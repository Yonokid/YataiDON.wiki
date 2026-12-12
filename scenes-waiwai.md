Waiwai is the two-player cooperative mode: both seats share one stage, one gauge and one result, and the skin drives the presentation through [[objects-waiwai-overlay|WaiwaiOverlay]]. Five screens make up the mode, all registered under their own `Screens` values.

| Screen | `Screens` | Skin |
|---|---|---|
| `WaiwaiSongSelectScreen` | `WAIWAI_SONG_SELECT` | `song_select` |
| `WaiwaiTutorialScreen` | `WAIWAI_TUTORIAL` | `waiwai_tutorial` |
| `WaiwaiGameScreen` | `WAIWAI_GAME` | `game` |
| `WaiwaiResultScreen` | `WAIWAI_RESULT` | `result` + `waiwai_result` sounds |
| `WaiwaiRetryGameScreen` | `WAIWAI_RETRY_GAME` | `retry_game` |

The overlay is always created as `WaiwaiOverlay(<lua class>, <script name>)` and only draws once its Lua object exists (`loaded()`); a skin without it falls back to the normal screen art.

## WaiwaiSongSelectScreen

Inherits from [[scenes-song-select-2p|SongSelect2PScreen]], so it browses and confirms exactly like normal 2P select.

| Override | Value |
|---|---|
| `get_game_screen_target()` | `Screens::WAIWAI_GAME` |
| `is_waiwai_screen()` | `true` (navigator layout) |
| `bgm_override()` | `Sounds/waiwai/waienso/jingle_waigenre_1.ogg` |

`on_screen_start()` calls the base, sets the shared start voice on both players (`voice_waiwai_begin_1p` / `_2p`) and creates the overlay as `("WaiwaiSongSelect", "waiwai_song_select")`.

While the overlay is loaded and not finished it swallows input: `handle_input()` counts every don press into `don_hits`, clears the buffers and returns, so the intro animation cannot be skipped into a song. `update()` and `draw()` run the base first and then advance/draw the overlay. `select_song()` plays both begin voices before the base selection starts the transition.

## WaiwaiTutorialScreen

Inherits from `Screen`, skin `"waiwai_tutorial"`, `two_player_audio()` = `true`.

```cpp
WaiwaiTutorialScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, creates `WaiwaiOverlay("WaiwaiTutorial", "waiwai_tutorial")`, records `start_ms` and clears `kat_hits`. Each frame `update()` counts kat presses (both seats), advances the overlay with the elapsed time and the hit count, and returns `Screens::WAIWAI_SONG_SELECT` as soon as the overlay is missing or finished. `draw()` clears to black and draws the overlay at the elapsed time.

## WaiwaiGameScreen

Inherits from [[scenes-game-2p|Game2PScreen]].

| Override | Value |
|---|---|
| `select_screen()` | `Screens::WAIWAI_SONG_SELECT` |
| `result_screen()` | `Screens::WAIWAI_RESULT` |
| `background_scene_preset()` | `"WAIWAI_" + scene_preset` |

`on_screen_start()` runs the base and then creates the overlay as `("WaiwaiGame", "waiwai_game")` and calls `apply_shared_art()`. `initialize_chart()` calls the base and applies the art again, because the players are rebuilt per chart.

`apply_shared_art()` needs the overlay to be loaded and the skin to have `effect/gauge_back`. It then hides both players' own gauges, turns on the rainbow arc, places the stage characters at (510, 710) and (770, 710) × `screen_scale`, and loads the per-seat synchro art (`effect/synchro_big_don_1p_*` and `…_2p_*`) into each player.

### Collab art and rare notes

The song's collab is its `SCENEPRESET` in lower case when the skin has `Graphics/waiwai_game/tips/<collab>.png`, otherwise `taiko` (`waiwai_state.collab`, set by song select and again at game start). That banner is drawn by the song transition (`Transition::add_tips`) at (64, 413) over the closed rainbow, fading with the song title, on both the song select and the game side.

`apply_shared_art()` also loads `waiwai_game/rare/<collab>` (`note_0`…`note_2`; a frame folder animates at 150 ms per frame). When the set has art, the song gets 1–3 rare notes (`1 + hash(song_hash) % 3`, `waiwai_state.rare_total`), and each player gets that many of their own small don notes from the middle 80% of the chart, picked with a seed from the song hash (different per seat). `Player::set_rare_notes` stores them by rounded hit time; they draw with the collab art (kind = order % number of kinds) and fly along the rainbow arc with it when hit. Scoring is unchanged. Hits are kept as a bitmask per player; `on_screen_end` ORs both into `waiwai_state.rare_hits` for the result.

`update()` runs the base, then feeds the overlay the chart time (`clock.position() - start_delay`), a finished flag once the later end time is reached, and the shared gauge point. There is no synchronisation tracking yet, so the point is derived from the mean of both gauges: `mean × 50`, clamped to 35–50 when both cleared and 0–34 otherwise.

`draw_players()` draws the base lanes, then the stage characters, then the overlay at the chart time, then both players' arcs.

## WaiwaiResultScreen

Inherits from [[scenes-result|ResultScreen]].

```cpp
bool two_player_audio() const override; // true
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
double reveal_end_ms() override;
bool run_failed() const override;
```

`on_screen_start()` calls the base and then replaces the normal result layout: `player_1` and `background` are dropped, any `Loading.png` graphic is unloaded, `bgm` is stopped and the `waiwai_result` sounds are loaded. It builds `FadeIn` for `PlayerNum::TWO_PLAYER`, creates both character models (P1 and P2), creates `WaiwaiOverlay("WaiwaiResult", "waiwai_result")` and hands it the score with `set_result(gauge_point, duet_percent, message, retry_pending(), collab, rare_total, rare_hits)`. PTG shows one of the collab's message plates for the tier (`waiwai_result/messages/<collab>_<tier>/plate.png`, one atlas per tier whose crop frames repeat for repeated lines; picked at random) instead of the `text_config` line, and after the duet count a rare-note step

The score is derived from the two sessions: the gauge point from the mean of `gauge_length / 87`, the duet percent from weighted accuracy (`good × 2 + ok` over `judged × 2`), and the message tier from the point (50+ excellent, 35+ good, 17+ bad, otherwise very bad). `run_failed()` is true when either seat did not clear.

`update()` advances the fade and the models, runs the shared input/timeout handling, then drives the overlay with the skip flag. `reveal_done` is set when the overlay is missing or finished, and `reveal_end_ms()` returns `0` until then so the base class keeps input locked. The overlay's `motion()` selects the model animation (`DON_MISS_NORMAL`, `DON_NORMAL`, `DON_SABI`). The back key quits to the credit end while the reveal is still running (once the skip delay has passed). When the reveal is done the screen calls `begin_exit()`; a retry ends at `Screens::WAIWAI_RETRY_GAME`, a normal exit at `credit_end_screen()` or `Screens::WAIWAI_SONG_SELECT`.

`draw()` draws the overlay, both models at (190, 470) and (1100, 470) × `screen_scale`, the overlay's front layer and the shared result overlay.

## WaiwaiRetryGameScreen

```cpp
class WaiwaiRetryGameScreen : public RetryGameScreen {
protected:
    Screens select_screen() const override { return Screens::WAIWAI_SONG_SELECT; }
};
```

The revive mini-game of [[scenes-retry-game]], but a failed revive returns to waiwai song select.
