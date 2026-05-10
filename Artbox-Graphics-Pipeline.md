# Artbox Graphics Pipeline

Artbox converts PNG artwork into Neo Geo graphics data and generated metadata.
The current pipeline is rule-driven through `artbox/assets.cfg`.

## Inputs

- `artbox/in/` for sprite and screen/background PNG sources
- `artbox/infix/` for FIX-layer PNG sources

## Rule Fields

Each `[rule:name]` section can define:

- `pattern`
- `mode`: `screen` or `sprite`
- `category`
- `fit`
- `anchor`
- `target_width` / `target_height`
- image-processing and palette settings

## Categories

Generated category constants:

```c
#define NG_ASSET_CATEGORY_BACKGROUND 0
#define NG_ASSET_CATEGORY_MAIN_CHARACTER 1
#define NG_ASSET_CATEGORY_OPPONENT 2
#define NG_ASSET_CATEGORY_NPC 3
```

Default filename rules:

| PNG pattern | Mode | Category |
| --- | --- | --- |
| `[0-9].png` | `screen` | `background` |
| `background_*.png` | `screen` | `background` |
| `zz_npc_forest_alley.png` | `screen` | `background` |
| `sprite_*.png` | `sprite` | `main_character` |
| `opponent_*.png` | `sprite` | `opponent` |
| `z_npc_*.png` | `sprite` | `npc` |

## Generated Files

- `artbox/assets_manifest.json`
- `artbox/out.srt`
- `artbox/sprite_meta.h`
- `artbox/screens.c`
- graphics ROM data used by the main build

`sprite_meta.h` exposes tile base, palette bank, strips, active rows, content
bounds, mode, and category for 68000-side sprite setup.

## Build

Linux / WSL:

```bash
cd artbox
./makeartbox.sh
cd ..
make
```

Windows:

```bat
cd artbox
makeartbox.bat
cd ..
make -f MakefileWin32.mak
```

## Runtime Use

The game can use `NGSpriteAssetMeta.category` to separate backgrounds,
main-character sprites, opponents, and NPCs without changing the graphics ROM
layout.
