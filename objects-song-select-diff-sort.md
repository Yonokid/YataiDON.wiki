`DiffSortSelect` is the difficulty-sort window. The [[objects-song-select-navigator|navigator]] raises `awaiting_diff_sort` when the player enters a `DIFFICULTY` collection folder, and [[scenes-song-select]] creates this object with the collected [[objects-song-select-navigator|Statistics]]; confirming it reloads the folder with a course/level filter.

Two modes exist: the classic two-step window (course, then star level) and the skin-driven "one menu" window (`ONE_MENU_SORT` skin option plus a `SongSelect:draw_sort_window` hook), where the skin draws three parameter rows and the engine only tracks their values.

## Construction

```cpp
DiffSortSelect(Statistics statistics, int prev_diff, int prev_level, SongSelectScript* script = nullptr,
               int prev_order = 1, bool two_players = false);
```

- restores the previous choice (`prev_diff`, `prev_level`, `prev_order`);
- `num_boxes = 6` (back, four courses, "previous") and `limits = {5, 7, 8, 10, 10}` — the highest star level offered per course;
- grabs animations 19 (background resize), 20 (fade-in), 21 (box flicker), 22 (confirmation bounce) and 29/30 (arrows); in one-menu mode the skin owns the animation, so they are not started;
- `which_dialog` is set for 2P classic mode, which first asks *which player's* statistics to show;
- plays `voice_diff_sort_which` or `voice_diff_sort_enter`.

## Methods

```cpp
void update(double current_ms);
std::optional<std::pair<int, int>> input_select();
void input_left();
void input_right();
void draw();
std::optional<std::array<int, 3>> take_result();
```

`input_select()` is a small state machine and returns a selection when the player commits:

| State | Result |
|---|---|
| which-dialog, index 1 | `{-1, -1}` — cancel |
| which-dialog, index 0 or 2 | use that seat's statistics (`stats_player = which_index / 2`) |
| confirmation, index 0 | back out of the confirmation |
| confirmation, index 1 | `{selected_box, selected_level}` — apply |
| confirmation, index 2 | cancel the confirmation |
| level select | open the confirmation (refused with a `cancel` sound when the level has no songs) |
| box `-1` | `{-1, -1}` — cancel |
| box `5` | `{prev_diff, prev_level}` — previous filter |
| any course box | enter level select |

`input_left()` / `input_right()` clamp within whichever list is active (which-dialog, confirmation, levels 1…`limits[box]`, or boxes `-1…5`).

`draw()` delegates to `SongSelectScript::draw_sort_window()`, so the skin (or the default `song_select/sort_window` module) paints everything from the exposed state.

## One-menu mode

| Member | Meaning |
|---|---|
| `session` | 0..2 = the row being chosen, 3 = all decided |
| `sort_param[3]` | course 1..5 (5 = Oni/Ura), star 1..10, order 1..4 |
| `song_num` | Songs matching the current course/level |
| `t_open`, `t_end`, `t_out` | Fade-in, end-of-input and fade-out timestamps |
| `one_menu_sort_result` | The final `{course, level, order}` |

`update()` drives the timings: after the last row is decided it waits `SORT_END_WAIT_MS` (2 s), fades out over `SORT_OUT_MS`, then publishes the result. `take_result()` hands it to the scene, which calls `Navigator::apply_diff_sort(course, level, order)`.

## State for the skin

`lua_*()` accessors (bound as the `SortWindow` usertype) expose `session`, `diff`, `star`, `order`, `song_num`, `phase` (0 fading in, 1 open, 2 the 2 s hold, 3 fading out), `alpha`, `arrow_offset(row)`, the classic-window fields (`box`, `level`, `in_level`, `confirmation`, `confirm_index`, `num_boxes`, `prev_diff`, `prev_level`, `limit(box)`, `which`, `which_index`, `stats_player`), `stats(diff, level)` / `sums(diff)` as `{total, clears, full_combos}` and `anim()` as `{bg_resize, fade_in, flicker, bounce, arrow_fade, arrow_move}`.
