`DanBetween` plays the intro between songs in a dan course: sliding doors close over the lane, the next song's title is shown, and the doors open as the chart starts. The C++ side owns timing and the door sounds; the skin's `game/dan_between.lua` draws the frame for the elapsed time.

It is a `LuaScript` loaded from the `DanBetween` global and the `dan_between` module, so a skin can replace it. `DanGameScreen` starts it before each song after the first.

## Timing

The animation is defined in frames at 60 FPS.

| Constant | Value | Meaning |
| --- | --- | --- |
| `FPS` | 60 | Frame rate the constants are expressed in |
| `F_START` | 2 | First animation frame |
| `F_OPEN` | 201 | Frame where the lane opens and the song may start |
| `F_END` | 366 | Last frame |
| `SONG_OPEN_MS` | `(F_OPEN - F_START) * 1000 / FPS` | Time until the song may start (about 3317 ms) |
| `TOTAL_MS` | `(F_END - F_START) * 1000 / FPS` | Total animation length (about 6067 ms) |

## Methods

```cpp
void start(double now, const std::string& title, const std::string& subtitle, bool show_subtitle);
```
Starts the animation at `now`, loads `DanBetween` and calls its `start` callback, and plays `fusuma_close`.

```cpp
void stop();
```
Stops the animation, clears the cached Lua function, and drops the Lua table so it cannot outlive a skin reload.

```cpp
void update(double now);
```
Tracks `elapsed = now - start_ms`, plays `fusuma_open` once when `SONG_OPEN_MS` is reached, and stops at `TOTAL_MS`.

```cpp
void draw(float lane_y);
```
Calls `DanBetween:draw(lane_y, elapsed)` when active.

```cpp
bool is_active() const;
bool song_may_start() const;
```
`is_active()` reports whether the animation is running. `song_may_start()` is true once the doors are open (or when inactive), and gates the next chart's start.

## Lua contract

The skin module `game/dan_between.lua` must provide:

| Callback | Arguments | Purpose |
| --- | --- | --- |
| `start` | `title`, `subtitle`, `show_subtitle` | Prepare the title card |
| `draw` | `lane_y`, `elapsed` (ms) | Draw the door frame for the elapsed time |

Sounds `fusuma_close` and `fusuma_open` are played through the normal screen sound loader, so the skin's `Sounds/` folder supplies them.

See [[scenes-game-dan|DanGameScreen]] for the song sequencing and [[objects-game-transition|SongTransition]] for the normal (non-dan) intro.
