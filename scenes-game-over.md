The game over screen ends a credit: it plays the curtain and "Game Over" sequence, then returns to the [[scenes-title|title]] screen. There are two ways a credit ends, and they use different objects:

- **The shared overlay** ([[objects-game-over-overlay|GameOverOverlay]], owned by `Screen` as `game_over`) plays over whatever screen ends the credit. `Screen::end_or_game_over()` starts it instead of leaving when the next screen is `Screens::GAME_OVER` and the credit is not guest-only, so the last screen stays live underneath.
- **This screen** plays the full `GameOverSequence` — the version with the advertisement — which is what a guests-only credit gets.

## GameOverScreen

Inherits from `Screen`. Constructed with `"game_over"`.

### Members

| Member | Type | Description |
|---|---|---|
| `sequence` | `optional<GameOverSequence>` | The skin-side sequence, created on start |
| `allnet_indicator`, `coin_overlay` | objects | HUD |

### Lifecycle

```cpp
GameOverScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base (which loads the `"game_over"` textures and sounds) and creates the sequence.

`on_screen_end()` drops the sequence before calling the base, so its textures are released with the screen's.

### Update

```cpp
std::optional<Screens> update() override;
```

Each frame it runs `Screen::update()`, updates the all-net icon and the sequence, and returns `Screens::TITLE` through `on_screen_end()` once the sequence reports finished. There is no input handling: the sequence runs on its own.

### Draw

```cpp
void draw() override;
```

Draws the sequence (background, curtains, kitsune, text and fade), then the coin overlay and all-net icon. All of that art and its animation timing live in the skin's Lua for `game_over`; the screen only advances it.

The retry mini-game that can precede this screen is on [[scenes-retry-game]].
