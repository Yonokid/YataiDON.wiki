`NeiroSelector` is the hit-sound picker on the [[scenes-song-select|song select]] screen. It opens when the player confirms the Neiro tile in the difficulty wheel and closes once a sound is chosen; the choice is written straight into the player's `PlayerData`.

The panel itself is drawn by the skin (`draw_option_panel`); this object owns the state and the preview audio.

## Construction

```cpp
NeiroSelector(PlayerNum player_num, PlayerData* player);
```

- reads the names with `read_neiro_names()` (`neiro_list_<language>.txt`, falling back to `ja`, `en`, then `neiro_list.txt`, all through the resolved skin chain) and appends the silent entry labelled with the skin's `modifier_text_muon` text;
- starts from `player->neiro_index` (`-1` means the silent entry) and clamps it into range;
- loads the selected sound and plays `voice_hitsound_select_<n>p`;
- grabs the shared animations: panel slide `28` (and `43` for the slide-out when the skin has it), arrow fade `29`, arrow move `30`, sideways text move `31` and fade `32`.

`PlayerSoundScope` is held for the whole constructor so the preview sound is routed to the right player.

## Members

| Member | Type | Description |
|---|---|---|
| `is_finished` | `bool` | Exit animation done |
| `is_confirmed` | `bool` | A sound was chosen |
| `move` | `MoveAnimation*` | Panel slide; replaced by `move_out` on confirm |
| `move_out` | `MoveAnimation*` | Optional separate close animation |
| `lua_*()` accessors | | State for the skin panel (see below) |

## Methods

```cpp
void update(double current_ms);
void left();
void right();
void confirm();
```

`left()` / `right()` ignore input while the panel is still sliding, step `selected_sound` with wrap-around, unload the old preview, load and play the new one, and restart the sideways text animation. Both directions do the same thing apart from the animation direction flag.

`confirm()` marks the selector confirmed, writes `player->neiro_index` (`-1` for the silent entry) and starts the close animation. `update()` sets `is_finished` once the close animation ends; [[objects-song-select-player|SongSelectPlayer]] keeps forwarding input to the panel until then.

`load_sound()` builds `Sounds/hit_sounds/<index>/don.wav` for index 0 and `don.ogg` for the rest, loading it under the shared name `"hit_sound"`; the silent entry unloads instead.

## Skin state

| Accessor | Meaning |
|---|---|
| `lua_names()` / `lua_index()` | Sound list and current index |
| `lua_change_dir()` / `lua_change_seq()` | Direction and a counter that changes on every step |
| `lua_change_move()` / `lua_change_fade()` / `lua_change_active()` | Sideways text animation |
| `lua_arrow_fade()` / `lua_arrow_move()` | Blue arrow animation |
| `lua_id()` | Instance id, so the skin can tell a reopened panel from the old one |
| `lua_player()` | Seat, for 2P panels |

`box_lua_bindings.cpp` wraps these into the `neiro_change_table()` the option-panel hook receives.
