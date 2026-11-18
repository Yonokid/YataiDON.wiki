`Timer` is a countdown used by the screens that time out: song select, difficulty select, dan select, the entry login screen, the reward shop and AI battle level select. The clock, blips and voice clips live in `Scripts/global/timer.lua`; the C++ class owns the Lua object and reports the remaining time.

## Timer

```cpp
Timer(int time, double current_time_ms, const std::function<void()>& confirm_func);
```
Loads the `Timer` class with `(time, current_time_ms, confirm_func, is_frozen)`. `time` is in seconds. `is_frozen` comes from `limits.timer_frozen` in [[libs-file-config|config.toml]] at construction, so a frozen timer draws but never counts down.

`confirm_func` is a Lua callable: the script calls it once the countdown has reached zero and the 0-second voice clip has finished. It fires once per timer.

### Update and Draw

```cpp
void update(double current_ms);
```
Forwards the time. The script decrements once per 1000 ms, plays `timer_blip` and the number animations below 10 seconds, plays `voice_timer_30`, `voice_timer_10` and `voice_timer_5` at those values, and calls the confirm callback at zero.

```cpp
void hold(double current_ms);
```
Call instead of `update()` while the countdown is paused. Sets the script's `last_time` to now, so resuming does not drop a second at once.

```cpp
void draw(float x = 0, float y = 0);
```
Forwards the position. The script draws the background (red below 10 seconds), the highlight, and each digit from the counter sprite sheet, spaced by the `timer_text_margin` skin value and centred.

```cpp
int time() const;
```
Returns the script's current `time` field, or `-1` when the timer was not loaded. Callers use it to display or branch on the remaining seconds.

## Usage

| Screen | Length |
|---|---|
| [[scenes-entry|Entry]] | 60 s waiting, 15 s side select, 60 s mode select |
| [[scenes-song-select|Song select]] | 100 s, 60 s for difficulty select |
| [[scenes-dan-select|Dan select]] | 100 s, 30 s for course select |
| [[scenes-reward-shop|Reward shop]] | shop-specific |
| AI battle | 100 s, level-select length |

Each screen constructs a new `Timer` when its timed phase starts and drops it when the phase ends. Practice song select does not use it; the session [[objects-global-practice-timer|PracticeTimer]] replaces both select timers there.
