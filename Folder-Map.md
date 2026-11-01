# Folder Map

Same names as the plugin AppData root. Full contract: [content-library.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/content-library.md).

| Folder | Role |
| --- | --- |
| `controllers/` | Custom controller layout JSON (nested brand/device OK) |
| `effects/volume/` | Volume engine `.fs` looks |
| `effects/audio/` | Audio engine `.fs` looks |
| `effects/media/` | Media / texture `.fs` looks (not movies) |
| `effects/shader-field/` | Shader Field `.fs` looks |
| `effects/patterns/` | Strip `.kernel` patterns |
| `action-editor/toolbox/` | Action Editor tool `.fx` (+ optional shaders) |
| `action-editor/gradients.json` etc. | Swatches — plugin create-on-save |
| `triggers/effects/` | Trigger timelines (`*.action.json`) |
| `triggers/triggers.json` | Bindings — plugin create-on-save |
| `movie-sync/` | Catalog, shared looks, VLC helper, authoring notes |
| `docs/` | Catalog, format, device notes |
| `scripts/` | Catalog generator + smoke tests |

Missing files ⇒ missing rows in that engine’s library list.
