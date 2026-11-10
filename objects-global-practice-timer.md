`PracticeTimer` is the practice-mode session countdown. The clock lives in C++ so one timer can span practice song select and the practice game; the skin only draws the gauge, digits and time-up banner.

One instance is shared through `global_data.practice_timer` and drawn by `Scripts/global/practice_timer.lua`.

## PracticeTimer

```cpp
PracticeTimer(int limit_seconds, double current_ms);
```
Loads the `PracticeTimer` class with `limit_seconds` (the full gauge) and starts with `limit_seconds` remaining.

| Member | Description |
|---|---|
| `hidden` | Skip drawing (set while the last play runs) |
| `remaining_ms` | Time left in the session |
| `up_ms` | Time since the clock hit zero, `-1` while running |
| `max_seconds` | Full gauge value |

### Session lifecycle

```cpp
static void begin_session(double current_ms);
static void end_session();
static PracticeTimer* active();
```
- `begin_session` creates the shared timer when `limits.practice_time_limit` is greater than zero and no timer exists yet. A limit of `0` means unlimited practice and no timer.
- `end_session` destroys it.
- `active` returns the shared timer or `nullptr`; every consumer guards on that.

Practice song select calls `begin_session` on screen start and keeps the timer when moving to the practice game. The practice game calls `begin_session` on start and `end_session` when leaving for any screen other than practice select or the practice game, so the session survives a song change but not a return to entry.

### Update

```cpp
void update(double current_ms, bool running = true);
```
Advances the clock by the frame delta. Nothing advances when `running` is false (paused game, open menu, review panel) or when `limits.timer_frozen` is set. Once the clock is up it accumulates `up_ms` instead.

In the practice game, `running` is true while the chart is not paused (or the clock has expired) during practice, and while the review panel and menu are closed during review. Practice song select calls `update` with the default `running = true`.

### Ending and review

```cpp
void expire();
void start_review(int seconds, double current_ms);
bool is_up() const;
bool is_finished() const;
```
- `expire` drops the remaining time to zero; the practice menu's "end game" uses it to play the normal time-up flow instead of jumping straight to entry.
- `start_review` restarts the timer as the review countdown with its own length.
- `is_up` is true once the clock has run out.
- `is_finished` is true when the time-up banner has been on screen for 3000 ms. The practice game then moves to the last play; practice song select returns to entry.

### Draw

```cpp
void draw();
```
Skips drawing when `hidden`, otherwise calls the Lua `draw` with `(remaining_seconds, up_ms, max_seconds)`. Seconds are rounded up and clamped at zero; the script switches to a minutes display at 60 seconds, fills a 120-frame gauge, and fades in the time-up banner from `up_ms`.

## Usage

- [[scenes-song-select|Practice song select]] replaces the normal select/difficulty timers with this session timer and draws it in place of the song number.
- [[scenes-game-practice|Practice game]] draws it in its HUD pass and drives the phase changes from `is_finished` / `is_up`; it hides it for the last play.
