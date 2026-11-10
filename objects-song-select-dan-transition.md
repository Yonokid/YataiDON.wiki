`DanTransition` plays the slide-in that covers the [[scenes-song-select|song select]] screen while it hands over to the dan course, and the reverse when the player backs out of [[scenes-dan-select]]. It is a pure texture animation with no Lua.

## Construction

```cpp
explicit DanTransition(int base_id = 38);
```

Stores the animation id base. Nothing is loaded until `start()`, because a skin may not have the animation at all.

## Animation ids

`start()` binds five animations at `base_id + n` and starts them:

| Offset | Animation | Texture |
|---|---|---|
| `+0` | `slide_in` (`MoveAnimation`) | `dan_transition/background`, drawn with `x2` = its attribute |
| `+1` | `don_rise` (`MoveAnimation`) | `dan_transition/don`, drawn with `y` |
| `+2` | `emblem_fade` (`FadeAnimation`) | `dan_transition/emblem` |
| `+3` | `emblem_spin` (`MoveAnimation`) | same texture, rotation about its centre |
| `+4` | `flash` (`FadeAnimation`) | `dan_transition/flash` |

```cpp
bool start(); // false when the skin has no slide-in animation at base_id
```

Only `slide_in` is required. If `dan_transition/flash` is missing or any of the optional animations is not the expected type, the Don, emblem and flash are dropped and the transition is just the curtain. `start()` returns `false` in that case only when `slide_in` itself is absent — [[scenes-song-select]] then skips the transition and switches screen immediately.

## Methods

```cpp
void update(double current_ms);
void draw();
bool is_started() const;
bool is_finished() const;
double progress() const;
double duration() const;
```

`update()` records the first timestamp it sees and advances every animation. `is_finished()` waits on `flash` when it exists, otherwise on `slide_in`. `progress()` is `(last_ms - start_ms) / duration()` clamped to 0…1 — the song-select screen passes it to `SongSelect:draw_top()` so the skin can react while the curtain is down.

The scene creates it as `dan_transition.emplace()` (the default base id) when the player confirms a dan folder, and `DanSelectScreen` creates one with `emplace(19)` to slide back to song select; see [[scenes-dan-select]] and [[objects-dan-select-scene]].
