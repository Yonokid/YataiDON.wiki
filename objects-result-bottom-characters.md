`BottomCharacters` is the wrapper for `bottom_characters.lua`, the two characters that pop up along the bottom of the result screen. The C++ class is a pure pass-through: it holds no animation state and does no drawing itself.

## Construction

```cpp
BottomCharacters();
```

Loads the `BottomCharacters` class. A skin without the script leaves every function invalid; `is_finished()` then returns `true` so the result screen can still progress.

## Methods

```cpp
void start();
void update(double current_ms, int state);
bool is_finished();
void draw();
```

| Method | Lua function | Arguments |
|---|---|---|
| `start` | `start` | — |
| `update` | `update` | current time, state code |
| `is_finished` | `is_finished` | — |
| `draw` | `draw` | — |

`state` is an integer code chosen by the caller and interpreted by the skin; the C++ side does not define its values.

## Who uses it

No C++ screen constructs `BottomCharacters`. [[objects-result-player|ResultPlayer]] preloads `bottom_characters.lua` so the result player script can create the Lua class itself and drive it from the same state that decides the crown and gauge.

## Related

- [[objects-result-player|ResultPlayer]] preloads the script.
- [[objects-result-result-crown|ResultCrown]] and [[objects-result-gauge|the result gauge]] are the neighbouring result elements.
- [[Skinning-Lua-Scripting|Skinning: Lua scripting]] covers the script layout.
