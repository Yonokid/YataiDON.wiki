`AIIntro` is the one-time introduction that plays before the AI battle song select, when the skin provides `Scripts/ai_intro.lua` and the player has never seen it. It is a full-screen Lua animation that swallows input until it reports it is done.

## Construction

```cpp
AIIntro();
```

Loads the `AIIntro` object from the `ai_intro` script and caches `update`, `input`, `draw` and `is_done`.

```cpp
bool unavailable() const;
```

`true` when the script has no `input` hook. [[scenes-ai-battle|AISongSelectScreen]] creates the intro only when `script_manager.has_lua_script("ai_intro")` and `scores_manager.first_visit(..., "ai_intro_seen")` is true, and drops it again if `unavailable()` — in that case the normal song select runs and only the call voice plays.

## Methods

```cpp
enum Action { LEFT = 1, RIGHT = 2, DECIDE = 3 };

void update(double current_ms);
void input(Action action);
void draw();
bool is_done();
```

`input()` forwards the action as an integer to Lua; the screen maps kat left / kat right / don to `LEFT` / `RIGHT` / `DECIDE` and also handles the screen's back key through `Screen::update()`. `is_done()` defaults to `true` when the hook is missing or errors, so a broken script cannot trap the player.

## Flow

1. `AISongSelectScreen::on_screen_start()` stops the BGM and the enter voice, then creates the intro.
2. While it exists, `update()` calls `Screen::update()` (back button), feeds input, updates the intro, and never runs the normal song-select update.
3. When `is_done()` becomes true the screen drops it, restarts the `bgm`, plays the AI call voice (`ai_select_vo_call`, or `ai_select_vo_kadai` for the rank-10 assignment) and starts the 100 s selection timer.
4. `draw()` replaces the whole song-select draw while the intro is up.

The AI song select itself is documented in [[scenes-ai-battle]]; the other AI objects are [[objects-song-select-ai-support-menu]] and [[objects-song-select-ai-vs-chara]].
