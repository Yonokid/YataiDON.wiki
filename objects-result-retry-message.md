`ResultRetryMessage` is the "Revive!" card shown between a failed result and the retry mini-game. It is drawn by `result_retry_message.lua`; C++ only creates it at the right moment, forwards time and waits for it to finish.

## Construction

```cpp
ResultRetryMessage();
```

Loads the `ResultRetryMessage` class from `result_retry_message.lua`. A skin without the script makes `is_finished()` return `true` immediately, so the transition is not blocked.

## Methods

```cpp
void update(double current_ms);
void draw();
bool is_finished();
```

All three forward to the same-named Lua function. `is_finished()` defaults to `true` when Lua cannot answer.

## Flow in the result screen

`retry_pending()` is true when all of these hold:

- `allow_retry` is set (false on the 2P screen).
- `SCO::DISABLE_RETRY_GAME` is off.
- The run failed (`!result_data.cleared`).
- The song limit was not reached.
- The skin has a `retry_game` script.

Confirming (or the auto-advance timeout) calls `begin_exit()`. With a retry pending it sets `retrying`, plays `retry_transition` and starts the [[objects-result-fade-in|FadeIn]] in reverse instead of the fade-out. Once the reverse fade is finished the screen creates `ResultRetryMessage`, updates it each frame and draws it in the overlay, and returns `Screens::RETRY_GAME` when it reports finished.

Leaving the result screen for `RETRY_GAME` (or `WAIWAI_RETRY_GAME`) keeps the session data; every other destination resets it.

## Related

- [[scenes-result|Result screen]] owns the message and the retry decision.
- [[scenes-retry-game|Retry mini-game]] is the destination.
- [[objects-result-fade-in|FadeIn]] runs the reverse fade before it.
- [[scenes-game-over|Game over]] is the alternative credit-end path.
