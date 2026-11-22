The song select screen browses songs, folders, dan courses and tutorials, picks a difficulty, and fades into gameplay. It is the base class for [[scenes-song-select-2p|two-player select]], the waiwai and AI variants, and the practice select screen.

It is constructed with the name `"song_select"`, which the base `Screen` class uses to load the skin's textures and sounds.

## SongSelectState

| Value | Description |
|---|---|
| `BROWSING` | Scrolling the song/folder list |
| `SONG_SELECTED` | A song is open and the difficulty selector is up |
| `DIFF_SORTING` | The [[objects-song-select-diff-sort|diff sort]] window is open |
| `SEARCHING` | The [[objects-song-select-search-box|search box]] is open |
| `DAN_SELECTED` | A dan folder was confirmed |
| `TUTORIAL_SELECTED` | A tutorial entry was confirmed |
| `NORMAL_MODE_SELECTED` | Mode entry that switches to 2P select |
| `WAIWAI_TUTORIAL_SELECTED`, `WAIWAI_MODE_SELECTED` | Waiwai entries |

## SongSelectScreen

Inherits from `Screen`.

### Members

| Member | Type | Description |
|---|---|---|
| `state` | `SongSelectState` | Current phase |
| `player` | `unique_ptr<SongSelectPlayer>` | The seat's cursor, difficulty panel and character |
| `script` | `unique_ptr<SongSelectScript>` | Skin-side footer/overlay drawing |
| `navigator` | global object | Shared box list, see [[objects-song-select-navigator]] |
| `diff_fade_out` | `FadeAnimation*` | Skin animation 2, used when the difficulty panel closes |
| `game_transition` | `optional<Transition>` | Fade-out into gameplay |
| `dan_transition` | `optional<DanTransition>` | Slide into dan select |
| `diff_sort_selector`, `search_box` | `optional<…>` | Overlays, created on demand |
| `select_timer`, `diff_select_timer` | `unique_ptr<Timer>` | 100 s browse timeout, 60 s difficulty timeout |
| `indicator`, `song_num`, `coin_overlay`, `allnet_indicator` | objects | HUD |
| `cached_stats`, `stats_future`, `stats_stop` | `Statistics`, `future`, `stop_source` | Background statistics for the diff sort window |
| `shader` | `Shader` | `colortransform` shader used by the skin |
| `join_request_ms`, `join_existing_seat`, `awaiting_join_don_release` | — | Second-player join request state |
| `last_jump_poll_ms` | `double` | Last `/poll_jump` call |

### Lifecycle

```cpp
SongSelectScreen();
explicit SongSelectScreen(const std::string& name);
~SongSelectScreen() override; // stops the statistics task
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, loads `bgm_override()` as `"bgm"` when a variant supplies one, plays the entry voice, takes skin animation 2 as `diff_fade_out` (throwing if it is not a fade), creates the script, the song-number background and the colour shader, resets the transitions, configures the global navigator (`hide_dan`, `hide_collections` for guest-only seats, `ai_assigned`, `is_2p`, `waiwai`, `start_path`) and calls `navigator.init(tja_path)`. Unless the build is Emscripten it then launches `navigator.get_statistics()` on a worker thread, refreshes the scores, and creates the player, indicator, song number, browse timer and (for variants that use it) the [[objects-global-practice-timer|practice timer]] session.

`on_screen_end()` drops the sort window, hides the on-screen keyboard, stops and joins the statistics task, cancels the navigator load and unloads the shader.

### Update

```cpp
std::optional<Screens> update() override;
```

Per frame:

1. `Screen::update()`.
2. `update_selection_ui()`: all-net icon, `diff_fade_out`, the script, the timers (the practice session timer instead when `uses_session_timer()`), the indicator and the search box.
3. `update_diff_sort()`: when the navigator's diff sort folder is ready, waits for `stats_future`, builds the `DiffSortSelect` from the cached or scoped statistics and enters `DIFF_SORTING`. With the `one_menu_sort` skin option the window applies its result itself (`apply_sort_window_result()`).
4. `poll_song_jump()` asks `/poll_jump` at most every 10 s for P1 and jumps to a song the server suggests.
5. `take_replay_jump()` fetches a replay from the server, stores the `ReplayData` as the seat's `SessionData::replay` and returns `Screens::GAME`.
6. `poll_second_player_join()`: a don on the other seat asks to join, returns to `Screens::ENTRY` after a 1.5 s hold, and only while fewer than two songs have been played and nothing is loading.
7. `handle_input()`.
8. The player is updated; when it reports ready, the current song is selected (`select_song()`), or `Difficulty::BACK` closes the panel and returns to `BROWSING`.
9. The navigator is updated, then `game_transition` (returns `get_game_screen_target()` when the fade and the start voice are done) and `dan_transition` (returns `Screens::DAN_SELECT`).
10. With the practice session timer, an expired session returns `Screens::ENTRY`.
11. The back key returns `Screens::ENTRY` while the song limit is not in force.
12. On a state change: restart the script's text fade, drop the keyboard when leaving `SEARCHING`, create or drop the 60 s difficulty timer, start the search box, start the dan transition, or return `Screens::TUTORIAL`.

### Input

```cpp
virtual void handle_input(double current_ms);
virtual void handle_input_browsing(double current_ms);
virtual void handle_input_selecting();
void handle_input_diff_sorting();
void handle_input_search();
```

Input is dropped while the navigator is loading and while the difficulty panel is still expanding (a finger gesture then is dropped too). Each state forwards to the player: browsing navigation, the difficulty cursor, the sort window or the search box. A confirmed sort applies `navigator.apply_diff_sort()`; a confirmed search stores the query on the navigator (a blank query just closes the box).

The touch mode is `SCREEN` (no touch drum), and `handle_touch()` runs before the state handlers:

- **Browsing**: dragging along the wheel (horizontal, or vertical in a vertical gallery) moves it one box per `navigator.box_pitch()` of travel, with `kat`; dragging left or up brings the next boxes in. Lifting the finger while it still moves (within 80 ms of its last movement) flicks the wheel: `fling_wheel()` keeps stepping it at the finger's speed, decaying to 1/e every 325 ms until it drops under 0.15 px/ms (scaled). A new touch, or leaving browsing, stops it. A tap on a side box (`navigator.offset_at()`) plays `kat` and moves the wheel to it. A tap on the open box plays `don` and sets `player->touch_select`, so it opens like a deferred don once the wheel settles.
- **Difficulty select** (no panel open): a tap sets `player->touch_difficulty` from `difficulty_at()`. A sideways swipe (over 80 px scaled, more horizontal than vertical) sets `player->touch_ura_swipe`.
- **Search**: taps are ignored; the keyboard owns input.
- Anything else (modifier or neiro panel, sort window): `press_touch_drum()`.

Timeouts: `on_select_timeout()` opens the highlighted song after 100 s of browsing, and `on_diff_select_timeout()` picks the first available difficulty after 60 s so the credit keeps moving.

### Selection

```cpp
virtual void select_song(SongBox* song);
virtual Screens get_game_screen_target() { return Screens::GAME; }
```

`select_song()` records the song path, collection, difficulty, hash, genre and last difficulty in the seat's `SessionData`, adds the song to the recent list and starts `game_transition` (with a `Loading.png` from the song folder when present).

### Extension points

| Method | Default | Used for |
|---|---|---|
| `get_game_screen_target()` | `GAME` | `GAME_2P`, `GAME_PRACTICE`, `AI_GAME`, `WAIWAI_GAME` |
| `hides_dan()` | `disable_dan` set, or `entry_dan` skin config present | Hide dan courses in 2P/practice/AI |
| `shows_ai_assigned()` | `false` | AI assigned-song folder |
| `is_2p_screen()` / `is_waiwai_screen()` | `false` | Navigator layout |
| `allows_second_player_join()` | `true` | Practice and AI say no |
| `bgm_override()` | empty | Waiwai jingle, AI select music |
| `uses_session_timer()` | `false` | Practice replaces both countdowns |
| `second_player()` | `nullptr` | 2P's second player |
| `draw_overlays()` | HUD + script | Variants add their own art |

### Draw

```cpp
void draw() override;
virtual void draw_overlays();
```

1. `navigator.draw_background()`.
2. The player's faded difficulty decorations.
3. In difficulty select: the navigator's diff-select background and the Lua difficulty selector.
4. `navigator.draw()`, then `script->draw_footer()`.
5. `player->draw()`.
6. `draw_overlays()`: the script's overlays, the song number (unless the script draws it), the active timer, the all-net icon, coin overlay and indicator.
7. The score history panel, unless a neiro or modifier popup is open in the same corner.
8. The sort window or search box.
9. The game transition (with the coin overlay drawn over it), then `script->draw_top()` and the dan transition.

## PracticeSongSelectScreen

Inherits from `SongSelectScreen`, uses the same `"song_select"` skin and is registered as `Screens::PRACTICE_SELECT`.

| Override | Value |
|---|---|
| `get_game_screen_target()` | `Screens::GAME_PRACTICE` |
| `hides_dan()` | `true` |
| `allows_second_player_join()` | `false` |
| `uses_session_timer()` | `true` |

It starts a [[objects-global-practice-timer|PracticeTimer]] session in `on_screen_start()` and ends it on exit unless the next screen is `GAME_PRACTICE` or `PRACTICE_SELECT`. The practice game itself is on [[scenes-game-practice]].
