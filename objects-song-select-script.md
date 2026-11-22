`SongSelectScript` is the engine's handle on the skin's `Scripts/song_select.lua` object. Almost every visual on the [[scenes-song-select|song select]] screen is painted from here, so it is also the contract between the scene and the skin.

## Loading

```cpp
SongSelectScript();
```

Loads the `SongSelect` object from the `song_select` script and caches these hooks:

| Hook | Called from |
|---|---|
| `update` | `SongSelectScript::update` |
| `restart_text_fade` | after a selection change |
| `draw_footer` | bottom strip |
| `draw_overlays(state)` | scene overlays |
| `draw_top(dan_progress)` | above everything, with `-1` normally and the [[objects-song-select-dan-transition|dan transition]] progress while it runs |
| `draw_box(box)` | the wheel, once per visible box |
| `draw_box_bg(box)` | the open box's background behind the sort window |
| `draw_background(navigator)` | the scrolling genre background |
| `draw_genre_bg(genre_bg)` | the [[objects-song-select-genre-bg|genre frame]] |
| `draw_selector(player, is_half, fade_in, pass)` | the difficulty wheel |
| `difficulty_at(player, x, y)` | optional; touch: the `Difficulty` value of the slot at a canvas point, or `nil`. Without it [[objects-song-select-player|SongSelectPlayer]] uses the outline textures and `song_select_diff_pitch` |
| `draw_option_panel(player, kind)` | neiro / modifier panel |
| `draw_sort_window(window)` | [[objects-song-select-diff-sort]] |
| `draw_background_diffs(player)` | difficulty banners behind the wheel |
| `draw_search_box(box)` | [[objects-song-select-search-box]] |
| `draw_song_num()` | the song counter |

Missing hooks are filled from the skin's own modules, resolved through the inheritance chain:

```cpp
sol::protected_function load_skin_module_fn(const char* module, const char* fn_name);
sol::protected_function cached_skin_module_fn(const char* module, const char* fn_name, const char* global_name);
```

| Module | Provides |
|---|---|
| `song_select/player_ui` | `draw_selector`, `draw_background_diffs`, `draw_search_box` |
| `song_select/option_panel` | `draw_option_panel`, `slide_out` |
| `song_select/sort_window` | `draw_sort_window` |

## Methods

```cpp
void update(double current_ms);
void restart_text_fade();
void draw_footer();
void draw_overlays(int state);
void draw_top(float dan_progress);
bool draw_box(BaseBox* box);
bool draw_box_bg(BaseBox* box);
bool draw_background(Navigator* nav);
bool draw_genre_bg(GenreBG* genre_bg);
bool draw_selector(SongSelectPlayer* player, bool is_half, float fade_in, int pass);
bool draw_background_diffs(SongSelectPlayer* player);
bool draw_search_box(const std::string& search, double bg_resize, double fade_in);
bool draw_option_panel(SongSelectPlayer* player, int kind);
bool draw_sort_window(DiffSortSelect* window);
bool draw_song_num();
```

The `draw_*` methods return `true` when the skin drew the thing. `call_handled()` treats only an explicit `false` return (or a Lua error) as "declined", so a hook that returns nothing counts as handled; when it declines, the default module is called instead.

`box_to_lua()` casts each box to its concrete usertype (`SongBox`, `FolderBox`, `BackBox`) before the call, so `lua_kind`-specific fields are available. `has_draw_box()` / `has_box_bg()` / `has_sort_window()` let the caller skip work when the skin has no hook at all.

## Animation clock

```cpp
void start_folder_open();
void finish_folder_open();
```

With `general.fast_transitions` enabled, opening a folder runs the skin's animation at 4× for up to 500 ms. Every hook call goes through `call()` / `call_handled()`, which set `script_manager.current_ms_override` to `animation_ms()` — the real time plus a retained offset — so skin timers never jump backwards when the acceleration ends.

## Bindings

`register_song_select_lua_bindings()` (`box_lua_bindings.cpp`) installs the usertypes the script uses: `BaseBox`, `SongBox`, `FolderBox`, `BackBox`, `DanBox`, `GenreBG`, `Navigator`, `SortWindow`, `SongSelectPlayer`, plus `text.word_wrap` and `text.language_is_cjk`. The `SongSelectPlayer` usertype exposes `selected_difficulty`, `player_num`, `difficulty_decided()`, `selector_state` and `bg_diff_state`, which is how the skin draws the wheel and its banners.
