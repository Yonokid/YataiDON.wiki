`ModifierSelector` is the options panel on the [[scenes-song-select|song select]] screen. It opens when the player confirms the Modifier tile and walks through one row per modifier; each row is adjusted with left/right and accepted with Don. The values are written directly into the player's `PlayerData`, so they persist through the normal save path.

The panel is drawn by the skin; this object owns the rows and the state.

## Rows

`BASE_MOD_NAMES` is `{"auto", "speed", "display", "inverse", "random"}`, in that order. Two optional rows are appended:

| Row | Added when | Values |
|---|---|---|
| `skip` | `OPTION_SKIP_ROW` skin option | off / on |
| `neiro` | `OPTION_NEIRO_ROW` skin option | the `read_neiro_names()` sounds plus the silent entry |

| Row | Value |
|---|---|
| `auto` | `PlayerData::modifier_auto` |
| `speed` | `modifier_speed` in tenths: 1…20, then 30, 40, wrapping at both ends (`speed_step()`) |
| `display` | `modifier_display` (normal / hidden) |
| `inverse` | `modifier_inverse` |
| `random` | `modifier_random` 0 off, 1 kimagure, 2 detarame |
| `skip` | `modifier_skip`, greyed out for `PlayerNum::TWO_PLAYER` |

The `neiro` row keeps its own index and loads a preview sound on every step, from the resolved skin chain, playing it as a hit sound.

## Construction

```cpp
ModifierSelector(PlayerNum player_num, PlayerData* player);
```

Builds the row list, reads the language for labels, grabs animations 28/29/30/31/32 (plus the optional 43 close animation), starts the slide-in and plays `voice_options_<n>p`. The destructor unloads the neiro preview.

`song_select/player.cpp` calls `SongSelectPlayer::push_modifiers()` when the panel closes: after `scores_manager.save_player_data()` it sends the six rows and the neiro index to the account's `user_settings` on a worker thread, so the website copy stays current. It is skipped offline and for guest ids.

## Members

| Member | Type | Description |
|---|---|---|
| `is_finished` | `bool` | `is_confirmed` and the close animation done |
| `is_confirmed` | `bool` | Every row has been accepted |
| `move` / `move_out` | `MoveAnimation*` | Slide-in, and slide-out when the skin has one |

## Methods

```cpp
void update(double current_ms);
void left();
void right();
void confirm();
```

`left()` / `right()` ignore input on a confirmed or greyed row, step the current row's value and start the sideways text animation. Booleans simply toggle, so both directions behave the same for them.

`confirm()` advances `current_mod_index`. When it passes the last row the selector is confirmed and the close animation starts (via `move_out` when present, otherwise a restart of `move`).

## Rows for the skin

```cpp
struct ModRow {
    std::string name;    // "auto", "speed", ...
    std::string value;   // formatted value ("1.5", "きまぐれ", ...)
    std::string label;   // font_manager label "modifier_name_<name>"
    int state;           // raw numeric state
    bool changed;        // differs from the default
    bool enabled;        // not confirmed and this row or a later one
    bool greyed;
};
std::vector<ModRow> lua_rows();
```

`row_label()` looks labels up through `font_manager.get_text_label()`, so skins can translate them. `lua_rows()` is exposed to Lua as the `modifier_rows_table()` array, and the animation state (`dir`, `fade`, `active`, `move`, `seq`, `id`, `arrow_fade`, `arrow_move`) through `modifier_change_table()`.
