`DanSelectScene` is the Lua half of the [[scenes-dan-select|dan select]] screen: it draws the parts that are pure skin art (background, title, confirm prompt, ribbon metrics) while the engine owns the course list ([[objects-dan-select-navigator]]) and the dan boxes ([[objects-song-select-box-dan]]).

It is a thin `LuaScript` wrapper: one method per hook, no state of its own.

## Construction

```cpp
DanSelectScene();
```

Loads the `DanSelect` object from `dan_select.lua` and caches `draw_back`, `draw_confirm`, `draw_title` and `ribbon`.

```cpp
bool valid() const;   // the object loaded and has draw_back
```

The screen creates it in `on_screen_start()` and keeps it in `std::optional<DanSelectScene>`; when the script is missing, `valid()` is false and the screen simply skips these draws.

## Methods

```cpp
void draw_back();
void draw_confirm(float fade, int confirm_index);
void draw_title();
std::optional<std::array<float, 4>> ribbon();
```

| Method | Lua hook | Used for |
|---|---|---|
| `draw_back()` | `draw_back` | Background art of the dan dojo |
| `draw_confirm(fade, index)` | `draw_confirm` | The "start this course?" prompt; `fade` is the prompt's current opacity, `index` the highlighted button |
| `draw_title()` | `draw_title` | Screen title |
| `ribbon()` | `ribbon` | `{center, spacing, side_l, side_r}` for the course ribbon |

`ribbon()` returns `nullopt` when the hook is missing or returns nothing; the screen then leaves [[objects-dan-select-navigator|DanNavigator]] on its legacy layout. Otherwise it calls `DanNavigator::set_ribbon()` with the four numbers, which the navigator uses unscaled (skin pixels).

## Relation to the navigator's paint surface

The navigator separately loads `dan_select.lua` and instantiates `DanSelect.new()` for `draw_box` / `draw_cursor` / `update`. Both objects come from the same file, so the ribbon geometry, the box art and the background line up by construction. See [[scenes-dan-select]] for the input states and the confirm timer.
