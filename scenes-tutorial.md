The tutorial screen plays a fixed tutorial chart on the normal gameplay engine, with the skin's [[objects-game-tutorial-overlay|TutorialOverlay]] explaining each drum over it. It is reached from song select and returns to whichever select screen sent the player there.

It uses the `"game"` skin and the `TUTORIAL` background preset.

## TutorialScreen

Inherits from [[scenes-game|GameScreen]]. Constructed with `"game"`.

### Members

| Member | Type | Description |
|---|---|---|
| `overlay` | `optional<TutorialOverlay>` | The skin-side tutorial script |
| `hits` | `vector<Hit>` | Hits spawned this frame (`kat`, `right`) |
| `rim_count` | `int` | Rim (kat) hits counted towards the skip |
| `pending_rims` | `vector<double>` | Kat presses still inside the follow-along window |
| `last_kat_ms` | `double` | Chart time of the last kat that hit a note |
| `prev_song`, `prev_difficulty` | — | Session values restored on exit |
| `return_screen` | `Screens` | Where the screen goes when it ends |
| `skip_player` | `PlayerNum` | Whose kat counts towards the skip |

Constants: `SKIP_HITS` = 5 rim hits, `LANE_Y` = 276, `FOLLOW_ALONG_MS` = 250.

### Lifecycle

```cpp
TutorialScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
Modifiers get_player_modifiers(PlayerNum pn) override;
void create_players() override;
```

`on_screen_start()` saves the session's song and difficulty, points the session at `selected_tutorial` (or the bundled `Songs/00 Tutorial/<TUTORIAL_CHART>`), forces `Difficulty::EASY`, and clears the hit and rim state. It derives `return_screen` from `global_data.previous_screen`: `SONG_SELECT_2P`, `WAIWAI_SONG_SELECT` or `SONG_SELECT`. `skip_player` is the active seat when returning to song select and `PlayerNum::ALL` otherwise, so 2P and waiwai playthroughs cannot skip each other's drum. It then runs the base game start, calls `transition->set_rainbow_only()` and creates the overlay.

`on_screen_end()` drops the overlay, restores the previous song and difficulty in the session, then calls the base game end.

`get_player_modifiers()` returns auto-play, and `create_players()` builds the tutorial's own `TutorialPlayer` instead of a normal `Player`.

### TutorialPlayer

A `Player` subclass in `tutorial.cpp` that plays the chart on Easy with auto-play, hides the lane name and lane badges, uses `tutorial/wakaba` as the lane mark when the skin has it, and records every spawned hit into `TutorialScreen::hits` — that is how the overlay knows what the player drummed.

### Update

```cpp
std::optional<Screens> update() override;
double chart_ms() const; // clock.position() - start_delay
```

Per frame: the all-net icon, clock, opening transition and `update_gameplay()`, then the overlay is advanced with the chart time. Every recorded hit is handed to `overlay->hit(kat, right, ms)`; a kat also records `last_kat_ms` and drops pending rim presses inside the follow-along window.

The skip counts real rim presses only: a kat held while following along with the auto-play kats is not counted until it is at least `FOLLOW_ALONG_MS` away from the last kat that hit a note. Five such rims (`SKIP_HITS`) end the tutorial, as does the overlay reporting `is_finished()` (or the chart ending when the skin has no overlay).

The overlay can also drive the gauge with `overlay->gauge(ms)`, which is written into the player's gauge. Finally `global_keys()` handles restart and the back key.

### Draw

```cpp
void draw() override;
```

1. Black clear, then `background->draw_back()`.
2. `overlay->draw_back(ms)`.
3. The single lane at `LANE_Y × screen_scale`.
4. `background->draw_fore()`.
5. `overlay->draw(ms, rim_count)` — the instructions and the skip counter.
6. `draw_overlay(false)` — no song info.
