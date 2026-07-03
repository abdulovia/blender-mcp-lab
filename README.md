# blender-idea

Эксперименты по генерации 3D-сцен и анимации в **Blender** под управлением LLM через **MCP** (Model Context Protocol). Идея: описываешь сцену/действие текстом — ассистент строит геометрию, настраивает материалы и свет, расставляет ассеты, анимирует и рендерит.

Репозиторий носит показательный характер — это галерея результатов и накопленные заметки по пайплайну. Исходные `.blend` в репозиторий не включены (тяжёлые, с запакованными текстурами); здесь — рендеры, видео и документация.

## Стек

- **Blender 5.1.2** (нативно на Windows), рендер в **Cycles на OptiX** (GPU).
- **MCP-мост** [`ahujasid/blender-mcp`](https://github.com/ahujasid/blender-mcp) — управление Blender из ассистента.
- Ассеты: **PolyHaven** (HDRI, PBR-текстуры), **Sketchfab** (готовые модели).

## Галерея

| Работа | Что демонстрирует |
|---|---|
| **01 — Качество** | HDRI-освещение + PBR-текстуры + Cycles |
| **02 — Ассеты** | импорт фотореалистичной мебели |
| **03 — Анимация** | облёт камеры (видео) |
| **04 — Geometry Nodes** | процедурный разброс объектов |
| **05 — Sketchfab** | готовая модель растения в сцене |
| **06 — Lego-анимация** | персонаж из примитивов с сюжетом (видео) |

### 01 — Качество: HDRI + PBR + Cycles
![quality](works/01-quality-hdri-pbr/renders/room_cycles.png)

### 02 — Готовые ассеты
![furniture](works/02-assets-furniture/renders/room_furnished.png)

### 04 — Geometry Nodes: процедурный разброс
![geonodes](works/04-geometry-nodes-scatter/renders/books_dense.png)

### 05 — Sketchfab: монстера в углу
![sketchfab](works/05-sketchfab-plant/renders/room_monstera.png)

### 06 — Lego-анимация (12 сек)
![lego](works/06-lego-animation/renders/poster.png)

Видео: [`03` облёт](works/03-animation-turntable/renders/room_arc0001-0096.mp4) · [`06` Lego-сюжет](works/06-lego-animation/renders/lego_story0001-0288.mp4)

## Документация

- [`CLAUDE.md`](CLAUDE.md) — рабочий гайд по сетапу, рендер-пайплайну и граблям.
- [`docs/cloud-gpu-blender-render.md`](docs/cloud-gpu-blender-render.md) — раннбук по рендеру длинных/высококачественных анимаций на арендованном GPU-сервере.
