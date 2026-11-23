# Getting Started

The [OpenRGB 3D Spatial plugin](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin) contains no effects of its own. This pack provides the effects, tools and device layouts; without it, the Effect Library is empty.

## 1. Install the plugin first

Follow the plugin's [Getting Started](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/wiki/Getting-Started) guide, including the Qt files it lists for your OS.

## 2. Download this pack

Green **Code → Download ZIP** on the [presets repo](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets), or `git clone` it.

## 3. Copy the folders in

Copy into the plugin folder (create it if it doesn't exist):

| OS | Plugin folder |
| --- | --- |
| Windows | `%AppData%\OpenRGB\plugins\settings\OpenRGB3DSpatialPlugin\` |
| Linux / macOS | `~/.config/OpenRGB/plugins/settings/OpenRGB3DSpatialPlugin/` |

| Folder | Contents | Required |
| --- | --- | --- |
| `effects/` | Effects shown in the **Effect Library** | Yes |
| `controllers/` | Ready-made device layouts (**Object Creator → Add from preset**) | Recommended |
| `action-editor/` | Tools for building light shows | For Actions |
| `triggers/` | Lighting played on events | For Triggers |
| `movie-sync/` | Lighting synchronised with video in VLC | For Movie Sync |

If you have customised `triggers.json` or the Action Editor swatches, merge the files rather than overwriting them.

## 4. Restart OpenRGB

Effects appear under **Run → Effect Library**. To update, download the latest version and copy it over the existing folders.

## For content authors: smoke test

From the presets repo root:

```text
python scripts/smoke_presets.py
```

Optional GLSL compile check: `python scripts/smoke_presets.py --compile-glsl` (needs `moderngl`).
