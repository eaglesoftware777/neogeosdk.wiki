# Neo Geo SDK Wiki

This wiki is the high-level entry point for the 68000-side SDK and the current YM2610 sound stack.

## Main Pages

- [[Build-and-Installation]]
- [[Runtime-Layer]]
- [[SDK-Library-Reference]]
- [[Sound-System-Guide]]

## Repository Links

- Source repository: https://github.com/eaglesoftware777/neogeosdk
- SDK header: https://github.com/eaglesoftware777/neogeosdk/blob/main/sdk/neogeo.h
- SDK API guide: https://github.com/eaglesoftware777/neogeosdk/blob/main/SDK_API_GUIDE.md
- Runtime layer guide: https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/RUNTIME_LAYER.md
- Makefile integration note: https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/MAKEFILE_INTEGRATION.md
- Sound driver guide: https://github.com/eaglesoftware777/neogeosdk/blob/main/sound/SOUND_DRIVER_GUIDE.txt
- Changelog: https://github.com/eaglesoftware777/neogeosdk/blob/main/CHANGELOG.md

## SDK Structure

- `sdk/neogeo.h` is the public 68000-side SDK header.
- `sdk/neogeolib.c` contains the implementation of the graphics, FIX, timing, input, and sound helper functions.
- `sdk/sound_ids.h` contains named music, SFX, FM, SSG, and voice cue IDs.
- `sdk/ng_*.h` and `sdk/ng_*.c` provide the functional runtime layer.
- `sound/driver/driver.asm` is the authoritative playable YM2610 driver.
- `sound/driver/driver.c` is the experimental C migration path for the Z80 driver.

## Typical Workflow

1. Initialize the runtime state.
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

Runtime-layer pattern:

```c
game_runtime_init();

while (1) {
    waitVbl();
    game_interupt();
}
```

For the full call surface, use [[SDK-Library-Reference]].
For environment setup and build targets, use [[Build-and-Installation]].
