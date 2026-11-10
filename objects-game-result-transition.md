`ResultTransition` is the hand-off between gameplay and the result screen: the player's panel slides to its result
position while the transition voice plays. The slide is animation 5 of the result skin (`global_tex`); the drawing is
`Scripts/global/result_transition.lua` (class `ResultTransition`).

## ResultTransition

### Construction

```cpp
ResultTransition() = default;
ResultTransition(PlayerNum player_num);
```

Resolves `global_tex.get_animation(5)` as a `MoveAnimation` and resets it; a missing or wrongly typed animation is
logged and throws. Then `load("ResultTransition", "result_transition", static_cast<int>(player_num))` and resolves
`start`, `update`, `draw` and `is_finished`. The default constructor exists for scenes that only declare the member
and assign later.

### Members

| Member        | Type        | Description                                              |
| ------------- | ----------- | -------------------------------------------------------- |
| `is_started`  | `bool`      | Mirrors the move animation; true once `start()` ran       |
| `is_finished` | `bool`      | True when the slide is done and the Lua agrees            |

### Methods

```cpp
void start();
void update(double current_ms);
void draw();
```

`start()` starts the move animation and calls `ResultTransition:start()`.

`update()` advances the move and copies `is_started` / `is_finished` from it. Before the move starts it forces
`is_finished = false` and returns, so a pending transition can never end early. Once started it also calls
`ResultTransition:update(current_ms)` and asks `ResultTransition:is_finished()`; a `true` from the Lua finishes the
transition even if the move animation has not ended, so the skin can extend the sequence with its own effects.

`draw()` is a plain forward to `ResultTransition:draw()`; the Lua places the panel using the move animation's value.

### Use

[[scenes-game|GameScreen]] owns it as a value and rebuilds it on restart. `end_song()` starts it once the result delay
has passed (8533 ms normally, 2800 ms after a skip, `kFastResultTransitionDelayMs` with fast transitions) and plays
the `result_transition` voice. The screen leaves for [[scenes-result|ResultScreen]] when `is_finished` is true *and*
the voice has stopped, so the two never overlap.
