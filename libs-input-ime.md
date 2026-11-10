`libs/input/ime_ui.h` / `ime_ui.cpp` draw the IME composition string and candidate list inside the game window. Desktop SDL3 hides the OS candidate windows behind a fullscreen or borderless game window, so the game tells SDL it implements the IME UI itself (`SDL_HINT_IME_IMPLEMENTED_UI = "composition,candidates"`) and paints the overlay.

It is desktop-SDL3-only: on other platforms every function is a no-op and nothing is drawn. SDL2 builds also compile the drawing out.

```cpp
void ime_ui_set_hint();                       // before InitWindow
void ime_ui_install();                        // after InitWindow
void ime_ui_text_input_changed(bool active);  // sync_text_input started/stopped text input
void ime_ui_set_field(Rect rect);             // virtual-screen rect of the field being edited
void ime_ui_draw(const Camera2D& camera);     // the overlay, inside BeginMode2D(camera)
```

| Function | When |
|----------|------|
| `ime_ui_set_hint()` | Before the window exists — SDL reads the hint when text input first starts. Called by `platform_init_window()` |
| `ime_ui_install()` | After the window exists: installs an SDL event watch for `SDL_EVENT_TEXT_EDITING` and `SDL_EVENT_TEXT_EDITING_CANDIDATES` |
| `ime_ui_text_input_changed(active)` | From `sync_text_input()`: clears the overlay when text input stops |
| `ime_ui_set_field(rect)` | From a text field each frame: where the composition is drawn, in virtual screen coordinates |
| `ime_ui_draw(camera)` | From `run_frame()` after the screen and the overlays, inside the 2D camera |

## What it keeps

The event watch fills an `ImeState` under a mutex: the composition string, the cursor/clause start and length in code points, the candidate list, the selected candidate, whether the list is horizontal, and the largest page size seen since the list opened. `ime_ui_draw()` draws the composition and the numbered candidate list (with a page label when the list is paged) in virtual screen coordinates, and updates SDL's text input area from the field rect. Without a field rect it falls back to a band across the middle of the screen.

The overlay only exists while a text field is being edited, which is exactly the window in which `poll_text_edit()` ran that frame; see [[libs-input|libs-input]].

## Placement

The text field reports its rect every frame with `ime_ui_set_field()`; the rect is in virtual screen coordinates and is cleared at the start of each `ime_ui_draw()`, so a field that stops drawing stops anchoring the overlay. The song select search box (`song_select_script.cpp`) and the settings option box (`option_box.cpp`) are the two fields that do this.

Sizes inside the overlay are multiplied by `tex.screen_scale`, like the rest of the UI, so a 1080p skin gets proportionally larger composition text and rows.

## Enabling

`platform_init_window()` calls `ime_ui_set_hint()` before creating the window and `ime_ui_install()` after, so the order is:

1. Hint set (SDL reads it when text input first starts).
2. Window created.
3. Event watch installed.
4. A text field runs `poll_text_edit()`; `sync_text_input()` tells the overlay that text input is active.
5. `run_frame()` calls `ime_ui_draw()` inside the 2D camera, after the screen and the other overlays.
6. The field stops being edited; `sync_text_input()` reports inactive and the overlay disappears.

On Windows SDL numbers the candidates itself (`"1 候補"`); elsewhere the numbers are added by the overlay. When the selection index covers the whole list, the page is derived from the largest page size seen, which is why `ImeState` keeps it.
