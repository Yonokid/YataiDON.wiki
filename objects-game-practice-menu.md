The `PracticeMenu` is the pause menu of [[scenes-game-practice|practice mode]]: a list of rows, a two-button confirmation dialog and two sub-modes (the jump-point editor and free-roam jump navigation). C++ keeps the state and returns an `Action`; the skin's `game/practice_menu.lua` draws the panel and hit-tests the pointer.

## Construction and lifetime

```cpp
void init_textures();   // loads the skin script
void unload();          // drops the Lua object before the Lua state goes away
```

`PracticeGameScreen::on_screen_start()` calls `init_textures()`; leaving the screen re-assigns `menu = PracticeMenu()` and drops the script. Loading the script sets `fn_draw`, `fn_draw_dialog` and `fn_hit_test`; without it the menu still works by drum input but draws nothing.

## State

| Member          | Type     | Description                                       |
| --------------- | -------- | ------------------------------------------------- |
| `open`          | `bool`   | Menu visible (it only opens while the song is paused) |
| `index`         | `int`    | Selected row, `0..ROW_COUNT-1`                     |
| `dialog`        | `Dialog` | `NONE`, `AUTO`, `RESTART`, `ANOTHER`, `END`, `REVIEW_END` |
| `dialog_sel`    | `int`    | `0` = left button, `1` = right button             |
| `editing_marks` | `bool`   | Jump-point editor is open                          |
| `jumping_marks` | `bool`   | Free-roam jump navigation is open                  |

`MARK_SLOTS = 5` and `ROW_COUNT = 7`.

## Rows

| `index` | Row | `activate()` |
| ------- | --- | ------------ |
| 0 | Leave practice        | opens `END` dialog |
| 1 | Pick another song     | opens `ANOTHER` dialog |
| 2 | Restart from the top  | opens `RESTART` dialog |
| 3 | Auto play on/off      | opens `AUTO` dialog, preselected from the current auto state |
| 4 | Jump to a mark        | returns `JUMP_TO_MARK` |
| 5 | Set the jump point    | returns `SET_MARK` |
| 6 | Close the menu        | closes, stays paused |

`open_menu()` sets `open = true` and `index = ROW_COUNT - 1`, i.e. the cursor starts on the close row.

## Methods

```cpp
void open_menu();
void close();

void step(bool right);
Action activate(bool auto_on);
Action confirm();

Action handle_mouse_input(const Camera2D& camera, Vec2 mouse_pos, bool clicked, bool auto_on);

void open_mark_edit();
void close_mark_edit();
void open_jump_mode();
void open_review_end();

void draw();
void draw_dialog();
```

`step(right)` moves the cursor by one row (wrapping) or, while a dialog is open, moves the selection to the left/right button.

`confirm()` closes the dialog and turns the selection into an action: `AUTO_ON` / `AUTO_OFF`, `RESTART`, `ANOTHER_SONG`, `END_GAME`, or `NONE` when the right button ("no") was chosen. `open_review_end()` is the one dialog that opens without `open_menu()` — the review screen uses it when the practising seat presses DON.

`handle_mouse_input()` converts the pointer to virtual coordinates, asks the script which row or button is under it (`hit_test(x, y, dialog_name)`), hovers the row, and on click runs `activate()` or `confirm()`. It returns `NONE` when the pointer hits nothing.

`draw()` calls `PracticeMenu:draw(index)`; `draw_dialog()` calls `PracticeMenu:draw_dialog(name, dialog_sel)` where `name` is `"auto"`, `"restart"`, `"another"`, `"end"` or `"review_end"`.

## Input flow in PracticeGameScreen

The drums are split by seat: the seat the player is *not* practising on pauses and opens the menu, and once the menu is open either seat can step and confirm it.

| State | Input | Result |
| ----- | ----- | ------ |
| Playing | other seat's DON or KAT | pauses, starts the pause/resume animation |
| Paused, menu closed | other seat's DON | `open_practice_menu()` |
| Paused, menu open | KAT | `step(right)` (either seat) |
| Paused, menu open | DON | `confirm()` inside a dialog, otherwise `activate(auto)`; the returned `Action` goes to `handle_menu_action()` |
| `jumping_marks` | practising seat's KAT | steps to the previous/next mark and scrobbles there |
| `jumping_marks` | practising seat's DON | closes the menu, back to paused practice |
| `editing_marks` | practising seat's KAT / DON / other seat's DON | move the bar cursor / toggle a mark (max 5) / leave the editor |

`handle_menu_action()` maps the result: `END_GAME` leaves practice (or expires an active practice timer), `ANOTHER_SONG` returns to practice select, `RESTART` restarts the chart, `AUTO_ON` / `AUTO_OFF` toggle autoplay on the player, `JUMP_TO_MARK` opens the jump mode only when at least one mark is set, `SET_MARK` opens the editor.

## Lua contract

| Item      | Value                                                                   |
| --------- | ----------------------------------------------------------------------- |
| Script    | `Scripts/game/practice_menu.lua`                                        |
| Class     | `PracticeMenu`                                                          |
| Functions | `draw(index)`, `draw_dialog(name, selected)`, `hit_test(x, y, dialog)` → row/button index or `nil` |

`hit_test` receives the dialog name as a third argument (or `nil` when no dialog is open), so one script can lay out both the rows and the two dialog buttons.
