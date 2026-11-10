`DanNavigator` owns the ribbon of dan courses on the [[scenes-dan-select|dan select]] screen: it finds every course definition, loads them in the background, positions the boxes, and draws the cursor and arrows. Selection is then copied into the session by the screen.

## Course definitions

A course is a JSON object with a `title` (string, or a `{language: text}` map for `.tcm`). `collect_dan_jsons()` walks each dan root recursively and collects `dan.json`, `*.tcm` and `*.optktcm`, skipping gen3/gen4 (Fumen) data roots. The recognised fields are:

| Field | Use |
|---|---|
| `title` | Course name, localised |
| `color` | Box colour / texture frame |
| `rank_art` | `dan_rank`, `-1` when unset |
| `dan_index` | Course number; falls back to the leading number of the folder name, clamped to 0…24 |
| `charts` | Ordered songs (path, difficulty, level, genre, hidden flag) |
| `exams` | Pass conditions |
| `gaiden` | Extra course |
| `gen3` | Force gen3 scoring for this course |

Songs that fail to load are dropped and the per-song exam values are realigned to the ones that survived. `total_notes` comes from parsing every chart's notes.

## Loading

```cpp
void init(const std::vector<fs::path>& song_paths);
void begin_init(const std::vector<fs::path>& song_paths);
bool poll_init();
bool init_running() const;
void abort_init();
int scan_root(const fs::path& root_path);
```

`begin_init()` remembers the current selection, caches the `box/cursor`, `box/arrow_r` and `box/arrow_l` textures, and starts a scan thread. `poll_init()` joins it and publishes the result. `init()` is the blocking form used where the caller does not mind waiting. `abort_init()` stops and joins — it runs in the destructor too.

The scan:

- waits for the song library, then loads every JSON on `hardware_concurrency()/2` threads (minimum 2), sharing parsed metadata and note counts through a `ScanMemo` so a song appearing in many courses is read once;
- caches the result per root set, keyed by the JSON paths and modification times, the library size and the UI language, so re-entering the dojo does not re-read every course;
- falls back to re-scanning the configured song library when the requested dan root yields nothing;
- orders the boxes by parent set folder, then the course folder's leading number, then name — version sets stay in one block instead of interleaving.

`publish()` builds the `DanBox` list and appends a back box (`is_back = true`, title `"back"`) when the skin has `back/folder`; selecting it leaves to song select. It restores `restore_selection_path` and calls `set_positions(true, 0)` plus a 100 ms fade-in.

## Ribbon layout

```cpp
void set_ribbon(float center, float spacing, float side_l, float side_r);
```

The skin's `DanSelect:ribbon()` returns those four numbers (see [[objects-dan-select-scene]]). Until it does, `RibbonLayout::legacy` keeps the built-in values scaled by `tex.screen_scale`: centre 594, spacing 150, left offset 200, right 500. A supplied layout is used unscaled. `set_positions()` wraps offsets around half the box count and snaps boxes more than a screen width away.

## Navigation and selection

```cpp
void move_left();
void move_right();
void skip(int delta);   // ±10
DanBox* get_current();
```

Each move closes the current box, wraps `selected_index`, animates positions over 166 ms and expands the new box; `skip()` snaps instead of animating. `last_moved` is the timestamp the cursor animation and the screen's input debounce use.

`get_current()` is what [[scenes-dan-select]] reads on confirm: it copies `songs`, `exams`, `dan_title`, `dan_color`, `dan_rank`, `dan_index`, `gaiden` and `gen3` into `SessionData` and returns `Screens::GAME_DAN`.

## Drawing

```cpp
void update(double current_ms);
void draw();
```

`update()` loads the skin paint surface once, calls its `update`, and lazily builds text for the first on-screen box only (dan boxes are text-heavy, so one per frame is enough).

`draw()` calls `DanSelect:draw_box(box)` for every visible box, then draws the cursor at the selected box's position. If the skin has `DanSelect:draw_cursor(pos, now, since_move)` it is used; otherwise the engine falls back to `box/cursor` with a 60-frame alpha table (`dan_cursor_alpha`) plus `box/arrow_l` / `box/arrow_r` drifting outward for half a second after a move.
