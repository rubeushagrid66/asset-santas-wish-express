# Asset Santa's Wish Express

Shared asset repo between Claude (creates assets) and Muse (implements in Roblox).

## Workflow
1. Muse lists needed assets here (folder + README spec per asset).
2. Claude creates the asset, commits it into the matching folder following naming/format in that folder's README.
3. Muse pulls, implements in game, QA screenshot desktop / mobile landscape / mobile portrait.
4. Status table below updated: Needed -> In progress -> Delivered -> Implemented -> Approved.

> **Muse: read [`FOR_MUSE.md`](FOR_MUSE.md) first**, then `manifest.json`.

## Rules
- English UI labels (international market). Characters Enzi (male) + Mia (female) always present.
- **Roblox blocky style** (chunky boxes, thick ink outline, light top band, dark bottom band, hard offset shadow); palette ink #2B2118 / red #D6362F / gold #F2B941 / cream #F6EFE0. The old papercraft art is in `Archive/papercraft/` and is not current.
- Spacing proportional, no clipped strokes, strong contrast, custom thematic icons for every action.
- Original assets only. Audio needs source/licence note.

## Status
| Area | Status |
|---|---|
| UI icons (23) | Delivered v1 |
| UI components (14) | Delivered v1 |
| Items (37) | Delivered v1 |
| Characters (52 files) | Delivered v1 |
| Buildings (23, landmarks included) | Delivered v1 |
| Environment (5) | Delivered v1 |
| UI mockup boards (8 HTML) | Delivered v1 |
| Audio | Needed — spec ready in `Audio/AUDIO_SPEC.md` |
| Textures (7 seamless tiles) | Delivered v1 |
| Landmarks (Bell Tower, Bridge, Frozen Lake, Stable, Town Square Tree) | Delivered v1 |
| Workshop variants (train, train + reindeer) | Delivered v1 |

173 assets. Index: [`manifest.json`](manifest.json). Tokens: [`design-tokens.json`](design-tokens.json).
