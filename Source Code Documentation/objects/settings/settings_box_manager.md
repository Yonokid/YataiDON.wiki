The `SettingsBoxManager` owns all [[settings_box|SettingsBox]] instances on the [[settings]] screen. It parses the skin's `settings_template.json` to construct the box list, manages which box and which option within that box is currently selected, and exposes a pending screen-change request for options that need to navigate away (e.g., opening audio calibration).

## SettingsBoxManager

```cpp
SettingsBoxManager(const json& settings_template);
```
Parses the JSON template and creates one `SettingsBox` for each entry. Boxes are stacked vertically, spaced 100 px apart, with an initial Y position of −50 px. The initially selected box is index 3.

### Members

| Member | Type | Description |
|---|---|---|
| `boxes` | `vector<SettingsBox>` | All setting boxes in display order |
| `selected_index` | `int` | Index of the currently highlighted box |
| `box_selected` | `bool` | `false` = navigating between boxes; `true` = editing the active box's option |
| `pending_screen` | `optional<Screens>` | Screen to transition to, set by an option that requires leaving the settings screen |

### Navigation

```cpp
void move_left();
void move_right();
```
When `box_selected` is `false`, shifts the selected box index left or right (wrapping). When `box_selected` is `true`, forwards the input to the active box to change the selected option value.

```cpp
void select();
```
When `box_selected` is `false`, enters the active box and sets `box_selected = true`. When `box_selected` is `true`, confirms the active option. If the active box is the Exit box, sets `pending_screen` to `Screens::ENTRY`.

### Update and Draw

```cpp
void update(double current_time);
```
Advances all box position animations.

```cpp
void draw();
```
Draws all boxes. Each box receives its own selected/highlighted state before drawing.
