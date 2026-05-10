# Build and Installation

This page documents the current repository layout, install requirements, `SDKHOME`
usage, and the default versus experimental sound-driver build paths.

The Neo Geo is a hardware-first SNK platform built around a 68000 main CPU, a
Z80 sound subsystem, and the YM2610. This SDK follows that model closely. It is
meant for self-made games, demos, and homebrew projects that want low-level Neo
Geo development with modern build tooling rather than a large abstraction layer.

## SDKHOME Layout

Both makefiles expect `SDKHOME` to point to the directory that contains both
`neogeosdk/` and `x-tools/`.

```text
SDKHOME/
  neogeosdk/
  x-tools/
```

If `SDKHOME` is unset, both makefiles default to the parent directory of the
repository checkout.

Examples:

```bash
export SDKHOME=$HOME/neogeo
export SDKHOME=/mnt/c/neogeo
```

```bat
set SDKHOME=D:\projects\arcade
set SDKHOME=E:\homebrew\snk
```

## Linux

Install the base packages:

```bash
sudo apt-get update
sudo apt-get install git mame srecord cmake build-essential python3 python3-pip python3-numpy python3-pil sqlite3 sox
python3 -m pip install --user pypng
```

Install `wla-z80` and `wlalink`:

```bash
git clone https://github.com/vhelin/wla-dx.git
cd wla-dx
cmake -S . -B build
cmake --build build -j
sudo cp build/binaries/wla-z80 build/binaries/wlalink /usr/local/bin/
```

Install the Linux 68000 cross compiler by extracting `x-tools.tar` from the
project release page so that `x-tools/` lands next to the repository checkout:

```bash
mkdir -p $HOME/neogeo
cd $HOME/neogeo
curl -L -o x-tools.tar https://github.com/eaglesoftware777/neogeosdk/releases/download/v1.2.0/x-tools.tar
tar -xf x-tools.tar
```

Verify:

```bash
$HOME/neogeo/x-tools/m68k-unknown-elf/bin/m68k-unknown-elf-gcc --version
```

Typical layout:

```text
$HOME/neogeo/neogeosdk
$HOME/neogeo/x-tools
```

Build:

```bash
export SDKHOME=$HOME/neogeo
cd $SDKHOME/neogeosdk
make all
make test
```

## WSL

Use the Linux `Makefile`, not `MakefileWin32.mak`.

WSL should use:

- Linux `python3`
- Linux `wla-z80` / `wlalink`
- Linux `$(SDKHOME)/x-tools/...`

Do not point the WSL build at the Windows SysGCC tree.

Typical WSL setup:

```bash
sudo apt-get update
sudo apt-get install git mame srecord cmake build-essential python3 python3-pip python3-numpy python3-pil sqlite3
python3 -m pip install --user pypng

mkdir -p $HOME/neogeo
cd $HOME/neogeo
git clone https://github.com/eaglesoftware777/neogeosdk.git
curl -L -o x-tools.tar https://github.com/eaglesoftware777/neogeosdk/releases/download/v1.2.0/x-tools.tar
tar -xf x-tools.tar

export SDKHOME=$HOME/neogeo
cd $SDKHOME/neogeosdk
make all
```

If the checkout lives on `/mnt/c/...`, the rule is still the same:

```bash
export SDKHOME=/mnt/c/neogeo
cd /mnt/c/neogeo/neogeosdk
make sound
```

## Native Windows

Recommended layout:

```text
<sdk root>\neogeosdk
<sdk root>\x-tools
```

The Win32 makefile accepts a configurable `M68K_ELF_ROOT`. The tested default is a
SysGCC-style layout:

- `C:\SysGCC\m68k-elf\bin\m68k-elf-gcc.exe`
- `C:\SysGCC\m68k-elf\bin\m68k-elf-ld.exe`
- `C:\SysGCC\m68k-elf\bin\m68k-elf-objcopy.exe`

Install Python from python.org or the Microsoft Store so the `py` launcher is
available.

Install Python packages:

```bat
py -m pip install numpy pillow pypng
```

Install a Windows `m68k-elf` GCC toolchain such as a SysGCC-style package, then
verify:

```bat
C:\path\to\m68k-elf\bin\m68k-elf-gcc.exe --version
```

If your toolchain is not under `C:\SysGCC\m68k-elf`, pass its root to `make`:

```bat
make -f MakefileWin32.mak M68K_ELF_ROOT=D:\toolchains\m68k-elf all
```

The Windows build also requires:

- GNU Make
- `wla-z80`
- `wlalink`
- MAME
- optional `sox`

Verify the core Windows tools:

```bat
make --version
wla-z80 --version
wlalink --version
mame -help
```

Build:

```bat
set SDKHOME=D:\projects\arcade
make -f MakefileWin32.mak all
```

## Sound Build Notes

`sox` is optional on both Linux and Windows.

`make samples` uses the bundled Python WAV converter by default on both Linux and
Windows.

Set `SOX=/path/to/sox` only when you explicitly want the SoX conversion path.

No separate Python `sox` module is required.

## Key Targets

```text
make all             : art + sfix + sound + p1
make sound           : samples + vrom + fmpatches + fm + mml + ssgconfig + ssg + m1rom
make p1              : build only the 68000 game ROM
make art             : rebuild sprite C ROMs
make sfix            : rebuild S1 FIX ROM
make m1rom           : authoritative ASM sound-driver build
make m1rom-c         : experimental C-linked sound-driver build
make compare-driver  : compare ASM and C M1 outputs
make debug-build     : build P1 with debug symbols and linker map
make debug-artifacts : write size, symbols, readelf, map, and disassembly files
make gdb-trace       : generate dump/gdb_trace.txt from a batch GDB script
make gdb             : open GDB on out/game
make gdb-remote      : open GDB and connect to GDB_REMOTE=host:port
```

On Windows, use the same target names with `-f MakefileWin32.mak`.

## Debug and Trace Builds

Linux:

```bash
make debug-build
make debug-artifacts
make gdb-trace
make gdb
make gdb-remote GDB_REMOTE=localhost:1234
```

Windows:

```bat
make -f MakefileWin32.mak debug-build
make -f MakefileWin32.mak debug-artifacts
make -f MakefileWin32.mak gdb-trace
```

Generated debug files:

- `dump/game.size.txt`
- `dump/game.sym`
- `dump/game.readelf`
- `dump/game.debug.dump`
- `dump/game.map`
- `dump/gdb_trace.gdb`
- `dump/gdb_trace.txt`

If the bundled cross-GDB cannot start because of host library dependencies,
override it:

```bash
make gdb-trace GDB=/path/to/m68k-gdb
```

The P1 build crops the linked program to the full 512 KB program ROM window
before byte swap and padding. This avoids truncating larger 68000 builds at 128 KB.

## Game Engine Integration

The repository contains `sdk/ng_*` game-engine modules, and the default
makefiles already compile and link them into the 68000 game binary.

The linker scripts reserve `game_engine_bss` for the engine state objects.

The current default module set includes level/camera, FIX cache, sprite groups,
actions, characters, NPCs, physics, border constraints, events, timers, status,
progress, and properties.

For the current integration path, use:

- [[Game-Engine-Layer]]
- https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/MAKEFILE_INTEGRATION.md

## Artbox Integration

Artbox is rule-driven through `artbox/assets.cfg`.

Important generated files:

- `artbox/assets_manifest.json`
- `artbox/out.srt`
- `artbox/sprite_meta.h`
- `artbox/screens.c`

Use [[Artbox-Graphics-Pipeline]] for the current category and naming rules.

## Default vs Experimental Sound Driver

- `sound/driver/driver.asm` is the authoritative playable sound runtime.
- `sound/driver/driver.c` is the experimental migration path.

Build modes:

```bash
make m1rom
make m1rom USE_Z80C=1
make m1rom-c
make compare-driver
```

- `make m1rom` builds the default ASM runtime.
- `make m1rom USE_Z80C=1` compiles the experimental C path while still linking the
  final playable M1 from `driver.asm`.
- `make m1rom-c` links the experimental C runtime into the output M1.

## Release Assets

The release page publishes:

- a source snapshot
- a ROM bundle
- `x-tools.tar` for the Linux toolchain layout

`x-tools.tar` stays on the release page, but it is not refreshed by every
documentation or ROM-only update.
