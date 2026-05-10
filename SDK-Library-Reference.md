# SDK Library Reference

This page summarizes the public 68000-side SDK helpers declared in `sdk/neogeo.h`.

For install, `SDKHOME`, WSL, and build-target usage, see [[Build-and-Installation]].

## Sprite Control Block Helpers

Use these before `vram_sprite()` or the sprite move helpers.

| Function | Purpose |
| --- | --- |
| `setSCB2(x_shrink, y_shrink)` | Build the sprite shrink word. |
| `setSCB3(y_pos, sticky_flag, height_factor)` | Build the sprite Y / sticky / height word. |
| `setSCB4(x_pos)` | Build the sprite X position word. |
| `setSCB1_2(pal_offset, tile_offset, bit3_autoanim, bit2_autoanim, vflip, hflip)` | Build the per-tile attribute word. |
| `setFIXDATA(palette_index, tile_number)` | Build a FIX layer tile word. |

## Palette and VRAM Helpers

| Function | Purpose |
| --- | --- |
| `setBACKDROP(backdrop_color)` | Set the backdrop color register. |
| `load_palettes(palette, palette_offset)` | Copy 16 palette entries into the palette RAM address passed in `palette_offset`. |
| `vram_init(start, vram_inc)` | Set the VRAM cursor and auto-increment registers. |
| `setpal(...)` | Fill a 16-entry palette buffer in RAM. |
| `vram_SCB1(scb1_tiles, scb1_attrs, tiles_number)` | Write SCB1 tile/attribute pairs. |
| `vram_sfix(vram_inc, fix_addr, fix_data)` | Write a FIX tile with explicit increment and address. |
| `vram_sfix1(fix_data)` | Write a FIX tile using the current VRAM cursor. |
| `vram_SCB234(scb_addr, scb_value)` | Write one SCB2 / SCB3 / SCB4 value. |
| `vram_sprite(...)` | Upload a full sprite entry with SCB1/2/3/4 data. |
| `vram_sprite_mvx(vram_offset, scb4)` | Update a sprite X position in VRAM. |
| `vram_sprite_mvy(vram_offset, scb3)` | Update a sprite Y/height word in VRAM. |

## FIX Layer and HUD Helpers

| Function | Purpose |
| --- | --- |
| `fixtext_out(x, y, text, pal)` | Write an ASCII string to the FIX layer. |
| `fixtext_out1(x, y, tiles, pal, count)` | Write a tile array to the FIX layer. |
| `fixtext_out2(x, y, a, b, c, mod, tiles, pal, count)` | Variant helper used for generated FIX strings. |
| `fix_svalue1(x, y, value, pal, offset)` | Display a numeric value with a custom digit tile offset. |
| `fix_svalue(x, y, value, pal)` | Display a numeric value with the default digit tile offset. |
| `display_digit(x, y, value, pal, offset)` | Display a `uint32_t` value without floating-point helpers. |
| `displayCreditP1()` / `displayCreditP2()` | Show credit counters from BIOS memory. |
| `mess_outtest()` | Demo helper for the BIOS message output path. |
| `setsfix()` | Enable the S-FIX border behavior used by the demo. |
| `setBIOSMESSBusy()` / `setBIOSMESSReady()` | Gate access to the BIOS message output path. |

## Timing and Housekeeping Helpers

| Function | Purpose |
| --- | --- |
| `clearRAM()` | Clear the SDK work RAM area. |
| `clearSprs()` | Clear the visible sprite list. |
| `clearFix()` | Clear the FIX layer. |
| `waitVbl()` | Wait for the next VBlank. |
| `cycle10ms()` | Rough 10 ms delay helper. |
| `cycle1s()` | Rough 1 second delay helper. |
| `cyclexms1(ticks_10ms)` | Delay in coarse 10 ms units. |
| `cyclexs(seconds)` | Delay in coarse second units. |
| `cyclexms(milliseconds)` | Delay in millisecond-style SDK units. |
| `kickWatchDog()` | Service the hardware watchdog register. |
| `sleep1FFF()` | Short busy-wait helper used by low-level routines. |

## Input and Status Helpers

| Function | Purpose |
| --- | --- |
| `poll_joystick()` | Read the BIOS-managed joystick state. |
| `read_p1credit()` | Read the player 1 credit counter. |
| `read_joy1()` | Read the raw joystick hardware ports directly. |

## Sound API Summary

The sound API is grouped separately because it maps onto the YM2610 Z80 driver.

- Core control: `soundInit`, `soundReset`, `soundStopAll`, `soundStopMusic`, `soundCancelFade`, `soundSceneReset`
- Raw command path: `playSoundtest`, `soundCommand`, `isZ80Ready`
- Music and samples: `playMusic`, `playSFX`, `playSFXB`
- FM: `playFMDebug`, `playFMTrack`, `soundSetFMVolume`
- SSG: `playSSGTrack`, `soundSetSSGPreset`, `playInsertCoinSSG`
- Voice cues: `playVoiceCue`, `playGetReadyVoice`, `playAttackVoice`, `playCoinThenReady`
- Fade and mix: `soundFadeOut`, `soundFadeIn`, `soundFadeOutSpeed`, `soundFadeInSpeed`, `soundSetTempo`, `soundSetADPCMAVolume`, `soundSetADPCMBVolume`, `soundSetSSGVolume`, `soundApplyMix`
- Scene helpers: `soundPlayDemoFM`, `soundPlayTitleMusic`, `soundPlayGameLoop`

For argument ranges, track IDs, and command behavior, use [[Sound-System-Guide]].

Current shipped helper behavior:

- `soundPlayTitleMusic(track)` resets the scene, plays the title gong, then starts the direct ADPCM-B title theme
- `soundPlayGameLoop(track)` resets the scene and selects the direct ADPCM-B stage or ending bed
- `playMusic(track)` remains the explicit path when you want the MML/SSG music engine directly

## 2D Game Engine Layer Summary

The repository also includes a reusable game engine layer under `sdk/ng_*`.

Primary entry header:

```c
#include "sdk/ng_game_engine.h"
```

Core calls:

- `game_engine_init()`
- `game_engine_frame()`
- `game_engine_set_hooks(...)`
- `chars_add(...)`
- `actions_register(...)`
- `char_action(...)`
- `level_set_world_bounds(...)`
- `level_set_camera(...)`
- `level_camera_joystick(...)`
- `ng_fix_puts(...)`
- `npc_spawn(...)`
- `physics_attach(...)`
- `game_events_send(...)`
- `timer_start(...)`
- `progress_start(...)`
- `status_set(...)`
- `prop_set(...)`
- `border_constraints_load(...)`

For the full module overview, use [[Game-Engine-Layer]].

## Debug Build Outputs

Use [[Build-and-Installation]] for setup. The debug build targets generate:

- `dump/game.size.txt`
- `dump/game.sym`
- `dump/game.readelf`
- `dump/game.debug.dump`
- `dump/game.map`
- `dump/gdb_trace.gdb`
- `dump/gdb_trace.txt`

## Artbox Asset Categories

The Artbox pipeline now writes gameplay categories into
`artbox/assets_manifest.json` and generated `artbox/sprite_meta.h`.

Generated category constants:

- `NG_ASSET_CATEGORY_BACKGROUND`
- `NG_ASSET_CATEGORY_MAIN_CHARACTER`
- `NG_ASSET_CATEGORY_OPPONENT`
- `NG_ASSET_CATEGORY_NPC`

Default filename rules:

- `background_*.png` and `zz_npc_forest_alley.png` are backgrounds
- `sprite_*.png` are main-character frames
- `opponent_*.png` are opponent frames
- `z_npc_*.png` are NPC frames

For rule details, use [[Artbox-Graphics-Pipeline]].

## Typical Call Patterns

### One-time startup

```c
soundInit();
clearSprs();
clearFix();
```

### Draw a sprite and move it

```c
uint16_t scb2 = setSCB2(0x0F, 0xAF);
uint16_t scb3 = setSCB3(496 - y, 1, 9);
uint16_t scb4 = setSCB4(x);

vram_sprite(vram_start, 1, vram_offset, tiles, attrs, tile_count, scb2, scb3, scb4);
vram_sprite_mvx(vram_offset, setSCB4(x + 8));
```

### FIX text and numbers

```c
fixtext_out(10, 10, "INSERT COIN", 0);
display_digit(20, 15, score, 0, 48);
```

### Game-engine frame loop

```c
game_engine_init();

while (1) {
    waitVbl();
    game_engine_frame();
}
```
