# 2D Game Engine Layer

The v1.7.0 C engine lives in `sdk/2d_engine/`. Its C ABI is the common
contract; `sdk/2d_engine_plus/` supplies the C++ implementation and wrappers.
Use `USE_2D_PLUS=1` for the C++ engine. The demo_plus project shares the
main demo's scenes, art, and sound rather than maintaining another reel.

## Entry Points

```c
#include "sdk/2d_engine/ng_engine.h"

void NEOGEO_USER run_game(void)
{
    ng_game_engine_init();
    while (1) {
        waitVbl();
        ng_game_engine_frame();
    }
}
```

Call from an initialized game entry path, not a replacement for cartridge
startup or interrupt vectors. Configure scene assets and frame hooks for real
gameplay. Use the [tutorial project](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/games/tutorial) as a minimal example.

## Modules and Responsibilities

- Characters and NPCs: fixed pools, actions, frame binding, facing, and callbacks.
- Physics: fixed-point motion, gravity, solid collision, and grounded state.
- Joystick: held/pressed/released input, move recognition, jump, and attack helpers.
- Camera and levels: world-space motion, follow/dead-zone modes, bounds and parallax.
- Palette assets: independent uploads; palette effects do not allocate sprites.
- Sprite windows: slot ownership, maximum strip count, and stale-tail cleanup.
- Scene lifecycle: explicit resource reset and optional synchronized transitions.
- Render queue: controlled VRAM uploads, priorities, and dirty state.
- Particles, feedback, and depth: bounded effects, impact/shake, and perspective shrink.
- FIX, events, timers, status, properties, and progress: UI and gameplay state.

## Rendering Model

```text
Artbox metadata -> asset registry -> owned sprite window -> render queue -> VRAM
```

Backgrounds, characters, NPCs, and effects must not overwrite each other's
sprite slots. Palette RAM and FIX tiles are separate resources. Keep logic
updates separate from uploads; do not add hidden screen draws to preload colours
or repeatedly clear all VRAM inside a normal frame.

## References

- [Engine concepts and integration](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/GAME_ENGINE_LAYER.md)
- [C API: signatures and argument descriptions](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/API_2D_ENGINE_C.md)
- [C++ API](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/API_2D_ENGINE_CPP.md)
- [Rendering ownership model](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/NEOUNIVERSAL_VIDEO_MODEL.md)
- [Scene-by-scene demo and source locations](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/DEMO_CHAPTERS.md)

The older [[Runtime-Layer]] page remains as a navigation alias.
