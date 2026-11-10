The `SettingsBoxManager` owns the vertical carousel of [[objects-settings-settings-box|SettingsBox]] tiles on the [[scenes-settings|settings screen]]. It is built from the skin's `settings_template.json` (read by the screen), creates one box per category, and routes input either to the carousel or to the option inside the active box.

## Construction

```cpp
explicit SettingsBoxManager(const rapidjson::Document& tmpl);
```

Iterates the template's members in file order. Each member is a category:

- `name` is an object keyed by language; the configured `general.language` is preferred, `en` is the fallback, and a missing name gives an empty label.
- `options` is an object of options, or empty when absent.
- One `SettingsBox(cat_name, label, options)` is created per category.

Layout uses the same 1280×720 base canvas as the boxes: `set_y((-50 + i * 100) * tex.screen_scale)`, and every box is told the total count with `set_box_count()` so its wrap range covers the full carousel. `selected_box_index` starts at `INITIAL_SELECTED` (3) and is clamped to the number of boxes. Zero categories leaves an empty manager.

## Members

| Member | Type | Description |
|---|---|---|
| `boxes` | `vector<unique_ptr<SettingsBox>>` | Categories in template order |
| `selected_box_index` | `int` | Highlighted category |
| `box_selected` | `bool` | `false` = browsing categories, `true` = editing an option |

## Navigation

```cpp
void move_left();
void move_right();
```

With `box_selected` set, the active box handles the move (change a value, step an option, or leave the box). Otherwise the whole carousel shifts one step and the index wraps modulo the box count. The carousel move is all-or-nothing: it only starts when every box reports `can_move()`, so a box still animating cannot leave the index out of sync.

```cpp
bool select_box();
```
Returns `true` when the highlighted box is named `exit` — the settings screen then leaves to entry. Otherwise it either enters the box (`box_selected = true`, `select()`) or confirms the highlighted option (`select_option()`).

```cpp
std::optional<Screens> pending_screen_change();
```
Asks every box whether an option requested a transition and returns the first one. It consumes the request, so it is not a pure query; the screen calls it after `update()` and exits to that screen.

```cpp
bool editing_text() const;
bool editing() const;
```
Both require `box_selected`; `editing_text()` is true only for a free-form text field, `editing()` for any highlighted option (text, keybind, value list). The screen uses them to keep the back key and drum input away from the field.

## Update and draw

```cpp
void update(double current_time_ms);
void draw();
```

`update()` passes `selected = (i == selected_box_index && !box_selected)` to each box, so the highlight disappears while a box is open. `draw()` draws every box in order; each box draws its own options and arrows.

## Related

- [[scenes-settings|Settings screen]] creates the manager, handles exit and skin reload.
- [[objects-settings-settings-box|SettingsBox]] is the per-category tile.
- [[objects-settings-option-box|OptionBox]] is the control inside a box.
