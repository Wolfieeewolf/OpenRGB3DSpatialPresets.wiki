# Controller Presets

Layout JSON for **Object Creator → Add from preset**.

- Format: [docs/PRESET_FORMAT.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets/blob/master/docs/PRESET_FORMAT.md)
- Catalog: [docs/PRESET_CATALOG.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets/blob/master/docs/PRESET_CATALOG.md)
- Template: [template.controller.json](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets/blob/master/template.controller.json)
- How to contribute: [CONTRIBUTING.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets/blob/master/CONTRIBUTING.md)

## Quick rules

- One device/kit layout per file under `controllers/`
- `controller_name` must match OpenRGB’s device string
- `controller_location` stays `1:1` in this repo (portable)
- After edits: `python scripts/generate_preset_catalog.py`

Issue forms: **new controller preset** / **preset correction** (blank issues disabled).
