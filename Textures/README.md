# Textures

Seamless tiles, 512x512, transparent-free (every tile is fully opaque). Each PNG
has its SVG source beside it. They repeat with no visible seam: any shape that
crosses an edge is drawn again on the opposite side.

| File | Use |
|---|---|
| `texture-snow-ground-v1` | open snow ground across the village |
| `texture-snow-path-v1` | trodden path, slightly darker and flatter than the ground |
| `texture-wood-planks-v1` | workshop and shop floors, four plank rows per tile |
| `texture-paper-grain-v1` | paper backing for UI panels, very subtle |
| `texture-felt-red-v1` | felt for Santa's coat and red fabric |
| `texture-ice-surface-v1` | frozen lake and ice patches |
| `texture-knit-pine-v1` | knitted wool for scarves and mittens |

Keep them subtle. They carry surface, not pattern: at in-game scale a texture
should read as material, never as wallpaper. Tile the snow and wood at roughly
8 studs per tile, the fabrics at 2 to 3 studs.

Recolour by tinting in engine rather than re-exporting: every tile is built from
one palette colour plus lighter and darker versions of it.
