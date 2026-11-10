`game_over.h` holds two things: `GameOverSequence`, the Lua animation of the game-over curtain, and `GameOverOverlay`, the wrapper that lets any screen play that animation on top of itself instead of switching to the [[scenes-game-over|game over]] screen.

## GameOverSequence

```cpp
explicit GameOverSequence(bool overlay = false);
```

Loads the `GameOver` object from `game_over.lua`, passing `overlay` to Lua so one script can behave differently in the two cases. It caches `update`, `draw` and `is_finished`.

```cpp
void update(double current_ms);
void draw();
bool is_finished();
```

`is_finished()` defaults to `true` when the hook is missing or errors, so a skin without the script cannot stall the credit.

## GameOverOverlay

```cpp
void start();
void reset();
bool active() const;
void update(double current_ms);
bool is_finished();
void draw();
```

`start()` is idempotent. On the first call it:

- loads the `game_over` texture folder and its sounds into the **host** screen's asset set, so the host's own `on_screen_end` unloads them;
- stops the `bgm` sound, because the jingle is the only music during the curtain;
- emplaces the sequence with `overlay = true`.

`draw()` draws the sequence only; the host screen keeps drawing itself underneath (frozen, since its update no longer runs).

## Where it is used

`Screen` owns one (`GameOverOverlay game_over`) and every screen ends a credit through:

```cpp
std::optional<Screens> end_or_game_over(Screens next_screen) {
    if (next_screen == Screens::GAME_OVER && game_over_overlay()) {
        game_over.start();
        return std::nullopt;
    }
    return on_screen_end(next_screen);
}
```

`game_over_overlay()` is `!global_data.guest_credit`, so a guests-only credit still gets the real game-over screen and its advertisement. While the overlay is active the main loop calls `Screen::update_game_over()` instead of the screen's `update()`, and `_do_draw()` draws the host then the overlay. When the sequence finishes, the loop ends the screen with `Screens::TITLE`.

Screens that use it: [[scenes-result]], [[scenes-total-result]], [[scenes-reward-shop]], [[scenes-kinotake-result]] and the retry screen. The standalone [[scenes-game-over]] screen uses `GameOverSequence` directly (`overlay = false`).
