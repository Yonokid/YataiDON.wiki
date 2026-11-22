A `Box` is one selectable tile in the [[objects-entry-box-manager|mode carousel]] on the [[scenes-entry|entry screen]]. It is given a label and a destination screen, and owns a slide animation for carousel moves plus an "open" animation that widens the highlight while the tile is selected. All drawing is done by the skin's `EntryBox` Lua class.

## Construction

```cpp
Box(const std::string& text_str, int font_size, Screens location);
```

Reads the rest position and width from the `mode_select/box` texture and fetches two animations:

| Animation id | Type | Role |
|---|---|---|
| 10 | `MoveAnimation` | Carousel slide, used by `move_left/right/up/down` |
| 11 | `MoveAnimation` | Highlight open/close while the tile is selected |

Both must exist or the constructor throws. It then loads the `EntryBox` class from `box.lua` with `(text_str, font_size, mode_key)` and binds `draw`. A missing script only logs an error; `draw()` then does nothing.

### Mode keys

The third constructor argument selects the Lua draw mode:

| `Screens` value | Key |
|---|---|
| `SONG_SELECT`, `SONG_SELECT_2P` | `entry_game` |
| `DAN_SELECT` | `entry_dan` |
| `AI_SELECT` | `entry_ai_battle` |
| `BATTLE_SELECT` | `entry_enso_battle` |
| `PRACTICE_SELECT` | `entry_practice` |
| `ENTRY` | `entry_costume` |
| `REWARD_SHOP` | `entry_shop` |
| `WAIWAI_SONG_SELECT` | `entry_waiwai` |
| `SETTINGS` | `entry_settings` |
| anything else | empty string |

## Members

| Member | Type | Description |
|---|---|---|
| `location` | `Screens` | Destination reported by the manager when this box is confirmed |
| `width` | `float` | Tile width, used for carousel spacing |
| `move` | `MoveAnimation*` | Carousel slide animation (id 10) |
| `x`, `y_pos` | `float` | Current position |
| `static_x`, `static_y` | `float` | Rest position the slide eases from |
| `left_x`, `right_x` | `float` | Highlight edge positions passed to Lua |
| `is_selected` | `bool` | Whether this tile currently has the highlight |

## Methods

```cpp
void set_positions(float x, float y = 0);
```
Sets the rest position, recomputes the highlight edges from `mode_select/box` and `mode_select/box_highlight_right`, and resets the slide animation. The manager calls this for every box when it rebuilds the board.

```cpp
void update(double current_ms, bool is_selected);
```
Advances the slide animation and offsets `x`/`y_pos` by its attribute while a direction flag is set. When the slide finishes the current position becomes the new rest position. Selecting the box starts the open animation; while selected, `left_x`/`right_x` are pushed outward by its attribute.

```cpp
void move_left();
void move_right();
void move_up();
void move_down();
```
Start the slide animation with one direction set. Each call clears the other three flags, so the last direction wins.

```cpp
bool contains(Vec2 world, bool vertical) const;
```
Touch hit test. When the skin's `EntryBox` defines `contains(x, y)` (canvas coordinates, returns a bool) that answers it; otherwise it is `mode_select/box`'s row (or `y_pos` in a vertical layout) and height, from `x` to `x + width` when closed, or from `left_x` to the end of `mode_select/box_highlight_right` while selected.

```cpp
void draw(float fade, bool has_prev = false, bool has_next = false, bool disabled = false);
```
Calls `EntryBox:draw` with `(x, left_x, right_x, is_selected, move_finished, open_attribute, fade, y_pos, has_prev, has_next, disabled)`. `fade` comes from the manager's fade-out, `has_prev`/`has_next` tell the skin whether arrows should be drawn, and `disabled` greys out the tile.

## Related

- [[objects-entry-box-manager|BoxManager]] builds, positions and drives the boxes.
- [[scenes-entry|Entry screen]] owns the manager and routes the chosen `Screens` value.
