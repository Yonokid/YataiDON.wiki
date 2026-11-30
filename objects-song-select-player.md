`SongSelectPlayer` is the per-seat state of the [[scenes-song-select|song select]] screen: the difficulty wheel, the 3D character, the nameplate and the optional [[objects-song-select-neiro|neiro]], [[objects-song-select-modifier|modifier]] and [[objects-song-select-ura-switch|ura]] panels. It also holds the input state machine for browsing and selecting.

One instance exists per seat (the 2P screen owns two); the screen drives it and reads back a `SongSelectState`.

## Construction

```cpp
SongSelectPlayer(PlayerNum player_num);
```

Loads the saved `PlayerData` for that seat's access code, builds the `Nameplate` and the `Chara3D` (Don colours, face, `DON_SELECT_LOOP`), and caches animations 26/27 (selector moves), 33 (bounce), 34 (fade-in), 35 (highlight fade), 36 (text resize) and 37 (text fade). The wheel starts on `Difficulty::BACK`.

## Members

| Member | Type | Description |
|---|---|---|
| `player_num` | `PlayerNum` | Seat |
| `player_data` | `PlayerData` | The live copy; modifiers and neiro are written here and saved on close |
| `selected_difficulty` | `Difficulty` | Current wheel slot (`EASY`…`URA`, `NEIRO`, `MODIFIER`, `BACK`) |
| `prev_diff` | `Difficulty` | Previous slot, for the slide animation |
| `curr_diffs` | `std::vector<Difficulty>` | Difficulties the open song has |
| `last_moved` | `double` | Last navigation timestamp |
| `hold_start`, `next_repeat`, `hold_dir` | | Kat auto-repeat (350 ms, then every 70 ms) |
| `pending_select_ms` | `double` | A don pressed while the wheel still scrolls, taken once it settles |
| `touch_select` | `bool` | A tap on the open box; browsing treats it as that deferred don |
| `touch_difficulty` | `optional<Difficulty>` | A tapped difficulty slot, handled on the next selecting frame |
| `touch_ura_swipe` | `bool` | A sideways swipe in the difficulty select, handled on the next selecting frame |
| `open_frames` | `int` | Frames the current box has been drawn open |
| `selected_song` / `is_ready` | `bool` | A song is open / the choice is final |
| `is_ura` / `ura_toggle` | `bool` / `int` | Ura mode and the 10-step Oni↔Ura toggle |
| `diff_select_move_right` | `bool` | Direction of the last wheel move |
| `search_string` | `std::string` | Text typed in the search box |
| `search_guard`, `search_guard_until_ms` | | Swallows the drum keystroke that opened the search |
| `neiro_selector`, `modifier_selector`, `ura_switch` | `std::optional<...>` | Open panels |
| `chara`, `nameplate` | | Visuals |
| `solo` | `bool` | Single-player (used for the papamama hint) |
| `shared_start_voice` | `std::string` | Voice name shared by both seats (waiwai) |
| `start_voice` | `std::string` | Replaces this seat's `voice_start_song_<N>p` (battle mode sets `voice_battle_begin` when the skin has it) |
| `oni_open_ms` | `double` | When a hidden Oni slot was opened, `-1` if never |

## Update

```cpp
void update(double current_time);
bool is_voice_playing();
bool difficulty_decided() const;
```

`update()` advances every wheel animation, the nameplate and the character, updates an open neiro/modifier panel and, when one finishes, saves `player_data` and plays `DON_SELECT_PANELDOWN`. It also advances the ura animation and sets `is_ready` once the start voice has finished (or immediately with `fast_transitions`).

`difficulty_decided()` is `selected_difficulty >= EASY` and either the voice played or `is_ready` — the AI screen uses it to know when to offer its level submenu.

## Input

```cpp
SongSelectState handle_input_browsing(double current_ms);
SongSelectState handle_input_selecting();
std::optional<std::pair<int, int>> handle_input_diff_sort(DiffSortSelect* window);
std::optional<std::string> handle_input_search();
```

**Browsing** — kat left/right (or arrow keys, or the mouse wheel) move the wheel; a second kat within 50 ms, or Ctrl, skips ten; holding a kat repeats. Hitting both kats within 30 ms (a big kat) inside a folder closes it (`Navigator::close_folder()`). Space toggles favourite on a song, F5 reloads the directory. Don is deferred until the box under the cursor has been drawn open for two frames (or 500 ms), which avoids opening a box the skin has not drawn yet; then it calls `select_song()`. Confirming the search collection returns `SEARCHING`.

**Selecting** — kat moves between wheel slots (or inside an open panel), don confirms. Confirming `MODIFIER` opens [[objects-song-select-modifier|ModifierSelector]], `NEIRO` opens [[objects-song-select-neiro|NeiroSelector]] unless the neiro row lives in the modifier panel (skin option `option_neiro_row`, or always on the battle select, whose screen takes don on that slot for its [[scenes-enso-battle#skill-picker|skill picker]]), an actual difficulty sets `voice_played`, plays `DON_SELECT1P_OUT`, starts the background banners and plays `voice_start_song_<n>p` (unless a shared waiwai voice is set), and `BACK` sets `is_ready`. While `voice_played` is true the function returns immediately, so the wheel is locked.

**Touch** — `difficulty_at()` maps a canvas point to a slot. A skin whose `SongSelect` defines `difficulty_at(player, x, y)` answers it from Lua; otherwise the course columns are `diff_select/<n>p_outline` shifted by the course pitch per difficulty (the Oni column is Ura while `is_ura`), and the back / option / neiro slots are `<n>p_outline_back` shifted by the option pitch, both from `song_select_diff_pitch` (115 / 70·scale by default). With no panel open, `handle_input_selecting()` walks the cursor to a tapped slot with `walk_difficulty_to()`, which uses the normal left/right moves and stops at the last available course, so the hidden-Oni command is never counted. It then plays `kat` and bounces the new course. A course needs a second tap to start; back, option and neiro act as a don on the first tap. A swipe, when the song has both Oni and Ura, walks to that column and calls `toggle_ura_mode()` straight away instead of the ten right presses the drum needs.

**Diff sort** — forwards kat/don to the [[objects-song-select-diff-sort|sort window]] and returns the chosen `{course, level}`.

**Search** — polls the platform text editor. On a physical keyboard the guard swallows typed characters until every don key is released, so the opening drum keystroke does not land in the query. Enter returns the trimmed string (ideographic space included), Escape returns an empty string.

## Selecting a song

```cpp
SongSelectState select_song();
```

| Current item | Result |
|---|---|
| Directory with genre `DAN` | Stores `selected_dan_folder` / `global_data.dan_folder`, returns `DAN_SELECTED` |
| Directory with genre `TUTORIAL` | Stores the tutorial chart, returns `TUTORIAL_SELECTED` |
| Waiwai collection folders | `NORMAL_MODE_SELECTED`, `WAIWAI_TUTORIAL_SELECTED`, `WAIWAI_MODE_SELECTED` |
| `SongBox` | Fills `curr_diffs`, calls `navigator.enter_diff_select()`, `init_diff_cursor()`, starts the bounce/fade, returns `SONG_SELECTED` |
| Any other directory | `navigator.load_current_directory()`, stays `BROWSING` |

The screen then turns that state into a transition: for a song it calls `SongSelectScreen::select_song()`, which writes `SessionData` and starts the [[objects-game-transition|game transition]].

## Difficulty wheel

```cpp
void navigate_difficulty_left();
void navigate_difficulty_right();
void toggle_ura_mode();
void sync_ura(bool ura);
void init_diff_cursor();
void reset_selection();
```

Left/right walk the wheel cyclically through the song's difficulties plus `NEIRO`/`MODIFIER`/`BACK`, skipping slots the song lacks. A right press on Oni/Ura, when the song has both, increments `ura_toggle`; ten of them swap the two (`toggle_ura_mode()`), which flips `is_ura`, mirrors the difficulty index (`7 - d`), plays `ura_switch`, and starts the Lua animation.

`init_diff_cursor()` hides the Oni slot when the `HIDDEN_ONI` skin option applies (`hide_oni()`), syncs `is_ura` with whether the chart has an Ura chart, and restores `global_data.last_difficulty` clamped to what the song offers. `sync_ura()` is used by 2P to mirror the other seat's mode before the choice is locked.

`open_oni()` records `oni_open_ms` and plays `oni_open`; the slot then appears after `ONI_OPEN_MS` (2 s) or when the other seat opens it, and input is ignored meanwhile.

## Drawing

```cpp
void try_lua_selector(bool is_half, float fade_in, int pass);
void draw_background_diffs(SongSelectState state);
void draw(SongSelectState state, bool is_half, float diff_fade_in);
```

`draw()` asks the skin to paint the wheel (`draw_selector`, `pass = 1`), then draws the nameplate and character — shifted up by `option_panel_offset()` while a panel is open, unless the skin drew the panel itself — then the option panel (`kind` 1 = modifier, 2 = neiro) and finally the ura animation. `draw_background_diffs()` asks the skin for the difficulty banners, which only appear while a song is selected and a real difficulty is highlighted.

`option_panel_by_lua` records whether the skin handled the panel, so the character stops moving for skins that draw their own.
