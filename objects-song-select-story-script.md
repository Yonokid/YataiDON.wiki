`StoryScript` (`objects/song_select/story_script`) runs a full-screen Lua scene that swallows input until it reports it is done. Two screens use it: the AI battle song select for its one-time introduction (`AIIntro` in `Scripts/song_select/ai_intro.lua`), and the battle song select for the Enso battle story (`BattleStory` in `Scripts/song_select/battle_story.lua`, see [[scenes-enso-battle#story]]).

## Construction

```cpp
template <typename... Args>
StoryScript(const std::string& class_name, const std::string& script_name, Args&&... args);
```

Loads `class_name` from the `script_name` script, passing `args` to its `new`, and caches `update`, `input`, `draw`, `is_done` and the optional `played`.

```cpp
bool unavailable() const;
```

`true` when the script has no `input` hook. The screen drops the scene again in that case and runs normally.

## Methods

```cpp
enum Action { LEFT = 1, RIGHT = 2, DECIDE = 3 };

void update(double current_ms);
void input(Action action);
void draw();
bool is_done();
std::vector<std::string> played();
```

`input()` forwards the action as an integer to Lua; the screens map kat left / kat right / don to `LEFT` / `RIGHT` / `DECIDE` and also handle the screen's back key through `Screen::update()`. `is_done()` defaults to `true` when the hook is missing or errors, so a broken script cannot trap the player. `played()` returns the Lua `played()` list (empty without the hook); the battle story uses it to report the scenes the player watched.

## AI intro flow

[[scenes-ai-battle|AISongSelectScreen]] creates the intro only when `script_manager.has_lua_script("ai_intro")` and `scores_manager.first_visit(..., "ai_intro_seen")` is true.

1. `AISongSelectScreen::on_screen_start()` stops the BGM and the enter voice, then creates the intro.
2. While it exists, `update()` calls `Screen::update()` (back button), feeds input, updates the intro, and never runs the normal song-select update.
3. When `is_done()` becomes true the screen drops it, restarts the `bgm`, plays the AI call voice (`ai_select_vo_call`, or `ai_select_vo_kadai` for the rank-10 assignment) and starts the 100 s selection timer.
4. `draw()` replaces the whole song-select draw while the intro is up.

The intro's dialogue (`PHRASES`) and tutorial captions (`CAPTIONS`) are `{ ja = ..., en = ... }` tables in `ai_intro.lua`, picked by `tex.language()` with English, then Japanese, as fallback. `\n` splits rows, `*word*` draws a word in the emphasis colour of its style, and `{win}` inlines the `icon_win` texture. Captions shrink their font until they fit their `width`. Stylised art (titles, the ahead/behind bursts, badges, judgement marks, the rank panel and the difficulty bubble) stays baked into textures.

The AI song select itself is documented in [[scenes-ai-battle]]; the other AI objects are [[objects-song-select-ai-support-menu]] and [[objects-song-select-ai-vs-chara]].
