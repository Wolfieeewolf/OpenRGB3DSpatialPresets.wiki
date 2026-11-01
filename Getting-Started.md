# Getting Started

## Prerequisites

1. A working [OpenRGB3DSpatialPlugin](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin) build (OpenRGB **1.0**, Plugin API **5**, matching **Qt 6**).
2. This presets repo (clone or download).

## Install the pack

Copy into the plugin data root (merge with any files you already customized):

```text
Windows: %AppData%\OpenRGB\plugins\settings\OpenRGB3DSpatialPlugin\
Linux:   ~/.config/OpenRGB/plugins/settings/OpenRGB3DSpatialPlugin/
```

You need at least:

- `effects/` — Effect Library looks
- `controllers/` — Object Creator presets (optional but useful)
- `action-editor/toolbox/` — Action Editor tools (optional)
- `triggers/` / `movie-sync/` — if you use those features

Restart OpenRGB after copying.

## Smoke test

From the presets repo root:

```text
python scripts/smoke_presets.py
```

Optional GLSL compile check: `python scripts/smoke_presets.py --compile-glsl` (needs `moderngl`).

## Controllers only

Copy [`controllers/`](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets/tree/master/controllers) only, then in the plugin: **Object Creator → Add from preset**.
