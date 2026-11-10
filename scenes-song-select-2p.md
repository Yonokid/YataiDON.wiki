The two-player song select is the same screen as [[scenes-song-select]] with a second seat: both players browse the shared box list, each opens the same song, and each picks their own difficulty before the pair fades into [[scenes-game-2p|two-player gameplay]].

It reuses the `"song_select"` skin name, so no extra textures are needed.

## SongSelect2PScreen

Inherits from `SongSelectScreen`. Constructed with `"song_select"`.

### Members

| Member | Type | Description |
|---|---|---|
| `player_2` | `unique_ptr<SongSelectPlayer>` | P2's cursor, difficulty panel, nameplate and character |

### Lifecycle

```cpp
SongSelect2PScreen();
bool two_player_audio() const override; // true
void on_screen_start() override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base and then creates `player_2` for `PlayerNum::P2`, sharing the same script, and clears `solo` on both players so each one draws a half-width panel.

`two_player_audio()` returns `true`, so the base `Screen::on_screen_start()` puts the audio system in two-player mode before any sound is loaded.

### Update

```cpp
std::optional<Screens> update() override;
```

`update()` is a full override of the base loop — it does not use the second-player join poll, the replay jump or the dan transition:

1. `Screen::update()`, then the shared UI, the diff sort window, the song-jump poll (a replay jump result is dropped so a 1P replay cannot start later) and input.
2. Both players are updated.
3. When both are ready with a real difficulty, `select_song()` starts `game_transition`.
4. If either player chose `Difficulty::BACK`, the panel closes and both selections reset.
5. The navigator is updated, then the transition; when the fade and both start voices finish the screen returns `Screens::GAME_2P`.
6. The back key returns `Screens::ENTRY` while the song limit is not in force.
7. `TUTORIAL_SELECTED` returns `Screens::TUTORIAL`, `NORMAL_MODE_SELECTED` re-enters `Screens::SONG_SELECT_2P`, `WAIWAI_TUTORIAL_SELECTED` returns `Screens::WAIWAI_TUTORIAL` and `WAIWAI_MODE_SELECTED` returns `Screens::WAIWAI_SONG_SELECT`.
8. State changes restart the script fade and create or drop the 60 s difficulty timer.

### Input

```cpp
void handle_input_browsing(double current_ms) override;
void handle_input_selecting() override;
void select_song(SongBox* song) override;
void on_select_timeout() override;
```

`handle_input_browsing()` runs both players. Whichever player opens a song first initialises the other player's difficulty list from the same `SongBox` (`selected_song`, `curr_diffs`, cursor, bounce and fade-in), so both panels appear together.

`handle_input_selecting()` lets each player that is not ready move its own cursor. The ura (hidden) difficulty toggle is mirrored onto the other player while that player has not confirmed yet, so both always play the same chart variant.

`select_song()` writes `SessionData` for both `PlayerNum::P1` and `PlayerNum::P2` — path, collection, each player's own difficulty and hash, genre and last difficulty — and starts `game_transition` with the song folder's `Loading.png` when present.

`on_select_timeout()` opens the highlighted song and initialises P2's difficulty list the same way.

### Draw

```cpp
void draw() override;
void draw_overlays() override; // forwards to the base
```

1. `navigator.draw_background()`, then both players' background difficulty decorations.
2. In difficulty select: the navigator's diff-select background (when the script has one) and both Lua selectors, each drawn half-width when both players picked the same difficulty (`same_diff`).
3. `navigator.draw()` and `script->draw_footer()`.
4. `player->draw()` and `player_2->draw()` side by side.
5. `draw_overlays()`.
6. The score history panel unless either player has a neiro or modifier popup open.
7. The sort window or search box.
8. The game transition with the coin overlay, then `script->draw_top(-1.0f)`.

The waiwai variant of this screen is documented on [[scenes-waiwai]].
