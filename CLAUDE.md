# blender-idea — руководство для агента

Проект: AI, который превращает промпты в 3D-сцены и анимацию через **Blender + MCP + LLM (Claude)**. Долгосрочная цель — ролики/фильмы. Управление: Claude Code (в WSL) ↔ MCP-мост ↔ Blender.

## СНАЧАЛА ПРОЧТИ: текущий сетап

- **Основной Blender — нативный на Windows 11, версия 5.1.2**, управляется через MCP-сервер `blender`. Удобный GUI + **OptiX** на RTX 5050 (быстрый рендер).
- **MCP-мост**: `blender-mcp` (репо ahujasid) запускается Claude Code в WSL и коннектится к сокету аддона Blender на `localhost:9876`. WSL↔Windows работает, потому что в WSL включён `networkingMode=mirrored` (общий localhost).
- **В начале каждой сессии**: убедись, что Windows-Blender открыт и в нём запущен сервер (боковая панель `N` → вкладка **BlenderMCP** → **Connect to Claude**). Порт `9876` может держать только ОДИН Blender.
- **Проверка, к кому подключён**: выполни `platform.system()` (ждём `Windows`) + `bpy.app.version_string` (`5.1.2`); OptiX — через `cycles` prefs (`OptiX present: True`).
- Legacy WSL-Blender (4.5.11 LTS в `~/apps/`) **устарел и остановлен** (можно удалить). **НЕ удаляй** `~/dev/blender-idea/blender-mcp` — это код MCP-моста, который запускает Claude Code.
- Файлы .blend сохранены из 5.1.2 → в старом 4.5.11 могут не открыться (обратной совместимости нет).

## Рендер (Cycles на OptiX)

```python
scene.render.engine='CYCLES'
prefs.compute_device_type='OPTIX'; [d.use=(d.type=='OPTIX') for d in prefs.devices]
scene.cycles.device='GPU'; scene.cycles.denoiser='OPTIX'
scene.render.use_persistent_data=True   # для АНИМАЦИИ обязательно — не пересобирать сцену каждый кадр
```
- Скорость: ~1.05 c/кадр @ 800×600, 48 сэмплов, OptiX-денойз; первый кадр ~5.5 c (компиляция ядра).
- **Долгий рендер** (`bpy.ops.render.render(animation=True)`) упрётся в таймаут MCP-сокета («No data received»), но **в Blender продолжит рендериться**. Не повторяй вызов — жди из bash появления **`moov`-атома**: `strings out.mp4 | grep -q moov` (НЕ по «плато» размера файла — оно ложно срабатывает на середине).
- В WSL **нет ffmpeg/ffprobe** — кадры извлекай рендером PNG из Blender.
- **Blender 5.x**: у `render.image_settings` есть `media_type` (IMAGE|VIDEO). Ставь `IMAGE` перед `file_format='PNG'`, `VIDEO` перед `FFMPEG` — иначе ошибка enum.
- `get_viewport_screenshot` на софт-GL даёт ЧЁРНЫЙ кадр — используй offscreen-рендер. На Windows-Blender может работать.

## Конвенция работ

- Каждая сцена → `works/<NN-slug>/`: `.blend` в корне, картинки/видео в `renders/`.
- **Паковать ассеты** (`bpy.ops.file.pack_all()`) перед сохранением/переносом — иначе текстуры отваливаются (Linux-пути, кросс-ОС).
- Windows открывает WSL-файлы по UNC: `\\wsl.localhost\Ubuntu\home\ilyaa\dev\blender-idea\...`.
- Сделано: `01` качество (HDRI+PBR), `02` ассеты (кресло), `03` анимация (облёт-дуга), `04` geometry-nodes (разброс книг), `05` sketchfab (монстера), `06` lego-animation (12-сек сюжет с персонажем).

## Грабли (проверено на практике)

- **`keyframe_insert` ВСЕГДА с `frame=f`** — иначе все ключи лягут на текущий кадр и перезапишутся → застывшая поза.
- **Анимация персонажа без ручного риггинга**: строй фигуру из примитивов, суставы — **Empties**; меш парентим с `child.matrix_parent_inverse = parent.matrix_world.inverted()` (снимок world ДО парентинга), тогда вращение пустышки крутит конечность вокруг сустава. Анимируем `rotation_euler` пустышек + `location`/`rotation_euler` корневой пустышки.
- **Камера для комнаты со стенами**: фронтальная дуга-качание, а не полный 360° turntable (иначе половину времени видны глухие спины стен).
- PolyHaven/Sketchfab включаются через `scene.blendermcp_use_*` (или чекбоксы в панели). **Токен Sketchfab** храни в аддоне, НЕ коммить в репо.

## Генеративное 3D (текст→модель) — ТОЛЬКО ОБЛАКО

Локально не выходит: нет свободных 8 ГБ VRAM под Hunyuan3D; у Hyper3D/Rodin бесплатного API больше нет (только business). Генерацию гнать на **арендованном GPU (24 ГБ)** — см. `docs/cloud-gpu-blender-render.md`. Дешёвая альтернатива без своего сервера — `fal.ai` (режим `FAL_AI`, оплата per-generation). Sketchfab (бесплатный токен) тянет готовые модели как замену генерации.

## Облачный рендер / фильмы

`docs/cloud-gpu-blender-render.md` — полный раннбук: headless-рендер длинных/высококачественных анимаций на GPU-сервере (`blender -b` + PNG-секвенция + ffmpeg), запуск генеративки там же.
