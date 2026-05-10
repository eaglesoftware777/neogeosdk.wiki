# Game Engine Layer

The repository includes a reusable 2D game engine layer under `sdk/ng_*`.

This layer is plain C. It is based on fixed-size arrays and explicit per-frame
updates rather than a larger entity/component framework.

## Main Pieces

- character pool
- action scripts
- per-frame `game_engine_frame()`
- small game-event queue
- timers
- progress counters
- status flags
- properties matrix
- level state and camera scroll
- cached FIX text output
- NPC helpers
- physics bodies and solids
- border constraints
- sprite-group helpers

## Main Header

```c
#include "sdk/ng_game_engine.h"
```

## Startup

```c
game_engine_init();
```

This resets:

- time
- timers
- progress
- status
- game events
- level/camera state
- cached FIX text state
- border constraints
- actions
- characters
- NPC pool
- physics bodies and solids

## Per-frame Call

```c
waitVbl();
game_engine_frame();
```

`game_engine_frame()` runs this sequence:

1. `game_time_tick()`
2. optional `before_logic` hook
3. `timers_update()`
4. `level_update()`
5. `npcs_update()`
6. `physics_update_pre()`
7. `border_constraints_update()`
8. `chars_update()`
9. `physics_resolve()`
10. optional `collision_logic` hook
11. `game_events_update()`
12. optional `after_events` hook
13. `progress_update()`
14. optional `before_draw` hook
15. `chars_draw()`
16. optional `after_draw` hook

## Frame Hooks

You can register frame-stage callbacks:

```c
game_engine_set_hooks(
    before_logic,
    collision_logic,
    after_events,
    before_draw,
    after_draw
);
```

## Characters

Characters are stored in a fixed pool of `NG_MAX_CHARS`.

Core calls:

```c
NGCharacter *c = chars_add(kind, x, y);
chars_remove(c);
chars_find(kind);
chars_count();
```

Useful per-character helpers:

- `char_set_sprite`
- `char_set_body`
- `char_set_pos`
- `char_set_speed`
- `char_damage`
- `char_heal`

Characters keep world-space `x`/`y` values. `chars_draw()` subtracts the current
level scroll before writing sprite transforms, so physics and collision remain in
world coordinates.

## Action Scripts

Action scripts are const arrays of `NGActionCmd` and use commands such as:

- `FRAME(tile, ticks)`
- `WAIT(ticks)`
- `MOVE(dx, dy)`
- `SPEED(vx, vy)`
- `SFX(id)`
- `MUSIC(id)`
- `EVENT(id, a, b)`
- `GOTO(action)`
- `LOOP()`
- `END()`

Register them with:

```c
actions_register(action_id, script);
char_action(c, action_id);
```

Input-driven player states should use an explicit priority order. The demo uses:

1. attack
2. jump
3. run
4. idle

This keeps joystick combinations deterministic.

## Level and Camera

Core calls:

- `level_set_world_bounds`
- `level_set_camera`
- `level_move_camera`
- `level_camera_follow`
- `level_camera_input`
- `level_camera_joystick`

Axis flags:

- `NG_CAMERA_AXIS_X`
- `NG_CAMERA_AXIS_Y`
- `NG_CAMERA_AXIS_BOTH`

Example:

```c
level_set_world_bounds(0, 0, 639, 447);
level_camera_joystick(2, NG_CAMERA_AXIS_BOTH, 320, 224);
```

## NPCs and Opponents

NPC records are backed by normal character slots:

```c
NGNpc *npc = npc_spawn(NPC_KIND, CHAR_KIND, 160, 180);
npc_set_think(npc, npc_think_patrol, 1);
```

Use `npc_char(npc)` for sprite, body, HP, and action access.

Opponent behavior can be implemented as an NPC category plus body-rectangle
checks:

```c
if (ng_rect_hit(char_body_rect(player), char_body_rect(npc_char(opponent)))) {
    char_damage(player, 1);
}
```

## Physics

Core calls:

- `physics_attach`
- `physics_detach`
- `physics_set_gravity`
- `physics_set_drag`
- `physics_add_solid`
- `physics_is_grounded`

Example:

```c
physics_attach(player, NG_PHYSICS_GRAVITY | NG_PHYSICS_WORLD | NG_PHYSICS_SOLIDS);
physics_add_solid(0, 208, 320, 16, 0);
```

## FIX Cache

Use `ng_fix` for cached text/HUD writes:

```c
ng_fix_puts(2, 1, "READY", 0);
ng_fix_put_u16(10, 1, lives, 0, 48);
```

## Events, Timers, Progress, Status

Game events:

- `game_events_send`
- `game_events_set_handler`
- `game_events_count`

Timers:

- `timer_start`
- `timer_stop`
- `timer_active`
- `timer_done`

Progress:

- `progress_start`
- `progress_set`
- `progress_add`
- `progress_done`

Status:

- `status_set`
- `status_clear`
- `status_has`
- `status_toggle`

## Properties Matrix

The properties matrix is the shared runtime value table.

Use it for:

- player position
- stage time
- camera values
- level state
- boss state
- debug data

API:

- `prop_set`
- `prop_get`
- `prop_add`
- `prop_clear_group`

## Border Constraints

Border constraints are invisible rectangles that emit events when the player
enters them.

API:

- `border_constraints_load`
- `border_constraints_update`
- `border_constraints_reset_used`

## Important Build Note

The game engine layer source files are present in the repository, the linker
scripts reserve `game_engine_bss` for `out/ng_*0.o`, and the default makefiles
now compile and link the `sdk/ng_*.c` files automatically.

Use the repository docs for integration details:

- https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/GAME_ENGINE_LAYER.md
- https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/MAKEFILE_INTEGRATION.md

## Compatibility aliases

Older code can still use:

- `#include "sdk/ng_runtime.h"`
- `game_runtime_init()`
- `game_interupt_set_hooks()`
- `game_interupt()`
