The `Background` class is a thin bridge to the skin's background script. All visual behaviour lives in Lua
(`Scripts/background/background.lua`, class `Background`); the C++ side instantiates that object per lane, forwards
the frame update and every gameplay event, and calls its draw functions in the right order around the lanes.

## Background

### Construction

```cpp
Background(PlayerNum player_num, float bpm, const std::string& scene_preset);
```

Loads `background.lua` once per Lua state (the `Background` table is cached there), calls
`Background.new(player_num, bpm, scene_preset)` and resolves the callbacks below. `scene_preset` is the chart's
`scene_preset` field; `bpm` is the chart's starting BPM. Copying is deleted: the Lua object is owned by the instance.
On destruction the optional `destroy(lua_object)` function is called if the script defines it, so scripts can free
audio or other handles.

A missing function is simply stored as an invalid `sol::protected_function`; the corresponding method then does
nothing. The event callbacks (`handle_*`, `draw_ending`, `draw_gauge`) run inside `PlayerSoundScope`, so sounds the
script starts are owned by that player; `update`, `draw_back` and `draw_fore` are not.

### Lua callbacks

| Function                | Called with                                   | Purpose                                      |
| ----------------------- | --------------------------------------------- | -------------------------------------------- |
| `update`                | `current_ms`, `bpm`                           | Advance the animation                        |
| `handle_good/ok/bad`    | `player_num`                                  | One lane's note was judged                   |
| `handle_drumroll`       | `player_num`                                  | Drumroll hit                                 |
| `handle_balloon`        | `player_num`, `remaining`                     | Balloon hit; `remaining` is `-1` when unknown |
| `handle_kusudama`       | `player_num`                                  | Kusudama hit; falls back to `handle_balloon` |
| `handle_balloon_end`    | `player_num`                                  | A balloon ended without bursting              |
| `handle_gauge`          | `player_num`, `progress`, `is_clear`, `is_rainbow`, `clear_progress`, `flash` | Gauge state per frame |
| `handle_gogo`           | `player_num`, `on`                            | Go-go time started / ended                   |
| `handle_miss_streak`    | `player_num`, `on`                            | 6 misses in a row started / ended            |
| `handle_score`          | `player_num`, `score`                         | Score changed                                |
| `handle_song_end`       | `player_num`, `good`, `ok`, `bad`, `total`    | Song finished                                |
| `handle_dan`            | `player_num`, `state`                         | Dan course state (see below)                 |
| `handle_skip`           | `player_num`, `state`                         | Skip gesture state                           |
| `handle_ending`         | `player_num`, `kind`                          | Ending animation started                     |
| `draw_ending`           | `player_num`                                  | Draw the ending animation instead of C++     |
| `draw_back`             | —                                             | Background layer, before the lanes           |
| `draw_fore`             | —                                             | Foreground layer, after the lanes            |
| `draw_gauge`            | `player_num`                                  | Extra art behind/around the gauge            |

`handle_ending` receives `"fail"`, `"clear"`, `"full_combo"` or `"donderful"`, matching what
[[objects-game-ending-animations|Player::spawn_ending_anim]] picked. `handle_dan` receives the table built by
`DanGameScreen::push_dan_state()`: `dan_color`, `dan_title`, `song_index`, `song_count`, `total_notes`,
`remaining_notes`, `gauge`, `gauge_max` and an `exams` array whose rows carry `type`, `range`, `red`, `gold`, `value`,
`progress`, `bar`, `failed` and, for per-song borders, `song_red` / `song_gold`. `handle_skip` receives `count`,
`total`, `remaining` and `skipped`.

### Methods

```cpp
void update(double current_ms, float bpm);
void handle_good(PlayerNum player_num);
void handle_ok(PlayerNum player_num);
void handle_bad(PlayerNum player_num);
void handle_drumroll(PlayerNum player_num);
void handle_balloon(PlayerNum player_num, int remaining = -1);
void handle_kusudama(PlayerNum player_num);
void handle_balloon_end(PlayerNum player_num);
void handle_gauge(PlayerNum player_num, float progress, bool is_clear, bool is_rainbow,
                  float clear_progress = 1.0f, float flash = 0.0f);
void handle_gogo(PlayerNum player_num, bool on);
void handle_miss_streak(PlayerNum player_num, bool on);
void handle_score(PlayerNum player_num, int score);
void handle_song_end(PlayerNum player_num, int good, int ok, int bad, int total_notes);
void handle_dan(PlayerNum player_num, const sol::table& state);
void handle_skip(PlayerNum player_num, const sol::table& state);
void handle_ending(PlayerNum player_num, const std::string& kind);
void draw_ending(PlayerNum player_num);
void draw_back();
void draw_fore();
void draw_gauge(PlayerNum player_num);
```

### Capability queries

The scenes ask before they build anything, so a skin without these hooks keeps the C++ behaviour:

| Query                  | True when                          | Used for                                   |
| ---------------------- | ---------------------------------- | ------------------------------------------ |
| `wants_dan()`          | `handle_dan` exists                | `DanGameScreen` pushes the dan state        |
| `wants_skip()`         | `handle_skip` exists               | The skin draws the skip counter and text    |
| `wants_ending()`       | `handle_ending` and `draw_ending`  | Skin takes the whole ending                 |
| `wants_handle_ending()`| `handle_ending` exists             | Skin wants the notification only            |
| `wants_draw_ending()`  | `draw_ending` exists               | `Player::draw_overlays` draws via the skin  |
| `wants_gauge_draw()`   | `draw_gauge` exists                | Extra gauge art                             |

### Draw order

[[scenes-game|GameScreen]] (and the 2P, dan, practice and AI battle scenes) call `draw_back()` before the lanes,
then each `Player::draw()`, then `draw_fore()`. The background therefore decides what sits behind and in front of
the notes; it does not draw the lanes, the gauge or any HUD itself unless it implements `draw_gauge` or the ending.
