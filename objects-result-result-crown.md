`ResultCrown` is the wrapper for `result_crown.lua`, the Clear / Full Combo / DFC crown on the result screen. The entrance animation, gleam and white flash are all drawn by Lua; C++ passes the crown type and the 2P flag and forwards update, draw and a settled query.

## CrownType

Defined in `result_crown.h`:

| Value | Number | Meaning |
|---|---|---|
| `CROWN_CLEAR` | 0 | Cleared with at least one Bad |
| `CROWN_FC` | 1 | No Bads |
| `CROWN_DFC` | 2 | No Bads and no OKs |

[[objects-result-player|ResultPlayer]] computes the value from the session result and passes it to both the crown and its own script.

## Construction

```cpp
ResultCrown() = default;
ResultCrown(CrownType crown_type, bool is_2p);
```

Loads the `ResultCrown` class with `(crown_type, is_2p)`.

## Methods

```cpp
void update(double current_ms);
void draw();
bool is_settled();
```

`update()` and `draw()` call the matching Lua functions. `is_settled()` reports whether the entrance animation has finished; it returns `true` when the script has no `is_settled` function or errors, so it can be used as a gate without special cases.

## Who uses it

No C++ screen constructs `ResultCrown`; the class exists as the C++ side of the script. [[objects-result-player|ResultPlayer]] preloads `result_crown.lua` so the result player script can create the crown itself.

## Related

- [[objects-result-player|ResultPlayer]] preloads the script and computes the type.
- [[objects-result-result-crown-message|Crown message]] is the text shown with the crown.
- [[objects-result-score-animator|ScoreAnimator]] runs the count-up that precedes it.
