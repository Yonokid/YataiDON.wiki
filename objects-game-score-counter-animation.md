The floating score numbers that pop out of the lane are no longer a C++ class. They are created and animated inside the skin's `game/score_counter.lua`, and the engine only reports the values through [[objects-game-score-counter|ScoreCounter]]`::add_popup()`.

## How a popup is requested

```cpp
void ScoreCounter::add_popup(int value, bool limited = false);
```

| Argument  | Meaning                                                                 |
| --------- | ----------------------------------------------------------------------- |
| `value`   | Points to show. Always positive today; the script is free to render it any way it likes |
| `limited` | `true` when the popup belongs to a fast stream of hits (a score tick), `false` for a one-off bonus |

`limited` comes from the judge's `tick` flag, so the script can drop a popup when too many are already on screen — a long drumroll must not flood the lane.

## Where the calls come from

| Call site                                             | `value` | `limited` |
| ----------------------------------------------------- | ------- | --------- |
| `JudgeCore::note_correct()` — GOOD / OK note score     | base score | `true` |
| `JudgeCore::check_drumroll()` — every drumroll hit     | `100`   | `true`  |
| `JudgeCore::check_balloon()` — every balloon hit       | `100`   | `false` |
| `JudgeCore::check_kusudama()` — every kusudama hit     | `100`   | `false` |
| `JudgeCore::note_correct()` — GEN3 100-combo bonus     | `10000` | `false` |
| `Player::balloon_counter_manager()` — GEN3 balloon clear | `5000` | `false` |

`Player::on_score_popup(int amount, bool tick)` is the override that forwards the judge's call to `score_counter.add_popup(amount, tick)`.

## Lua contract

```lua
function ScoreCounter:add_popup(value, limited)
```

The script owns everything else: spawn position, per-digit animation, fade, colour and lifetime. There is no `is_finished()`, no list of live popups in C++ and no animation ids reserved for it, so a skin can implement the popups however it wants (or not at all).

The running total shown on the lane cover is separate — that is `ScoreCounter::update(current_ms, score)`.
