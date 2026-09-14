# Build and Installation

**Release: v1.7.0.** For a prebuilt demo, use [[Release-v1.7.0]]; no compiler is
needed. This page covers building from source.

## Checkout and SDKHOME

Clone the repository wherever you keep your projects. Check out `v1.7.0` in
a clean release checkout. There is no required Windows drive or clone path.

When unset, `SDKHOME` defaults to the parent of the checkout. Put extracted
toolchains alongside it:

```text
<parent>/
  <checkout>/
  x-tools-v3/          Linux/WSL
  x-tools-v3-win/      native Windows
```

Set `SDKHOME` to that parent if using another layout. Linux prefers v3, then
installed v2 and legacy x-tools. Windows prefers v3-win, then v2-win, then
the existing SysGCC-style fallback. Do not use Windows .exe tools for a Linux build.

## Linux and WSL

Install system dependencies on Ubuntu/Debian:

```sh
sudo apt-get update
sudo apt-get install git build-essential cmake srecord sqlite3 mame python3 python3-pip python3-venv
```

From the checkout, create an isolated Python environment:

```sh
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install numpy Pillow pypng
python3 -c "import numpy, PIL, png; print('Build dependencies OK')"
```

For the desktop studios, also install `PyQt6 scipy` in this environment.
Use Linux `python3`, `wla-z80`, `wlalink`, and MAME under WSL.
See the [dependency guide](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/DEPENDENCIES.md) for WLA-DX installation.

Download `x-tools-v3.tar.xz` from the
[release](https://github.com/eaglesoftware777/neogeosdk/releases/tag/v1.7.0),
verify it with the attached toolchain `SHA256SUMS.txt`, and extract it into
the parent directory. From the checkout with the default layout:

```sh
../x-tools-v3/m68k-unknown-elf/bin/m68k-unknown-elf-gcc --version
make GAME=demo GAME_CFG_FILE=games/demo/game.cfg all
make GAME=demo GAME_CFG_FILE=games/demo/game.cfg test
```

MAME requires your separately supplied Neo Geo BIOS. WSL graphical sessions
also need a working display/audio environment; see the
[WSL setup notes](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/README.md#installation-on-wsl).

## Windows CMD

Install GNU Make, Python with the `py` launcher, `wla-z80`/`wlalink`,
and MAME. Extract the attached `x-tools-v3-win.zip` beside the checkout.
Check its checksum with PowerShell `Get-FileHash -Algorithm SHA256`.

Use the same interpreter for package installation and builds:

```bat
py -0p
py -m pip install --upgrade pip
py -m pip install numpy Pillow pypng
py -c "import numpy, PIL, png; print('Build dependencies OK')"
make --version
wla-z80 --version
wlalink --version
..\x-tools-v3-win\m68k-unknown-elf\bin\m68k-unknown-elf-gcc.exe --version
make -f MakefileWin32.mak GAME=demo GAME_CFG_FILE=games/demo/game.cfg all
make -f MakefileWin32.mak GAME=demo GAME_CFG_FILE=games/demo/game.cfg test
```

Do not substitute `pip` or `pip3` from a different Python installation.
For desktop tools, add `py -m pip install PyQt6 scipy`.
An existing custom compiler can be selected with `TOOLCHAIN=legacy` and
`M68K_ELF_ROOT=<your toolchain root>`; see the
[toolchain guide](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/TOOLCHAIN.md).

## Main Targets

Run from the repository root, adding `-f MakefileWin32.mak` on Windows.

| Target | Purpose |
|---|---|
| `make` / `make p1` | Build the 68000 program ROM |
| `all` | Rebuild graphics, FIX, sound, and P1 |
| `art` | Sprite/background C1 and C2 ROMs and generated metadata |
| `sfix` | FIX S1 ROM |
| `sound` | Samples, V-ROM, music/patch tables, and M1 |
| `test` | Launch existing ROMs in MAME using the matching software list |
| `clean` | Remove P1 and related program intermediates |
| `clean-all` | Remove all generated build outputs; rebuild before testing |

`samples` uses the bundled Python WAV conversion path by default.
SoX is optional and must be selected explicitly with `SOX=...`.
Installing a Python package named sox does not install the executable.

## Sound Driver Selection

```sh
make GAME=demo m1rom
make GAME=demo m1rom-asm
make GAME=demo m1rom USE_Z80C=1
make GAME=demo m1rom-c
make GAME=demo compare-driver
```

- `m1rom`/`m1rom-asm`: default `sound/driver/driver.asm`.
- `USE_Z80C=1` alone: compile the C path, but still link the playable ASM driver.
- `m1rom-c`: explicitly link the experimental C driver.
- `compare-driver`: build both for comparison; do not assume functional equivalence.

See [[Sound-System-Guide]] and the [sound documentation](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/SOUND_DRIVER.md).

## Debugging and Further Reading

Use `debug-build`, `debug-artifacts`, `gdb`, and `gdb-remote` as described
in the [GDB guide](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/GDB_GUIDE.md). Offline GDB disassembly is distinct
from a live emulator debug server.

- [Complete setup and dependency list](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/DEPENDENCIES.md)
- [Build rules and game integration](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/MAKEFILE_INTEGRATION.md)
- [Add a game](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/ADDING_A_GAME.md)
- [[Desktop-Studios]]
