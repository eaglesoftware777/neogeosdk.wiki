# Build and Installation

This page documents the current repository layout, install requirements, `SDKHOME`
usage, and the default versus experimental sound-driver build paths.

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
set SDKHOME=C:\neogeo
set SDKHOME=D:\sdkroot
```

## Linux

Install the base packages:

```bash
sudo apt-get update
sudo apt-get install mame srecord cmake build-essential python3 python3-pip python3-numpy python3-pil sqlite3
pip3 install pypng
```

Install `wla-z80` and `wlalink`, then place the Linux `x-tools/` bundle next to the
repository checkout.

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

If the checkout lives on `/mnt/c/...`, the rule is still the same:

```bash
export SDKHOME=/mnt/c/neogeo
cd /mnt/c/neogeo/neogeosdk
make sound
```

## Native Windows

Expected layout:

```text
C:\neogeo\neogeosdk
C:\neogeo\x-tools
```

The Win32 makefile assumes SysGCC `m68k-elf` tools under:

- `C:\SysGCC\m68k-elf\bin\m68k-elf-gcc.exe`
- `C:\SysGCC\m68k-elf\bin\m68k-elf-ld.exe`
- `C:\SysGCC\m68k-elf\bin\m68k-elf-objcopy.exe`

Install Python packages:

```bat
py -m pip install numpy pillow pypng
```

Build:

```bat
set SDKHOME=C:\neogeo
make -f MakefileWin32.mak all
```

## Sound Build Notes

`sox` is optional on both Linux and Windows.

If `sox` is present, `make samples` uses it. If `sox` is missing, the build falls
back to `sound/tools/wav_to_raw_pcm.py`. No separate Python `sox` module is
required.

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
```

On Windows, use the same target names with `-f MakefileWin32.mak`.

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
