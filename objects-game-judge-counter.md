The `JudgeCounter` keeps the player's GOOD / OK / BAD / drumroll tallies and hands them to the skin, which draws the counter. It is a thin [[libs-file-script|LuaScript]] wrapper: all layout and graphics live in `game/judge_counter.lua`. [[objects-game-player|Player]] owns it as an `optional<JudgeCounter>`.

## Construction

```cpp
JudgeCounter();
```

Loads the skin script `judge_counter` (class `JudgeCounter`) and caches its `draw` function. The constructor is also used to reset the counter: `Player::reset_performance()` re-assigns `judge_counter = JudgeCounter()`.

`Player` only creates it when the `judge_counter` config option is on **and** the lane is not 2P:

```cpp
if (global_data.config->general.judge_counter && !is_2p) {
    judge_counter = JudgeCounter();
}
```

`PracticePlayer` ignores that check and always creates one, so practice mode shows the tally regardless of the option.

## Members

| Member        | Type                      | Description                          |
| ------------- | ------------------------- | ------------------------------------ |
| `good`        | `int`                     | GOOD count                           |
| `ok`          | `int`                     | OK count                             |
| `bad`         | `int`                     | BAD count                            |
| `drumrolls`   | `int`                     | Total drumroll / balloon hits        |
| `fn_draw`     | `sol::protected_function` | The script's `draw`                  |

## Methods

```cpp
void update(int good, int ok, int bad, int drumrolls);
```

Stores the four values. `Player::update()` calls it every frame with `good_count`, `ok_count`, `bad_count` and `total_drumroll`.

```cpp
void draw();
```

Calls the script:

```lua
function JudgeCounter:draw(good, ok, bad, drumrolls)
```

No-op when the skin has no `judge_counter.lua` (`fn_draw` stays invalid and `LuaScript::call` returns early).

## Lua contract

| Item      | Value                                             |
| --------- | ------------------------------------------------- |
| Script    | `Scripts/game/judge_counter.lua`                  |
| Class     | `JudgeCounter`                                    |
| Functions | `draw(good, ok, bad, drumrolls)`                  |

Textures, fonts and positions are entirely the script's business; the C++ side has no textures, animations or skin-config keys for this counter.
