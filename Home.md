# NeoGeoSDK Wiki

**NeoGeoSDK v1.7.0 - The 2D Engine Release**

NeoGeoSDK is a C/C++ homebrew development environment for SNK Neo Geo hardware:
68000 game code, the Z80/YM2610 sound subsystem, sprite and FIX graphics, and
reusable 2D engine modules. The v1.7.0 release includes a 25-chapter showcase,
six game projects, and project-aware Artbox Studio and Sound Studio.

## Start Here

- [[Release-v1.7.0]]: release downloads and the ready-to-run demo ROM package (777).
- [[Build-and-Installation]]: Linux, WSL, Windows, dependencies, and toolchains.
- [[Desktop-Studios]]: graphics and sound authoring tools.
- [[Game-Engine-Layer]]: characters, scenes, camera, physics, input, and rendering.
- [[Artbox-Graphics-Pipeline]]: PNG sources, conversion rules, metadata, and ROMs.
- [[SDK-Library-Reference]]: low-level graphics, FIX text, input, and sound calls.
- [[Sound-System-Guide]]: driver APIs, sample formats, and build modes.

## Release Source

The [release page](https://github.com/eaglesoftware777/neogeosdk/releases/tag/v1.7.0)
and [source tree](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0) follow the `v1.7.0` tag.
Wiki reference links are pinned to that tag rather than to an older main branch.

- [README and setup](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/README.md)
- [Release notes](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/CHANGELOG.md)
- [Demo chapters and controls](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/DEMO_CHAPTERS.md)
- [Game project layout](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/GAMES.md)
- [Programmer's manual](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/PROGRAMMERS_MANUAL.md)

## Repository Layout

- `sdk/neogeo.h`, `sdk/neogeolib.c`: low-level 68000 API.
- `sdk/2d_engine/`: C engine and public C ABI.
- `sdk/2d_engine_plus/`: C++ engine implementation and wrappers.
- `games/<game>/game.mk`: game sources, ROM ID, and shared-asset selection.
- `games/<game>/artbox/`: source art, rules, and generated metadata.
- `games/<game>/sound/`: project audio, with shared/root fallbacks where configured.
- `sound/driver/driver.asm`: default playable sound driver.
- `sound/driver/driver.c`: experimental C sound-driver path.
- `roms/<game>/`: generated ROMs; `hash_eagle/<game>/neogeo.xml`: matching MAME software list.

Eagle Software: https://eaglesoftware.biz
