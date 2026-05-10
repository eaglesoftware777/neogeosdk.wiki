# Neo Geo SDK Wiki

This wiki is the high-level entry point for the 68000-side SDK and the current YM2610 sound stack.

## Main Pages

- [[Build-and-Installation]]
- [[Game-Engine-Layer]]
- [[Artbox-Graphics-Pipeline]]
- [[SDK-Library-Reference]]
- [[Sound-System-Guide]]

## Repository Links

- Source repository: https://github.com/eaglesoftware777/neogeosdk
- SDK header: https://github.com/eaglesoftware777/neogeosdk/blob/main/sdk/neogeo.h
- SDK API guide: https://github.com/eaglesoftware777/neogeosdk/blob/main/SDK_API_GUIDE.md
- Game engine guide: https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/GAME_ENGINE_LAYER.md
- Artbox pipeline guide: https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/ARTBOX_PIPELINE.md
- Makefile integration note: https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/MAKEFILE_INTEGRATION.md
- Sound driver guide: https://github.com/eaglesoftware777/neogeosdk/blob/main/sound/SOUND_DRIVER_GUIDE.txt
- Changelog: https://github.com/eaglesoftware777/neogeosdk/blob/main/CHANGELOG.md

## SDK Structure

- `sdk/neogeo.h` is the public 68000-side SDK header.
- `sdk/neogeolib.c` contains the implementation of the graphics, FIX, timing, input, and sound helper functions.
- `sdk/sound_ids.h` contains named music, SFX, FM, SSG, and voice cue IDs.
- `sdk/ng_*.h` and `sdk/ng_*.c` provide the 2D game engine layer.
- `artbox/assets.cfg` controls PNG conversion modes and asset categories.
- `artbox/sprite_meta.h` is generated metadata for sprite/background setup.
- `sound/driver/driver.asm` is the authoritative playable YM2610 driver.
- `sound/driver/driver.c` is the experimental C migration path for the Z80 driver.

## Typical Workflow

1. Initialize the game engine state.
2. Clear FIX and sprite state.
3. Load palettes and build sprite control block values.
4. Upload sprite or FIX content.
5. Initialize sound and trigger the desired music/effects.

Minimal pattern:

```c
soundInit();
clearSprs();
clearFix();

fixtext_out(10, 10, "INSERT COIN", 0);
playSFX(SOUND_SFX_COIN_CHIME);
```

Game-engine pattern:

```c
game_engine_init();

while (1) {
    waitVbl();
    game_engine_frame();
}
```

Current engine highlights:

- world-space characters with camera-adjusted sprite drawing
- horizontal, vertical, and both-axis camera scroll helpers
- action scripts for input-driven idle, run, jump, hit, and attack states
- NPC and opponent helpers built on the character pool
- optional physics bodies, solids, and world-bound resolution

Current debug support:

- `make debug-build`
- `make debug-artifacts`
- `make gdb-trace`
- `make gdb`
- `make gdb-remote GDB_REMOTE=host:port`

For the full call surface, use [[SDK-Library-Reference]].
For environment setup and build targets, use [[Build-and-Installation]].
