`SearchBox` is the text-entry overlay for the song search. It is created by [[scenes-song-select]] when the player confirms the `SEARCH` collection folder, and it holds only the typed string and the two open animations — the field itself is painted by the skin.

## Construction

```cpp
SearchBox();
```

Reads animations 19 (`TextureResizeAnimation`, the panel's width) and 20 (`FadeAnimation`) and starts both, so the panel opens as soon as it is emplaced.

## Members

| Member | Type | Description |
|---|---|---|
| `current_search` | `std::string` | The text typed so far |

## Methods

```cpp
void update(double current_ms);
void draw(SongSelectScript* script);
```

`update()` advances the two animations. `draw()` calls `SongSelectScript::draw_search_box(search, bg_resize, fade_in)`, which:

1. sets the IME field rectangle from the skin's `search_box_layout` table (`x`, `y`, `width`, `height`, centred on screen, scaled by `tex.screen_scale`) so the platform IME can position its candidate window;
2. calls the skin's `SongSelect:draw_search_box` hook with a table of `{search, bg_resize, fade_in}`;
3. falls back to the skin's `song_select/player_ui` module when the screen hook is absent or declines.

## Input

Typing is not handled here. `SongSelectPlayer::handle_input_search()` accumulates characters into `search_string`; the scene copies it into `current_search` each frame, and on Enter it closes the box, stores the query in `Navigator::current_search` and reloads the collection folder. An all-blank query only closes the box. While searching, the scene also asks the platform for the on-screen keyboard (`set_keyboard_visible`).
