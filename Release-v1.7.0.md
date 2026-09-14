# NeoGeoSDK v1.7.0

**The 2D Engine Release - September 14, 2026**

The release tag identifies the publication commit on `neo_universal_2d`.
It includes the C/C++ 2D engines, a 25-chapter demo, project-aware desktop
studios, and the current multi-game build setup.

- [Release and downloads](https://github.com/eaglesoftware777/neogeosdk/releases/tag/v1.7.0)
- [Demo ROM package 777](https://github.com/eaglesoftware777/neogeosdk/releases/download/v1.7.0/neogeosdk_v1.7.0_demo_777.zip)
- [Demo ZIP SHA-256](https://github.com/eaglesoftware777/neogeosdk/releases/download/v1.7.0/neogeosdk_v1.7.0_demo_777.sha256)
- [Release notes](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/CHANGELOG.md)
- [Installation and PDF addendum](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/RELEASE_v1.7.0.md)

## Prebuilt Demo

Verify the archive checksum, then extract into a new folder. It contains
the six `roms/demo/777-*` files, the matching `hash_eagle/demo/neogeo.xml`,
per-file checksums, and `BUILD.txt` identifying the exact source commit.
Supply your own compatible BIOS as `roms/neogeo.zip`; neither BIOS nor MAME
is included.

From the extracted folder on Linux/WSL:

```sh
mame neogeo -rompath roms -hashpath hash_eagle/demo -bios euro -cart1 demo -window -nofilter -waitvsync
```

On Windows CMD:

```bat
mame.exe neogeo -rompath roms -hashpath hash_eagle\demo -bios euro -cart1 demo -window -nofilter -waitvsync
```

Use the full executable path if MAME is not on PATH. Review BIOS and controller
mappings in your installation. A advances, C restarts except when reserved
for gameplay, and Sky Lance uses B to fire and D for a super missile.

Packaging preserves the committed ROM bytes: no art/audio rebuild. File sizes,
manifest CRC/SHA-1, SHA-256, and ZIP integrity are checked. This publication
is not a new emulator or hardware playthrough claim.

## Documentation and Toolchains

The existing manual and overview PDFs remain attached. They are September 13
snapshots; the addendum covers the current 25 chapters, shared demo_plus
sources, desktop workbenches, and archive names.

The attached `x-tools-v3.tar.xz`, `x-tools-v3-win.zip`, and their `SHA256SUMS.txt`
are unchanged. The demo ZIP has its own separately named checksum file.

See [[Build-and-Installation]], [[Desktop-Studios]], and [[Game-Engine-Layer]].
