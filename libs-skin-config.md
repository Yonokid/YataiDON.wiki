`libs/skin_config.h` is the bridge between `Graphics/skin_config.json` and C++. It defines two enums of typed keys and the string-to-key maps, so code reads a value by name (`SC::GAME_NOTES`) instead of by string, and a skin cannot silently typo a key that code depends on.

The JSON side of the file is documented on [[Skinning-Skin-Config|Skinning-Skin-Config]]; this page is about the C++ side.

## `SC` — positioned values

```cpp
enum class SC : unsigned int {
    DAN_SELECT_EXAM_INFO, ... TRANSITION_TITLE,
    // keys below are optional: absent from tex.get_skin_config() unless the skin defines them
    OPTIONAL_KEYS,
    SCREEN_FADE_MS, ... AI_GAME_SONG_INFO,
};
```

Everything before `OPTIONAL_KEYS` is **required**: after loading, `FontManager` fills a zeroed `SkinInfo` for each of them, so `tex.get_skin_config(SC::GAME_NOTES)` always returns a pointer — a skin that omits the key reads as `x = y = width = height = 0`. Everything after `OPTIONAL_KEYS` is only inserted when the skin (or an ancestor) defines it, so the pointer is null otherwise. `SCREEN_FADE_MS`, `LOADING_FADE_MS` and the other optional keys are read exactly this way; code checks the pointer before using the value.

`skin_config_map` maps the JSON name to the enum:

| JSON key | Enum |
|----------|------|
| `game_notes` | `SC::GAME_NOTES` |
| `game_judge_pos` | `SC::GAME_JUDGE_POS` |
| `game_p1_y` | `SC::GAME_P1_Y` (optional) |
| `game_lane_panel_offset` | `SC::GAME_LANE_PANEL_OFFSET` |
| `game_moji`, `game_moji_drumroll` | `SC::GAME_MOJI`, `SC::GAME_MOJI_DRUMROLL` |
| `song_select_box_name`, `song_select_box_subtitle`, `song_select_box_bg`, `song_select_box_bpm` | `SC::SONG_SELECT_BOX_*` |
| `transition_title`, `transition_subtitle`, `transition_offset` | `SC::TRANSITION_*` |
| `screen_fade_ms` | `SC::SCREEN_FADE_MS` |
| `lyric`, `mod_badge_grid`, `song_select_row_pitch`, `song_select_row_curve`, `song_select_diff_pitch`, `ai_game_song_info`, `game_p1_y`, `song_select_row_center`, `song_select_diff_offset` | the matching optional `SC` |
| ... | one entry per `SC`, see the header |

`std::hash<SC>` is specialised, so `SC` works as an `unordered_map` key.

## `SCO` — boolean screen options

```cpp
enum class SCO : unsigned int {
    HORIZONTAL_SONG_SELECT, ONE_MENU_SORT, OPTION_SKIP_ROW, OPTION_NEIRO_ROW,
    DAN_TITLE_HORIZONTAL, DAN_CHIP_NAME_BLACK, DISABLE_CHARA_3D, CROP_RESULT_SCREENSHOT,
    LOADING_COUNTDOWN, DISABLE_RETRY_GAME, HIDDEN_ONI, DISABLE_CAMPAIGNS,
    DISABLE_REWARD_SHOP, AI_WAIT_LOADING_CARD, AI_NO_SUPPORT_LEVELS,
    DISABLE_TOTAL_RESULT, DISABLE_WAIWAI, DISABLE_ENSO_BATTLE, DISABLE_DAN,
};
```

`screen_options_map` maps the names in `screen.options` to the enum:

| JSON option | Effect |
|-------------|--------|
| `horizontal_song_select` | Song select uses the horizontal layout |
| `one_menu_sort` | One menu-sort mode |
| `option_skip_row`, `option_neiro_row` | Show the skip / neiro option rows |
| `dan_title_horizontal` | Dan title is laid out horizontally |
| `dan_chip_name_black` | Dan chip name in black |
| `disable_chara_3d` | No 3D characters |
| `crop_result_screenshot` | F12 on the result screen saves only the top half |
| `loading_countdown` | Loading screen plays the countdown module |
| `disable_retry_game`, `disable_campaigns`, `disable_reward_shop`, `disable_total_result`, `disable_waiwai`, `disable_enso_battle`, `disable_dan` | Hide those flows |
| `hidden_oni` | Oni and Ura are hidden behind a locked slot that opens with the Oni command |
| `ai_wait_loading_card` | The AI battle chart waits for the loading card |
| `ai_no_support_levels` | AI select plays the chart as it is |

Only values that are JSON booleans and whose names are in the map are stored. Reading is `tex.options[SCO::X]`; a missing option reads `false` (the map default-inserts), so every option is opt-in. `std::hash<SCO>` is specialised too.

## How values are read

`TextureWrapper::init()` (`libs/gfx/texture.cpp`) parses the file:

- `screen.width` and `screen.height` set `tex.screen_width`, `screen_height` and `screen_scale = width / 1280`. Defaults are 1280 × 720.
- `screen.options` is read into `options[SCO]` as above.

Two objects are not `SkinInfo`s:

- `nameplate`: `{ "place": [x, y], ... }` → `nameplate_positions`, scaled like the other values.
- `chara_3d`: numbers `scale`, `rot_x`, `rot_y`, `rot_z` → `chara_3d_config`; `[x, y]` arrays per place (`"entry"`, `"song_select_1p"`, ...) → `chara_positions`.

`FontManager::load_text_config()` (`libs/gfx/text.cpp`) reads every other object entry, from `skin_config.json` and `text_config.json`, into a `SkinInfo` with `x`, `y`, `font_size`, `width`, `height`, `text` (a `language → string` map) and `outline` (default `-1`, meaning "not set"). Numbers are optional and default to 0. Entries are scaled: the skin itself by 1, each ancestor by `screen_width / ancestor_width`. Ancestors load farthest-first, so the nearest definition wins and the skin overrides them all. The result is indexed by JSON name (`get_text_info`, used by Lua and text rendering) and by `SC` (`skin_config[SC]`, the ones in `skin_config_map`); see [[libs-gfx-text|libs-gfx-text]].

## Reading from code

```cpp
const SkinInfo* info = tex.get_skin_config(SC::GAME_JUDGE_POS);
if (info) { use(info->x, info->y); }

if (tex.options[SCO::HORIZONTAL_SONG_SELECT]) { ... }
```

`SkinInfo` carries `x`, `y`, `font_size`, `width`, `height`, `text`, `outline`, plus `json_path` and `json_scale` so the debug menu can write an edited position back to the file it came from (`save_text_position()` for text entries, `save_texture_position()` for texture objects). The same `SkinInfo` type holds texture positions, text entries and skin config values.
