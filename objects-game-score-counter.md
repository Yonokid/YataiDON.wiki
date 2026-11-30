The `ScoreCounter` shows the player's score on the lane cover and pops up the points earned for each note. It is a [[libs-file-script|LuaScript]] wrapper: the skin's `game/score_counter.lua` owns the number drawing, the popups and their animations. [[objects-game-player|Player]] holds one by value as `score_counter`.

## Construction

```cpp
ScoreCounter(bool is_2p, PlayerNum player_num);
```

Loads the skin script `score_counter` (class `ScoreCounter`) with two constructor arguments:

```lua
function ScoreCounter:new(is_2p, player_num)
```

`is_2p` is the lane flag and `player_num` the `PlayerNum` as an integer (`P1 = 1`, `P2 = 2`, ...). If the script is missing the object stays inert and every method is a no-op.

## Members

| Member         | Type                      | Description                    |
| -------------- | ------------------------- | ------------------------------ |
| `fn_update`    | `sol::protected_function` | The script's `update`          |
| `fn_add_popup` | `sol::protected_function` | The script's `add_popup`       |
| `fn_draw`      | `sol::protected_function` | The script's `draw`            |
| `fn_set_best`  | `sol::protected_function` | The script's `set_best` (optional) |

## Methods

```cpp
void add_popup(int value, bool limited = false);
void update(double current_ms, int score);
void set_best(int score);
void draw(float y);
```

| Method     | Called from                                                  |
| ---------- | ------------------------------------------------------------ |
| `add_popup`| `Player::on_score_popup(amount, tick)` and the GEN3 balloon bonus (`add_popup(5000)`) |
| `update`   | `Player::update()` every frame, with `score`                  |
| `set_best` | `GameScreen::apply_personal_best()` once the players exist, with the best saved score on this chart |
| `draw`     | `Player::draw_overlays()`, unless `hide_score_counter` is set (the AI lane in an AI battle) |

`limited` is the judge's `tick` flag: it is `true` for per-hit score ticks (note score, each drumroll, balloon and kusudama hit) and `false` for one-off bonuses (GEN3 combo bonus, balloon clear). The script uses it to drop a popup when too many are already on screen, so a fast drumroll does not flood the lane.

`set_best` is skipped for auto-play, replays, modifier runs that are not recorded, and charts with no saved score. A skin that implements it can show a personal-best popup once the live score passes the value; a skin without the function ignores it.

`y` is the lane's vertical offset, so the 2P lane draws the counter at its own position.

## Lua contract

| Item      | Value                                                       |
| --------- | ----------------------------------------------------------- |
| Script    | `Scripts/game/score_counter.lua`                            |
| Class     | `ScoreCounter`                                              |
| Functions | `new(is_2p, player_num)`, `update(current_ms, score)`, `add_popup(value, limited)`, `set_best(score)` (optional), `draw(y)` |

The popup objects that used to be a C++ class are now script-side; see [[objects-game-score-counter-animation|Score popups]].
