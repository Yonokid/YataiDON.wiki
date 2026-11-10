`ResultCrownMessage` is the wrapper for `result_crown_message.lua`, the caption texture drawn on the result screen once the bottom characters settle — clear, full combo, failed and similar messages. Which message appears, and its scale/fade timing, are chosen by the skin.

## Construction

```cpp
ResultCrownMessage() = default;
ResultCrownMessage(int frame, bool is_2p);
```

Loads the `ResultCrownMessage` class with a frame/state index and the 2P flag. The caller chooses the index; the C++ side does not interpret it.

## Methods

```cpp
void update(double current_ms);
void draw();
```

Both forward to the same-named Lua function. There is no finished/settled query — the message is drawn until the screen moves on.

## Who uses it

No C++ screen constructs `ResultCrownMessage`; [[objects-result-player|ResultPlayer]] preloads `result_crown_message.lua` so the result player script can create it.

## Related

- [[objects-result-result-crown|ResultCrown]] is the award graphic shown alongside it.
- [[objects-result-player|ResultPlayer]] preloads the script.
- [[objects-result-retry-message|Retry message]] is the other message overlay on the result screen.
