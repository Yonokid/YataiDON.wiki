`GenreBG` is the coloured band that fills the [[scenes-song-select|song select]] background behind an expanded folder, with the folder's name tab. The [[objects-song-select-navigator|Navigator]] owns at most one (`std::optional<GenreBG> genre_bg`) and creates it when an inline folder opens; the band is drawn by the skin through `SongSelect:draw_genre_bg`.

## Construction

```cpp
GenreBG(const std::string& text_name, std::optional<Color> color, TextureIndex texture_index, float distance);
```

| Parameter | Description |
|---|---|
| `text_name` | Folder name for the title tab; the font shrinks by 10·scale at 30+ characters |
| `color` | Optional tint; loads a colour-transform shader so the skin can recolour the band |
| `texture_index` | Frame of the genre background atlas |
| `distance` | How far the band slides in, clamped to the screen width |

All four entry animations start immediately, and their durations are multiplied by 0.2 when `general.fast_transitions` is on:

| Animation | Role |
|---|---|
| `stretch` | 333 ms vertical stretch of the leading edge |
| `scale` | 100 ms resize from 0.9× |
| `move` | 600 ms slide of the right edge, delayed by 1.5× the stretch |
| `fade` | 100 ms fade-in |

## Methods

```cpp
void update(double current_ms, FolderBox* box);
void exit(float left_position, float right_position, FolderBox* center_box);
void fade_out();
void fade_in();
bool is_finished();
bool is_complete();
```

`update()` advances every animation and, when `box` is not null, also advances that folder box — during the close animation the box is owned by the `InlineState`, not by the list, so it would otherwise freeze.

`exit()` is the close animation: it sweeps the band's edges toward the boundary values from `SONG_SELECT_GENRE_BG_BOUNDARY` using two new animations, `move_left` and `move_right`, fades out after they finish, calls `center_box->exit_box()` and fades the folder box back in halfway through.

`fade_out()` / `fade_in()` replace `fade` with a 300 ms animation, used when the navigator swaps genres without a full open/close cycle.

`is_finished()` reports the entry `move`; `is_complete()` reports the exit pair (true when no exit has started). The navigator uses the second to decide when it may delete the inserted songs.

## Drawing

There is no `draw()` in C++. The navigator computes the band's `start_pos` / `end_pos` from the boxes' `left_bound` / `right_bound` (or an estimate while an inline load is still streaming) and calls:

```cpp
bool SongSelectScript::draw_genre_bg(GenreBG* genre_bg, float start_pos, float end_pos, BaseBox* folder);
```

The skin reads the object's animation attributes and draws the band; `has_recolor()` / `begin_recolor()` / `end_recolor()` wrap the texture draws when a genre supplies a custom colour. Bound fields: `texture_frame`, `name`, `stretch`, `scale`, `move`, `fade`, `move_left`, `move_right`, `is_finished`, `is_complete`.
