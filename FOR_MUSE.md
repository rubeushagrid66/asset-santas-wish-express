# For Muse — how to read and use this repo

Start here. This file is the entry point for the implementer agent. Read it
first, then `manifest.json`, then only the folder you are working in.

Last updated: 2026-12-13. Asset set: **blocky v1** (173 assets).

---

## 1. What changed, in one paragraph

Every asset in this repo is now **Roblox blocky**: chunky rectangular volumes
with slightly rounded corners, a thick `ink` outline, a lighter band across the
top of each slab and a darker band across the bottom, and a hard offset shadow.
Characters are stacked boxes like a Roblox avatar. The earlier soft papercraft
illustrations are kept under `Archive/papercraft/` for reference only — do not
build from them. The palette, the naming rules and `CLAUDE_BRIEF.md` are
unchanged.

## 2. Read in this order

1. `FOR_MUSE.md` — this file.
2. `manifest.json` — the index of every asset. Query it instead of walking folders.
3. `design-tokens.json` — colours (two themes), type scale, spacing, radius, shadow.
4. `CLAUDE_BRIEF.md` — the full brief: palette roles, shape language, hard
   acceptance criteria, formats, the complete asset list by folder.
5. The folder README for whatever you are implementing.

## 3. manifest.json

One JSON object. `assets` is a flat array; each entry looks like this:

```json
{
  "id": "icon-rucksack-v1",
  "subject": "Icons",
  "category": "ui",
  "view": "icon",
  "version": 1,
  "status": "blocky-v1",
  "style": "roblox-blocky",
  "png": "UI/Icons/icon-rucksack-v1.png",
  "svg": "UI/Icons/icon-rucksack-v1.svg",
  "width": 512,
  "height": 512,
  "tags": ["icon", "ui"]
}
```

- `category` is one of `ui`, `ui-component`, `item`, `character`, `building`,
  `environment`, `mockup`.
- `view` is `icon`, `full-body`, `reaction`, `portrait`, `three-quarter`,
  `front-elevation`, `component` or `screen`.
- `png` and `svg` are paths from the repo root. **Several contain spaces**
  (`Character/Santa/With Boot/...`, `Building/House Variant 1/...`), so quote
  them in shell commands.
- A later version suffix (`-v2`) replaces the `-v1` entry of the same subject
  and view. Never assume `-v1` is current without checking the manifest.
- `manifest.json` also carries `palette`, `style`, `outline`, `language` and
  `counts`.

Current counts: 52 character files, 37 items, 23 UI icons, 23 buildings,
14 UI components, 8 mockup previews, 5 environment props.

## 4. Where things are

| Folder | What | Size |
|---|---|---|
| `UI/Icons/` | 23 UI icons | PNG 512, SVG beside it |
| `UI/Panels/` | panel art (9-slice), button states, slots, progress bar | PNG 1024 / component sizes |
| `UI/Mockups/` | the interactive HTML boards — see §5 | HTML + preview PNG |
| `Items/<Item Name>/` | the 37 gift icons, named `item-<slug>-v1` | PNG 512 |
| `Character/<Name>/` | 12 children, each plain, `-happy`, `-portrait` | full body PNG 1024, portrait 512 |
| `Character/Santa/<Variant>/` | `With Boot`, `Raincoat`, `With Sack`, `Without Sack` | same |
| `Character/Elf Shopkeepers/`, `Character/Reindeer/` | 3 elves, 1 reindeer | PNG 1024 |
| `Building/` | workshop (3 variants), 4 houses, 5 shops, 5 landmarks | PNG 1024 three-quarter, 1024x768 front elevation |
| `Environment/` | tree, lamp post, snowman, fence, crate | PNG 512 |
| `Textures/` | 7 seamless tiles: snow, path, wood, paper, felt, ice, knit | PNG 512, SVG beside it |
| `Reference/` | 4 style boards: key art, character lineup, building lineup, colour and shape sheet | PNG 1920 wide |
| `Reference/Current State/` | screenshots of the live game, base64 encoded | decode before viewing |
| `Archive/papercraft/` | the old style, reference only | — |

Every PNG is transparent and has its editable SVG beside it. The SVGs have all
text converted to outlines, so no font file is needed to open them.

## 5. The UI boards

`UI/Mockups/*.html` are self-contained HTML files: inline CSS, inline JS, the
font and all art embedded as data URIs, **no external requests**. Open one in a
browser; it fills the viewport and adapts.

Each board is checked at three sizes, and the real game UI should match at all
three:

| Target | Size | What the layout does |
|---|---|---|
| Desktop | 1280x720 | full layout |
| Phone landscape | 844x390 | chrome and art shrink, every panel stays inside one screen, no scrolling |
| Phone portrait | 390x844 | rows stack, the dock goes full width, side panels move below the main panel |

Boards: `board-roam-hud-v1`, `board-roam-hud-portrait-v1`, `board-toy-shop-v1`,
`board-workshop-room-v1`, `board-assemble-minigame-v1`, `board-wrap-minigame-v1`,
`board-delivery-result-v1`, `board-upgrade-shop-v1`, and `all-boards-v1` which
shows every board at all three sizes at once.

Interactive bits: the minimap opens the big map and closes with the X, shop item
cards select and update the detail panel, buttons have a pressed state.

To pull values out of a board, read its `:root` block — the tokens there are the
same ones in `design-tokens.json`.

## 6. Rules that still bind every asset

From `CLAUDE_BRIEF.md` §3, repeated here because they are the ones that get broken:

1. Generous padding. Nothing crowds an edge or another object.
2. No clipped strokes. At least 24px clear on a 512 canvas, 32px on 1024.
3. Button content centred as a group — icon and label together, balanced padding.
4. Contrast: body text at least 4.5:1, large text 3:1. White text only on
   `night`, `santa` (large bold only), `santaDark`, `pineDark`, `ink`, `tray`.
   Ink text on `snow`, `paper`, `lamp`. Never white on gold.
5. A drawn icon for every action. Never a keyboard glyph, never an emoji. The
   live build currently uses an emoji magnifying glass on the Shelf Search
   button — replace it with `UI/Icons/icon-timer-v1` or a drawn search icon.
6. Icons must read at 96px and 32px.
7. English only in any text baked into an asset.
8. Original work only.
9. Enzi (male) and Mia (female) exist in every set that includes children.

## 7. Notes from the current build

Read against `Reference/Current State/`:

- Shop item art is still generic circles. Swap in `Items/<Item>/item-*-v1.png`.
- The Shelf Search button uses an emoji. See rule 5 above.
- Panel corners, shadows and radii vary between screens. `UI/Panels/` and the
  boards in `UI/Mockups/` set one consistent system: radius 12 tile, 18 pill,
  10 card, 14 panel, 16 CTA at phone scale, hard offset shadow, no blur.
- No phone portrait or phone landscape captures exist in `Current State/` yet.
  When you capture them, the boards above are what to compare against.

## 8. Landmarks and part specs

The five landmarks are in: `Building/Bell Tower`, `Building/Bridge`,
`Building/Frozen Lake`, `Building/Stable`, `Building/Town Square Tree`. The two
workshop variants are in `Building/Workshop/With Train` and
`Building/Workshop/With Train & Reindeer`.

Each of those seven folders has a `part-spec.md` beside the art: a table of
parts with sizes in studs and the exact palette hex for each, so you can build
the low-poly geometry without measuring the PNG. One stud is about 23px in the
1024 reference.

## 9. What is not here yet

**Audio** — nothing in `Audio/` is filled. `Audio/AUDIO_SPEC.md` now lists every
file to source: 4 music loops, 29 foley sounds, 13 voice lines, with formats,
loudness targets, the adaptive-music behaviour to implement, a licence-note
template and a priority order. Audio has to be recorded, commissioned or
licensed; it cannot be generated here.

**Textures are done** — 7 seamless 512 tiles in `Textures/`, with tiling advice
in its README. **Reference boards are done** — 4 style boards in `Reference/`,
including a colour and shape sheet with every token, hex and role.

**3D GLB models** are the only art left. The landmark `part-spec.md` files cover
the geometry for those in studs.

## Blank UI kit (UI/Panels/Blank)
Label-free, 9-sliceable button/progress sprites used by the game (`ArtUIKit`): primary, primary-press, neutral, success, disabled, cream buttons plus `progress-track-v1` / `progress-fill-v1`. Draw text in code on top of them; never bake labels into sliceable art.
