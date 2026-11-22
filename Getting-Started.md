# Getting Started

The [OpenRGB 3D Spatial plugin](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin) is only the engine — it ships with **no effects**. This pack is where the looks, tools and device layouts come from. Without it the Effect Library is empty and pressing Start does nothing.

## 1. Install the plugin first

Follow the [plugin Getting Started guide](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/wiki/Getting-Started) (Windows users: don't skip the two Qt DLLs).

## 2. Download this pack

Green **Code → Download ZIP** on the [presets repo](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPresets), or `git clone` it.

## 3. Copy the folders in

Copy into the plugin folder (create it if it doesn't exist):

| OS | Plugin folder |
| --- | --- |
| Windows | `%AppData%\OpenRGB\plugins\settings\OpenRGB3DSpatialPlugin\` |
| Linux / macOS | `~/.config/OpenRGB/plugins/settings/OpenRGB3DSpatialPlugin/` |

| Folder | You get | Need it? |
| --- | --- | --- |
| `effects/` | All the looks in the **Effect Library** | **Yes** |
| `controllers/` | Ready-made device layouts (**Object Creator → Add from preset**) | Recommended |
| `action-editor/` | Tools for building your own light shows | If you use Actions |
| `triggers/` | Lighting that fires on events | If you use Triggers |
| `movie-sync/` | Lighting synced to video (VLC) | If you use Movie Sync |

If you've customised `triggers.json` or swatches, merge rather than overwrite.

## 4. Restart OpenRGB

Effects show up under **Run → Effect Library**. To update, download again and copy over the top.

## For content authors: smoke test

From the presets repo root:

```text
python scripts/smoke_presets.py
```

Optional GLSL compile check: `python scripts/smoke_presets.py --compile-glsl` (needs `moderngl`).
