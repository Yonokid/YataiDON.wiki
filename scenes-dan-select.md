The dan select screen is the dojo: the player browses dan (ranking) courses, confirms one and drops into [[scenes-game-dan|dan gameplay]]. It uses the skin name `"dan_select"`.

## DanSelectScreen

Inherits from `Screen`. Constructed with `"dan_select"`.

### Members

| Member | Type | Description |
|---|---|---|
| `dan_navigator` | `DanNavigator` | Scans the dan folder and owns the course boxes, see [[objects-dan-select-navigator]] |
| `scene` | `optional<DanSelectScene>` | Skin-side drawing; empty when the skin has no `dan_select` Lua, see [[objects-dan-select-scene]] |
| `chara`, `nameplate` | `Chara3D`, `Nameplate` | The seat's model and plate |
| `indicator`, `coin_overlay`, `allnet_indicator` | objects | HUD |
| `state` | `SongSelectState` | `BROWSING` or `SONG_SELECTED` (the confirm box) |
| `confirm_index` | `int` | `CONFIRM_OPTION`, `CONFIRM_YES` or `CONFIRM_NO` |
| `confirm_fade`, `confirm_opened_at` | `FadeAnimation*`, `double` | Skin animation 8 and its 500 ms input lock |
| `modifier_selector` | `optional<ModifierSelector>` | The OPTION entry, see [[objects-song-select-modifier]] |
| `dan_player_data` | `PlayerData` | Working copy saved when a modifier selector closes |
| `dan_transition` | `optional<DanTransition>` | Plays when leaving back to song select |
| `select_timer`, `timer_started`, `timer_fired` | — | 100 s idle countdown |
| `screen_start_ms`, `intro_ms` | `double` | Intro length: `80` frames from song select, `257` from entry |
| `scan_ready`, `scan_ready_ms`, `scan_begin_ms` | — | Async course scan state |
| `wheel_locked`, `wheel_tick_epoch`, `wheel_tick_seen` | — | 100 ms debounce on kat navigation |
| `back_requested` | `bool` | Set when the back box is confirmed |
| `legacy_blocking` | `bool` | Forces the blocking `DanNavigator::init()` instead of the threaded scan |

### Lifecycle

```cpp
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, builds the `DanSelectScene` (dropping it when the skin has no valid `dan_select` Lua), passes the skin's ribbon layout (`center`, `spacing`, `side_l`, `side_r`) to the navigator, plays `bgm` and the `dan_select` voice, takes skin animation 8 as `confirm_fade`, and resets the state, confirm box, wheel lock and modifier selector. It loads the seat's `PlayerData` into the preview model and nameplate, loads the `song_select/modifier` folder, remembers `dan_player_data`, and starts the course scan from the folder in `SessionData::selected_dan_folder` (seeded from `global_data.dan_folder`). `legacy_blocking` runs `dan_navigator.init()` inline; otherwise `dan_navigator.begin_init()` starts a worker thread. It also tells the skin's Lua whether this is a `"full"` intro (arriving from entry) or `"open"` one, and publishes the scan state.

`on_screen_end()` aborts a running scan and drops the scene. When leaving for `Screens::GAME_DAN` it copies the selected course into `SessionData`: `selected_dan` (songs), `selected_dan_exam`, `song_title`, `dan_color`, `dan_rank`, `dan_index`, `dan_index_max` (the highest index in the folder), `dan_gaiden`, `dan_gen3` and the first song as `selected_song`.

### Scan state and the timer

```cpp
void publish_scan_state(double current_ms);
std::optional<Screens> tick_timer(double current_ms);
std::optional<Screens> start_dan_transition();
void open_confirm(double current_ms);
```

`publish_scan_state()` polls the threaded scan and exposes two Lua globals: `__hss_dan_ready` (scan finished) and, from the start, `__hss_dan_intro`. If the scan runs longer than `SCAN_TIMEOUT_MS` (20 s) the dojo opens anyway and the ribbon fills in when the scan lands.

`tick_timer()` starts the 100 s countdown only after the scan is ready and the intro has finished. When it fires: in `BROWSING` it opens the confirm box (or leaves back to song select when the back box is highlighted); in the confirm box it confirms YES and returns `Screens::GAME_DAN`.

`open_confirm()` plays `confirm_box` and the `dan_confirm` voice, starts the fade, switches to `SONG_SELECTED`, highlights NO, drops any modifier selector and, when fewer than 30 s are left, restarts the countdown at 30 s.

`start_dan_transition()` returns `Screens::SONG_SELECT` immediately when the skin has no `dan_transition/background` texture; otherwise it plays a `DanTransition` and leaves when it finishes.

### Input

```cpp
void handle_input_browsing(double current_ms);
std::optional<Screens> handle_input_selected();
```

In `BROWSING`, Ctrl+left/right skips ten boxes, left/right kat move one box (debounced by the wheel lock, 100 ms), and don either requests the back transition (back box) or opens the confirm box. The skin's back key also requests the transition.

In the confirm box, input is locked for 500 ms after opening. Entries run OPTION, YES, NO left to right, but the order flips when the skin places the `yes` texture to the right of `no`. Kat moves between the three entries; don opens the modifier selector on OPTION, returns `Screens::GAME_DAN` on YES, and returns to `BROWSING` on NO. A finished modifier selector saves `dan_player_data`.

### Update

```cpp
std::optional<Screens> update() override;
```

Publishes the scan state, updates the all-net icon, navigator, indicator, confirm fade, nameplate and model, then handles an active dan transition. Otherwise it runs the timer and the state's input handler, and finally checks the back key.

### Draw

```cpp
void draw() override;
```

1. `scene->draw_back()`.
2. Coin overlay.
3. `dan_navigator.draw()` — the course ribbon (Lua paint surface when the skin provides one).
4. The character model and nameplate, always placed on the P1 slot because dan select is single-player.
5. In the confirm box: `scene->draw_confirm(fade, confirm_index)` and, when open, the shared `song_select/option_panel` `draw_modifier`.
6. `indicator->draw_on("dan_select")`, `scene->draw_title()`, the all-net icon, the countdown timer and `indicator->draw_top()`.
7. The dan transition, when leaving.
