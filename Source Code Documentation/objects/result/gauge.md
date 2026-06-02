Displays the player's clear gauge on the result screen. Used by [[player|ResultPlayer]] (normal mode) and [[result|DanResultScreen]] (dan mode). Supports two distinct visual layouts selected by `GaugeMode`.

## GaugeMode

| Value    | Description                                      |
| -------- | ------------------------------------------------ |
| `NORMAL` | Standard per-difficulty gauge (Easy/Normal/Hard) |
| `DAN`    | Dan-course gauge with a fixed scale              |

## ResultState

Computed at construction from `gauge_length`.

| Value     | Condition                           | Description                    |
| --------- | ----------------------------------- | ------------------------------ |
| `FAIL`    | Did not reach the clear threshold   | Stage failed                   |
| `CLEAR`   | Reached the clear threshold         | Stage cleared                  |
| `RAINBOW` | Gauge is completely full (`== max`) | Perfect clear / full gauge     |

## ResultGauge

### Construction

```cpp
ResultGauge(GaugeMode mode, PlayerNum player_num, float gauge_length, bool is_2p = false);
```

**NORMAL mode** — `gauge_max` is 87. Clear thresholds by difficulty: Easy 52, Normal 60, Hard 69. Animations are loaded immediately and `gauge_fade_in` is started at construction.

**DAN mode** — `gauge_max` is 89. `visual_length` is pre-scaled (`gauge_length * 8`). Animations are loaded lazily on the first `update()` call.

### Members

| Member                | Type                        | Description                                         |
| --------------------- | --------------------------- | --------------------------------------------------- |
| `mode`                | `GaugeMode`                 | NORMAL or DAN                                       |
| `player_num`          | `PlayerNum`                 | Which player owns this gauge                        |
| `gauge_length`        | `float`                     | Raw gauge fill value from the session               |
| `is_2p`               | `bool`                      | Whether to use 2P texture indices                   |
| `scale`               | `float`                     | Render scale (10/11 for NORMAL, 1.0 for DAN)        |
| `difficulty`          | `Difficulty`                | Clamped to HARD; determines threshold and textures  |
| `clear_start`         | `vector<int>`               | Per-difficulty clear thresholds: `{52, 60, 69}`     |
| `gauge_max`           | `float`                     | Maximum gauge value (87 NORMAL / 89 DAN)            |
| `string_diff`         | `string`                    | Texture suffix: `"_easy"`, `"_normal"`, `"_hard"`  |
| `gauge_fade_in`       | `FadeAnimation*`            | Controls gauge opacity on entry                     |
| `tamashii_fire_change`| `TextureChangeAnimation*`   | Cycles the soul-fire frames on RAINBOW              |
| `rainbow_start_ms`    | `double`                    | Timestamp when RAINBOW animation began              |
| `rainbow_frac`        | `float`                     | Fractional frame index for the rainbow cycle        |
| `state`               | `ResultState`               | Computed clear result (FAIL / CLEAR / RAINBOW)      |
| `visual_length`       | `float`                     | Pre-scaled bar width for DAN mode                   |

### Methods

```cpp
void update(double current_ms);
```
Loads DAN-mode animations on the first call if not yet loaded. Advances `tamashii_fire_change` and `gauge_fade_in`. Computes `rainbow_frac` for the frame-blending loop when `state == RAINBOW`.

```cpp
void draw(double external_fade = 1.0);
```
Does nothing until `anims_loaded` is true.

**NORMAL mode** draws:
- Unfilled gauge background texture (difficulty-specific suffix).
- If RAINBOW: two consecutive rainbow frames cross-faded using `rainbow_frac`.
- Otherwise: the filled bar up to the clear threshold, a transition piece at the boundary, and a clear-top/bottom cap beyond it.
- Gauge overlay (15% opacity cap) and footer.
- If cleared: "Clear" label texture and soul icon with fire animation; if RAINBOW, adds the fire sprite and an overlay on specific fire frames.
- If not cleared: dark "Clear" label and dark soul icon.

**DAN mode** draws:
- Unfilled bar background.
- Filled bar up to `visual_length` (omitted when RAINBOW).
- If RAINBOW: same two-frame cross-fade as NORMAL.
- Overlay (15% opacity cap), footer, and the soul icon / fire animation.

```cpp
ResultState get_state() const;
bool is_clear() const;   // true when state is CLEAR or RAINBOW
bool is_finished() const; // true when gauge_fade_in has completed
```
