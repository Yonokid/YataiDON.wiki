The `FadeIn` plays the opening reveal of the normal result screens. It is a wrapper over `result_fade_in.lua`, which draws the backdrop and any overlay while animating them in; C++ only starts it, updates it and asks whether it has finished.

## Construction

```cpp
FadeIn() = default;
FadeIn(PlayerNum player_num);
```

Loads the `ResultFadeIn` class with `(int)player_num`, so the skin can build a different reveal for 1P, 2P and the combined `TWO_PLAYER` panel.

## Methods

```cpp
void start_reverse();
void update(double current_ms);
bool is_finished();
void draw();
```

`start_reverse()` plays the animation backwards — used when the run failed and the screen is about to show the retry mini-game instead of leaving. `is_finished()` returns `true` when the script is missing or errors, so a broken script never blocks the screen.

## Use on the result screens

- [[scenes-result|ResultScreen]] creates one in `on_screen_start()` and draws it last in `draw_overlay()`, over the background, song info and player panel.
- [[scenes-result-2p|Result2PScreen]] replaces it with a `TWO_PLAYER` instance.
- The screen passes `is_finished()` into `ResultPlayer::update()`, which is what lets the score count-up start.
- On exit, `begin_exit()` calls `start_reverse()` when a retry is pending; otherwise the separate fade-out animation runs.

## Related

- [[objects-result-background|ResultBackground]] is the static backdrop under the reveal.
- [[objects-result-retry-message|Retry message]] appears after the reverse fade completes.
- [[objects-result-player|ResultPlayer]] waits for `is_finished()`.
