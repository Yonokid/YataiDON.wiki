`SubdiffPicker` (`objects/song_select/subdiff_picker`) is the support-level picker shared by the AI battle and Enso battle song selects. It owns the [[objects-song-select-ai-support-menu|AISupportMenu]] that draws it, and turns the chosen level into `SessionData::subdiff`, which the game screen passes to the chart through `Modifiers::subdiff` (`modifier_difficulty` in [[libs-parsers-tja]] thins the notes).

Support levels exist only for courses with more than one level: `FIRST_LEVEL = {1, 2, 6, 10}` and `LEVEL_COUNT = {1, 4, 4, 4}` for Easy/Normal/Hard/Oni. The picker times out after `LEVEL_SELECT_SECONDS` (10 s) and keeps the highlighted level.

| Method | What it does |
|---|---|
| `reset()` | Creates the support menu and closes the picker. Called on screen start |
| `clear()` | Drops the support menu. Called on screen end |
| `support_menu()` | The menu, or `nullptr`, for `set_status` |
| `hovered_course(state, player)` | The open song's selected course, or `-1` when the menu has no script, the screen is not in `SONG_SELECTED`, or the `AI_NO_SUPPORT_LEVELS` skin option is set |
| `handle_input()` | While the picker is open: kat moves the cursor, don decides. Returns `true` when it took the input, so the screen skips its own difficulty input |
| `open_if_decided(course, player, timer, ms)` | Opens the picker once the difficulty is decided on a course with several levels; the cursor starts on the full chart and `timer` (the screen's diff-select timer) decides for the player. Returns `true` only on the call that opens it |
| `blocks_select()` | `true` while a level is still undecided; `select_song()` waits for it |
| `subdiff()` | `FIRST_LEVEL[course] + cursor`, or 0 for the full chart |
| `draw(ms, course, song, player, tension)` | Draws the menu; `tension` < 0 hides the AI condition badge |

A sub-difficulty run saves no normal score (see [[scenes-game]]).
