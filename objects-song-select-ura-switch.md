`UraSwitchAnimation` is a thin Lua wrapper around the skin's `UraSwitchAnimation` module (`Scripts/ura_switch.lua`). It plays when the player toggles between Oni and Ura on the [[scenes-song-select|song select]] screen.

## Construction

```cpp
UraSwitchAnimation();
```

Loads the Lua object; when the skin has no such script every call is a no-op and the toggle simply happens without the visual.

## Methods

```cpp
void start(bool is_backwards);
void update(double current_ms);
void draw();
```

| Call | Lua hook |
|---|---|
| `start(is_backwards)` | `start` — the argument is the new `is_ura` value, so the module can reverse its sequence when entering Ura |
| `update(current_ms)` | `update` |
| `draw()` | `draw` |

[[objects-song-select-player|SongSelectPlayer]] owns it as `std::optional<UraSwitchAnimation> ura_switch`, creates it in `toggle_ura_mode()` and calls `draw()` from its draw path while the animation is alive. The toggle itself (swapping the Oni and Ura slots in `curr_diffs`, setting `is_ura`) is engine state; the module only animates it. PyTaikoGreen's module also plays `ura_land` when a switch onto Ura finishes.
