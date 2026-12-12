`Navigator` owns the browsable song/folder list on the [[scenes-song-select|song select]] screen: directory traversal, the inline folder expansion, special collections, score refreshing, box positions and the genre background. A single instance is declared as `extern Navigator navigator` and shared by every song-select variant (2P, waiwai, AI, practice).

## File split

Everything lives in `src/objects/song_select/file_navigator/`:

| File | Role |
|---|---|
| `navigator.h` / `.cpp` | The object itself: navigation, positions, inline state, diff sort, favorites/recent, drawing hooks |
| `navigation_load.h` / `.cpp` | Worker-side loading: `LoadRequest` → stream of `PreparedEntry` (songs, folders, back boxes, summaries) |
| `navigation_loader.cpp` | `NavigationLoader`: the background thread, request cancellation and result queue |
| `navigation_scan.h` / `.cpp` | Cheap filesystem predicates (`has_def_file`, `has_child_folders`, gen3/gen4/osu roots) with `FolderScanner` caches |
| `folder_scan.cpp` | `scan_folder()`: song count and best crown per course for one folder |
| `box_*.h` / `.cpp` | The box classes ([[objects-song-select-box-base|BaseBox]], [[objects-song-select-box-song|SongBox]], [[objects-song-select-box-folder|FolderBox]], [[objects-song-select-box-back|BackBox]], [[objects-song-select-box-dan|DanBox]], [[objects-song-select-box-song-osu|SongBoxOsu]]) |
| `genre_bg.h` / `.cpp` | [[objects-song-select-genre-bg|genre background]] |
| `score_history.h` / `.cpp` | [[objects-song-select-score-history|score history]] |
| `color_utils.h` / `.cpp` | `BoxColors`, `resolve_box_colors`, per-genre default colours |
| `text_layout.h` | `word_wrap()` and `language_is_cjk()` (also exposed to Lua) |
| `box_lua_bindings.cpp` | `register_song_select_lua_bindings()`: the usertypes skins script against |

The split is one-way: `Navigator` submits a `LoadRequest` and never touches the filesystem on the draw/update path; the loader thread parses charts, scans folders and emits prepared entries, which `Navigator::apply_entry()` turns into boxes on the main thread in small batches.

## Public members

| Member | Type | Description |
|---|---|---|
| `is_processing` | `std::atomic<bool>` | A load is running or the genre frame's sides are moving; the scene suppresses input |
| `current_path` | `fs::path` | Directory currently listed |
| `start_path` | `fs::path` | Configured `start_path`, resolved inside a song root |
| `current_search` | `std::string` | Active search query for the `SEARCH` collection |
| `hide_dan` | `bool` | No dan folder (screens that replace it) |
| `hide_collections` | `bool` | Guests: no collection folders, favourites or recent |
| `ai_assigned` | `bool` | AI battle rank 10: show the assigned-songs folder |
| `waiwai` / `is_2p` | `bool` | Build the box list for the waiwai / 2P variants |
| `online_shared` | `std::vector<fs::path>` | Online battle host: songs both players own, listed in the Shared Songs folder |
| `remote` | `bool` | Online battle guest: the list holds the host's boxes (`show_remote`); folder summaries are skipped |
| `inline_streaming` | `bool` | An inline folder is opening; input is locked |
| `script` | `SongSelectScript*` | Skin hooks for drawing (see [[objects-song-select-script]]) |
| `wheel_event` / `wheel_event_seq` | `int` | Skin-visible cursor/open/close markers (see below) |

## Initialization

```cpp
void preload(std::vector<fs::path> songs_paths);
void init(std::vector<fs::path> songs_paths);
void reset_for_skin_reload();
void cancel_loading();
```

`preload()` starts the song-library scan and locates the `RECENT` / `FAVORITE` folders from the `box.def` files directly under each root. `init()` sets up the background texture, records the `hide_dan` / `hide_collections` / `waiwai` / `is_2p` / `ai_assigned` flags (rebuilding the list when they changed), resolves `start_path` and opens the start listing. `reset_for_skin_reload()` drops the boxes and the script pointer but keeps the roots.

```cpp
void load_current_directory(fs::path path);
```

Decides what "enter this path" means:

- a root with children, reached while inside an inline list → collapse the inline list and go back to the roots;
- a folder with child folders → `request_directory()` (new listing, back box added);
- a leaf folder → start an inline load (`begin_inline_load()`), or, for a `DIFFICULTY` collection, set `awaiting_diff_sort` and let the scene open [[objects-song-select-diff-sort]];
- while already inline → `exit_inline()`.

## Inline expansion

A leaf folder's songs replace the list in place instead of opening a new directory level.

| Method | Description |
|---|---|
| `begin_inline_load()` | Emits the open wheel event, starts the [[objects-song-select-genre-bg|genre frame]] popping in and submits an `INLINE` request; once the songs are in, the frame's sides open and carry the neighbouring boxes out |
| `exit_inline()` | Fades out the inserted songs and closes the genre frame's sides, which carry the neighbouring boxes back to their closed slots; then the folder returns and the frame pops out. Sets `is_processing` |
| `collapse_inline_now()` | Drops the inline list immediately (used when jumping away) |

`InlineState` records what to restore:

| Field | Description |
|---|---|
| `saved_folder_box` | The folder box that was opened (released from `items` while inline) |
| `folder_index` | Its index in the list |
| `first_song_index` | Index of the first inserted song |
| `songs_count` | Inserted song count (grows as entries stream in) |
| `fading_out` | The inline view is animating out |

The loader repeats a back box every ten songs; `setup_back_box()` gives those boxes the folder's genre and colours.

## Navigation

```cpp
void move_left();
void move_right();
void skip_left();   // -10
void skip_right();  // +10
```

```cpp
void move_by(int delta);                      // navigate(delta, false)
std::optional<int> offset_at(Vec2 world) const;
float box_pitch() const;
bool is_vertical() const;
```

All four moves, and `move_by()`, call `navigate(delta, snap)`, which closes the old box, advances `open_index` with wrap-around, records the new genre for the background cross-fade, calls `set_positions()` and expands the new box.

```cpp
void set_positions(bool init, float duration);
```

Positions every box by its offset from `open_index`, wrapping at half the list length. Two layouts exist:

- **wheel** (default): spacing 100·scale, centre at 594·scale, extra gap on the right; boxes further than a screen width away are snapped instead of animated.
- **vertical gallery** (`vertical_gallery`): a column at 640·scale, pitch from `SONG_SELECT_ROW_PITCH`, horizontal drift from `SONG_SELECT_ROW_CURVE`.

`row_pitch()` reads the gallery's row spacing and open-row gap (120 / 90·scale unless the skin sets them). For touch, `box_pitch()` is the travel per box (100·scale on the wheel, the row spacing in the gallery), and `offset_at()` maps a canvas point to a box offset from the open one. On the wheel it uses the slot layout: the open box spans from `slot_x(-1) + 100·scale` to `slot_x(1)`, closed boxes are 100·scale apart on either side, and only the band of `box/folder_texture_left` counts. In the gallery it measures from the centre row. An offset with no box (a list too short to fill it) returns nothing.

## Difficulty sort

```cpp
bool needs_diff_sort() const;   // also diff_sort_ready()
void apply_diff_sort(int course, int level, int order = 1);
void cancel_diff_sort();
void enter_diff_select();
void exit_diff_select();
float get_diff_fade_in();
const std::optional<std::set<fs::path>>& get_diff_sort_scope() const;
Statistics get_statistics(const std::vector<fs::path>& paths, const std::stop_token& stop,
                          const std::set<fs::path>* scope = nullptr);
```

`Statistics` is `map<course, map<level, CourseStats>>`; `CourseStats` holds `total`, `full_combos`, `clears` and the `_2p` variants. `get_statistics()` counts from the song library's course levels (not by parsing every chart) and honours a stop token. `diff_sort_scope` restricts the sort to the songs around a collection box (`surrounding_songs()`); `nullopt` means the whole library.

## Favourites and recent

```cpp
void toggle_favorite(SongBox* song);
void add_to_recent(const SongBox* song);
```

Both rewrite `song_list.txt` in the `FAVORITE` / `RECENT` folder through `queue_song_list_write()` and invalidate the folder summaries. `toggle_favorite()` needs a chart hash, so it refuses songs whose hash cannot be computed. With an account owning the lists (see [[libs-file-filesystem|libs-file-filesystem]]) the write goes to that account's file and the whole list is also sent to the server on a worker thread. `init()` calls `reload_favorites()` so a list downloaded at login replaces what `preload()` read at startup.

## Jumping

```cpp
bool jump_to_song(const std::string& hash);
bool jump_to_song_path(const fs::path& song_path);
```

Reopen the folder that contains a chart, restore the cursor to its box and inline-expand it. Used by the server `/poll_jump` path in the scene.

## Remote view

```cpp
void show_remote(std::vector<std::unique_ptr<BaseBox>> boxes, int cursor, std::unique_ptr<FolderBox> folder = nullptr,
                 int first = 0, int count = 0);
void end_remote();
const std::vector<std::unique_ptr<BaseBox>>& boxes() const;
int cursor() const;
const InlineState* open_folder() const;
bool folder_closing() const;
```

`show_remote` replaces the list with boxes built elsewhere and puts the cursor on `cursor`, with no loading. With `folder`, boxes `[first, first + count)` are that folder's inline songs, shown inside its genre frame. Without an already open folder the frame pops in and opens its sides as usual, and the folder's songs fade in; a list without `folder` keeps a frame that is popping out. `open_folder` is the inline-open folder, or null, and `folder_closing` is true while it closes. `end_remote` clears them and marks the navigator for a fresh `init`. `boxes` and `cursor` read the current list. The [[scenes-online-battle|online battle]] host reads its list through them, and the guest shows it with `show_remote`.

## Update and draw

```cpp
void update(double current_ms);
```

Updates the genre background and the background scroll/fade, then `flush_pending_boxes()`, which:

1. drains `load_results` (at most 16 entries per frame unless loading synchronously),
2. applies folder summaries and prepared boxes,
3. sorts the non-`preserve_order` items alphabetically (`alpha_less`),
4. restores a pending cursor / reopened song,
5. calls `set_positions(false, 800)`, expands the open box and clears `is_processing`,
6. requests folder summaries for the visible folders.

Boxes only call `load_text()` once they are on screen.

```cpp
void draw_background();       // skin hook, else the scrolling genre background
void draw();                  // genre background + boxes, all through the skin
void draw_diff_select_bg();   // the open box's background behind the sort window
void draw_score_history();    // the open SongBox's history panel
```

The boxes are drawn only through the skin: `draw()` calls `SongSelectScript::draw_box()` / `draw_genre_bg()`, so a skin owns the wheel's visuals (see [[objects-song-select-box-base]] for the exposed box fields). `draw_background()` falls back to the tiled texture when the skin has no hook.

## Wheel events

The skin's folder animation needs to know when the cursor moves or a folder opens/closes, and whether it finished before the engine swaps the list.

| Constant | Meaning |
|---|---|
| `WHEEL_EVENT_SCENE_ENTRY` | The screen just started |
| `WHEEL_EVENT_CURSOR_MOVE` | `navigate()` moved the cursor |
| `WHEEL_EVENT_OPEN_BEGIN` / `OPEN_SWAP` | Inline open started / list swapped |
| `WHEEL_EVENT_CLOSE_BEGIN` / `CLOSE_SWAP` | Inline close started / list restored |
| `WHEEL_EVENT_COURSE_BACK` | Left the course |

`emit_wheel_event()` bumps `wheel_event` / `wheel_event_seq` and also drives the skin's fast-folder-open clock. `swap_is_early(begin_id)` returns true during the arcade leg-timing window (`kSwapDelayMs`) after a begin event — but only for a skin that actually reads `navigator.wheel_event`, so skins without that animation are not made to wait.

## Queries

```cpp
BaseBox* get_current_item();
bool is_directory(BaseBox* item);
bool is_song(BaseBox* item);
```

`is_song()` is a `dynamic_cast<SongBox*>`; `is_directory()` is a `FolderBox` or any non-song box whose path is a directory (this is how dan and tutorial folders are recognised). Selection then flows to `SongSelectScreen::select_song()` — see [[objects-song-select-player]] for the state machine and [[scenes-song-select]] for the screen.

Folders become boxes through `box.def`; see [[Box-Def-Format|box.def format]] for the directives that drive genre, collection and colour handling.
