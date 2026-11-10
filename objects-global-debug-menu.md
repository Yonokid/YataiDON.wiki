The debug menu is the in-game skin editor: a slide-in panel over the running game that lists every texture drawn this frame, lets you move and reorder frames, saves the result back to the skin's JSON, and reports which Lua line drew what. It is the tool that replaces the old standalone skin viewer.

`DebugMenu` lives entirely in `src/objects/global/debug_menu.h` (header-only) and is exposed as the global `inline DebugMenu debug_menu;`.

## Opening

`F7` toggles the panel (`update` checks it every frame). It slides in from the right over 180 ms (`MoveAnimation`) and shows the cursor while open; closing hides it again. The panel is `360 px` wide and covers the full screen height.

The main loop calls `debug_menu.update(camera)` before drawing and `debug_menu.draw()` after the screen has drawn, so the panel and its selection boxes sit on top. Both calls are skipped when `global_data.skinless` is set (no skin loaded).

| Member | Description |
|---|---|
| `open` | Whether the panel is open |
| `active_tab` | `0` Textures, `1` Scenes, `2` Lua |
| `requested_screen` | Screen jump requested by the Scenes tab, consumed by the main loop |
| `reload_scripts` | Set by the Lua tab, consumed by the main loop |

`TAB` cycles the tab slots while no value field is being edited (there are four slots; the fourth has no label and draws nothing). Clicking a tab header selects it directly.

## Textures tab

The list is built from the draw log of the previous frame (`debug_draw_log_prev`), so it contains what was actually on screen, including textures drawn from Lua and from C++.

- Draws are grouped by subset: the first path segment of a texture name, `[c++]` for C++ draws without a texture object, or the Lua file stem. Click a header to expand or collapse it. A texture drawn several times in one frame keeps one row pointing at its first draw.
- Moving the mouse over an element on screen highlights its row and draws a yellow box and a label over it. Clicking an element on screen selects it and switches to the Textures tab, expanding and scrolling to its row.
- The wheel scrolls the list; the scrollbar on the right can be dragged.

Selecting a row fills the edit panel at the bottom:

| Part | Description |
|---|---|
| Verdict | Where the position comes from: green `texture.json`, orange `caller adds x/y to the json base`, green `x/y are the skin text offset`, red `no texture.json behind this draw`, or `origin/rotation in use` when the numbers are only approximate |
| Info | Texture size and frame count, or the text config key for text elements |
| `x` / `y` / `x2` / `y2` | `-` / `+` buttons (hold `Shift` for steps of 10) and a typed value field |
| Save | Writes the edit back to the skin's `texture.json` (`save_texture_position`) or to the text config (`save_text_position`) and shows a short status line; disabled with `no source json` when the element has no file behind it |
| Frames | For textures with more than one frame: thumbnails with `<` / `>` buttons that swap the frame with its neighbour, which is how you reorder an animation strip |

The edit panel grows with the number of frames; the list shrinks to match.

## Scenes tab

The list at the top shows every screen in `ALL_SCREENS` (title, entry, song select, game, results, dan, practice, settings, campaign, waiwai, AI, ...). The current screen is sky blue, the selected one yellow. `Switch to <screen>` requests a jump; the main loop clears the asset caches and calls `on_screen_end` on the current screen, so skin edits are re-read on arrival.

The lower part is a live editor for `global_data` and the active `session_data`. Fields are integers, booleans, strings, `PlayerNum` and floats:

- `+` / `-` step integers and floats (hold `Shift` for 10); `PlayerNum` cycles through all six values.
- Booleans toggle on click; strings and numbers open a text field.
- Fields cover the player seat and login state, songs played, skip counters, the selected difficulty/genre/song, dan state, and the result / dan result blocks.

## Lua tab

Shows where the selected element came from:

- the draw count for that name this frame, and which loader owns the texture (`tex.load_folder` from Lua, C++ `load_screen_textures`, or the global textures);
- the Lua source path with line and function (`file.lua:123, in draw()`), or `Drawn from C++: no lua frame was on the stack`;
- the call text around that line, up to six rows, so nested calls are readable;
- buttons: `reload scripts`, `copy path`, `copy path:line`.

`reload scripts` makes the main loop call `clear_asset_caches()`, end and re-enter the current screen, and reload its scripts; the screen you are on stays current. This is the normal edit loop for skin Lua: change the file, press the button, see the result without restarting the game.

## Fonts and lifetime

`load_fonts` loads `Fonts/debug_ui.ttf` and `Fonts/debug_code.ttf` from the skin; both are loaded at skin load and unloaded with the skin. `clear_selection` (called on skin unload) drops the current selection and source cache so nothing points into the old skin.

Skinning side: [[Skinning-Debug-Menu|Debug Menu]], [[Skinning-Graphics|Graphics]], [[Skinning-Animations|Animations]].
