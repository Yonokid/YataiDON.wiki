The `EntryScript` is the C++ handle for the skin's `entry.lua`. It exposes the entry screen's background, side-select, footer and waiting-room drawing to Lua and forwards a few state changes; it holds no layout of its own.

## Construction

```cpp
EntryScript();
```

Loads the `Entry` class from `entry.lua`. A skin without that script leaves every function invalid: each call is a no-op and each getter returns its fallback. All calls go through `LuaScript::call` / `call_r`, so a Lua error is logged and does not crash the screen.

## Lua methods

| C++ method | Lua function | Arguments | Purpose |
|---|---|---|---|
| `update(current_ms)` | `update` | current time | Advance Lua-side animation state |
| `start_side_select()` | `start_side_select` | — | Start the side-select intro |
| `restart_side_select()` | `restart_side_select` | — | Replay it after a card login |
| `get_side_select_fade()` | `get_side_select_fade` | — | Fade value, `1.0` if Lua cannot answer |
| `draw_background()` | `draw_background` | — | Full-screen background |
| `draw_side_select()` | `draw_side_select` | — | Side-select panel art |
| `draw_side_select_buttons(side)` | `draw_side_select_buttons` | `0` = 1P, `1` = middle/cancel, `2` = 2P | Button highlight state |
| `decide_side_select(side)` | `decide_side_select` | same side codes | Play the chosen-side animation |
| `draw_footer(p1_joined, p2_joined)` | `draw_footer` | two bools | Bottom join prompts |
| `draw_waiting(idle_ms)` | `draw_waiting` | ms since last input | Idle/AFK waiting art |
| `wait_chara_pos(p2)` | `wait_chara_pos` | bool | Character position on the waiting panel |
| `draw_player_entry()` | `draw_player_entry` | — | Player-entry banner (skipped while the name picker is open) |
| `side_at(world)` | `side_at` (optional) | canvas `x`, `y` | Touch: side code of the button there, or `nil`. `has_side_at()` tells whether the skin defines it; without it the screen hit-tests `side_select/1P`, `cancel` and `2P` |

```cpp
std::optional<std::pair<float, float>> wait_chara_pos(bool p2);
```
Returns `{x, y}` from the Lua table, or `nullopt` when the function is missing, returns nothing, or omits either coordinate. The screen then keeps the last preview character and skips drawing it.

## Draw order on the entry screen

The screen calls `draw_background()`, then the mode-specific art, then `draw_footer()`, the per-player nameplates, and finally `draw_player_entry()` — the last one is skipped while the name picker is open, because the picker draws its own title. `draw_waiting()` and `wait_chara_pos()` are used only in `EntryState::WAITING`.

## Notes

- `BoxManager::build_board_list()` sets the Lua global `__hss_entry_reset` before rebuilding, so the skin can reset per-board state.
- `draw_side_select_buttons()` and `decide_side_select()` use the screen's `side` field (`0`, `1`, `2`), not a `PlayerNum`.

## Related

- [[scenes-entry|Entry screen]] owns the script and calls it.
- [[objects-entry-box-manager|BoxManager]] drives the mode carousel drawn on top.
- [[objects-entry-player|EntryPlayer]] has its own separate Lua class.
