# Runbook: рендер Blender-анимаций/фильмов на арендованном GPU-сервере

Инструкция для Claude (и человека) — как гнать длинные высококачественные рендеры на внешнем headless GPU-инстансе. Локальная машина (RTX 5050 Laptop, 8 GB VRAM, WSL/Windows) — для творческой итерации; облако — для финального рендера и тяжёлой генерации.

## Когда это нужно
- Разрешение > 1080p, длинные секвенции, высокие сэмплы, тяжёлые сцены.
- Генеративное 3D (TRELLIS / Hunyuan3D), которому мало 8 GB VRAM.
- Параллельный рендинг кадров (render farm).

## Выбор инстанса
- Провайдеры: **RunPod, Vast.ai, Lambda, Paperspace**, AWS/GCP (дороже).
- GPU: NVIDIA с большим VRAM — **RTX 4090 24GB** (дёшево, ~$0.3–0.7/час), A5000, A6000, A100. Все поддерживают **OptiX** (RT-ядра) → кратно быстрее ноутбучной CUDA.
- Диск: хватит 30–100 GB под Blender + ассеты + кадры.
- ОС: Ubuntu 22.04/24.04. Доступ по SSH (console-only — этого достаточно, GUI не нужен).

## Установка на сервере (headless)
```bash
# Blender headless — тянем LTS-архив, распаковываем (совпадать с локальной 4.5.x LTS!)
cd ~ && wget -q https://download.blender.org/release/Blender4.5/blender-4.5.11-linux-x64.tar.xz
tar xf blender-4.5.11-linux-x64.tar.xz && ln -sf ~/blender-4.5.11-linux-x64/blender /usr/local/bin/blender
# ffmpeg для склейки видео (на локальной WSL его НЕТ — на сервере ставим обязательно)
sudo apt-get update && sudo apt-get install -y ffmpeg
blender --version   # проверка
```
Blender рендерит **полностью без дисплея** через `-b`. Xvfb НЕ нужен для чистого рендера. (Xvfb нужен только если хочется гонять интерактивный blender-mcp аддон на сервере — тогда `xvfb-run blender ...`.)

## Перенос сцены — КРИТИЧНО
- **Запаковать ассеты в .blend** перед отправкой: в Blender `File → External Data → Pack Resources`, или скриптом `bpy.ops.file.pack_all()`. Иначе на сервере серые материалы (пути к текстурам не резолвятся, особенно Linux↔Windows).
- Проверить, что рендер-движок = **CYCLES** и в сцене нет ссылок на внешние линкнутые .blend.
- Передача: `scp packed.blend user@host:~/proj/` или git/облако. Держать проект в репозитории — инстансы эфемерны, диск теряется при остановке.

## Включить GPU + OptiX на сервере (headless-скрипт)
Cycles по умолчанию рендерит на CPU — устройство надо задать явно. Файл `gpu_setup.py`:
```python
import bpy
scene = bpy.context.scene
scene.render.engine = 'CYCLES'
prefs = bpy.context.preferences.addons['cycles'].preferences
prefs.compute_device_type = 'OPTIX'      # на облачных NVIDIA доступен, в отличие от нашего WSL
prefs.get_devices()
for d in prefs.devices:
    d.use = (d.type == 'OPTIX')          # только GPU, CPU выключаем
scene.cycles.device = 'GPU'
scene.cycles.denoiser = 'OPTIX'          # OptiX-денойзер быстрый, на GPU
scene.render.use_persistent_data = True  # НЕ пересобирать сцену каждый кадр (анимация!)
print("GPU:", [d.name for d in prefs.devices if d.use])
```

## Рендер: ВСЕГДА PNG-секвенция, не сразу видео
Секвенция кадров надёжнее: упал на 800-м кадре — не потеряешь ролик, докинешь только недостающие кадры. mp4 собираем потом через ffmpeg.
```bash
blender -b packed.blend --python gpu_setup.py \
  -o //frames/frame_#### -F PNG \
  -s 1 -e 250 -a
# -s/-e/-a можно и внутри .blend через frame_start/end; -a рендерит всю секвенцию
```
Многокадровый прогресс виден в stdout (`Fra:N`). Долгий рендер запускать через `nohup`/`tmux`, чтобы пережил разрыв SSH:
```bash
tmux new -s render 'blender -b packed.blend --python gpu_setup.py -o //frames/f_#### -F PNG -a; echo DONE'
```

## Склейка видео (ffmpeg на сервере)
```bash
# из PNG-секвенции в H.264 mp4, 24 fps, высокое качество
ffmpeg -y -framerate 24 -i frames/f_%04d.png \
  -c:v libx264 -crf 16 -pix_fmt yuv420p -preset slow out_1080p.mp4
# 4K downscale-вариант / прокси — по вкусу. Для YouTube: yuv420p обязателен.
```

## Забрать результат
```bash
scp user@host:~/proj/out_1080p.mp4 .   # или заливка в облако/S3
```
После — **остановить инстанс** (почасовая оплата!).

## Оценка стоимости/времени
- Локально мы мерили ~1.8 с/кадр (CUDA, 800×600, 48 сэмплов). На RTX 4090 + OptiX при 1080p и разумных сэмплах — обычно быстрее на кадр даже при большем разрешении.
- Прикидка: 250 кадров × ~3 с ≈ 12 мин GPU-времени ≈ копейки. Полноценный фильм на минуты → часы GPU, планировать бюджет.

## Генеративное 3D (текст→модель) — тоже сюда, на облачный GPU
Локально не вышло: на машине **нет свободных 8 GB VRAM** под Hunyuan3D, а у **Hyper3D/Rodin бесплатного API больше нет** (только business-подписка). Вывод — генерацию 3D гоним на том же арендованном GPU:
- **Hunyuan3D / TRELLIS** ставим на 24GB-инстанс (RTX 4090/A6000) как локальный inference-сервер (у Hunyuan это `:8081`), лимит VRAM снят, оплата — только почасовая аренда, без пофайлового API.
- Blender-MCP аддон может указывать `hunyuan3d_api_url` на этот сервер (если инстанс доступен по сети/туннелю), либо генерим модели скриптом на сервере и импортим `.glb` в сцену.
- **Дешёвая альтернатива без своего сервера:** `fal.ai` хостит Rodin/Hunyuan с оплатой per-generation (центы за модель) — в аддоне это режим `FAL_AI` + ключ fal.ai. Дешевле business-подписки Hyper3D, если генераций немного.

## Гдё Claude driving это делает
- Claude Code прекрасно живёт на headless-Linux по SSH — может генерить/править .blend скриптами, запускать рендер, склейку, забор результата. Автоматизировать через bash-обёртки, а не через blender-mcp аддон (аддон отказывается работать в `-b` фоне; для рендера он и не нужен).
- Пайплайн: локально собрать/превью → pack → залить → на сервере headless-рендер PNG → ffmpeg → забрать.

## Чек-лист «не потерять время»
- [ ] Версия Blender на сервере == локальной LTS
- [ ] Ассеты запакованы (`pack_all`) — нет серых материалов
- [ ] `gpu_setup.py`: OPTIX + device GPU + persistent_data + OptiX denoiser
- [ ] Рендер в PNG-секвенцию, не в mp4 напрямую
- [ ] ffmpeg установлен, финальный mp4 в `yuv420p` (для YouTube)
- [ ] Долгий рендер в tmux/nohup
- [ ] Проект в git — инстанс эфемерный
- [ ] Остановить инстанс после забора результата
```
