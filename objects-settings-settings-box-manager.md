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
| `drag` | `optional<Drag>` | The finger gesture in progress: start, last applied scroll y and when it moved, smoothed scroll velocity, value steps applied, whether it began on the category list, whether it passed the tap slop |
| `fling_velocity` | `float` | List momentum after a flick, px per ms; 0 when still |
| `touch_mode` | `bool` | Set by any touch, cleared by `use_keys()` (the screen calls it on drum/key input); hides the browsing highlight while set |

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

## Touch

```cpp
bool touch(Vec2 start, Vec2 pos, bool down);
```

Called once per frame with the finger's world-space start and current position; a new `start` begins a new gesture. Base sizes are on the 1280×720 canvas and scale with `tex.screen_scale`.

| Gesture | Where | Action |
|---|---|---|
| tap (under 20 px of movement, on lift) | a category tile | opens it; another open box is closed first. The `exit` tile returns `true`. Ignored while an option is being edited |
| tap | inside the open box | `SettingsBox::tap()`; an arrow result runs `move_left()` / `move_right()` |
| vertical drag | started on the category list, no option being edited | free scroll: every box moves by the finger's delta with `scroll_by()`. Frames where a box is still sliding are skipped and caught up on the next one. While no box is open, the highlight follows whichever tile is nearest the keyboard slot (`(-50 + 3 * 100) * scale`) |
| vertical drag | outside the list, option with an open dropdown | scrolls the dropdown (`SettingsBox::scroll_option()`) |
| horizontal drag | outside the list, option being edited | one `move_right()` / `move_left()` per 40 px of travel, with `kat` |
| horizontal swipe (over 80 px, more horizontal than vertical, on lift) | outside the list, box open, nothing edited | swipe left steps to the next option, swipe right to the previous one (leaving the box from the first option, as left does) |

Lifting a list drag within 80 ms of its last movement keeps the list scrolling at the finger's speed, decaying to 1/e every 325 ms in `update()` until it drops under 0.02 px/ms (scaled). A new finger, a drum move, an edited option or a box still sliding stops it.

Taps play `don`; swipes and drag steps play `kat`. Taps keep the selection wherever the tapped tile sits, so later drum moves shift the list from there.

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

`update()` passes `selected = (i == selected_box_index && (box_selected || !touch_mode))` to each box: an open box is always highlighted, and while browsing the highlight only shows for drum or key input. `draw()` draws every box in order; each box draws its own options and arrows.

## Related

- [[scenes-settings|Settings screen]] creates the manager, handles exit and skin reload.
- [[objects-settings-settings-box|SettingsBox]] is the per-category tile.
- [[objects-settings-option-box|OptionBox]] is the control inside a box.
