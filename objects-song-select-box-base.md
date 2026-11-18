`BaseBox` is the abstract base for every item in the [[objects-song-select-navigator|Navigator]]'s list. It owns the geometry, the open/close state, the colour resolution and the text objects; the concrete boxes ([[objects-song-select-box-song|SongBox]], [[objects-song-select-box-folder|FolderBox]], [[objects-song-select-box-back|BackBox]], [[objects-song-select-box-dan|DanBox]], [[objects-song-select-box-song-osu|SongBoxOsu]]) add data. Drawing is not done here — the skin's `SongSelect:draw_box` reads the exposed fields and paints (see [[objects-song-select-script]]).

## BoxDef

`BoxDef` is the parsed `box.def` of a folder (or a synthesised definition for a dan / genre box):

| Field | Type | Description |
|---|---|---|
| `name` | `std::string` | Display name override |
| `genre_index` | `GenreIndex` | Genre, drives the background colour and voice |
| `genre_label` | `std::string` | Localised genre name |
| `collection` | `std::string` | Collection kind (`RECENT`, `FAVORITE`, `NEW`, `SEARCH`, `DIFFICULTY`, `RECOMMENDED`, `PLAY_COUNT`, AI-assigned, waiwai, ...) |
| `back_color` / `box_color` | `std::vector<Color>` | Colour lists; empty = unset, one colour = flat recolour, two or more = a gradient from top to bottom |
| `fore_color` | `std::optional<Color>` | Outline / text colour override |
| `explanation` | `std::array<std::string, 3>` | Up to three description lines |

`resolve_box_colors()` (`color_utils.h`) turns those three overrides into `BoxColors{box, outline, text}`; `DEFAULT_COLORS` supplies per-genre defaults.

## Construction

```cpp
BaseBox(fs::path path, const BoxDef& box_def);
```

Copies the definition fields, resolves the colours, creates the three animations every box shares and reads the texture widths used for the closed/open bounds:

| Animation | Created as |
|---|---|
| `open_anim` | `MoveAnimation` 233 ms, distance 150·scale, delay 133 ms |
| `open_fade` | `FadeAnimation` 200 ms, delay 133 ms |
| `move` | `MoveAnimation` 133 ms, cubic (started immediately) |

The box starts at `+infinity` on the x axis and fades in over 266 ms after a 100 ms delay.

## Members

| Member | Type | Description |
|---|---|---|
| `text_name` | `std::string` | Raw name; `SongBox` and `DanBox` overwrite it |
| `genre_index`, `genre_label`, `collection`, `explanation` | | Copied from `BoxDef` |
| `back_color` | `std::vector<Color>` | Resolved box colours (`box_color` if set, else `back_color`); drives the recolour shader (first colour) and the gradient textures (two or more) |
| `fore_color` / `text_color` | `Color` | Resolved colours |
| `fade`, `open_anim`, `open_fade` | `unique_ptr<...>` | Lifecycle animations |
| `position` | `float` | Position along the list axis (x, or y in a vertical gallery) |
| `cross_pos`, `cross_target`, `cross_lead`, `move_delta` | `float` | Row-axis drift for a vertical gallery |
| `vertical` | `bool` | Set by the navigator's gallery layout |
| `left_bound`, `right_bound` | `float` | Horizontal extent used by the genre background |
| `path` | `fs::path` | What this box represents |
| `is_new`, `preserve_order` | `bool` | "new song" badge; keep position when sorting |
| `text_loaded` | `bool` | `load_text()` already ran |

## Virtual interface

```cpp
virtual void load_text();
virtual void preregister_text();
virtual void get_scores();          // no-op
virtual void draw_score_history();  // no-op
virtual void reset();
virtual void expand_box();
virtual void close_box();
virtual void enter_box();
virtual void exit_box();
virtual void update(double current_time);
virtual const char* lua_kind() const; // "box", "song", "folder", "back"
```

- `load_text()` builds the `OutlinedText` name (font from `SONG_SELECT_BOX_NAME`, shrunk by 10·scale at 30+ characters) and, when the box has a `back_color`, a colour shader. It sets `text_loaded`.
- `preregister_text()` registers the name's glyphs ahead of time for the font atlas.
- `expand_box()` / `close_box()` only flip the state flags (`yellow_box_active`, `yellow_box_opened`, `is_diff_select`) and start or reset the open animation. The yellow-box geometry and its animation now live in the skin's Lua; the engine reads the shared animation attributes back to derive the box bounds.
- `enter_box()` / `exit_box()` move the box into and out of difficulty-select.
- `update()` advances the animations. While any of them runs it integrates `move->attribute` into `position` and interpolates the cross-axis drift; once everything has settled it snaps to the target and recomputes `left_bound` / `right_bound` from the Lua-driven yellow-box animations (ids 9/10 closed, 13/14 diff-select).

## Position helpers

```cpp
void set_position(float target_position);   // snap, no animation
void move_box(float target_position, float duration, float delay = 0.0f,
              std::optional<EaseType> ease = EaseType::Cubic);
void fade_in(float delay);
void fade_out();
void snap_cross(float x);
void glide_cross(float x);
float box_x() const;   // vertical ? cross_pos : position + ride (the genre frame carries boxes while its sides move)
float box_y() const;   // vertical ? position : 0
```

`move_delta` and `cross_lead` are what let a box slide diagonally in a vertical gallery: `update()` derives the progress from the move animation and applies it to the cross axis.

## State exposed to Lua

| Helper | Use |
|---|---|
| `draw_state()` | `"closed"`, `"open"` or `"diff_select"` |
| `bar_anime_count()` | Sine ramp for the opening bar, 200 ms delay, capped at 62 px |
| `name_text()` | The vertical `OutlinedText` |
| `horizontal_name()` / `horizontal_name_large()` | Lazily built horizontal variants |
| `has_recolor()` / `begin_recolor()` / `end_recolor()` | Shader guard for genre-coloured folder boards |
| `lua_kind()` | Which usertype the script receives |

The bindings (`box_lua_bindings.cpp`) expose `box_x`, `box_y`, `left_bound`, `right_bound`, `fade`, `open_fade`, `open_anim`, `draw_state`, `lua_kind`, `text_name`, `path`, `is_new`, `genre_frame`, `fore_color`, `name`, `collection`, `genre_index`, `texture_index` (0 = recolourable flat texture, 1 = recommended, 2 = favorite) and the recolour guard.

`utf8_char_count()` (also in `box_base.h`) counts code points after stripping text markup; every box uses it to shrink long names.

The fields set here come from the folder's `box.def`; see [[Box-Def-Format|box.def format]].
