# Runtime Layer

The repository includes a reusable functional runtime layer under `sdk/ng_*`.

This layer is plain C. It is based on fixed-size arrays and explicit per-frame
updates rather than a larger entity/component framework.

## Main Pieces

- character pool
- action scripts
- per-frame `game_interupt()`
- small game-event queue
- timers
- progress counters
- status flags
- properties matrix
- border constraints
- sprite-group helpers

## Main Header

```c
#include "sdk/ng_runtime.h"
```

## Startup

```c
game_runtime_init();
```

This resets:

- time
- timers
- progress
- status
- game events
- border constraints
- actions
- characters

## Per-frame Call

```c
waitVbl();
game_interupt();
```

The runtime frame order is:

1. `game_time_tick()`
2. `timers_update()`
3. `border_constraints_update()`
4. `chars_update()`
5. `game_events_update()`
6. `progress_update()`
7. `chars_draw()`

## Frame Hooks

You can register frame-stage callbacks:

```c
game_interupt_set_hooks(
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

The runtime layer source files are present in the repository, and the linker
scripts already reserve `runtime_bss` for `out/ng_*0.o`, but the default
makefiles do not compile `sdk/ng_*.c` automatically yet.

Use the repository docs for integration details:

- https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/RUNTIME_LAYER.md
- https://github.com/eaglesoftware777/neogeosdk/blob/main/docs/MAKEFILE_INTEGRATION.md
