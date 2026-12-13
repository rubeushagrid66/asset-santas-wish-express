# Current State — Santa's Wish Express (for Claude)

Captured 2026-12-13 ~16:15–16:27 WIB directly from Roblox Studio Play
(place 94959617170526, Phase 1 Snowfall Village + R2 UI fixes, saved v7)
via the Studio MCP bridge `screen_capture`, driving the real game:
Mia's order (Robot) end to end, Kenji (RC Car) + Leo (Gingerbread Box)
orders, tree puzzle, all 5 shop rooms, all workshop stations.
Viewport is the Studio window (near-square); phone portrait/landscape
renders are NOT in this set yet.

Read `../../CLAUDE_BRIEF.md` first for what to generate. This folder is
only "what it looks like now" so you never need the owner to screenshot.

> Encoding note: the GitHub connector available to Muse only pushes
> UTF-8 text, so each screenshot is committed as `<name>.png.b64`
> (base64 of the PNG/JPEG bytes). Decode before viewing, e.g.
> `base64 -d 01-roam-town-square-tree.png.b64 > 01.png`.
> The index below lists the decoded names.

## Index

| File | Screen | Notes |
|---|---|---|
| 01-roam-town-square-tree.png | Roam, Town Square big tree | HUD: location chip, bells, music/sound/help, minimap, CTA, dock |
| 02-workshop-exterior.png | Workshop building outside | |
| 03-mia-house.png | Mia's house + Mia NPC + snowman | "Peek at Mia's wish" CTA |
| 04-enzi-house.png | Enzi's house | Enzi (male) + Mia (female) are mandatory in every game |
| 05-roam-village-wide.png | Village wide shot | Bell tower right, bakery centre distance |
| 06-big-map-popup.png | Big map popup (minimap tapped) | Labelled markers + shop-colour legend + close |
| 07-mia-wishlist-peek.png | Wishlist peek panel | Mia wants Robot (Toy Shop, Wire) |
| 08-toy-shop-exterior.png | Toy Shop outside, order active | |
| 09-toy-shop-room.png | Toy Shop room | Needed-by-Mia highlight, detail card, Take, dock under detail |
| 10-hud-order-board-dock.png | Roam HUD with active order | Order board top-left, dock bottom |
| 11-shop-doll-plush.png | Doll & Plush room | |
| 12-shop-sports.png | Sports Corner room | |
| 13-shop-book-art.png | Book & Art Nook room | |
| 14-shop-bakery.png | Bakery room | |
| 15-minigame-find-shelf.png | Mini-game: Find It on the Shelf | |
| 16-workshop-room.png | Workshop room, 7 station cards | Battery Bench "Ready for Mia" |
| 17-upgrades-panel.png | Upgrade Shop panel | Bells prices, centred price buttons |
| 18-minigame-wires-battery.png | Mini-game: Wires & Battery | Robot for Mia |
| 19-minigame-wrap-tie.png | Mini-game: Wrap & Tie | Left/Right fold, Ribbon, Bow |
| 20-deliver-at-mia-house.png | Deliver CTA at Mia's house | Basket 1/2 |
| 21-delivery-result-card.png | Delivery result card | Base/Time/Neatness/Combo, DELIVERED stamp, +12 bells |
| 22-minigame-tree-puzzle.png | Mini-game: Christmas Tree Puzzle | Ornament tray + dashed branches |
| 23-minigame-assemble-puzzle.png | Mini-game: Assemble Puzzle | RC Car parts Body/Cabin/Wheel/Light, ghost slots |
| 24-minigame-decorate-cookie.png | Mini-game: Decorate the Treat | Gingerbread for Leo |
| 25-workshop-word-desk-no-order.png | Workshop, Word Desk tapped with no word order | Toast "Nothing for this table yet" |
| 26-minigame-word-earlier-build.png | Mini-game: Greeting Card Words | EARLIER Phase 1 build (pre-R2 UI), included because no word wish was active during capture; layout may differ from current |

## Known flaws — owner complaints (2026-12-13, verbatim intent)

Owner playtested on phone and said, in substance:

- "kalo lg jalan juga banyak ada glitch gitu, bangunan2nya belum ada"
  (lots of glitches while walking; buildings feel unfinished/missing)
- "karakter masih jelek, bangunan jelek, interface berantakan,
  experience jelek" (characters ugly, buildings ugly, interface messy,
  experience bad)
- Earlier same day: card strokes clipped at container edges (fixed in
  R2, verify in 17), price-button icon/text placement improper with huge
  right spacing (fixed, verify in 17), low-contrast text, components
  overlapping container strokes. Standing rule: these must never recur.
- Standing quality bar: proportional spacing between objects /
  containers / icons, never cramped, balanced and proper; custom
  self-made icons for EVERY action, all interactive and representative
  of the game theme; smooth on desktop, mobile landscape, mobile
  portrait. English UI always (international market).

## Flaws visible in these captures (agent-observed)

- World is placeholder-grade: big tree is a dark undecorated stepped
  block (01, 05); houses are boxy with flat roofs and checkerboard
  snow ground (03, 05); village reads empty/dark, lamps make hard
  light discs; kid NPCs are crude block figures; Santa is barely
  readable from behind. This is the #1 asset need (see CLAUDE_BRIEF P0).
- Station icons are generic shapes, not thematic: Assemble = red X,
  Battery Bench = clock-like glyph, Wrap = plus, Word Desk = lines,
  Upgrade = Y-shape (16). Item icons are crude silhouettes (09).
- In modal rooms the order board sits partly above the top edge
  (AbsolutePosition y = -38 in Studio) and shop tabs/Exit sit at
  y = -20, i.e. clipped by the viewport top in this window size
  (09, 16). Needs checking at phone sizes too.
- Shop shelf cards are very tall with large empty middles (09);
  detail panel has a big empty gap above Shelf Search/Take.
- Wishlist panel (07) is mostly empty for a 1-item wish.
- Walking glitches reported by the owner are NOT visible in stills;
  no video in this set yet. Treat locomotion/camera polish as open.

## How this folder is maintained

Muse re-captures this set after each significant build and commits it
here, so Claude always reviews the current game from the repo alone.
Owner never needs to screenshot individual screens.
