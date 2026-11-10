The `Transition` class plays the intro between song select and the first note: the rainbow backdrop slides up, the
title and subtitle fade in, and a song-specific `Loading.png` can take over the background. The animation itself lives
in `Scripts/global/transition.lua` (class `SongTransition`); C++ keeps the text, the loading texture and the dan
variants.

## Transition

### Construction

```cpp
Transition(const std::string& title, const std::string& subtitle, bool is_second);
~Transition() override;
```

Builds the `OutlinedText` title and subtitle at the `transition_title` / `transition_subtitle` font sizes, loads
`rainbow_transition/text_bg` and then `load("SongTransition", "transition", title, subtitle, is_second)`. `is_second`
lets the script offset the block by the `transition_offset` skin config (used for the second song of a session). The
destructor unloads the loading graphic.

### Methods

```cpp
void start();
void add_loading_graphic(const std::string& path);
void set_dan(int color, const std::string& rank_name);
void set_rainbow_only();
void update(double current_ms);
void draw();
bool is_finished() const;
```

- `start()` calls `SongTransition:start()` and records the dan timer. Nothing moves before it.
- `add_loading_graphic()` loads the texture mipmapped and replaces any previous one; a failed load is logged and
  ignored.
- `set_dan(color, rank_name)` switches to the dan loading art: loads the `dan_loading` folder (`loading_dan/night`,
  `loading_dan/plaque`), the rainbow backdrop and, when `rank_name` is not empty, the rank text.
- `set_rainbow_only()` shows just the rainbow backdrop, no title and no characters (used by
  [[scenes-tutorial|TutorialScreen]]).

### Lua contract

| Function                  | Called with                                      | Purpose                        |
| ------------------------- | ------------------------------------------------ | ------------------------------ |
| `SongTransition.new`      | `title`, `subtitle`, `is_second`                 | Build the object               |
| `start`                   | —                                                | Begin the sequence             |
| `update`                  | `current_ms`, `cur_rainbow`, `cur_fade`           | Advance the animation          |
| `state`                   | —                                                | Returns a table (see below)    |
| `draw_bg`                 | `total_offset`, `cur_rainbow`                     | Backdrop                       |
| `draw_info`               | `total_offset`, `cur_rainbow`, `cur_fade`, `cur_fade_out` | Title block           |

`state` must return `rainbow_up`, `fade`, `fade_out` and `finished`. `update()` caches them; `is_finished()` reports
the cached `finished`. Without a `draw_info`, C++ falls back to `draw_song_info()`, which draws the text bg and the two
`OutlinedText`s centred on the screen at the config positions minus `cur_rainbow` (and the second-song offset).

### Draw order

`draw()` picks one of three paths:

| State                              | What is drawn                                                  |
| ---------------------------------- | -------------------------------------------------------------- |
| `set_rainbow_only()`               | Rainbow backdrop only, nothing else                             |
| `set_dan()` with `loading_dan/night` | `draw_dan()`: night sky, dan plaque at `dan_color`, rank text, black fade |
| `set_dan()` without that art        | Rainbow backdrop only                                           |
| Normal                             | `draw_bg()`, then the loading graphic if set, then `draw_info()` or the C++ fallback |

The loading graphic is stretched to the screen and slid with `cur_rainbow` and the second-song offset, so it rises
with the rest of the intro. A dan course with neither loading art nor a rainbow backdrop, and a rainbow-only
transition without a backdrop, set `finished` immediately in `update()`: the song starts at once.

### Ownership

[[scenes-game|GameScreen]] and [[scenes-game-dan|DanGameScreen]] own it as `optional<Transition>` and advance it every
frame; the game starts the song as soon as `is_finished()` turns true. Song select builds a `Transition` for its
preview (`is_second = false`), the tutorial uses the rainbow-only variant, and the dan scene calls `set_dan()` with the
course colour and the rank name.
