The `CostumeMenu` is the per-seat customisation panel opened from the costume tile on the [[scenes-entry|entry screen]]. It has two stages: the item menu (costume, default, head/body, three presets, random) and, for the costume and head/body items, an icon carousel. The panel art is drawn by `costume_menu.lua`; C++ loads the icons, filters them by what the account owns, and reports the pick.

## Stages

```cpp
enum class CostumePickStage {
    NONE,   // whole costume
    HEAD,   // head icons, then body icons
    BODY    // body icons
};
```

## Construction

```cpp
CostumeMenu(PlayerNum player_num, bool collabo_bonus = false);
```

`player_num` doubles as the 2P flag (`is_2p = player_num == PlayerNum::P2`). The constructor reads the `entry_costume_text` label and position, picks `costume_select/item_box_1p` or `item_box_2p`, and loads the `CostumeMenu` class with `(is_2p, text, title_x, title_y, collabo_bonus)`. It binds `update`, `draw_bg`, `draw_fg`, `position` and `is_ready`. The destructor unloads every loaded icon texture.

## Item list

`ITEMS` is a fixed array of seven texture keys, in menu order:

| Index | Key | Behaviour |
|---|---|---|
| 0 | `costume_select/costume` | Opens the whole-costume icon carousel |
| 1 | `costume_select/default` | Preset `default` |
| 2 | `costume_select/head_body` | Opens the head carousel, then the body carousel |
| 3 | `costume_select/preset_1` | Preset `cool` |
| 4 | `costume_select/preset_2` | Preset `cute` |
| 5 | `costume_select/preset_3` | Preset `joke` |
| 6 | `costume_select/random_item` | Random costume, re-rolled on every confirm |

## Public state

| Member | Type | Description |
|---|---|---|
| `player_num` | `PlayerNum` | Owning seat |
| `is_2p` | `bool` | 2P layout |
| `selected_index` | `int` | Highlighted item (0–6) |
| `costume_select_mode` | `bool` | Icon carousel is open |
| `costume_icon_index` | `int` | Centred icon in the carousel |
| `confirmed` | `bool` | The pick is final; the screen saves it |

## Icons

`load_costume_icons(subdir, json_key)` reads PNGs from `Models/<subdir>` (`costume_icon`, `costume_head_icon`, `costume_body_icon`). File stems must be numeric and are sorted; the list is filtered by `network.fetch_owned_cosmetics()` — an account that does not own everything only sees the ids in the matching `head` / `body` / `costume` set. Display names come from `Models/costume_names.json`, keyed the same way. Missing or unreadable files are logged and skipped; an empty list keeps the menu where it is.

## Presets

`Models/costume_presets.json` maps `default`, `cool`, `cute`, `joke` and `random` to id arrays; `Models/costume_icon` supplies the fallback pool. Sets are filtered by owned costumes, and `default` falls back to `{0}`. A preset rolls once per menu and is remembered (`preset_rolled`), so moving back to it shows the same costume; `random_item` re-rolls every time. Each new pick bumps `preset_seq`, which the player uses to refresh its 3D preview through `get_preset_cos_id()` / `get_preset_seq()`.

## Input

```cpp
void handle_input();
```

Ignored until Lua `is_ready()` returns true. In the item menu, left/right cycle `selected_index` and apply a preset when the highlighted item is one; Don opens the costume carousel, opens the head carousel, or confirms a preset (rolling it first if needed). In the icon carousel, left/right cycle icons modulo the list; Don either moves from head to body (reloading icons for the body) or sets `confirmed`. If the body list is empty, confirming the head alone sets `confirmed`. There is no cancel path: the menu closes only through `confirmed`, and the entry screen returns to mode select when no seat has a menu open.

```cpp
std::optional<int> get_index();
std::string get_costume_name() const;
CostumePickStage get_pick_stage() const;
int get_picked_head_id() const;
std::optional<int> get_preset_cos_id() const;
int get_preset_seq() const;
```

`get_index()` returns `nullopt` outside the icon carousel. `get_costume_name()` returns the picked id as a string (the preset id when the carousel is closed, or the picked head when a body list is missing); it can be empty, which the player treats as "nothing to preview".

## Update and draw

```cpp
void update(double current_time_ms);
void draw();
```

`update()` records the opening time and, once the intro voice has finished (after a 6 s delay when `collabo_bonus` is set), plays `select_costume` for the seat. `draw()` calls `draw_bg(x, y, selected_index, costume_select_mode, preset_seq, pick_stage)`, draws up to five 80 px icons with a 67 ms glide when the index changes, then calls `draw_fg(x, y, name_or_nil)`.

## Related

- [[objects-entry-player|EntryPlayer]] owns the menu and applies the preview and the save.
- [[scenes-entry|Entry screen]] enters `SELECT_COSTUME` while a menu is open.
- [[Skinning-Graphics|Skinning graphics]] covers the `Models/` icon layout.
