# Sound System Guide

**v1.7.0** uses the default `sound/driver/driver.asm` runtime, with 68000
wrappers in `sdk/neogeolib.c` and declarations in `sdk/neogeo.h`.
This release publication does not modify the sound engine or rebuild the ROMs.

## Sound Sources

- ADPCM-A: six sample channels for effects, percussion, and short voice cues.
- ADPCM-B: one variable-rate V-ROM sample channel for longer beds and speech.
- SSG: three tone channels plus shared noise/envelope resources.
- FM: four four-operator channels with compiled tracks and patch banks.

ADPCM-A and ADPCM-B use different Yamaha encodings. Use the SDK's conversion
and V-ROM tools, not arbitrary files from a generic ADPCM encoder.

## Safe Call Patterns

Initialize sound once through normal game startup. For scene changes use an
explicit stop/reset policy; do not reset or retrigger a music bed every frame.

```c
soundSceneReset();
playSFXB(SOUND_TRACK_B);
playSFX(SOUND_SFX_1);
```

The sample constants are zero-based indices into the selected game's tables.
They are not raw sound command bytes. Include `sdk/neogeo.h` and
`sdk/sound_ids.h`.

Useful API groups:

- Start/stop: `soundInit`, `soundStopAll`, `soundStopMusic`, `soundSceneReset`.
- Playback: `playMusic`, `playFMTrack`, `playSSGTrack`, `playSFX`, `playSFXB`.
- Voices: `playVoiceCue` and the named cue helpers.
- Mix: `soundApplyMix` and per-source volume controls.
- Tempo: `soundFMSetBPM` and `soundSSGSetBPM` accept 1..255 BPM.
  The older `soundSetTempo` is a different control; do not treat it as the BPM API.
- Loop policy: `soundSetADPCMBLoop` configures repeat for the next B sample start.

## Scene Helper Semantics

`soundPlayTitleMusic(track)` currently ignores its argument, resets the scene,
plays ADPCM-A sample 3, and starts `SOUND_TRACK_A`.

`soundPlayGameLoop(track)` selects an eight-entry pool with `track & 7`:
A, B, C, D, F, G, H, I. Track E is reserved for the eyecatcher and is available
through `playSFXB(SOUND_TRACK_E)`. This helper sets FM/SSG volumes to zero;
use an explicit mix when layering synthesized tracks.

Use [the implementation](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/sdk/neogeolib.c) and
[driver guide](https://github.com/eaglesoftware777/neogeosdk/blob/v1.7.0/sound/SOUND_DRIVER_GUIDE.txt) for exact stop/fade semantics,
volume ranges, register commands, and per-game sample maps.

## Build and Audition

```sh
make GAME=demo sound
make GAME=demo m1rom-asm
make GAME=demo m1rom-c
make GAME=demo compare-driver
```

Use `-f MakefileWin32.mak` on Windows. The ASM path is the default;
`m1rom-c` explicitly links the experimental C driver. `USE_Z80C=1` alone
compiles the comparison path but retains the ASM driver unless C linking is enabled.

Sample conversion uses Python by default. SoX is optional and explicitly selected.
Always build M1 and V-ROM from matching sample tables.

[[Desktop-Studios]] covers Sound Studio, FM patches, SSG presets, MML, and sample
auditions. The desktop synthesizer is an approximate preview, not proof of
cycle-accurate playback. Validate the compiled ROM pair in MAME or on hardware.
