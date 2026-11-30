`src/libs/file/script.{h,cpp}` owns the Lua runtime. A single global `ScriptManager script_manager` creates the `sol::state`, indexes the skin's `Scripts/` folders, installs the `require` resolver, and registers every C++ binding. `LuaScript` is the base class that drawable objects inherit to get a per-object Lua table.

## ScriptManager

| Member | Type | Meaning |
| --- | --- | --- |
| `lua` | `std::unique_ptr<sol::state>` | The Lua state, created in `init()` and destroyed in `shutdown()` |
| `tex` | `TextureWrapper&` | Alias of the global `::tex`; the same object Lua sees as `tex` |
| `scripts` | `std::map<std::string, std::string>` | Script name to absolute `.lua` path |
| `executed_scripts` | `std::set<std::string>` | Scripts whose file has already been run in this state |
| `current_ms_override` | `std::optional<double>` | Replaces `tex.get_current_ms()` while set (song-select animations) |

```cpp
void init(const fs::path& script_path);
void shutdown();
bool has_lua_script(const std::string& script_name) const;
std::string get_lua_script_path(const std::string& script_name);
void index_scripts(const fs::path& script_path);
void register_lua_bindings();
void refresh_method_cache();
bool script_executed(const std::string& script_name) const;
void mark_script_executed(const std::string& script_name);
```

`init()` opens only `base`, `package`, `string`, `math` and `table` (no `io` or `os`). It then builds `package.path` from the active skin's `Scripts/` followed by each ancestor's, nearest first, and replaces `require` with a wrapper that resolves a module from the caller's own skin level before falling back to Lua's normal search. That is what lets a child skin override a module while its parent's modules still see the parent's siblings. `shutdown()` clears the index and resets the state; it deliberately does not unload textures because `tex` belongs to `load_skin()`.

`init()` is called by `load_skin()` with `Skins/<skin>/Scripts`, and again by `reload_current_screen_scripts()` after a skin switch; every screen and Lua-backed object is recreated because their `sol::table`s belong to the old state.

### Script names

`index_scripts()` turns the folder layout into names:

| File | Name |
| --- | --- |
| `Scripts/timer.lua` | `timer` |
| `Scripts/background/background.lua` | `background` |
| `Scripts/background/bg_objects/donbg.lua` | `donbg` |

Files already indexed keep their entry, so the skin's own script wins over a parent's same-named script; ancestors only fill gaps.

## LuaScript

```cpp
class LuaScript {
protected:
    sol::table lua_object;

    template<typename... Args>
    bool load(const std::string& class_name, const std::string& script_name, Args&&... args);

    template<typename... Args>
    void call(sol::protected_function& fn, std::string_view context, Args&&... args);

    template<typename Ret, typename... Args>
    sol::optional<Ret> call_r(sol::protected_function& fn, std::string_view context, Args&&... args);
};
```

`load()` is lazy and per script file: the first object that asks for `timer` runs `timer.lua` once, later objects reuse the loaded globals. It then requires a global class table named `class_name` with a `new` function and calls `new(args...)`; the returned table becomes `lua_object`. It returns `false` without an error when the skin simply has no script of that name, and logs an error when the file or class is broken. `refresh_method_cache()` runs after the first load of a script file, not on every object created from it; the main loop also refreshes it once a second.

Objects pass the class and script name, for example:

```cpp
if (!load("Timer", "timer", time, current_time_ms, confirm_func, is_frozen)) { ... }
if (!load("Entry", "entry")) { ... }
```

`call()` invokes a Lua method with `lua_object` as the first argument (so `self` is correct), profiles it as `lua`, and logs a `Lua error in <context>` instead of propagating. `call_r<Ret>()` does the same and converts the return value, logging bad return types and yielding `sol::nullopt`. Both silently do nothing if the function is invalid, which is how optional callbacks are written.

`log_lua_site(DrawLogEntry&, lua_State*)` fills the source, line and function of the first non-C Lua frame, used by draw warnings.

## Bindings

`register_lua_bindings()` installs these globals:

| Global | Contents |
| --- | --- |
| `anim` | `fade`, `move`, `texture_change`, `text_stretch`, `texture_resize` constructors |
| `tex` | texture, layout, drawing and runtime queries |
| `text` | `create_text`, `create_raw_text` |
| `audio` | `play_sound`, `stop_sound`, `is_sound_playing`, `play_count`, `has_sound` |
| `camera` | webcam `open`, `close`, `update`, `draw` |

Animation usertypes (`BaseAnimation`, `FadeAnimation`, `MoveAnimation`, `TextureChangeAnimation`, `TextStretchAnimation`, `TextureResizeAnimation`) inherit the base fields `attribute`, `duration`, `is_finished`, `is_started`, and `update(t)`; the base also has `restart`, `start` and `reset`, while each subclass exposes the subset it implements. All are callable, so `box:fade()` and `box.fade` behave alike.

### `tex`

| Function | Result |
| --- | --- |
| `get_texture(path)` | Texture userdata for `"screen/subset/name"`, loading the folder on a miss; language variants are tried first |
| `draw_texture(texture, params?)` | Draws a texture returned by `get_texture` |
| `get_texture_keys(subset)` | Array of texture names under a subset, or `nil` |
| `get_texture_info(subset, name)` | `{name, x, y, x2, y2, width, height, frame_count}` or `nil` |
| `get_animation(id, copy?)` | Animation by id; `true` returns a private copy |
| `load_folder` / `unload_folder` | Load or unload one screen/subset |
| `load_folders` | Load a list of screen/subsets together (decode overlaps the uploads) |
| `get_skin_config(key)` | `{x, y, font_size, width, height, outline}` or `nil` |
| `get_option(name)` | Whether the current screen's option is on |
| `skin_text(key, lang?)` | Localised label from the skin's text config |
| `language()` | Active language code |
| `current_screen()`, `in_transition()` | Current screen id and transition flag |
| `get_screen_width()`, `get_screen_height()`, `get_screen_scale()` | Screen metrics |
| `get_canvas_height()` | Full drawable height; larger than `get_screen_height()` on a portrait skin |
| `push_view(x, y, scale?)`, `pop_view()` | Until `pop_view`, draws (textures, text, 3D characters) are scaled by `scale` and placed at `(x, y)` of the current view, so a child skin can move or resize what an ancestor's script draws. Views nest and are dropped at the end of each frame |
| `song_select_view()` | `x, y, scale` for `push_view` that match how song select draws its difficulty select, for skin parts drawn outside it |
| `get_draw_offset()` | `x, y` draw offset |
| `draw_rect`, `draw_rounded_rect` | Immediate-mode rectangles |
| `begin_scissor` / `end_scissor` | Clip rectangle |
| `begin_recolor` / `end_recolor` | Recolour shader from one colour to another |
| `get_current_ms()` | Game clock, or `current_ms_override` |
| `player_num()`, `guest_credit()`, `skip_enabled()` | Session state |
| `song_title()`, `song_subtitle()`, `genre_frame(i)`, `songs_played()`, `song_limit()` | Song-select state |
| `display_bpm()`, `timing_offset(player)` | Timing display helpers |
| `last_input_ms()` | Time of the last input |
| `log(message)` | Info log with a `[lua]` prefix |

Draw params (`draw_texture`, `OutlinedText:draw`) accept `x`, `y`, `x2`, `y2`, `fade`, `frame`, `scale`, `rotation`, `index`, `center`, `color` (`{r,g,b,a}`), `src` (`{x,y,width,height}`), `origin` (`{x,y}`), `mirror` (`"horizontal"` / `"vertical"`) and `blend = "additive"`.

`text.create_text(skin_config_key, color, outline_color, is_vertical, outline_thickness, spacing, font?)` builds text from a skin-config entry; `text.create_raw_text(content, font_size, color, outline_color, is_vertical, thickness?, spacing?, v_advance?, font?)` builds arbitrary text. `OutlinedText` exposes `width`, `height`, `text` and `draw(params?)`.

Song-select adds its own box bindings through `register_song_select_lua_bindings()`; see [[objects-song-select-script|Song Select Script]].
