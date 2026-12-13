# CLAUDE BRIEF — Asset Santa's Wish Express

**Read this one file. It contains everything you need to generate every asset.**
You (Claude) create the assets and commit them into this repo's folders.
Muse (the implementer) pulls them, builds them into the Roblox game, and QA-checks
desktop + mobile landscape + mobile portrait. You do not need any other file.

Repo: `asset-santas-wish-express` (private). Title: **Asset Santa's Wish Express**.

---

## 0. Style direction (current)

All art is **Roblox blocky**: chunky rectangular volumes with slightly rounded
corners, a thick `ink` outline, a lighter band across the top of every slab and a
darker band across the bottom, and a hard offset shadow. Characters are built from
stacked boxes like a Roblox avatar (box head, box torso, box limbs). Palette and
naming are unchanged.

The earlier soft papercraft illustrations are kept under `Archive/papercraft/` for
reference only. Do not build on them.

Read `manifest.json` at the repo root to find any asset by id, subject, category,
view or tag.

## 1. The game in one paragraph

**Santa's Wish Express** is a kid-friendly Roblox Christmas game (target age 5–40,
international market, **all UI text in English**). The player is Santa in Snowfall
Village, a snowy night village. Loop: peek at a child's wishlist thought-bubble over
their house → tap **Prepare Gift** (bonus timer starts, never a fail state) → visit
shops and take the items (limited rucksack slots) → return to Santa's Workshop →
assemble and/or wrap each gift in mini-games → put gifts in the basket → deliver to
the child's house → the child reacts with joy (the main reward) → score, 1–3 stars
and **Bells** currency → buy upgrades (bigger rucksack/basket, sleigh, reindeer,
elf table, map, workshop decor) → wishlists get bigger. Pillars: warm, never
stressful; the village is the toy (free roam first); one small decision each minute;
playable without reading (icons + colour + sound carry meaning, text assists);
hand-made feel, original assets, nothing generic or AI-looking.

Current state: Phase 1 is built and playable with code-drawn placeholder art
(12 houses, 5 shops, 30 items, 7 mini-games, upgrades). Your assets replace the
placeholders and set the real visual quality. The owner has explicitly said the
current buildings, characters and interface look bad and glitchy — your job is the
visual quality bar. One approved example asset's style gets multiplied across
everything, so consistency beats variety.

## 2. Visual style — locked, do not improvise

**Warm low-poly papercraft / felt, hand-crafted, organic imperfection.**
Think: faceted low-poly shapes, flat clean colour, strong silhouettes readable by a
5-year-old, slightly imperfect hand-drawn lines, paper/felt texture feel in UI,
thick warm-brown outlines, hard offset shadows (no blur), generous spacing.
Night village: blue-purple night sky, snow-cream ground, pine trees, red roofs,
**warm yellow-orange windows always lit** (the eye magnet), garland lights,
striped shop awnings, wooden shelves/trays.

### Palette (exact hex — use only these, plus tints/shades of them)

| Token | Hex | Role |
|---|---|---|
| snow | `#F6EFE0` | panels, tiles, ground cream (60%) |
| paper | `#E3D6BC` | icon backing, inactive, tracks |
| night | `#2A3558` | headers, night surfaces (30%) |
| sky | `#3E6FB0` | secondary, Sports Corner, Enzi's roof |
| santa | `#D6362F` | primary CTA (white text), badges, Toy Shop (10%) |
| santaDark | `#A92320` | small red text, stamps |
| pine | `#2E6B4A` | complete/ready/deliver, Doll & Plush |
| pineDark | `#1E4A32` | green fill behind white text |
| lamp | `#F2B941` | gold: currency, progress, highlight, combo, Bakery |
| lampSoft | `#FFD166` | icon highlight |
| ink | `#2B2118` | warm brown outlines, hard shadows, dark text |
| muted | `#54432F` | secondary text on snow (8.3:1 contrast) |
| wood / woodDark | `#C89B6A` / `#7A4E31` | trays, shelves, floors |
| tray | `#241A12` | dark inventory trays |
| window | `#FFB84D` | warm window glow |
| plum | `#7B4B94` | Book & Art Nook |

60-30-10 rule: snow/cream dominates, night/sky supports, santa red + lamp gold are
accents only. Shop colours are a code and must match everywhere (sign, minimap dot,
tab, item tag): Toy Shop red, Doll & Plush pine, Sports Corner sky, Book & Art
Nook plum, Bakery lamp gold.

### Typography

Fredoka (FredokaOne) everywhere — display, buttons, body, labels. No secondary
sans. English labels only. Numbers in English format `1,250`. Minimum body size
equivalent 12px on phone; nothing important below that.

### Shape language

- Thick ink outline: ~3px at 512px icon canvas (scale proportionally), panels 3px,
  tiles/buttons 2.5px, chips 2px.
- Hard offset shadow, no blur: chip 3, tile 4, panel 5 (at phone scale).
- Radius varies per element (tile 12, pill 18, card 10, panel 14, CTA 16 at phone
  scale) — never one radius for everything. Slight tilt ±1.3° on tiles/cards is
  welcome in mockups; stamps tilt −8°.
- Spacing scale 4/8/12/16/24. Text padding inside buttons ≥12px. Touch targets ≥48px.

## 3. Hard acceptance criteria (every asset, no exceptions)

These come from the owner's repeated, explicit complaints. An asset that breaks one
is rejected, however pretty:

1. **Spacing proportional, balanced, never cramped.** Generous padding inside every
   container; objects/icons never crowd edges or each other.
2. **No clipped strokes, ever.** Full outline visible inside the canvas/container
   with clear margin on all sides (≥8px at phone scale, ≥24px on a 512px canvas).
   This exact bug shipped twice; it must not happen again.
3. **Button content centred as a group.** Icon + label/price centred together with
   balanced left/right padding — never stuck left with dead space on the right.
4. **Contrast:** body text ≥4.5:1, large text ≥3:1. White text only on night, santa
   red (large bold only), santaDark, pineDark, ink, tray. Ink text on snow, paper,
   lamp. Never white on gold. Never grey-brown small text on cream.
5. **Custom thematic icon for every action.** Hand-drawn, representative of the
   Santa theme, interactive states where relevant (idle / hover / press / disabled).
   **Never keyboard glyphs (★ ● ▲ ■ $), never emoji as icons.** Stars, chevrons,
   close X, arrows are all drawn shapes.
6. **Readable small:** icons legible at 96px and 32px; silhouette first, detail second.
   Colour + shape coded (colour-blind safe: shapes differ too).
7. **English only** in any text baked into an asset. Prefer no baked text at all —
   Muse adds live text in Roblox; bake text only into signs/logos where specified.
8. **Original work only.** No copied/traced assets, no stock, no other game's art.
   Audio needs a source/licence note beside it.
9. **Characters Enzi (male) and Mia (female) always exist** in every deliverable
   set that includes children. Other names are fixed in §6 — do not rename anyone.

## 4. Formats and naming (exact)

| Asset kind | Deliver | Size / spec |
|---|---|---|
| Icon / item / character portrait | PNG transparent + SVG source beside it | PNG **512×512**, subject centred, ≥24px clear margin, no background, no drop shadow baked outside outline (hard shadow may be part of the drawing, inside margin) |
| Building / landmark concept | PNG transparent front 3/4 view + SVG or layered source | PNG **1024×1024**, ground line near bottom, ≥32px margin; plus a flat front elevation PNG 1024×768 if the design has signage |
| Character full body | PNG transparent + SVG source | PNG **1024×1024**, feet on a shared baseline, front view; side view 1024×1024 when asked |
| UI mockup / screen | Single self-contained **HTML file** (inline CSS/JS, no external requests) | Boards 1280×720 landscape; add 720×1280 portrait board for HUD screens; interactive states clickable |
| Panel / frame art | PNG transparent 9-slice-friendly + SVG | PNG **1024×1024**, corners clean, centre stretchable, note slice insets in the folder README |
| Texture (snow, wood, felt, paper) | PNG tileable | **512×512**, seamless edges, subtle (never noisy) |
| Music | WAV + OGG | 44.1kHz, seamless loop point noted, −14 LUFS integrated target |
| Foley / SFX / voice | WAV + OGG | 44.1kHz mono or stereo, trimmed tight, peak ≤ −3 dBFS, licence note `.md` beside it |
| 3D model (only if asked) | GLB | Low-poly, flat colours from palette, origin at ground centre, real-world scale note in README |

Naming: kebab-case with version suffix, e.g. `santa-with-boot-v1.png`,
`workshop-with-train-v1.png`, `icon-bells-v1.png`, `item-rc-car-v1.png`.
Revisions bump the version (`-v2`), never overwrite silently. Keep the source file
(SVG/HTML/project) beside every export.

## 5. Priority order — generate in this order

**P0 — style proof (do these first, owner approves the style before the rest):**
1. `Character/Santa/With Boot` — Santa full body
2. `Character/Enzi` — Enzi full body + portrait
3. `Character/Mia` — Mia full body + portrait
4. `Building/Workshop` — workshop exterior (base, no train)
5. `Building/House Variant 1` — one kid house exterior

**P1 — core game:** remaining houses/shops/landmarks, all 12 children, elf
shopkeepers, reindeer, all 30 item icons, full UI icon set, HUD + room mockups.
**P2 — depth:** environment set, panels, audio (music, foley, voice), Santa
variants, workshop train/reindeer variants, reference boards.

If you can only do some, do P0 perfectly rather than everything roughly.

## 6. Every asset needed, by folder

Commit each asset into the folder named here. Each folder already has a README spec;
this brief wins if they differ.

### Building/

Exteriors, front 3/4 view, snow on roofs/ground, warm lit windows, garland lights,
a readable sign shape (bake the English name into the sign only where noted).
Muse rebuilds each as low-poly Roblox geometry from your art — clear silhouette,
roof shape and sign shape matter more than texture detail. Each shop must be
recognisable from its silhouette + colour alone, without reading.

- `Building/Workshop/` — Santa's Workshop: cozy cabin-workshop, big door, chimney
  with smoke curl, warm windows, sign "Santa's Workshop", workbench glow inside
  the windows. Spawn point and upgrade home.
  - `Building/Workshop/With Train/` — same workshop + a small toy train on a loop
    of track around it (upgrade visual).
  - `Building/Workshop/With Train & Reindeer/` — plus reindeer + sleigh parked
    beside it (top upgrade visual).
- `Building/House Variant 1/` … `House Variant 4/` — four kid-house designs,
  distinct roof shape + wall colour each (one sky-blue roof for Enzi's house),
  chimney, wreath on door, one big warm window where the child appears, snowman
  or sled prop variation. 12 houses reuse these 4 with colour swaps.
- `Building/Toy Shop/` — red, awning, toy blocks/train sign shape.
- `Building/Doll & Plush/` — pine green, teddy sign shape, soft round windows.
- `Building/Sports Corner/` — sky blue, ball sign shape, striped awning.
- `Building/Book & Art Nook/` — plum, open-book sign shape, tall windows.
- `Building/Bakery/` — lamp gold, windmill or cupcake roof sign, warm oven glow.
- `Building/Town Square Tree/` — the big Christmas tree: layered pine, ornaments,
  star topper (drawn), garland lights, gift boxes at base, daily puzzle landmark.
- `Building/Bell Tower/` — village bell tower with visible bell, clock face.
- `Building/Frozen Lake/` — frozen pond, ice sheen, reeds, skaters' bench, sign.
- `Building/Bridge/` — small arched wooden bridge with garland railings.
- `Building/Stable/` — reindeer stable, hay, lanterns, name boards (blank).

### Character/

Full body front view + circular portrait (head/shoulders, snow background disc)
for every character. Cute proportions (big head), distinct silhouette, scarf/hat
colour coding. Children react at the window/door: also deliver one **happy
reaction pose** (jump/wave, arms up) per child. Enzi is male, Mia is female —
always present, never renamed.

- `Character/Santa/With Boot/` — **P0.** Santa: red suit, white fur trim, black
  belt with gold buckle, big black boots, hat with pompom, round glasses, warm
  beard, gift sack over shoulder. Friendly, not realistic.
  - `Character/Santa/Without Sack/` — same, sack removed (workshop state).
  - `Character/Santa/Raincoat/` — yellow raincoat + sou'wester variant (weather).
- `Character/Enzi/` — **P0, male.** Cheerful boy, sky-blue scarf/hat, loves trains.
- `Character/Mia/` — **P0, female.** Girl with red bow/scarf, loves plush toys.
- `Character/Leo/`, `Ava/`, `Noah/`, `Sofia/`, `Kenji/`, `Priya/`, `Mateo/`,
  `Freya/`, `Omar/`, `Luna/` — the other 10 children, each a distinct silhouette,
  skin tone, hairstyle and scarf colour; diverse and warm, no stereotypes.
- `Character/Elf Shopkeepers/` — 5 elves, one per shop, outfit in the shop colour,
  each with a tiny thematic prop (toy hammer, needle, whistle, book, rolling pin).
- `Character/Reindeer/` — one reindeer, friendly, red nose optional, harness with
  bells; side view too (it trots beside Santa / pulls the sleigh).

### Items/ — 30 gift items, icon each (512 PNG + SVG)

One folder per item, folder name = item name. Icon must read instantly at 32px;
it appears in thought bubbles, shop shelves, rucksack slots and order cards.

- Toy Shop: `RC Car`, `Robot`, `Toy Train`, `Music Box`, `Star Kite`,
  `Building Blocks` (folder names in repo: RC Car, Robot, Toy Train, Music Box,
  Kite, Building Blocks).
- Doll & Plush: `Teddy Bear`, `Bunny Plush`, `Dollhouse`, `Cloth Doll`,
  plus penguin plush and fox plush art into `Cloth Doll` folder is wrong — put
  extra plush variants as additional files in `Bunny Plush`/`Teddy Bear` folders
  named `item-penguin-plush-v1.png`, `item-fox-plush-v1.png`.
- Sports Corner: `Baseball`, `Baseball Glove`, `Roller Skates`, `Basketball`,
  plus wooden sled + jump rope as extra files in `Roller Skates` folder
  (`item-wooden-sled-v1.png`, `item-jump-rope-v1.png`).
- Book & Art Nook: `Story Book`, `Watercolour Set`, `Coloured Pencils`, `Puzzle`,
  `Snow Globe`, plus sketchbook as extra file in `Story Book` folder.
- Bakery: `Gingerbread Box`, `Candy Cane`, `Cookies`, `Hot Cocoa Mug`, plus
  cupcake box + fruit cake as extra files in `Cookies` folder.
- Also in repo folders: `Drum`, `Mittens`, `Scarf`, `Telescope`, `Toy Plane`,
  `Yo-yo` — deliver those icons too (future catalogue).

Assemble items (RC Car, Robot, Toy Train, Music Box, Building Blocks, Roller
Skates, Puzzle, Dollhouse) also need **part icons**: 4–6 separated parts on one
512 sheet each (e.g. RC car body/cabin/wheel/light) for the assemble mini-game,
same style, parts clearly separated with generous spacing.

### UI/

- `UI/Icons/` — full icon set, 512 PNG + SVG each, drawn, thematic, states
  idle/press/disabled where relevant: bells (currency — must read as a sleigh
  bell, not a lightbulb), rucksack, basket, order card, house, workshop hammer,
  wrap gift, sleigh, reindeer, map pin, minimap, music note, speaker, speaker
  muted, help question mark, close X (drawn), chevron down/up (drawn), star
  filled, star empty, timer hourglass, check tick, lock, hint lightbulb,
  skip fast-forward, double-score ×2 badge, shop awning per shop colour (5),
  upgrade icons (bigger rucksack, bigger basket, sleigh, reindeer, elf table,
  village map), decor icons (mini tree, rocking chair, rug, garland arch,
  fireplace, golden bell trophy).
- `UI/Panels/` — panel/frame art: snow panel with ink outline + hard shadow
  (9-slice), night header bar, dark inventory tray with dashed empty slots,
  order card frame, result card frame, speech bubble, thought bubble,
  "Needed by Mia" ribbon, DELIVERED stamp, garland light strip (tileable),
  striped awning (per shop colour), wooden shelf bar.
- `UI/Mockups/` — interactive HTML boards, 1280×720 (+720×1280 portrait for HUD):
  (1) roam HUD: order board top-left, bells pill top-right fit-content, small
  round minimap (tap → big popup map with close), merged rucksack+basket dock
  centre-bottom clear of joystick/jump zones, contextual CTA above dock, small
  location chip top-centre, round Music/Sound/Help icon buttons;
  (2) Toy Shop room: thin awning, shop tabs (active tab is the title, no duplicate
  heading), wishlist strip, 6 item cards fully visible no scroll no clipped
  strokes, needed item gold highlight + ribbon, detail panel with big Take button
  always visible + "For Mia" + "Takes 1 slot", exit small top-right, dock visible;
  (3) Workshop room: 4 station cards (Assemble Table, Wrap Table, Basket Rack,
  Upgrade Shop) with status badges, garland, exit;
  (4) Assemble mini-game: drag parts to dashed ghost silhouette, step dots,
  Hint + Skip; (5) Wrap mini-game; (6) delivery result card: stars, score
  breakdown, combo, speech bubble, Continue;
  (7) Upgrade Shop: price buttons with icon+price centred as a group, level pips,
  strong contrast. Every board must pass §3 at phone size.

### Environment/

- `Environment/Trees/` — pine tree variants (3 sizes/shapes), snow-loaded branches,
  one decorated mini tree.
- `Environment/Lamps/` — village lamp post with warm globe, lantern string.
- `Environment/Props/` — snowman, sled, gift boxes, fence segment, bench, signpost
  (blank boards), mailbox, barrels/crates, ice skates pair, hot cocoa stall cart.
- `Environment/Snow/` — tileable snow ground texture, path texture, roof snow cap
  shapes, falling-snow sprite (soft dot cluster, transparent).

### Audio/

Original or properly licensed only, licence note beside every file. Warm, gentle,
never startling; child-safe volume. Pitch variation will be done in code.

- `Audio/Music/` — adaptive layers as separate seamless loops, same tempo/key:
  `music-base` (celesta/music-box + pizzicato, roaming), `music-rhythm`
  (sleigh bells + light percussion, active order), `music-fanfare` (short warm
  delivery sting, not a loop), `music-workshop` (cozy indoor variant).
- `Audio/Foley/` — snow crunch steps (3 variants), wood floor steps, paper rustle,
  fold crease, ribbon pull + tink, puzzle pop (rising pitch set of 6), item pickup,
  rucksack full grumble-space thud, shop door bell (5 shop variants), UI click
  (small bell), coin/bell count tink, star chime, sleigh bells loop, reindeer
  trot, error gentle boop (never harsh), success chime.
- `Audio/Voice/` — Santa: warm "Ho-ho-ho!", "Merry Christmas!", thinking hum,
  full-bag line "Ho-ho… full already!"; children: happy gasp, giggle, "Yay!
  Thank you, Santa!" (a few voice variants). English only.

### Reference/

- `Reference/` — mood/style boards you create to lock the look: village at night
  key art 1920×1080, character lineup sheet, building lineup sheet, colour/script
  sheet. These guide Muse's Roblox rebuilds; label them `reference-*-v1.png`.

## 7. Delivery workflow

1. Generate in priority order (§5). Commit each finished asset into its folder in
   this repo with the naming in §4. One asset (or one coherent set) per commit,
   message like `asset: santa-with-boot v1`.
2. Update the status table in the root `README.md` (Needed → Delivered) for what
   you shipped.
3. If a spec here is ambiguous, choose the warmer, simpler, more readable option
   and note the choice in that folder's README — do not block on questions.
4. Muse then implements: icons become Roblox ImageLabels/sprite sheets, building
   and character art becomes low-poly geometry + costume/NPC rebuilds, mockups
   become HUD layout, audio becomes SoundGroups with adaptive layers. Muse QA-
   screenshots desktop / mobile landscape / mobile portrait and reports flops back
   as new version requests (`-v2`) in the same folders.

## 8. What "done" looks like

P0 set approved by the owner for style → P1 complete → game rebuilt with your art →
owner playtests on phone → fix list → `-v2` revisions. Quality bar, in the owner's
words: spacing proportional and balanced, custom thematic icons on every action,
everything interactive, smooth on desktop, mobile landscape and mobile portrait,
no clipped strokes, no low-contrast text, nothing overlapping container strokes —
and it must not look generic, dated or AI-made.
