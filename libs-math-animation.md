YataiDON is not frame-based: nothing happens at the frame level except producing the next frame. Animations therefore run on the clock and expose a value over time, instead of advancing a fixed number of steps per frame. The library is small on purpose — it groups common motions so a scene reads as intent.

## Time

`libs/time.h`:

```cpp
inline double get_current_ms();   // platform_game_time_ms()
extern double g_frame_ms;
inline double get_frame_ms();     // g_frame_ms, or the clock if it is not set yet
```

`get_current_ms()` is the only correct way to read the game clock. It is monotonic and frozen while a mobile app is suspended (see [[libs-platform|libs-platform]]). `g_frame_ms` is the value the main loop sampled at the top of the current frame; use `get_frame_ms()` when every caller in the frame must agree on one timestamp.

## `BaseAnimation`

```cpp
BaseAnimation(double duration, double delay = 0.0, bool loop = false, bool lock_input = false);

virtual void update(double current_time_ms);
virtual void restart();
void start();
void unlock_input();
void pause();
void unpause();
virtual void reset();
virtual std::unique_ptr<BaseAnimation> copy() const = 0;

double attribute{0};
double duration;
bool is_finished{false};
bool is_started{false};
bool is_reversing{false};
```

| Argument | Meaning |
|----------|---------|
| `duration` | Total run time in milliseconds, required |
| `delay` | Milliseconds before it starts |
| `loop` | Restart when it finishes |
| `lock_input` | Block input until it finishes |

`attribute` is the animation's output: an opacity for fades, a pixel offset for moves, a frame index for texture changes, a size for resizes.

`start()` must be called before the animation does anything; `update()` does nothing while `is_started` is false. `pause()`/`unpause()` freeze and resume it, `restart()` replays from now, `reset()` returns it to its initial value and stops it. `lock_input` increments a global counter on `start()` and releases it when the animation finishes or `unlock_input()` is called; `is_input_locked()` / `reset_input_lock()` (called by the main loop on every screen change) are the other half.

## The animations

```cpp
FadeAnimation(double duration, double initial_opacity = 1.0, bool loop = false, bool lock_input = false,
              double final_opacity = 0.0, double delay = 0.0,
              std::optional<EaseType> ease_in = std::nullopt, std::optional<EaseType> ease_out = std::nullopt,
              std::optional<double> reverse_delay = std::nullopt);

MoveAnimation(double duration, int total_distance = 0, bool loop = false, bool lock_input = false,
              int start_position = 0, double delay = 0.0,
              std::optional<double> reverse_delay = std::nullopt,
              std::optional<EaseType> ease_in = std::nullopt, std::optional<EaseType> ease_out = std::nullopt,
              std::vector<Waypoint> waypoints = {});

TextureChangeAnimation(double duration, const std::vector<std::tuple<double, double, int>>& keyframes,
                       bool loop = false, bool lock_input = false, double delay = 0.0);

TextStretchAnimation(double duration, double delay = 0.0, bool loop = false, bool lock_input = false);

TextureResizeAnimation(double duration, double initial_size = 1.0, bool loop = false, bool lock_input = false,
                       double final_size = 0.0, double delay = 0.0,
                       std::optional<double> reverse_delay = std::nullopt,
                       std::optional<EaseType> ease_in = std::nullopt,
                       std::optional<EaseType> ease_out = std::nullopt);
```

- `FadeAnimation` — `attribute` goes from `initial_opacity` to `final_opacity`. Fades out by default.
- `MoveAnimation` — `attribute` is `start_position + progress × total_distance`. Optional `Waypoint { at, value, ease_in, ease_out }` entries make a multi-segment path; a waypoint's easing applies to the segment ending at it, while the animation's own `ease_in`/`ease_out` ease the last segment. `reverse_delay` with waypoints is not supported and logs a warning instead of reversing.
- `TextureChangeAnimation` — `attribute` is the frame index of the keyframe covering the current time; each keyframe is `(start, end, index)` in milliseconds.
- `TextStretchAnimation` — `attribute` is a frame index that climbs during `duration` and falls back over the following 116 ms; used for the combo pop.
- `TextureResizeAnimation` — `attribute` goes from `initial_size` to `final_size` (a multiplier).

`reverse_delay` on the fade/move/resize animations swaps the endpoints and replays the animation backwards after the delay; `is_reversing` reports that state.

Easing is `enum class EaseType { Quadratic, Cubic, Exponential }`, applied to the normalised progress.

## Ownership

An animation from the skin is owned by `TextureWrapper` and borrowed through `get_animation(id, is_copy)`; a copy is owned by the wrapper. An animation created in code should be held in a `std::unique_ptr<BaseAnimation>` (or a concrete type) by the object that uses it. Always store animations as pointers.

## Parsing `animation.json`

`AnimationParser` turns the skin JSON into the same objects:

```cpp
std::unordered_map<int, std::unique_ptr<BaseAnimation>> parse_animations(const Value& animation_json);
std::unordered_map<int, std::unique_ptr<BaseAnimation>> parseAnimationsFromString(const std::string& json_str);
```

It resolves `refs` (an animation can be built from others) and returns them by id. `TextureWrapper::load_animations(screen_name)` calls it once per screen and `get_animation(id)` looks the result up. See [[Skinning-Animations|Skinning-Animations]] for the JSON format.
