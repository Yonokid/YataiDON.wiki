`GenreBG` is the coloured frame that fills the [[scenes-song-select|song select]] background behind an open folder's songs, with the folder's name tab. The [[objects-song-select-navigator|Navigator]] owns at most one (`std::optional<GenreBG> genre_bg`) and creates it when an inline folder opens; the frame is drawn by the skin through `SongSelect:draw_genre_bg`.

The motion follows the arcade's Lumen `GenreFolder` at 1.5× its length (a centre piece and two `SideFrame`s): the frame pops in at its closed size, then each side slides out to the genre's last box on that side, and the reverse on close.

## Construction

```cpp
GenreBG(const std::string& text_name, std::vector<Color> colors, int texture_index);
```

| Parameter | Description |
|---|---|
| `text_name` | Folder name for the title tab; the font shrinks by 10·scale at 30+ characters |
| `colors` | Box colour(s); one colour loads a recolour shader, several make gradient textures |
| `texture_index` | Frame of the `box/folder_background*` textures |

## Phases

| Phase | Edges | What happens |
|---|---|---|
| `POP_IN` | closed | 450 ms: scale 0.96 × 0.92 → 1 (y overshoots to 1.029), alpha 0 → 1 in the first 200 ms |
| `WAIT` | closed | the folder is swapped for its songs; waits until they are all in |
| `OPENING` | closed → live | each side slides 100 px per box beside the centre, 125 ms per box, at most 500 ms (up to five boxes), quadratic ease-in |
| `OPEN` | live | the sides follow the genre's first and last box |
| `CLOSING` | live → closed | the same timing, ease-out |
| `SHUT` | closed | waits for the songs to fade and the folder to return |
| `POP_OUT` | closed | 450 ms shrink to 0.96 × 0.92, then a 50 ms fade |
| `DONE` | | the navigator drops the object |

Pop-in and opening run 5× faster with `general.fast_transitions`.

## Edges

The navigator calls `set_edges(closed, live, pitch)` every frame, after the boxes update:

- `closed` is `SONG_SELECT_GENRE_BG_BOUNDARY` (`x` / `width`): the frame around the centre box.
- `live` puts each side a fixed distance from the genre's end box on that side (Lumen `SideFrame.SetPosX`): a box in the first slot beside the centre puts the side one pitch (100 px) past the closed span. A side never draws inside the closed span. When the genre wraps round the list, the far side is off screen and `wrap` holds the second span.
- With the cursor outside the genre, the frame spans only the genre's boxes (first to last, or to the screen edges when it wraps) and `show_tab` is false, so the tab and title are not drawn.

Drawn edges are clamped to one pitch outside the screen. While the sides move, the navigator offsets every box outside the genre by `ride` so the boxes stay attached to the side next to them; `BaseBox::box_x()` includes it.

## Methods

```cpp
void update(double current_ms);
void set_edges(Span closed, Span live, float pitch);
void open_sides();   // WAIT -> OPENING
void close_sides();  // -> CLOSING from the current edges
void pop_out();      // -> POP_OUT
void settle();       // straight to OPEN (jump to a song)
void fade_out();     // 300 ms dim, used by difficulty select
void fade_in();
```

## Drawing

There is no `draw()` in C++. The navigator calls:

```cpp
bool SongSelectScript::draw_genre_bg(GenreBG* genre_bg);
```

Bound fields: `left`, `right` (span edges), `center` (tab centre, the middle of the closed span), `show_tab` (false while the cursor is outside the genre), `scale_x`, `scale_y` (scale about the frame's centre), `fade`, `wrap_left` / `wrap_right` (nil unless the genre wraps), `texture_frame`, `name`, `has_recolor`, `begin_recolor`, `end_recolor`, `has_gradient`, `gradient_texture`.

PyTaikoGreen's `Scripts/song_select/file_navigator/genre_bg.lua` draws the edge pieces 5 px outside `left` / `right`, the fill between them, and the tab and name at `center`.
