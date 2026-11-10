# Animations

Animations are defined in `Graphics/<screen>/animation.json`. The file is a JSON array; each entry has a numeric `id` that Lua and C++ use to fetch it. A skin without the file for a screen has no animations there, so objects that require one (e.g. `gogo_time` animation 24) throw. Frame order and positions are inspected in game with the [[objects-global-debug-menu|Debug Menu]].

```json
[
    { "id": 0, "type": "move", "duration": 3000, "total_distance": -328, "loop": true },
    { "id": 1, "type": "fade", "duration": 150, "initial_opacity": 0.0, "final_opacity": 1.0 }
]
```

## Common Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | integer | required | Unique in the file; must be an int |
| `type` | string | required | `move`, `fade`, `texture_change`, `text_stretch`, `texture_resize` |
| `duration` | number | required | Milliseconds; must be positive |
| `delay` | number or object | `0` | Milliseconds before the animation starts, or a reference (below) |
| `loop` | boolean | `false` | Restart when finished |
| `lock_input` | boolean | `false` | While running, the engine reports input as locked |
| `ease_in` | string | none | `quadratic`, `cubic`, `exponential` |
| `ease_out` | string | none | `quadratic`, `cubic`, `exponential` |
| `reverse_delay` | number | none | At the end, swap the ends and play back once |
| `comment` | string | – | Ignored; useful for notes |

If both `ease_in` and `ease_out` are set, `ease_in` is used — only one applies.

## Types

### `move`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `total_distance` | integer | `0` | Pixels to travel (negative moves left/up) |
| `start_position` | integer | `0` | Starting offset in pixels |
| `waypoints` | array | none | Intermediate points, see below |

### `fade`

| Field | Type | Default |
|-------|------|---------|
| `initial_opacity` | number | `1.0` |
| `final_opacity` | number | `0.0` |

### `texture_change`

`textures` is a list of `[start_ms, end_ms, frame_index]`. Each entry must have exactly three numbers and an integer index; the active frame is the one whose range contains the elapsed time.

```json
{
    "id": 13,
    "type": "texture_change",
    "duration": 600,
    "textures": [[0, 100, 0], [100, 200, 1], [200, 300, 2]],
    "loop": true
}
```

### `texture_resize`

| Field | Type | Default |
|-------|------|---------|
| `initial_size` | number | `1.0` |
| `final_size` | number | `0.0` |

### `text_stretch`

No extra fields. The attribute is a frame index for a stretched text effect: it climbs while the animation runs, walks back down over the next 116 ms, then ends at `0`.

## Waypoints

A move can pass through intermediate values. `at` is milliseconds into the animation, `value` is pixels from `start_position`. Entries are sorted by `at`.

```json
{
    "id": 4,
    "type": "move",
    "duration": 532,
    "total_distance": 0,
    "ease_in": "quadratic",
    "waypoints": [
        { "at": 266, "value": -40, "ease_out": "quadratic" }
    ]
}
```

Each waypoint's own `ease_in`/`ease_out` eases the segment that ends at it. The animation's `ease_in`/`ease_out` ease the last segment (last waypoint to `total_distance`). `reverse_delay` with waypoints is not supported: the animation logs a warning and finishes instead of reversing.

## Delay References

A `delay` object copies a property from another animation in the same file, so chains do not hard-code numbers:

```json
{
    "id": 6,
    "type": "move",
    "duration": 798,
    "total_distance": 20,
    "delay": { "reference_id": 4, "property": "duration" },
    "loop": true
}
```

`reference_id` may be an int or a numeric string. `init_val` adds a base value, and can itself be a reference:

```json
"delay": {
    "init_val": { "reference_id": 4, "property": "duration" },
    "reference_id": 5,
    "property": "duration"
}
```

This resolves to `anim[4].duration + anim[5].duration`. Missing references and cycles are errors.

## Runtime

Animations take absolute times: `update(current_ms)` measures elapsed time from the moment `start()` was called. A looping animation starts by itself when it is created and restarts on finish; `reverse_delay` swaps the two ends and plays the same animation backwards once; `lock_input` holds the engine's input lock until the animation finishes or is unlocked.

When the file comes from a parent skin, `total_distance`, `start_position` and waypoint `value`s are scaled by the width ratio; durations are unchanged.

## Lua API

```lua
local move   = tex.get_animation(4)          -- shared instance from this screen
local copy   = tex.get_animation(4, true)    -- independent copy
local other  = tex.get_animation(13, "game") -- copy from another screen's animation.json

local fade   = anim.fade(150, { initial_opacity = 0.0, final_opacity = 1.0, loop = false })
local walk   = anim.move(3000, { total_distance = -328, start_position = 0, loop = true })
local change = anim.texture_change(600, { {0, 100, 0}, {100, 200, 1} }, { loop = true })
local stretch = anim.text_stretch(300, { loop = false })
```

`anim.move` does not accept `waypoints`, and `texture_resize` has no Lua constructor; load those from `animation.json`.

Animation objects expose:

| Member | Description |
|--------|-------------|
| `anim:update(ms)` | Advance to absolute `ms`; returns `attribute` |
| `anim:start()` | Start from the current time |
| `anim:restart()` | Restart and reset values |
| `anim:reset()` | Restart, then pause |
| `anim.attribute` | Current value: pixels, opacity, frame index or scale |
| `anim.duration` | Duration in ms |
| `anim.is_finished`, `anim.is_started` | State flags |
| `anim.start_position` | Move animation only |

`tex.get_animation(id)` throws when the id is not in the screen's `animation.json`; C++ has `tex.has_animation(id)` to test first.
