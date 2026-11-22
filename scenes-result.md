The result screen shows one run's score breakdown, crowns and gauge, then either returns to song select, offers the retry mini-game, or ends the credit (total result, Kinotake tally, reward shop, game over).

It is constructed with the name `"result"`. The two-player, waiwai and AI results and the dan result derive from it or share its skin.

## ResultScreen

Inherits from `Screen`.

### Members

| Member | Type | Description |
|---|---|---|
| `song_title`, `song_subtitle`, `song_number` | `string`, `string`, `int` | Header; the subtitle is empty when the chart hides it |
| `fade_out` | `FadeAnimation*` | Skin animation 0 |
| `fade_in` | `optional<FadeIn>` | Entry animation, also reversed for the retry |
| `player_1` | `optional<ResultPlayer>` | The score panel, see [[objects-result-player]] |
| `background` | `optional<ResultBackground>` | Tiled background, see [[objects-result-background]] |
| `loading_graphic` | `optional<Texture>` | The song folder's `Loading.png` used instead of the background |
| `retry_message` | `optional<ResultRetryMessage>` | The revive prompt after a failed run |
| `retrying`, `quitting` | `bool` | Exiting into the retry mini-game / exiting early |
| `credit_next` | `optional<Screens>` | Credit-end target, chosen once per exit |
| `allow_retry` | `bool` | Set to `false` by the 2P and AI variants |
| `skipped_time`, `skip_enabled_ms` | `double` | First skip press and when input opens |
| `allnet_indicator`, `coin_overlay` | objects | HUD |

Timings are frame-based (`kFrameMs` = 1000/120): `kEnableSkipMs` = 100 frames, `kWaitEffectEndMs` = 500 frames, `kWaitNextSceneMs` = 500 frames, `kAutoNextSceneMs` = 3600 frames, and `kFastInputDelayMs` = 250 ms when fast transitions are on.

### Lifecycle

```cpp
ResultScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, reads the title, subtitle and song number from `SessionData` (`songs_played` was already incremented by the game screen), plays `bgm`, takes skin animation 0 as `fade_out`, creates `FadeIn`, loads `Loading.png` as `loading_graphic` when the song folder has one (falling back to `ResultBackground` when the load fails) and builds `player_1`.

`on_screen_end()` unloads `loading_graphic` and resets the session — except when leaving for `Screens::RETRY_GAME` or `Screens::WAIWAI_RETRY_GAME`, which need the session to restart the song.

### Exit logic

```cpp
virtual bool run_failed() const;
bool retry_pending() const;
bool exiting() const;
void begin_exit();
void start_fade_out();
Screens credit_end_screen();
virtual Screens select_screen() const { return Screens::SONG_SELECT; }
virtual double reveal_end_ms();
```

`run_failed()` is `!result_data.cleared`.

`retry_pending()` is true when retries are allowed, the `disable_retry_game` skin option is off, the run failed, the song limit is not reached and the skin has a `retry_game` script.

`begin_exit()` starts the retry when `retry_pending()` (playing `retry_transition` and reversing `fade_in`), otherwise `start_fade_out()`.

`start_fade_out()` starts the credit end when the player quit or the song limit was reached. If the credit-end target is `Screens::GAME_OVER` and the game-over overlay applies (`game_over_overlay()`, i.e. not a guest-only credit) it starts the shared overlay and stops `bgm` instead of fading, so the ad plays over this screen.

`credit_end_screen()` calls `begin_total_result()` once and remembers the answer in `credit_next`. When a Kinotake answer is pending or a tally exists and the skin has a `kinotake_result` script, it returns `Screens::KINOTAKE_RESULT` with the real target stored in `global_data.campaign.kinotake_next`.

`reveal_end_ms()` is the player panel's reveal end; subclasses override it for two panels or a skin overlay.

### Input and timeouts

```cpp
virtual void handle_input(double current_ms);
void update_input_and_timeout(double current_ms);
```

Input opens after the fade-in plus `kEnableSkipMs` (or `kFastInputDelayMs`). The touch mode is `SCREEN` (no touch drum); a tap anywhere on the screen (`take_touch_tap()`) counts as a confirm press. Before the score panel has revealed, the first confirm press only records `skipped_time` (and plays `don`). After the reveal plus `kWaitEffectEndMs + kWaitNextSceneMs` (or `kFastInputDelayMs`), a confirm calls `begin_exit()`.

The back key quits straight to the credit end once the reveal is done. Without input, `begin_exit()` fires automatically `kWaitEffectEndMs + kAutoNextSceneMs` after the reveal.

### Update

```cpp
std::optional<Screens> update() override;
```

1. `Screen::update()`, all-net icon, `fade_in`.
2. `player_1->update(now, revealed, skipped)`.
3. `update_input_and_timeout()`.
4. If retrying: once the reverse fade is done, create and update `ResultRetryMessage`, and return `Screens::RETRY_GAME` when it finishes.
5. Otherwise the fade-out; when finished, return `credit_end_screen()` if the player quit or a credit end was chosen, else `select_screen()` after setting `global_data.returned_from_result`.

### Draw

```cpp
void draw() override;
void draw_song_info();
void draw_overlay();
```

1. `background->draw()`.
2. The `Loading.png` stretched over the whole screen when present.
3. `draw_song_info()` — the song number and title through `player_1->draw_song_info()`.
4. `player_1->draw()`.
5. `draw_overlay()`: the fade-in panel, the fade-out black rectangle, the retry message, the coin overlay and the all-net icon.

## Variants

| Screen | Page | Difference |
|---|---|---|
| `Result2PScreen` | [[scenes-result-2p]] | Two score panels, no retry, always `SONG_SELECT_2P` |
| `DanResultScreen` | [[scenes-dan-result]] | Two pages of course totals and exams |
| `WaiwaiResultScreen` | [[scenes-waiwai]] | Skin overlay instead of the score panel |
| `AIResultScreen` | [[scenes-ai-battle]] | Section board and reward flow |

The retry mini-game itself is on [[scenes-retry-game]].
