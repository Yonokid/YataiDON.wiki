The loading screen is the first screen of a normal boot. It walks the configured song folders on a background thread, hashes each difficulty, fills the score cache and the song library, preloads the [[objects-song-select-navigator|navigator]], then fades to the [[scenes-onboarding|onboarding]] screen (first run), the [[scenes-entry|entry]] screen (web build) or the [[scenes-title|title]] screen.

## LoadingScreen

Inherits from `Screen`. Constructed with the screen name `"loading"`, which the base class uses to load the skin's textures and sounds.

### Members

| Member | Type | Description |
|---|---|---|
| `loading_complete` | `atomic<bool>` | Set by the worker when the scan and the navigator preload are done |
| `progress` | `atomic<float>` | Fraction of files recorded (0.0–1.0), written by the workers |
| `songs` | `vector<fs::path>` | Every song file found in `tja_path`; filled on the worker thread, not at start |
| `progress_bar` | `Rect` | Bar geometry from the skin, or 43% width at 85% height |
| `t_warning` | `TextureObject*` | The skin's `kidou/warning` art |
| `has_countdown` / `countdown_ms` | `bool` / `double` | Minimum time the screen stays, from the skin's countdown module |
| `start_ms` | `double` | When the screen started, for the countdown |
| `skip_requested` | `bool` | A don was hit; skips the rest of the countdown once the scan is done |
| `loading_thread` | `thread` | Runs `load_song_hashes()`; joined in the destructor and in `on_screen_end` |
| `fade_in` | `unique_ptr<FadeAnimation>` | White overlay whose alpha fades 0 → 1 (the screen fades to white) before leaving |
| `allnet_indicator` | `optional<AllNetIcon>` | Online status icon, created with the visuals |
| `skin_reloaded` | `bool` | Guards the one-time reload after a skin update |

### Lifecycle

```cpp
LoadingScreen();
~LoadingScreen() override;
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls `init_visuals()`, records `start_ms`, starts the song library load with `get_song_library().begin_loading()` and launches `loading_thread`. If the thread cannot start, the library load is failed and the exception is rethrown (the base class then falls back to `Screens::SONG_SELECT`).

`init_visuals()` loads the `"loading"` textures and sounds itself instead of going through `Screen::on_screen_start()`, so it can run again after a skin update. It resolves the progress bar from `SC::LOADING_PROGRESS_BAR` (falling back to 43% width, 50 × `screen_scale` height, centred, at 85% height), builds `fade_in` from `SC::LOADING_FADE_MS` (default 1000 ms), creates the all-net icon, grabs `kidou/warning`, and asks the skin's `loading/loading_countdown` module for its `seconds` when the `loading_countdown` skin option is on.

`on_screen_end()` joins `loading_thread` before delegating to `Screen::on_screen_end()`.

### Song scan

```cpp
void load_song_hashes(bool populate_library); // worker thread
void load_navigator();
```

`load_song_hashes()` lists the song files, then runs 2–8 worker threads over them. Each file's modification time and size are compared against `scores_manager.load_song_cache()`; unchanged files reuse their cached hashes and metadata, changed or new files are parsed with `SongParser` and their per-course hashes, titles and levels stored afterwards. All database writes happen in one transaction (`begin_transaction()` / `commit()`), stale cache rows for deleted files are removed, and `scores_pytaiko.db` is imported and deleted when present. Songs that belong in the library are added with `get_song_library().add()`. Finally `load_navigator()` calls `navigator.preload(tja_path)` and the scan sets `loading_complete`.

### Update

```cpp
std::optional<Screens> update() override;
```

Each frame it updates the all-net icon, records a don press as `skip_requested`, and — once the scan is done, the skin updater is not applying updates, and either the countdown elapsed or a don was hit — starts `fade_in`. When the fade finishes the screen returns `Screens::ONBOARDING` if `global_data.needs_onboarding` is set, `Screens::ENTRY` on Emscripten, otherwise `Screens::TITLE`.

If a skin update was downloaded during this pass, the screen drops the other screens, resets the navigator, unloads and reloads the skin, rebuilds every screen and reruns `init_visuals()` once before leaving.

### Draw

```cpp
void draw() override;
```

Draws a black background, the dark-red bar track, the red fill scaled by `progress`, the warning texture, the skin's Lua countdown (`loading/loading_countdown`, `draw(left_ms)`) when it has one, a white rectangle at `fade_in` alpha, and the all-net icon.
