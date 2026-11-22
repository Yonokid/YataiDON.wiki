A `SettingsBox` is one category tile in the [[objects-settings-settings-box-manager|settings carousel]] — General, Audio, Video and so on. It holds the localised category label, the list of [[objects-settings-option-box|option boxes]] for that category, and the vertical slide that wraps it around the screen.

## Construction

```cpp
SettingsBox(std::string name, const std::string& label_text, const rapidjson::Value& options_json);
```

`name` is the template member name (also the key used to spot the `exit` box). `label_text` is already localised by the manager. Construction:

- Creates an `OutlinedText` label at `35 * tex.screen_scale` with a brown outline.
- Fetches animations 0 (move), 1 (`FadeAnimation`, blue arrow) and 2 (`MoveAnimation`, blue arrow); a wrong type throws.
- Fetches `box/box`, `box/box_highlight` and `background/blue_arrow`.
- Builds one option per member of `options_json`. An option whose `path` is not offered by the platform (`platform_offers_setting`) is skipped, and a malformed one is logged and skipped instead of aborting the screen.

Layout uses the 1280×720 base canvas scaled by `tex.screen_scale`: `x = 10 * scale`, the wrap top is `-50 * scale` and one carousel step is `100 * scale`.

## Members

| Member | Type | Description |
|---|---|---|
| `box_name` | `string` | Template key, e.g. `general` or `exit` |
| `in_box` | `bool` | Player has entered this box and is browsing options |
| `label` | `unique_ptr<OutlinedText>` | Category name |
| `options` | `vector<unique_ptr<BaseOptionBox>>` | Controls in template order |
| `option_index` | `int` | Highlighted control |
| `y` | `float` | Current vertical position |
| `target_position` | `float` | Slide target, `inf` when idle |
| `wrap_bottom` | `float` | Position at which the carousel wraps back to the top |

## Option types

`make_option_box()` maps the JSON `type` string to a concrete control:

| `type` | Class |
|---|---|
| `bool` | `BoolOptionBox` (labels from `values`, default Enabled/Disabled) |
| `int` | `IntOptionBox` |
| `float` | `FloatOptionBox` |
| `string` | `StrOptionBox` |
| `audiooffset` | `AudioOffsetOptionBox` (opens `Screens::INPUT_CALI`) |
| `account` | `AccountOptionBox` |
| `keybind` | `KeybindOptionBox` |
| `keybind_controller` | `KeyBindControllerOptionBox` |
| `skin` | `StrOptionBox` filled from `list_available_skins()` |
| `audiodevice` | `StrOptionBox` filled from `enumerate_audio_devices()` |

An unknown type throws; the constructor catches it and skips that option.

## Positioning

```cpp
void set_y(float new_y);
void set_box_count(int box_count);
bool can_move() const;
```

```cpp
bool contains(Vec2 world) const;   // the tile's rectangle
float right() const;               // right edge of the tile, the list column's edge
float top() const;
void scroll_by(float dy);
```

`scroll_by()` moves the tile and wraps it into `[wrap_top - step, wrap_bottom - step)`, so a tile only jumps once it is fully off screen, and sets the target to the new position so `can_move()` stays true.

`set_y()` sets the position and clears the target. `set_box_count()` sets `wrap_bottom = wrap_top + count * step`, so the carousel loops over exactly the visible categories. `can_move()` is true when idle.

```cpp
bool move_left();
bool move_right();
```
Start the slide one step down or up, wrapping at the bottom or top. They return false while the box is still moving.

## Option navigation

```cpp
bool move_option_left();
void move_option_right();
void select_option();
```

If the highlighted option wants the input (it is `is_highlighted`), left/right are forwarded to it. Otherwise the option index steps; stepping left from the first option clears `in_box` and returns false, which tells the manager to leave the box. The right index is clamped, not wrapped.

`select_option()` toggles `is_highlighted` on the current option, shows or hides the on-screen keyboard when the option needs text input, then calls `confirm()`.

```cpp
BoxTap tap(Vec2 world);   // None, Left, Right
bool scroll_option(float dy);   // forwards a drag to the highlighted option's scroll()
```

Touch inside the open box. The current option's `tap()` goes first: `Select` runs `select_option()`, `Handled` stops. Otherwise, while the option is highlighted, a tap left of `value_center_x()` runs its `move_left()` and a tap right of it `move_right()`. When not highlighted, the blue arrows (grown by 20 px on each side) return `Left` / `Right` for the manager; the right arrow only counts when it is drawn.

```cpp
bool editing_text() const;   // free-form text field is active
bool editing() const;        // any option owns input (text, keybind, value)
void select();               // in_box = true
```

`pending_screen_change()` returns the pending `Screens` from an `AudioOffsetOptionBox` and clears it; it is the only option type that leaves the screen.

## Update and draw

```cpp
void update(double current_time_ms, bool selected);
void draw();
```

`update()` advances the arrow and slide animations, interpolates `y` between `start_position` and `target_position`, and updates every option. `draw()` draws the tile, the highlight when selected, the active option plus the two blue arrows when `in_box` is set, and finally the label centred on the tile — red for an unselected `exit` box.

## Related

- [[objects-settings-settings-box-manager|SettingsBoxManager]] positions and moves the boxes.
- [[objects-settings-option-box|OptionBox]] documents each control type.
- [[scenes-settings|Settings screen]] loads `settings_template.json`.
