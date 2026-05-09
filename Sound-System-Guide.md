# Sound System Guide

The SDK uses a custom Z80-side YM2610 driver with 68000 wrappers in `sdk/neogeolib.c` and public declarations in `sdk/neogeo.h`.

## Sound Layers

- ADPCM-A: short effects and voice cues
- ADPCM-B: longer backing beds and ambience
- SSG: square-wave sequencing
- FM: patch-based tone sequencing

## High-Level 68000 API

### Core control

- `soundInit()`
- `soundReset()`
- `soundStopAll()`
- `soundStopMusic()`
- `soundCancelFade()`
- `soundSceneReset()`

### Playback

- `playMusic(track)`
- `playSFX(sample)`
- `playSFXB(sample)`
- `playFMTrack(track)`
- `playSSGTrack(track)`
- `playVoiceCue(cue)`

### Mix and timing

- `soundSetTempo(tempo)`
- `soundSetADPCMAVolume(volume)`
- `soundSetADPCMBVolume(volume)`
- `soundSetSSGVolume(volume)`
- `soundSetFMVolume(volume)`
- `soundApplyMix(adpcma_vol, adpcmb_vol, ssg_vol, fm_vol)`

### Scene helpers

- `soundPlayDemoFM(fm_track)`
- `soundPlayTitleMusic(music_track)`
- `soundPlayGameLoop(music_track)`

Current shipped helper behavior:

- `soundPlayTitleMusic()` resets the scene, plays the title gong, then starts ADPCM-B bed 0
- `soundPlayGameLoop()` resets the scene and selects:
  - `0` = stage loop 1
  - `1` = stage loop 2
  - `2` = ending / results

## Recommended Scene Pattern

```c
soundPlayTitleMusic(0);
soundPlayGameLoop(SOUND_MUSIC_SAMURAI_GAME_LOOP);
```

## Resource IDs

Named resource IDs live in:

- `sdk/sound_ids.h`

That file provides the canonical track/sample constants used by the demo code.

Current ADPCM-B bed mapping:

- `SOUND_BED_TITLE_THEME = 0`
- `SOUND_BED_STAGE_ONE = 1`
- `SOUND_BED_STAGE_TWO = 2`
- `SOUND_BED_ENDING_THEME = 3`

## Build Modes

- `make m1rom` builds the authoritative ASM runtime from `sound/driver/driver.asm`
- `make m1rom USE_Z80C=1` compiles the experimental C path while still linking the
  final playable M1 from `driver.asm`
- `make m1rom-c` links the experimental C runtime path
- `make compare-driver` builds both paths and compares them

On Windows, use the same target names with `-f MakefileWin32.mak`.

`make samples` uses the bundled Python WAV converter by default. Set `SOX=...`
only when you explicitly want the SoX path.

## Detailed Driver Reference

The full command map, valid argument ranges, MML directives, FM track flow, and ADPCM layout are documented in the repository here:

- https://github.com/eaglesoftware777/neogeosdk/blob/main/sound/SOUND_DRIVER_GUIDE.txt
- https://github.com/eaglesoftware777/neogeosdk/blob/main/sound/driver/readme
