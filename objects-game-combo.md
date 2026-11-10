The `Combo` class is a handle to the skin's combo counter. Counting is done by [[objects-game-player|Player]]
(`combo`, `max_combo`); the number, its stretch on every hit, the silver/gold digit tiers and the glimmers are all
implemented and drawn by `game/combo.lua` (class `Combo`).

## Combo

### Construction

```cpp
Combo() = default;
Combo(int combo, double current_ms);
```

`Combo(int, double)` loads the script through `LuaScript::load("Combo", "combo", combo, current_ms)` and resolves
`update` and `draw`. A skin without `game/combo.lua` leaves the object inert: every later call is a no-op.

`Player` holds it as a value (`combo_display`) and builds it in its constructor as `Combo(combo, 0)`, so the Lua
object exists before the first frame and draws the empty/zero state the way the skin wants.

### Methods

```cpp
void update(double current_ms, int curr_combo);
void draw(float y);
```

| Method   | Lua call                      | Notes                                              |
| -------- | ----------------------------- | -------------------------------------------------- |
| `update` | `Combo:update(current_ms, curr_combo)` | Called every frame from `Player::update()`  |
| `draw`   | `Combo:draw(y)`               | `y` is the lane's vertical offset (see `draw_players`) |

The class keeps no state of its own: it never compares `curr_combo` with a stored value, so the Lua is responsible for
detecting a change and restarting its own animations (PyTaikoGreen, for example, uses animation 5 as the stretch).
The combo resets to 0 on a miss and is capped only by the chart length.
