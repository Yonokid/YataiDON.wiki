`libs/song_library.h` / `song_library.cpp` (plus `song_library_loader.*`) hold an in-memory index of every chart on disk. Song select, dan select and the AI battle query it instead of walking the filesystem on every key press.

## Data

```cpp
struct SongMetadata {
    std::string title;                                    // audio-tagged title, else the "en" title
    std::string subtitle;                                 // the "en" subtitle
    std::vector<std::pair<std::string, std::string>> titles;     // (language, title)
    std::vector<std::pair<std::string, std::string>> subtitles;
    std::array<int, 5> levels = {-1, -1, -1, -1, -1};    // Easy..Ura; -1 = course absent
};
```

`SongIndex` is the immutable snapshot: a map of `(title, subtitle) → path`, a folded search text per path, the course levels per path, and three lookup tables built once (`title_subtitle_index`, `title_only_index`, `normalized_titles`). A `SongLibrary` owns one published `shared_ptr<const SongIndex>` and builds the next one in `building`.

## Lifecycle

```cpp
SongLibrary& get_song_library();

bool begin_loading();                 // IDLE/FAILED -> LOADING, creates the building index
void add(const path&, const SongMetadata&);   // ignored unless LOADING
void finish_loading();                // LOADING -> FINALIZING -> READY (builds the title index)
void fail_loading();                  // LOADING -> FAILED, drops the building index
bool wait(const std::atomic<bool>& cancel) const;   // polls every 4 ms until not loading
std::shared_ptr<const SongIndex> snapshot() const;
bool is_loaded() const;   bool is_loading() const;
```

`add()` skips a song with no course level at all (all five `-1`). Every public query (`search`, `filter_difficulty`, `songs_by_title`, `song_paths_under`, `course_levels_in_subfolders`, `find_*_title`, `course_levels`, `song_file_count`) takes a snapshot and forwards to it, returning empty results when nothing is published yet. Snapshots are cheap: a scene can hold one for a whole frame without locking.

## Scanning

Two paths fill the library, and they share `SongMetadata`:

**`LoadingScreen`** (the normal path, `scenes/loading.cpp`) walks `config.paths.tja_path` with `get_song_files()`, parses each chart on 2–8 `std::jthread`s and calls `get_song_library().add()` for every `.tja`/`.osu` while `begin_loading()` is active. It also fills `scores.db`:

- `scores_manager.load_song_cache()` supplies entries keyed by path with `mtime` and `size`.
- A file whose stamp matches is not parsed again; only new or changed files are parsed, and only those are written back (`store_song_cache`).
- Entries for files that no longer exist are removed.
- Per course it stores `get_diff_hash(course)`, plus title, subtitle, all localised titles and the five levels.

**`SongLibraryLoader`** is the background variant, started by `Navigator::preload()` with the configured song roots:

```cpp
SongLibraryLoader& get_song_library_loader();
void start(const std::vector<fs::path>& roots);   // no-op if loaded/loading
void stop();
```

It runs one worker thread, walks `get_song_files(roots)`, parses with `SongParser`, and feeds `add()` from `std::thread::hardware_concurrency()` worker threads sharing an atomic cursor. A parse failure logs a warning and skips that file; `stop()` sets the flag and joins. `is_library_song_file(path)` is the filter: regular file, extension `.tja` or `.osu`. `song_metadata_from(TJAMetadata)` builds the `SongMetadata` described above.

Both are safe to start: `begin_loading()` refuses when the library is already loading or loaded, so the loading screen and the navigator cannot race.

## Searching

`search(query)` folds both the query and the indexed text:

- ASCII is lower-cased.
- Full-width ASCII (U+FF01–FF5E) becomes half-width and U+3000 becomes a space.
- Simplified and traditional Han characters are folded to their Japanese shinjitai form using the sorted `gfx/han_fold_table.h`, so a Chinese query matches a Japanese title.
- Invalid UTF-8 bytes pass through unchanged.

Every title and subtitle in every language is concatenated per song, so a query matches a title in any of them. An empty query returns nothing.

`find_song_by_title(title, subtitle)` normalises both sides (ASCII punctuation and spaces dropped, ASCII lower-cased, non-ASCII kept), tries the exact title+subtitle pair, then title-only, then a substring match in either direction — refusing fragments shorter than 3 characters so `"a"` or `"the"` does not match everything. `find_exact_title()` is the strict map lookup with no normalisation.

All the loops take an optional `std::atomic<bool>* cancel` and stop early when it is set, which is how song select abandons a scan when the player scrolls away.

## How song select uses it

`Navigator` (`objects/song_select/file_navigator/`) keeps a `SongLibrary&` and calls `snapshot()` when it needs the index; the loading work runs in `NavigationLoad` with a `std::stop_token`, and `resolve_song_entry(index, entry)` turns a box's `(title, subtitle)` into a path. The queries map to UI actions:

| Query | Used for |
|-------|----------|
| `search()` | The search box |
| `filter_difficulty(course, level)` | The `DIFFICULTY` box (songs with that star level) |
| `songs_by_title()` | A stable "all songs" order |
| `song_paths_under(root)` | Songs inside one folder |
| `course_levels_in_subfolders(root)` | Folder summaries and dan song lists (needs at least two path components below the root) |
| `course_levels(path)` | Star levels for the difficulty display |
| `find_song_by_title()` | Dan definitions and tutorial charts that name a song instead of a path |

The dan navigator (`objects/dan_select/dan_navigator.cpp`) and the AI battle select use the same snapshot, so they do not rescan either.
