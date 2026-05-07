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

## Recommended Scene Pattern

```c
soundSceneReset();
soundSetADPCMAVolume(0x34);
soundSetADPCMBVolume(0xB8);
soundSetSSGVolume(0x08);

playSFX(SOUND_SFX_COIN_CHIME);
playMusic(SOUND_MUSIC_SAMURAI_GAME_LOOP);
playFMTrack(SOUND_FM_SAMURAI_MINOR);
```

## Resource IDs

Named resource IDs live in:

- `sdk/sound_ids.h`

That file provides the canonical track/sample constants used by the demo code.

## Build Modes

- `make m1rom` builds the authoritative ASM runtime from `sound/driver/driver.asm`
- `make m1rom USE_Z80C=1` compiles the experimental C path while still linking the
  final playable M1 from `driver.asm`
- `make m1rom-c` links the experimental C runtime path
- `make compare-driver` builds both paths and compares them

On Windows, use the same target names with `-f MakefileWin32.mak`.

`sox` is optional for `make samples`; if it is missing, the build falls back to
`sound/tools/wav_to_raw_pcm.py`.

## Detailed Driver Reference

The full command map, valid argument ranges, MML directives, FM track flow, and ADPCM layout are documented in the repository here:

- https://github.com/eaglesoftware777/neogeosdk/blob/main/sound/SOUND_DRIVER_GUIDE.txt
- https://github.com/eaglesoftware777/neogeosdk/blob/main/sound/driver/readme
