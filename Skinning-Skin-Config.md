# Skin Config

`Graphics/skin_config.json` is the skin's master configuration. It holds the native resolution, the parent skin, screen options, 3D character placement, and the positions and sizes the engine reads. Text strings live in the same file (entries with a `text` object) and in the skin's root `text_config.json`.

## Screen

```json
{
  "screen": {
    "width": 1280,
    "height": 720,
    "parent": "BaseSkin",
    "options": { "crop_result_screenshot": true }
  }
}
```

| Field | Description |
|-------|-------------|
| `width`, `height` | Native resolution; defaults `1280` × `720`. Coordinates are in these pixels; ancestor skins are rescaled to this width |
| `parent` | Optional parent skin folder under `Skins/`; see [[Skinning-File-Structure\|File Structure]] |
| `options` | Boolean screen options; see [[Skinning-Skin-Options\|Skin Options]] |

## Texture scale

Some skins ship sheets baked smaller than the size they are drawn at, to keep texture memory (and the song-start decode) down on memory-tight devices:

```json
"texture_scale": { "t14_mascot_don": 0.5 }
```

The key is the subset folder name under `Graphics/<screen>/` (`0 < scale <= 1`; `1` clears a scale inherited from a parent skin). `x`, `y`, `x2`, `y2` and the sprite's reported width/height stay in native-resolution pixels, so positions and drawn sizes do not change; only the PNG is smaller, and the atlas `crop` rects are read as pixels of the smaller image. A skin that inherits an ancestor's baked art inherits the scale as well, so it does not need its own entry. See [[libs-gfx-texture|Graphics / Textures]].

## Entry Format

Every named entry is an object. All fields are optional:

```json
"game_moji": {
    "x": 0,
    "y": 0,
    "width": 300,
    "height": 50,
    "font_size": 26,
    "outline": 5,
    "text": { "en": "English text", "ja": "日本語テキスト" }
}
```

| Field | Read by |
|-------|---------|
| `x`, `y` | Position or offset, scaled with the skin |
| `width`, `height` | Size or extent, scaled with the skin |
| `font_size` | Font size, scaled with the skin |
| `outline` | Text outline thickness; `-1` (default) means use the caller's |
| `text` | Localised strings; makes this a text entry (see below) |

Unknown fields are ignored.

## Text Entries

An entry becomes a text entry when it has a `text` object. Text entries are collected from `Graphics/skin_config.json` **and** `text_config.json`; later files and nearer skins override earlier ones.

```json
"free_play": {
    "x": 560,
    "y": 672,
    "font_size": 26,
    "text": { "ja": "フリープレイ", "en": "FREE PLAY" }
}
```

Lookup order is the current language, then `en`, then the first language present. Text is drawn with `text.create_text` in Lua, or with `OutlinedText` in C++. `tex.skin_text(key)` returns the string without creating an object.

## 3D Characters

`chara_3d` holds numbers for the model and `[x, y]` pairs for each place a character is drawn:

```json
"chara_3d": {
    "scale": 650.0,
    "rot_x": 181.25,
    "rot_y": 23,
    "rot_z": 0,
    "entry": [640, 455],
    "song_select_1p": [110, 610],
    "song_select_2p": [1160, 610],
    "game_p1": [160, 13],
    "game_p2": [160, 372],
    "game_balloon": [420, 120]
}
```

Positions the engine looks up: `entry`, `song_select_1p`, `song_select_2p`, `game_p1`, `game_p2`, `game_balloon`, `result`, `result_2p`, `dan_result`, `total_result`, `total_result_2p`, `kinotake_result`, `reward_shop`, `reward_shop_2p`. Missing keys fall back to a default name when the caller gives one (`dan_result` → `result`).

## Nameplates

`nameplate` is a map of name to `[x, y]`, scaled like everything else:

```json
"nameplate": {
    "entry": [500, 185],
    "song_select_1p": [30, 640],
    "song_select_2p": [950, 640],
    "game_p1": [-62, 100],
    "game_p2": [-62, 10],
    "result": [265, 80],
    "result_2p": [265, 380]
}
```

It uses the same names as `chara_3d`, plus `dan_result`, `kinotake_result`, `total_result`, `total_result_2p`, `reward_shop` and `reward_shop_2p`.

## Fixed Keys

These names are read by C++. **Required** keys are always present: a skin (or its chain) that omits one reads zeroes. **Optional** keys return nothing when absent, so a skin can test for them and keep its old behaviour.

### Song Select

| Key | Optional | Fields used |
|-----|----------|-------------|
| `song_select_box_bg` | | `width` — song box background width |
| `song_select_box_name` | | `font_size` — song name |
| `song_select_box_subtitle` | | `font_size` — subtitle |
| `song_select_box_bpm` | | `font_size` — BPM label |
| `song_select_genre_bg_boundary` | | `x` / `width` — left / right edge of the closed genre frame (around the centre box); the sides open from here |
| `song_select_row_pitch` | yes | `x` — row spacing, `y` — gap around the selected row (vertical gallery) |
| `song_select_row_center` | yes | `x`, `y` — the selected row's position (vertical gallery); default the 1280×720 point (640, 360), scaled |
| `song_select_diff_offset` | yes | `x`, `y` — moves the difficulty select (panel, cursor, option panels, ura switch, course guide) while a song is open |
| `song_select_row_curve` | yes | `x` — cross-axis spacing of the curved rows |
| `song_select_diff_pitch` | yes | Touch taps in the difficulty select: `x` — distance between course columns (default 115), `y` — distance between the back / option / neiro slots (default 70). Match the skin's selector script; a skin that defines `SongSelect:difficulty_at` does not need it |
| `mod_badge_grid` | yes | `x`, `y` origin, `width`/`height` cell pitch, `font_size` columns (default 3) |

### Entry

| Key | Optional | Fields used |
|-----|----------|-------------|
| `entry_box_text` | | `font_size` — menu entry text |
| `entry_box_spacing` | | `x` / `y` — spacing between menu boxes |
| `entry_dan` | yes | Presence hides the built-in Dan entry in song select |

### Dan Select

| Key | Optional | Fields used |
|-----|----------|-------------|
| `dan_select_title` | | `font_size` — dan title |
| `dan_select_subtitle` | | `font_size` — dan subtitle |
| `dan_select_exam_info` | | Box of the exam info panel |
| `dan_select_chip_name` | yes | `font_size` — dan chip name; falls back to `song_select_box_name` |
| `dan_loading_rank` | yes | `x`, `y` — centre of the rank text on the dan loading plaque |

### Transition and Loading

| Key | Optional | Fields used |
|-----|----------|-------------|
| `transition_title` | | `y`, `font_size` — transition title |
| `transition_subtitle` | | `y`, `font_size` — transition subtitle |
| `transition_offset` | | `y` — vertical travel of the transition |
| `screen_fade_ms` | yes | `x` — screen fade duration in ms (default 500) |
| `loading_progress_bar` | yes | `x`, `y`, `width`, `height` — progress bar rectangle |
| `loading_fade_ms` | yes | `x` — loading fade-in duration |
| `ai_game_song_info` | yes | `x`, `y` — song info position in AI battle |

### Game

| Key | Optional | Fields used |
|-----|----------|-------------|
| `game_notes` | | `y` — note lane offset |
| `game_moji` | | `y` — judgement text offset |
| `game_judge_pos` | | `x`, `y` — judgement text position |
| `game_p1_y` | | `y` — 1P lane position; default `184` (scaled) |
| `game_lane_panel_offset` | | `y` — moves the lane's left panel (drum and its hit flashes, score, combo, difficulty, course name, icons, modifiers, nameplate) away from the lane; default `0` |
| `game_moji_drumroll` | | `x`, `y` — drumroll counter offset |
| `game_drumroll_counter_margin` | | `x` — drumroll digit spacing |
| `game_drumroll_width_offset` | | `width` — added to the drumroll bar width |
| `game_balloon_offset` | | `x` — balloon note horizontal offset |
| `game_branch_indicator_y_offset` | | `y` — branch indicator offset per direction |
| `game_p2_y` | | `y` — Player 2 lane offset |
| `game_gauge_2p_offset` | | `y` — Player 2 gauge offset |
| `game_score_counter_2p_y_offset` | | `y` — Player 2 score counter and badge offset |
| `game_combo_announce_p2_y_offset` | | `y` — Player 2 combo announce and drumroll counter offset |
| `game_gauge_hit_effect_note` | | `x`, `y`, `height` — note icon in the gauge hit effect |
| `game_song_timer` | | `x`, `y`, `width`, `height` — song timer bar |
| `game_practice_progress_bar_width` | | `width` — practice progress bar width |
| `game_dan_exam_info` | yes | Exam info panel in dan game; falls back to `dan_select_exam_info` |
| `skip_counter` | yes | `x`, `y`, `font_size` — skip counter text |
| `skip_used_text` | yes | `x`, `y`, `font_size` — "skipped" text |
| `game_balloon_counter_2p_offset` | yes | `x`, `y` — Player 2 balloon counter rig |
| `game_balloon_counter_margin` | yes | `x` — balloon digit spacing |
| `game_balloon_pop_shake` | yes | Presence enables the balloon pop shake |
| `game_gogo_explosion_tilt` | yes | `x` — degrees per slot for the tilted 6-slot fireworks |
| `game_gogo_explosion_slots` | yes | `x` — slot count, `y` — first mirrored slot |
| `game_gogo_fire_anim` | yes | `x` — animation id for the gogo fire texture change |
| `game_gogo_fire_fade` | yes | `x` — gogo fire opacity (0–1) |
| `lyric` | yes | `font_size` — lyric text |

## Named Keys

Entries that are not in the table above are still stored by name and can be read from Lua with `tex.get_skin_config("name")` and `text.create_text("name", ...)`. Their meaning is defined by the skin's own scripts:

```json
"game_song_info":          { "x": 1252, "y": 50, "font_size": 40 },
"game_song_info_subtitle": { "y": 88, "font_size": 22 }
```

```lua
self.title_cfg = tex.get_skin_config("game_song_info")
self.sub_cfg   = tex.get_skin_config("game_song_info_subtitle")
```

A skin can therefore add position-only entries for its own layout without engine support.
