The `SongSelectPlayer` manages all per-player UI on the [[song_select]] screen: the difficulty selector, the 3D character, the nameplate, and the optional [[neiro]], [[modifier]], and [[ura_switch]] sub-panels. It also owns all input logic for browsing and selecting songs.

## SongSelectPlayer

```cpp
SongSelectPlayer(PlayerNum player_num);
```
Constructs the player for `P1` or `P2`. Retrieves all named animations from the skin (`diff_selector_move_1/2`, `text_fade_in`, `selected_diff_bounce`, `selected_diff_fadein`, `selected_diff_highlight_fade`, `selected_diff_text_resize`, `selected_diff_text_fadein`), creates the `Chara3D` model, and initialises the `Nameplate`.

### Members

| Member | Type | Description |
|---|---|---|
| `player_num` | `PlayerNum` | Which player this instance belongs to |
| `selected_difficulty` | `Difficulty` | Currently highlighted difficulty |
| `prev_diff` | `Difficulty` | Previous difficulty, used for transition animations |
| `curr_diffs` | `vector<Difficulty>` | Ordered list of difficulties the current song offers |
| `last_moved` | `double` | Timestamp of the last left/right move (used for debouncing) |
| `selected_song` | `bool` | Whether a song box is currently open |
| `is_ready` | `bool` | Whether the player has confirmed a difficulty and the voice has played |
| `is_ura` | `bool` | Whether Ura mode is currently active |
| `ura_toggle` | `int` | Counter tracking ONI/URA double-tap for Ura mode toggle |
| `diff_select_move_right` | `bool` | Direction of the last difficulty navigation move |
| `search_string` | `string` | Accumulated search text while in `SEARCHING` state |
| `neiro_selector` | `optional<NeiroSelector>` | Hit-sound selector panel, created on demand |
| `modifier_selector` | `optional<ModifierSelector>` | Modifier selector panel, created on demand |
| `ura_switch` | `optional<UraSwitchAnimation>` | Animation played when toggling Ura mode |
| `chara` | `unique_ptr<Chara3D>` | The player's 3D character model |
| `nameplate` | `Nameplate` | The player nameplate display |

### Update

```cpp
void update(double current_time);
```
Advances all animations (`diff_selector_move_1/2`, `selected_diff_bounce`, fades, resizes) and updates the `chara`, `nameplate`, and any active `neiro_selector`, `modifier_selector`, or `ura_switch`.

```cpp
bool is_voice_playing();
```
Returns `true` while the difficulty confirmation voice clip is still playing. The [[song_select]] screen uses this to delay the game transition until the voice finishes.

### Input Handling

```cpp
SongSelectState handle_input_browsing(double current_ms);
```
Handles all input while `BROWSING`:

- **L-Kat / mouse-wheel up** — `navigator.move_left()`
- **R-Kat / mouse-wheel down** — `navigator.move_right()`
- **L Ctrl** or **2 consecutive L-Kat** — `navigator.skip_left()` (jump 7)
- **R Ctrl** or **2 consecutive R-Kat**  — `navigator.skip_right()` (jump 7)
- **Space** — `navigator.toggle_favorite()` on the current `SongBox`
- **F5** — `navigator.load_current_directory()` to refresh
- **L-Don / R-Don** — calls `select_song()`, which opens a song or enters a folder and returns the appropriate next `SongSelectState`

Returns the new `SongSelectState` to signal the screen to switch states.

```cpp
SongSelectState handle_input_selecting();
```
Handles all input while `SONG_SELECTED`:

- **L-Kat** — `navigate_difficulty_left()`
- **R-Kat** — `navigate_difficulty_right()`
- **L-Don / R-Don on `NEIRO`** — creates a `NeiroSelector` and updates it until confirmed
- **L-Don / R-Don on `MODIFIER`** — creates a `ModifierSelector` and updates it until confirmed
- **L-Don / R-Don on a playable difficulty** — plays the selection voice and sets `is_ready = true`
- **L-Don / R-Don on `BACK`** — returns `BROWSING`
- **ONI / URA switch** — calls `toggle_ura_mode()`

Returns `BROWSING` when the back option is confirmed, otherwise returns `SONG_SELECTED`.

```cpp
optional<pair<int,int>> handle_input_diff_sort(DiffSortSelect* diff_sort_selector);
```
Forwards input to the `DiffSortSelect` overlay. Returns the selected `{course, level}` pair when the player confirms, or `nullopt` while still navigating.

```cpp
optional<string> handle_input_search();
```
Accumulates keyboard character input into `search_string`. Returns the completed string when Enter is pressed, or `nullopt` while still typing.

### Private helpers

```cpp
void navigate_difficulty_left();
void navigate_difficulty_right();
```
Cycle `selected_difficulty` through `curr_diffs`, skipping entries not available for the current song. Start the appropriate selector move and bounce animations.

```cpp
void toggle_ura_mode();
```
Flips `is_ura`, swaps the URA and ONI difficulty slots in `curr_diffs`, creates a `UraSwitchAnimation`, and plays the ura-switch sound.

```cpp
SongSelectState select_song();
```
Called when a Don input is received in `BROWSING`. If the current item is a `SongBox`, opens it, populates `curr_diffs`, and returns `SONG_SELECTED`. If it is a `FolderBox` or `DanBox`, delegates to `navigator.enter_box()` and returns the appropriate state. If it is the search collection, returns `SEARCHING`.

```cpp
void start_background_diffs();
```
Triggers the background difficulty animations that appear behind the song list when a song is selected.

### Drawing

```cpp
void draw(SongSelectState state, bool is_half, float diff_fade_in);
```
Draws the `chara`, `nameplate`, and (if `selected_song`) the difficulty selector. `is_half` reduces the selector to half-width (used in 2P mode). `diff_fade_in` is the current opacity of the difficulty panel.

```cpp
void draw_selector(bool is_half, float fade_in);
```
Draws the difficulty tile row, the highlighted selection box (with bounce and resize animations), arrow indicators, and any active `neiro_selector` or `modifier_selector` panel.

```cpp
void draw_background_diffs(SongSelectState state);
```
Draws the semi-transparent difficulty name banners behind the song list whenever the state is `SONG_SELECTED` or `DAN_SELECTED`.
