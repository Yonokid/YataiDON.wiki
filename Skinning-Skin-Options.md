# Skin Options

Boolean toggles live in `screen.options` in `Graphics/skin_config.json`. Only the child skin's block is read — a parent's options are not inherited. Unknown names and non-boolean values are ignored; every option defaults to `false`.

```json
{
  "screen": {
    "width": 1280,
    "height": 720,
    "options": {
      "crop_result_screenshot": true,
      "option_neiro_row": true
    }
  }
}
```

| Option | Effect when `true` |
|--------|--------------------|
| `horizontal_song_select` | The song list uses the horizontal gallery layout instead of the vertical one |
| `one_menu_sort` | Difficulty sort uses one menu instead of the separate sort window (needs a `song_select` script with `has_sort_window`) |
| `option_skip_row` | Adds a Skip row to the song select modifier list and enables the in-game skip counter |
| `option_neiro_row` | Adds a hit-sound row to the modifier list, read from `neiro_list.txt`; also adds a visual offset row (1 ms steps, -300 to 300, saved to `general/visual_offset`; text key `modifier_name_offset`, icon `mod_offset`) |
| `dan_title_horizontal` | Dan chip title is drawn horizontally instead of vertically |
| `dan_chip_name_black` | Dan chip name is drawn black with no outline |
| `disable_chara_3d` | No 3D characters are drawn (entry and song select fall back to their flat layout) |
| `crop_result_screenshot` | An F12 screenshot on the result screen keeps only the top half of the frame |
| `loading_countdown` | The loading screen requires `Scripts/loading/loading_countdown.lua` and waits for its `seconds` |
| `disable_retry_game` | The result screen never offers Retry |
| `hidden_oni` | Oni and Ura are removed from the difficulty list until the Oni slot is opened (`Scripts/song_select/oni_open.lua`) |
| `disable_campaigns` | No campaign events are offered, even when online |
| `disable_reward_shop` | The reward shop is removed from entry and total result |
| `disable_total_result` | The total result screen is skipped |
| `disable_waiwai` | Waiwai mode is removed from entry and song select |
| `disable_enso_battle` | The Enso Battle board is removed from entry |
| `disable_dan` | Dan courses are removed from song select |
| `ai_no_support_levels` | AI battle plays the chosen chart as-is, with no easier support levels |
| `ai_wait_loading_card` | The AI battle chart waits for the loading card to finish |

`loading_countdown` expects a module like:

```lua
local M = { seconds = 3 }
return M
```
