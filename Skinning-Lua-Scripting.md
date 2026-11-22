# Lua Scripting

Lua lives in `Scripts/`. Each script is a folder named after the script, holding `<name>.lua`:

```
Scripts/
└── background/
    ├── background.lua
    ├── bg_objects/
    │   ├── donbg.lua
    │   └── bg_normal.lua
    └── bg_collabs/
        └── a3.lua
```

A `.lua` file directly under `Scripts/`, or directly inside a script folder, is also indexed under its file stem. Scripts are indexed from the child skin first; a parent skin only fills names the child lacks.

## Entry Point

A script file defines a global table named after its class. The engine runs the file once, calls `Class.new(...)` once per object, and stores the returned table. A missing class or `new` is logged as an error and the object is skipped.

```lua
Background = {}
Background.__index = Background

function Background.new(player_num, bpm, scene_preset)
    local self = setmetatable({}, Background)
    self.scene_preset = scene_preset
    return self
end

function Background:update(current_ms, bpm) end
function Background:draw_back() end
function Background:draw_fore() end
```

Every callback is optional: one that is not defined is simply not called. The Lua tab of the [[objects-global-debug-menu|Debug Menu]] shows which line drew a selected texture and can reload the scripts.

## Scripts and Callbacks

| Script | Class | Constructor | Callbacks |
|--------|-------|-------------|-----------|
| `background` | `Background` | `new(player_num, bpm, scene_preset)` | `update(ms, bpm)`, `handle_good/ok/bad(p)`, `handle_drumroll(p)`, `handle_balloon(p, remaining)`, `handle_kusudama(p)` (falls back to `handle_balloon`), `handle_balloon_end(p)`, `handle_gauge(p, progress, is_clear, is_rainbow, clear_progress, flash)`, `handle_song_end(p, good, ok, bad, total)`, `handle_dan(p, state)`, `handle_skip(p, state)`, `handle_score(p, score)`, `handle_ending(p, kind)`, `handle_gogo(p, on)`, `handle_miss_streak(p, on)`, `draw_back`, `draw_fore`, `draw_gauge(p)`, `draw_ending(p)`, `destroy` |
| `song_select` | `SongSelect` | `new()` | `update`, `restart_text_fade`, `draw_background`, `draw_genre_bg`, `draw_box_bg`, `draw_box`, `draw_selector`, `difficulty_at`, `draw_top`, `draw_footer`, `draw_overlays`, `draw_option_panel`, `draw_sort_window`, `draw_background_diffs`, `draw_song_num`, `draw_search_box` |
| `entry` | `Entry` | `new()` | `update`, `start_side_select`, `restart_side_select`, `get_side_select_fade`, `draw_background`, `draw_side_select`, `draw_side_select_buttons`, `decide_side_select`, `draw_footer`, `draw_waiting`, `wait_chara_pos`, `draw_player_entry`, `side_at` |
| `dan_select` | `DanSelect` | `new()` | `draw_back`, `draw_confirm`, `draw_title`, `ribbon` |
| `gauge` | `Gauge` | `new(total_notes, difficulty, level, player_num)` | `draw` |
| `score_counter` | `ScoreCounter` | `new(is_2p, player_num)` | `update`, `add_popup`, `draw` |
| `combo` | `Combo` | `new(combo, current_ms)` | `update`, `draw` |
| `judge_counter` | `JudgeCounter` | `new()` | `draw` |
| `drumroll_counter` | `DrumrollCounter` | `new(player_num)` | `draw` |
| `kusudama_counter` | `KusudamaCounter` | `new(total)` | `update`, `miss`, `draw`, `has_popped`, `has_missed`, `is_finished`, `fx` |
| `song_info` | `SongInfo` | `new(name, subtitle, num, genre_label, color, genre_index)` | `update`, `draw` |
| `note_arc` | `NoteArc` | `new(note_type, big, balloon, player_num, x, y, rainbow, synchro)` | `draw`, `firework_frames` |
| `clear_animation`, `fail_animation` | `ClearAnimation`, `FailAnimation` | `new(is_2p)` | `update`, `draw` |
| `fc_animation` | `FCAnimation` | `new(is_2p, donderful)` | `update`, `draw` |
| `combo_announce` | `ComboAnnounce` | `new(combo, player_num)` | `draw` |
| `dan_game_draw` | `DanGameDraw` | `new(title)` | `draw` |
| `dan_between` | `DanBetween` | `new()` | `start`, `draw` |
| `transition` | `SongTransition` | `new(title, subtitle, is_second)` | `start`, `update`, `state`, `draw_bg`, `draw_info` |
| `result_transition` | `ResultTransition` | `new(player_num)` | `start`, `update`, `draw`, `is_finished` |
| `practice_menu` | `PracticeMenu` | `new()` | `draw`, `draw_dialog`, `hit_test` |
| `tutorial_overlay` | `TutorialOverlay` | `new()` | `update`, `hit`, `gauge`, `is_finished`, `draw_back`, `draw` |
| `papamama` | `Papamama` | `new()` | `update`, `draw` |
| `ai_battle` | `AIBattleOverlay` | `new()` | `reset`, `set_section_result`, `set_match_result`, `draw_back`, `draw_front`, `draw_scoreboard`, `draw_clash`, `draw_finale`, `border_x`, `handle_skip` |
| `enso_battle` | `EnsoBattleOverlay` | `new()` | `reset`, `pop_enemy`, `hit`, `roll_hit`, `kill`, `start_skill`, `drop_chest`, `song_end`, `set_status`, `draw_back`, `draw_front` |
| `battle_result` | `BattleResultBoard` | `new(data)` | `begin`, `update`, `decide`, `draw_background`, `draw`, `is_done`, `nameplate_pos` |
| `game_over` | `GameOver` | `new(overlay)` | `update`, `draw`, `is_finished` |
| `result_player` | `ResultPlayer` | `new(player_num, is_2p, has_2p, gauge_length, difficulty, difficulty, crown, score_diff, is_shinuchi, display, inverse, random, speed)` | `update`, `draw`, `draw_gauge`, `draw_front`, `draw_song_info`, `chara_pos`, `nameplate_pos`, `chara_mirror`, `fade_in_started`, `chara_reveal`, `ranking`, `reveal_end_ms`, `hide_stage`; `count_up_*` fields |
| `result_background` | `ResultBackground` | `new(player_num, width)` | `draw` |
| `bottom_characters` | `BottomCharacters` | `new()` | `start`, `update`, `draw`, `is_finished` |
| `result_crown`, `result_crown_message` | `ResultCrown`, `ResultCrownMessage` | `new(crown, is_2p)`, `new(frame, is_2p)` | `update`, `draw`, `is_settled` |
| `high_score_indicator` | `HighScoreIndicator` | `new(score_diff, is_2p)` | `update`, `draw` |
| `result_fade_in` | `ResultFadeIn` | `new(player_num)` | `start_reverse`, `update`, `draw`, `is_finished` |
| `result_retry_message` | `ResultRetryMessage` | `new()` | `update`, `draw`, `is_finished` |
| `retry_game` | `RetryGame` | `new(player_num, norma)` | `update`, `draw_back`, `draw_front`, `chara_pos`, `phase`, `hit`, `is_finished`, `is_success` |
| `dan_result_draw` | `DanResultDraw` | `new(result_table, ...)` | `draw`, `draw_overlay`, `chara_pos`, `nameplate_pos` |
| `ai_reward_flow`, `ai_section_result` | `AIRewardFlow`, `AISectionBoard` | `new(data)` | `update`, `input`, `draw`, `is_done` / `begin`, `update`, `decide`, `toggle`, `draw_background`, `draw`, `is_done` |
| `campaign_event` | `CampaignEvent` | `new(campaign_id, seats)` | `update`, `input`, `draw`, `is_done`, `get_reward`, `get_team`, `get_unlock`, `close` |
| `kinotake_result`, `total_result` | `KinotakeResult`, `TotalResult` | `new(data)` | `update`, `skip`, `draw`, `is_done`, `nameplate` |
| `reward_shop` | `RewardShop` | `new(data)` | `update`, `input`, `on_buy`, `draw`, `is_done`, `wants_input`, `in_shop`, `time_up` |
| `indicator` | `Indicator` | `new(state)` | `update`, `draw`, `draw_top`, `screen_pos` |
| `nameplate` | `Nameplate` | `new(name, title, seat, dan, gold, rainbow, title_bg, team)` | `update`, `draw` |
| `timer` | `Timer` | `new(time, now, confirm_fn, frozen)` | `update`, `draw`, `time` |
| `practice_timer` | `PracticeTimer` | `new(limit_seconds)` | `draw` |
| `coin_overlay`, `entry_overlay`, `network_msg`, `allnet_indicator`, `kinotake_indicator`, `toast` | `CoinOverlay`, `EntryOverlay`, `NetworkMsg`, `AllNetIcon`, `KinotakeIndicator`, `Toast` | `new()` (some take a flag or mode) | `update`, `draw` (plus `show`/`hide` on `network_msg`, `show(message)` on `toast`) |
| `box` | `EntryBox` | `new(text, font_size, mode)` | `draw`, `contains` |
| `player` (entry) | `EntryPlayer` | `new(side)` | `start_animations`, `update`, `draw_drum_back`, `draw_drum_front`, `is_cloud_finished`, `get_nameplate_fade`, `finish_cloud`, `nameplate_indicator_pos` |
| `costume_menu` | `CostumeMenu` | `new(is_2p, text, title_x, title_y, collabo_bonus)` | `update`, `draw_bg`, `draw_fg`, `position`, `is_ready` |
| `campaign_menu` | `CampaignMenu` | `new(ids)` | `update`, `input`, `draw`, `is_done`, `get_choice` |
| `name_entry` | `NameEntry` | `new(is_2p)` | `update`, `input`, `draw`, `is_done`, `get_name` |
| `practice_help`, `entry_info`, `bncoin_popup` | `PracticeHelp`, `EntryInfo`, `BanaCoinPopup` | `new(...)` | `update`, `input`, `draw`, `is_done` |
| `score_history` | `ScoreHistory` | `new(available, is_shinuchi, now)` | `update`, `draw`, `set_ranking` |
| `ai_intro`, `ai_support_menu` | `AIIntro`, `AISupportMenu` | `new()` | `update`, `input`, `draw`, `is_done` / `draw`, `set_status` |
| `battle_select` | `BattleSelectInfo` | `new(data)` | `draw` |
| `battle_story` | `BattleStory` | `new(ids)` | `update`, `input`, `draw`, `is_done`, `played` |
| `skill_picker` | `BattleSkillPicker` | `new(data)` | `open`, `move`, `decide`, `draw` |
| `ura_switch` | `UraSwitchAnimation` | `new()` | `start`, `update`, `draw` |
| `attract_scene`, `warning_screen`, `tournament_attract`, `attract_announce` | `AttractScene`, `WarningScreen`, `TournamentAttract`, `AttractAnnounce` | `new()` / `new(ms)` / `new(mode)` | `update`, `draw`, `is_finished`, `close` (tournament adds `can_spin`, `spin`) |

## `require`

`require` searches the calling script's own skin folder first, then deeper ancestors, then the normal `package.path`. Paths are relative to `Scripts/` and may use `?/init.lua`:

```lua
local DonBG = require("background/bg_objects/donbg")
local A3    = require("background/bg_collabs/a3")
```

A module in a parent skin resolves inside that parent even when the child has a module of the same name, so a child can add files without breaking inherited scripts.

## Globals

The game's `.luarc.json` lists the engine globals for editor completion: `tex`, `anim`, `text`, `audio`. `camera` also exists.

### `tex`

| Method | Description |
|--------|-------------|
| `get_texture(path)` | Texture for `"screen/subset/name"`; loads the subset on a miss, `nil` if absent |
| `get_texture_keys(subset)` | Keys loaded from that subset, or `nil` |
| `get_texture_info(subset, name)` | `name`, `x`, `y`, `x2`, `y2`, `width`, `height`, `frame_count` |
| `draw_texture(texture, params)` | Draw a texture object (see params below) |
| `load_folder(screen, subset)` / `unload_folder(...)` | Load or drop a subset's textures |
| `get_animation(id[, true \| "screen"])` | Animation from this screen, a copy, or another screen's file |
| `get_skin_config(key)` | `x`, `y`, `font_size`, `width`, `height`, `outline`, or `nil` |
| `skin_text(key[, lang])` | Localised string from the text entries |
| `get_option(name)` | Screen option, `false` when unset |
| `get_screen_width/height/scale()` | Skin resolution and width scale |
| `get_draw_offset()` | Global x/y draw offset |
| `draw_rect(x, y, w, h, r, g, b, a)` | Filled rectangle |
| `draw_rounded_rect(x, y, w, h, roundness, fill, thickness, line)` | Rounded rectangle with optional outline |
| `begin_scissor(x, y, w, h)` / `end_scissor()` | Clip subsequent draws |
| `begin_recolor(from, to)` / `end_recolor()` | Replace a colour in subsequent textures (`{r, g, b}`) |
| `current_screen()`, `in_transition()`, `skip_enabled()` | State queries |
| `player_num()`, `display_bpm()`, `songs_played()`, `song_limit()` | Session values |
| `song_title()`, `song_subtitle()`, `timing_offset(player)`, `genre_frame(index)` | Song values |
| `get_current_ms()`, `last_input_ms()`, `guest_credit()` | Clock and input |
| `language()` | Current language code |
| `log(message)` | Writes to the game log with a `[lua]` prefix |

### Draw Parameters

Passed as the second argument to `tex.draw_texture` and `OutlinedText:draw`:

| Field | Default | Meaning |
|-------|---------|---------|
| `x`, `y` | `0` | Offset added to the texture's `texture.json` position |
| `x2`, `y2` | `0` | Extra width/height added to the destination |
| `scale` | `1` | Destination scale |
| `frame` | `0` | Animated frame, or crop index |
| `index` | `0` | Which placement in a `texture.json` array |
| `fade` | `1` | Opacity multiplier (0–1) |
| `center` | `false` | Treat `x`/`y` as the centre of the `x2`/`y2` box |
| `rotation` | `0` | Degrees around `origin` |
| `origin` | `{0, 0}` | Rotation origin in pixels |
| `color` | white | `{r, g, b, a}` tint |
| `mirror` | none | `"horizontal"` or `"vertical"` |
| `blend` | none | `"additive"` |
| `src` | none | Source rectangle `{x, y, width, height}` |

### `anim`

```lua
local fade   = anim.fade(150, { initial_opacity = 0.0, final_opacity = 1.0 })
local move   = anim.move(3000, { total_distance = -328, loop = true })
local change = anim.texture_change(600, { {0, 100, 0}, {100, 200, 1} }, { loop = true })
local stretch = anim.text_stretch(300)
```

Common options: `delay`, `loop`, `lock_input`, `ease_in`, `ease_out`, `reverse_delay`. See [[Skinning-Animations|Animations]] for the object members.

### `text`

```lua
local label = text.create_text(
    "free_play",           -- text entry key: supplies the string and font_size
    {255, 255, 255, 255},  -- fill
    {0, 0, 0, 255},        -- outline
    false,                 -- vertical
    2,                     -- outline thickness
    0.0                    -- letter spacing
)
label:draw({ x = 100, y = 200 })

local raw = text.create_raw_text("HELLO", 32, {255,255,255,255}, {0,0,0,255}, false)
```

`create_text` also takes an optional font name as its last argument, looked up as `Fonts/<name>.ttf`. `OutlinedText` exposes `width`, `height`, `text` and `draw`; the first draw uploads the glyph texture, so it appears a frame or two later. `text.word_wrap(string, font_size, spacing, max_width)` and `text.language_is_cjk(lang)` are helpers.

### `audio` and `camera`

See [[Skinning-Sounds|Sounds]] for `audio.play_sound`, `stop_sound`, `is_sound_playing`, `play_count` and `has_sound`.

`camera.open()`, `camera.close()`, `camera.update()` and `camera.draw(x, y, w, h)` show the webcam configured in the game settings.
