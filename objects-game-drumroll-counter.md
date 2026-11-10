The `DrumrollCounter` shows how many hits the player has landed in the current drumroll. It appears on the first hit, counts up, and disappears once the fade restarted by the last hit has run out. [[objects-game-player|Player]] owns it as an `optional<DrumrollCounter>`.

## Construction

```cpp
DrumrollCounter(PlayerNum player_num);
```

| Resource  | Id / key                    | Used for                          |
| --------- | --------------------------- | --------------------------------- |
| animation | `8` (`FadeAnimation`)       | fade-out at the end of the roll   |
| animation | `9` (`TextStretchAnimation`)| digit squash on each hit          |
| texture   | `drumroll_counter/bubble`   | bubble behind the digits          |
| texture   | `drumroll_counter/counter`  | digit frames `0`–`9`              |

Missing or mistyped animations throw `std::runtime_error`. The constructor then loads the skin script `drumroll_counter` (class `DrumrollCounter`) with `player_num` as an integer and caches its `draw`.

## Members

| Member           | Type                      | Description                        |
| ---------------- | ------------------------- | ---------------------------------- |
| `drumroll_count` | `int`                     | Hits registered so far             |
| `fade`           | `FadeAnimation*`          | Opacity over the counter's lifetime |
| `stretch`        | `TextStretchAnimation*`   | Digit squash                       |
| `fn_draw`        | `sol::protected_function` | Script `draw`, if the skin has one |

## Methods

```cpp
void update(double current_ms, int count);
void update_count(int count);
void update_animations(double current_ms);
void draw(float y);
bool is_finished() const;
```

`update()` calls `update_count()` and then advances both animations. `update_count()` clamps the count at zero and restarts the fade and stretch whenever it changes.

`update_animations()` advances the animations without touching the count. `Player::drumroll_counter_manager()` uses it when the roll is over but the last count is still fading, so the number stays readable until the fade ends.

`draw(y)`:

- With a `drumroll_counter.lua` script it calls `DrumrollCounter:draw(y, count, fade, stretch)` and the skin draws everything.
- Without one it falls back to drawing the bubble and digits itself at `x = 0`, spaced by `game_drumroll_counter_margin`.

`Player` offsets `y` by `game_combo_announce_p2_y_offset` on the 2P lane.

## Use by Player

`Player::drumroll_counter_manager()` runs every frame:

| State | Action |
| ----- | ------ |
| roll active and `curr_drumroll_count > 0`, no counter | `drumroll_counter = DrumrollCounter(player_num)` |
| roll active                             | `update(current_ms, curr_drumroll_count)`      |
| roll over                               | `update_animations(current_ms)` until `is_finished()` |
| finished and no active roll             | `drumroll_counter.reset()`                     |

`Player::on_drumroll_hit()` also resets the counter when the new roll's first hit is counted (`curr_drumroll_count == 1`), because an identical leftover count would not restart the animations.

## Lua contract

| Item      | Value                                                              |
| --------- | ------------------------------------------------------------------ |
| Script    | `Scripts/game/drumroll_counter.lua`                                |
| Class     | `DrumrollCounter`                                                  |
| Functions | `new(player_num)`, `draw(y, count, fade, stretch)`                  |
