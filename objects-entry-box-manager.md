The `BoxManager` owns the mode carousel on the [[scenes-entry|entry screen]]: it decides which tiles exist for the current session, lays them out horizontally or vertically, moves the selection, and runs the fade-out when a mode is confirmed. Tiles are [[objects-entry-box|Box]] instances; each one carries the `Screens` value it routes to.

## Construction

```cpp
explicit BoxManager(bool two_player = false);
```

Requires `global_data.config` and animation id 9 as a `FadeAnimation` (the selection fade-out); throws if either is missing. It caches the `entry_waiwai` label unless `SCO::DISABLE_WAIWAI` is set, then builds the board.

### Board contents

`build_board_list()` adds tiles in this order. Labels come from the skin's text table through `font_manager.get_text_label()`, except the dan tile, which uses the manager's `dan_text` member:

| Tile | Added when |
|---|---|
| Game (`entry_game`) | Always, unless the Waiwai board replaces it |
| Dan (`entry_dan`) | `dan_available`, 1P only, not a guest board |
| AI battle (`entry_ai_battle`) | The skin has an `ai_support_menu` script |
| Enso battle (`entry_enso_battle`) | The skin has an `enso_battle` script |
| Practice (`entry_practice`) | Label is non-empty |
| Costume (`entry_costume`) | Label is non-empty and `SCO::DISABLE_CHARA_3D` is off |
| Reward shop (`entry_shop`) | Label non-empty, `SCO::DISABLE_REWARD_SHOP` off, skin has a `reward_shop` script |
| Settings (`entry_settings`) | Label is non-empty |

A guest board (`guests_only(is_2p)`) keeps only the game tile and costumes. In 2P, when both seats are guests and the label exists, `waiwai_replaces_game()` swaps the game tile for `entry_waiwai`. In 2P the game tile's location becomes `SONG_SELECT_2P`.

Font size comes from skin config `entry_box_text`; spacing from `entry_box_spacing`. A positive `y` spacing switches to a vertical carousel, otherwise tiles are laid out in a centred horizontal row using each box's width sized for six boxes. A horizontal row shows at most six boards at once; moving the selection past either end scrolls the row so the selected board stays in view, and boards outside the window are not drawn or hit-tested.

## Members

| Member | Type | Description |
|---|---|---|
| `boxes` | `vector<unique_ptr<Box>>` | Tiles in display order |
| `box_locations` | `vector<Screens>` | Destination per tile |
| `selected_box_index` | `int` | Currently highlighted tile |
| `costume_menu_open` | `bool` | Set by `open_costume_menu()`, consumed by the screen |
| `shop_request` | `bool` | Set when the shop tile is confirmed |
| `bncoin_request` | `bool` | Set when the practice tile is confirmed |
| `opening_player` | `PlayerNum` | Seat whose costume menu should open |

## Navigation

```cpp
void move_left();
void move_right();
```
Ignored while the current tile is still sliding. In a horizontal carousel the selection moves by one tile (clamped) and the neighbours slide; in a vertical one the neighbours move up/down. Selecting a tile by moving is purely visual — the tile is highlighted because its index matches.

```cpp
std::optional<int> box_at(Vec2 world) const;
void move_to(int index);
int selected_index() const;
```
`box_at()` returns the tile under a canvas point (`Box::contains()`). `move_to()` sets `target_box_index`; each `update()` then calls `move_left()` / `move_right()` towards it, so a tapped tile is reached one slide at a time with the usual animation. The target clears once reached, when the fade-out starts, or when the board list is rebuilt.

```cpp
void select_box();
```
Practice sets `bncoin_request` (the screen opens the BanaCoin popup) and the reward shop sets `shop_request`. Otherwise an unusable tile (`!selection_allowed()`) just plays `kat`. Game and AI battle play the `mode_game` / `mode_ai` voice, then the fade-out starts.

```cpp
void start_selected();
```
Starts the fade-out without routing, used after the practice help or reward-shop info popups.

```cpp
bool selection_allowed() const;
bool is_disabled(int index) const;
```
Practice, AI battle and enso battle are greyed out in 2P (no 2P mode); `selection_allowed()` also rejects the dan tile in 2P. Disabled tiles are still drawn, just not selectable.

### Queries

| Method | Returns |
|---|---|
| `selected_box()` | `Screens` of the highlighted tile |
| `is_costume_box()` | Whether the highlighted tile is the costume tile |
| `is_box_selected()` | Whether the fade-out has started |
| `is_finished()` | Whether the fade-out has finished |
| `check_board_list_change()` | Whether dan/waiwai/guest state changed since the board was built |

`update()` rebuilds the board when `check_board_list_change()` reports a change (and no fade-out is running), syncs the game tile between `SONG_SELECT` and `SONG_SELECT_2P` with the `two_player` argument, and updates every box. `draw()` forwards the fade attribute, neighbour flags and disabled state to each box.

## Related

- [[scenes-entry|Entry screen]] reacts to `costume_menu_open`, `shop_request`, `bncoin_request` and `is_finished()`.
- [[objects-entry-costume-menu|CostumeMenu]] is opened through `open_costume_menu(player)`.
- [[objects-entry-player|EntryPlayer]] forwards drum input to the manager.
