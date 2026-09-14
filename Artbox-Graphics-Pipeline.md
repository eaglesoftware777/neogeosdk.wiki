# Artbox Graphics Pipeline

**v1.7.0** uses project-specific source art and generated asset metadata.
The shared conversion tools live under `artbox/`; game data normally lives
under `games/<game>/artbox/`.

## Source and Output

- `in/`: PNG sprite, effect, screen, and background sources.
- `infix/`: FIX-layer artwork.
- `assets.cfg`: per-name/category import rules.
- `assets_manifest.json` and `out.srt`: generated asset layout reports.
- `sprite_meta.h`, palette tables, and generated screen code: runtime metadata.
- C1/C2 ROMs: sprite/background pixels; S1 ROM: FIX pixels.

`GAME_ART_FROM` can share another game's input art; generated data and ROM IDs
still belong to the selected game. For example, `demo_plus` uses the demo
sources but builds the 778 ROM set.

## Conversion and Runtime Rules

Configure the real source dimensions, screen/sprite/background mode, fit,
anchor, transparency, and palette policy in the active game's `assets.cfg`.
Do not assume all assets are full screens or use one palette per whole image.

A 16x16 sprite tile is 4bpp: 128 bytes across the ROM pair, 64 bytes in C1
and 64 in C2. Pixel index 0 is transparent; indices 1..15 select visible
colours from the tile's palette bank. FIX graphics use 8x8 tiles, not the
sprite tile layout.

Load palettes separately from drawing. Bind tile base, stride, active bounds,
per-tile palette metadata, and strip capacity from the generated tables.
A palette preload must not draw a hidden screen; scene cleanup must not be
an asset-import side effect. Reserve and clear sprite windows when frames
change width, rather than guessing tile addresses or leaving chained tails.

Artbox quantizes to hardware limits; it cannot reproduce arbitrary 24-bit
images losslessly. Compare decoded ROM output to the original before changing
rules, keep source PNGs, and validate the resulting scene in MAME.

## Build and Inspect

```sh
make GAME=demo art
make GAME=demo sfix
python3 artbox/artbox_studio.py demo
```

Windows CMD:

```bat
make -f MakefileWin32.mak GAME=demo art
make -f MakefileWin32.mak GAME=demo sfix
py artbox\artbox_studio.py demo
```

- [Full pipeline guide](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/ARTBOX_PIPELINE.md)
- [Studio usage and accurate ROM/palette layouts](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/DESKTOP_STUDIOS.md)
- [Sprite ownership and video model](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/NEOUNIVERSAL_VIDEO_MODEL.md)
