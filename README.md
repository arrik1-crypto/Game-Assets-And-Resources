# Game Assets And Resources

Source-of-truth storage for art, audio and reference material used by the games
in this organisation. Assets here are kept **unmodified**. Game repositories
import from this repository through their own pipelines and commit the processed
results.

---

## `metroidvania-pack/`

A Metroidvania asset pack organised by tutorial chapter. Consumed by
**Crimson Vespers** (`Claude-Code-Game-Studios`).

```
ch_01_player_foundations/     hero spritesheet, state diagram
ch_02_world_building_foundations/
                              forest tileset, autotile template (+ .aseprite),
                              level-bounds / transition / spawn gizmos
ch_03_game_systems/           UI audio, 3 music tracks, alagard font,
                              logo, save point, door/switch, input icons
ch_04_player_abilities/       ability + movement SFX, ability icons,
                              dust effects, weapon smears, destructible props
ch_05_enemies/                slime spritesheet + SFX, heart pickup,
                              AI gizmo icons
ch_06_boss_battles/           boss spritesheet, boss effects, boss music,
                              boss design worksheets (PDF)
```

### Key files and their geometry

| File | Size | Frame | Grid | Notes |
|---|---|---|---|---|
| `ch_01.../hero.png` | 1280×320 | 80×80 | 16×4 | Character ≈ 56 px tall |
| `ch_05.../slime/slime.png` | 288×96 | 48×32 | 6×3 | Row 0 hop, row 1 burst, row 2 reform |
| `ch_06.../nega_pink_box.png` | 640×560 | — | — | Boss; frame layout not yet mapped |
| `ch_02.../forgotten_forest_example_tileset.png` | 1024×512 | 16×16 | 64×32 | Forest theme |
| `ch_03.../fonts/alagard.ttf` | — | — | — | Pixel serif; project-wide UI font |
| `ch_03.../music/*.ogg` | — | — | — | title / dungeon / forest loops |

### Hero animation map

Verified frame-by-frame against the source sheet. Indices are into the 16×4 grid.

| Animation | Frames | Notes |
|---|---|---|
| idle | 0–11 | |
| run | 16–23 | |
| jump / fall | 20 / 22 | **No dedicated airborne poses in the pack** — mid-stride run frames substitute |
| crouch | 33 | **No dedicated crouch pose** — low sword-guard frame substitutes |
| attack (3 steps) | 32–35, 36–39, 40–43 | |
| morph ball | 44–46 | Used as the Mist Dash form |
| hurt | 47 | |
| death | 48–57 | |

## How Crimson Vespers consumes this

```bash
# from the Claude-Code-Game-Studios checkout
python3 tools/asset-pipeline/import_pack_assets.py \
    --pack ../Game-Assets-And-Resources/metroidvania-pack
```

The importer:

- downscales the hero **2:1** (80×80 → 40×40) to match that project's 16 px tile
  grid and ~28 px protagonist — see that repo's `design/art-bible.md` §4.1;
- writes a JSON manifest beside each spritesheet describing frame size, grid
  columns and animation ranges;
- copies audio and fonts verbatim.

Nothing in this repository is edited by the importer. To change how an asset is
used, change the importer — not the source.

## Adding a pack

1. Extract it under a descriptive top-level directory.
2. Record frame geometry and any animation mapping in this README, including
   gaps (missing poses are the single most common surprise).
3. Add an importer mapping in the consuming game's asset pipeline.

## Licensing

These assets are third-party. Confirm the pack's licence terms before shipping
anything built on them commercially. No licence file was supplied with the
upload; treat redistribution as restricted until that is resolved.
