# SDK Library Reference

This is the v1.7.0 high-level map of the 68000 SDK. Use the tagged headers and
manual for complete types, units, and valid ranges:

- [Public header: sdk/neogeo.h](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/sdk/neogeo.h)
- [Implementation: sdk/neogeolib.c](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/sdk/neogeolib.c)
- [Programmer's manual](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/PROGRAMMERS_MANUAL.md)
- [C engine API](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/API_2D_ENGINE_C.md)
- [C++ engine API](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/API_2D_ENGINE_CPP.md)

## Graphics and FIX

| API family | Responsibility |
|---|---|
| `setSCB2`, `setSCB3`, `setSCB4`, `setSCB1_2` | Build shrink, position, height, chain, and tile attribute words |
| `vram_sprite`, `vram_SCB1`, `vram_SCB234` | Upload sprite control data |
| `vram_sprite_mvx`, `vram_sprite_mvy` | Update sprite position |
| `load_palettes`, `setBACKDROP` | Palette RAM and backdrop control |
| `mess_out`, `mess_out_clipped`, `mess_out_vram` | Text with explicit coordinates or VRAM addressing |
| `clearFix`, `clearSprs` | Low-level layer cleanup; use engine scene ownership for ordinary transitions |

FIX transparency depends on the encoded glyph pixels, not a magic white or black
background colour. Index 0 must remain transparent. Use the generated blank tile
and current text routines; do not replace spaces with arbitrary glyph numbers.

## Timing, Input, and Engine

`waitVbl()` synchronizes to the next frame. Use the engine's joystick module for
held/edge input and special-move state, rather than adding unrelated polling and
debounce logic in each chapter.

The C entry header is `sdk/2d_engine/ng_engine.h`. Start with
`ng_game_engine_init()` and one `ng_game_engine_frame()` per VBlank;
[[Game-Engine-Layer]] covers module responsibilities.

## Sound

Initialization, playback, mixing, stops, voices, and tempo are documented in
[[Sound-System-Guide]]. Sample/track constants are in
[`sdk/sound_ids.h`](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/sdk/sound_ids.h); they are not interchangeable
with raw Z80 command bytes.

## Build and Debug

See [[Build-and-Installation]] for setup and
[the GDB guide](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/GDB_GUIDE.md) for offline symbols versus live remote
debugging. Build a matching P1 and symbol file before debugging; another game's
`out/game` does not describe the current ROM.
