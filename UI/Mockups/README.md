# Mockups

Interactive HTML boards, one self-contained file each (inline CSS, inline JS,
fonts and art embedded as data URIs, no external requests).

| File | Screen |
|---|---|
| `board-roam-hud-v1.html` | Roam HUD: order board, bells pill, location chip, minimap (tap for the big map), rucksack + basket dock, contextual CTA, Music/Sound/Help |
| `board-roam-hud-portrait-v1.html` | Roam HUD laid out for a tall phone |
| `board-toy-shop-v1.html` | Toy Shop room: awning, shop tabs, wishlist strip, item cards, needed-item highlight, detail panel with Take |
| `board-workshop-room-v1.html` | Workshop room: four station cards with status badges, garland, exit |
| `board-assemble-minigame-v1.html` | Assemble mini-game: parts tray, dashed ghost target, step dots, Hint and Skip |
| `board-wrap-minigame-v1.html` | Wrap mini-game: bonus timer, tile grid, Skip and confirm |
| `board-delivery-result-v1.html` | Delivery result: speech bubble, stars, score breakdown with combo, Continue |
| `board-upgrade-shop-v1.html` | Upgrade Shop: price buttons with icon and price centred, level pips, locked row |
| `all-boards-v1.html` | Every board at all three sizes, side by side |

## Sizes

Each board fills its viewport and adapts, so open a file and resize to check it.
The three targets are:

- **Desktop** 1280x720
- **Phone landscape** 844x390 — chrome and art shrink, panels stay in one screen
- **Phone portrait** 390x844 — rows stack, the dock goes full width, side panels drop below

The `*-preview.png` files are desktop screenshots for a quick look in GitHub.

## Interactive

Tap the minimap to open the big map, close it with the X. Shop item cards
select and update the detail panel. Buttons have a pressed state.
