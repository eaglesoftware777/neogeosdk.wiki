# Artbox Studio and Sound Studio

The v1.7.0 desktop tools share project selection, a searchable workspace,
document-saving helpers, and a guarded Make build panel. They resolve the
chosen game's configuration, including shared art and sound owners.

## Install and Launch

Linux/WSL, from the checkout:

```sh
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install PyQt6 numpy scipy Pillow pypng
python3 artbox/artbox_studio.py demo
python3 sound/sound_studio.py demo
```

Windows CMD:

```bat
py -m pip install PyQt6 numpy scipy Pillow pypng
py -c "import PyQt6, numpy, scipy, PIL, png; print('Studio dependencies OK')"
py artbox\artbox_studio.py demo
py sound\sound_studio.py demo
```

Use the same interpreter for installation and launching. Replace `demo` with
another project such as `skylance` or `demo_plus`. ROM builds also need the
toolchain and Make dependencies in [[Build-and-Installation]].

## Art Workflow

Inspect source PNGs against decoded C-ROM output, check palette banks and tile
ranges, preview animation, tune sprite bounds, and edit asset rules. Source
art belongs under `games/<art_owner>/artbox/in/`, with FIX art in `infix/`.
Use generated metadata, not guessed tile offsets.

Direct edits in generated C-ROMs are overwritten by the next art build.
Keep lasting changes in source artwork and rules, preserve originals, and
inspect the destination before deploying an alternative conversion.

## Sound Workflow

Tune FM patches and SSG presets, compose MML, compare source WAVs with sample
auditions, inspect ROMs, and rebuild the matching M1/V-ROM pair. The instrument
library provides starting points, not guaranteed final mixes.

Desktop synthesis is an approximate preview. Validate timing, modulation,
sample rate, loop boundaries, and mix levels in the compiled driver. The FM
compiler accepts `~` to loop; it does not accept dotted durations or bracket
repeat snippets. Current syntax and playback arguments are in the manual.

## Collaboration and Reference

Reload files changed by another session. Snapshot conflict checks depend on
the editor using them; do not assume every save is protected. Enable builds
only when no other process is generating the same assets.

- [Full desktop studios manual](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/DESKTOP_STUDIOS.md)
- [Sound Studio guide](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/docs/SOUND_STUDIO_GUIDE.md)
- [[Artbox-Graphics-Pipeline]]
- [[Sound-System-Guide]]
