The `EntryPlayer` owns everything that belongs to one joined seat on the [[scenes-entry|entry screen]]: the 3D character, the nameplate, the join-state indicator, the drum drawing and the optional [[objects-entry-costume-menu|costume menu]]. It also owns that seat's input while the mode carousel or the costume menu is active.

## Construction

```cpp
EntryPlayer(PlayerNum player_num, int side, BoxManager* box_manager);
```

`side` is the screen side the seat joined on: `0` for P1, `2` for P2 (the screen passes the same value to Lua). Construction:

- Builds an `Indicator` in `SELECT` state and a `Nameplate` from the seat's `PlayerData` (name, title, dan, gold, rainbow, title background).
- Builds the `Chara3D` with `make_chara_from_player_data()`, applies the saved colours and face, then plays `DON_ENTRY_IN`.
- Loads the `EntryPlayer` class from `player.lua` with `side` and binds its functions.
- Reads `nameplate_indicator_pos`, which returns four numbers: nameplate x/y and indicator x/y.

A missing script leaves every call a no-op and the overlay positions at `0`.

## Members

| Member | Type | Description |
|---|---|---|
| `player_num` | `PlayerNum` | Seat this instance belongs to |
| `costume_menu` | `optional<CostumeMenu>` | Open costume menu, if any |
| `nameplate` | `unique_ptr<Nameplate>` | Drawn by `draw_nameplate_and_indicator()` |
| `indicator` | `unique_ptr<Indicator>` | Join indicator next to the nameplate |
| `chara` | `unique_ptr<Chara3D>` | Character, replaced whenever the costume preview changes |
| `chara_index` | `int` | Last costume icon index used for the preview |
| `chara_pick_stage` | `CostumePickStage` | Last pick stage used for the preview |

## Lifecycle

```cpp
void start_animations(bool hold_cloud = false);
void finish_loading();
void refresh_from_player_data();
```

`start_animations()` calls the Lua `start_animations(hold_cloud)`. `hold_cloud` is true while a login is in flight, so the character stays behind the cloud; `finish_loading()` later lets the cloud fade with the Lua `finish_cloud()` function.

`refresh_from_player_data()` rebuilds the nameplate and character from the current `PlayerData`. It is called after a name change or when a login result arrives after the join animation already started.

```cpp
void update(double current_time);
```
Calls Lua `update(current_time)` and updates the nameplate, indicator, character and costume menu.

## Costume menu

```cpp
void open_costume_menu();
```
Creates the menu for this seat. The first time per screen, if the server has the `mario` campaign active, it is opened with the collaboration bonus (a delayed intro voice).

`handle_input()` forwards every press to the costume menu while it is open. As the selection changes it rebuilds `chara` so the drum previews the highlighted costume, head/body or preset. When `confirmed` is set it parses the costume name into `chara_head_index` / `chara_body_index` or `chara_cos_index` (`chara_is_costume` true for whole costumes), saves it with `save_player_costume()` and plays `costume_select_<n>p` plus `DON_ENTRY1P_COSCH_OUT`. Opening the menu plays `DON_ENTRY1P_COSCH_IN`. An unparsable name is logged and the menu closes without saving.

Otherwise `handle_input()` drives the carousel: confirm calls `confirm()`, and left/right call `move_left()` / `move_right()`. `confirm()` plays `don`, then opens the costume menu when the costume tile is highlighted, or calls `BoxManager::select_box()` for every other tile, playing `DON_ENTRY1P_OUT`. The entry screen also calls it for a tap on the highlighted tile.

## Drawing

```cpp
void draw_drum();
void draw_costume_menu();
void draw_nameplate_and_indicator(float fade = 1.0f);
```

`draw_drum()` calls Lua `draw_drum_back`, which returns `x`, `y` and scale for the character, draws `chara`, then calls `draw_drum_front` for whatever sits in front of it. `draw_costume_menu()` draws the open menu. `draw_nameplate_and_indicator()` draws both overlays at the positions read at construction, with the fade returned by `get_nameplate_fadein()`.

```cpp
bool is_cloud_animation_finished();
float get_nameplate_fadein();
```
Both default to `false` / `1.0` when Lua cannot answer. The screen uses the first to decide when mode select is ready and when to play the `select_mode` voice.

## Saving a costume

```cpp
void save_player_costume(const PlayerData& pd);
```
Free function in `player.cpp`: writes the row with `scores_manager.save_player_data()` and, when the player id matches slot 1 or 2 and that slot has an access code, pushes it with `network.update_costume()`.

## Related

- [[scenes-entry|Entry screen]] creates and drives the seats.
- [[objects-entry-costume-menu|CostumeMenu]] is the menu owned by this class.
- [[objects-entry-box-manager|BoxManager]] receives the drum input.
- [[objects-global-nameplate|Nameplate]], [[objects-global-indicator|Indicator]], [[objects-global-chara-3d|Chara3D]].
