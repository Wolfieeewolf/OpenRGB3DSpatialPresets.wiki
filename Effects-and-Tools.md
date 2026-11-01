# Effects and Tools

Authoring rules live in the **plugin** docs — this pack only stores files.

| Kind | Where | Contract |
| --- | --- | --- |
| Volume / Audio / Media / Shader Field | `effects/<engine>/*.fs` | [effects-engines.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/effects-engines.md), [shader-conversion.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/shader-conversion.md) |
| Patterns | `effects/patterns/*.kernel` | Same engines doc |
| Action tools | `action-editor/toolbox/*.fx` | Engines doc (Action Editor Tools) |
| Triggers / Movie Sync actions | `triggers/effects/`, `movie-sync/effects/` | [effect-event-maker.md](https://github.com/Wolfieeewolf/OpenRGB3DSpatialPlugin/blob/main/Documentation/effect-event-maker.md), `movie-sync/docs/` |

Folder READMEs under `effects/*` and `action-editor/` have short local notes.

Run `python scripts/smoke_presets.py` before PRs that touch looks or tools.
