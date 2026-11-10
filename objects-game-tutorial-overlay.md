The `TutorialOverlay` draws the tutorial's captions and hands the chart's teaching logic to the skin. It is a [[libs-file-script|LuaScript]] wrapper around `game/tutorial_overlay.lua`; C++ only feeds it time, hits and rim presses and reads back a gauge fill and a finished flag. [[scenes-tutorial|TutorialScreen]] owns it as an `optional<TutorialOverlay>`.

## Construction

```cpp
TutorialOverlay();
bool loaded() const;
```

Loads the skin script `tutorial_overlay` (class `TutorialOverlay`) and caches six functions. `loaded()` is `lua_object.valid()`; without the script the screen falls back to the chart's own end time and draws no captions.

## Methods

```cpp
void update(double chart_ms);
void hit(bool kat, bool right, double chart_ms);
std::optional<double> gauge(double chart_ms);
bool is_finished(double chart_ms);
void draw_back(double chart_ms);
void draw(double chart_ms, int rim_count);
```

| Method | Lua | Notes |
| ------ | --- | ----- |
| `update` | `update(chart_ms)` | Called every frame before the hits are flushed |
| `hit` | `hit("don"\|"kat", "l"\|"r", chart_ms)` | One call per drum press the tutorial player recorded |
| `gauge` | `gauge(chart_ms)` | Returns a 0–1 fraction or nothing; the screen writes it into the player's gauge |
| `is_finished` | `is_finished(chart_ms)` | `false` when the script is missing or returns nothing |
| `draw_back` | `draw_back(chart_ms)` | Behind the lane, after the background's back layer |
| `draw` | `draw(chart_ms, rim_count)` | Over the lane, with the current skip-rim count |

`chart_ms` is the song clock minus the start delay (`clock.position() - start_delay`), so the script works in chart time like a normal game.

## Input flow in TutorialScreen

The screen plays the tutorial chart with a single autoplaying `TutorialPlayer` (EASY, `lane_mark = tutorial/wakaba`, no lane name or badges) and records the player's drums on top of it:

1. `TutorialPlayer::spawn_hit_effects()` pushes `{kat, right}` into `TutorialScreen::hits` for every press.
2. Each frame those hits are forwarded to `overlay->hit()` and the list is cleared. A KAT press also resets the follow-along window.
3. Kat presses by the skip player that come at least `FOLLOW_ALONG_MS` (250 ms) after the last tutorial KAT are queued in `pending_rims`; each one that survives 250 ms counts as a rim.
4. `rim_count >= SKIP_HITS` (5) or `is_finished()` ends the tutorial; the screen then returns to the song select it came from (`SONG_SELECT`, `SONG_SELECT_2P` or `WAIWAI_SONG_SELECT`).

The skip player is the current player on the normal select screen and `PlayerNum::ALL` on 2P / waiwai, so either seat can skip there.

## Drawing

```cpp
overlay->draw_back(ms);   // after background->draw_back()
players[0]->draw(clock.position(), 0, LANE_Y * tex.screen_scale);  // LANE_Y = 276
overlay->draw(ms, rim_count);
```

`draw_back` and `draw` are the two halves of the overlay: anything the script wants under the lane (a spotlight, a hand cursor) goes in `draw_back`, anything over it (speech bubbles, the rim counter) in `draw`.

## Lua contract

| Item      | Value                                                                                  |
| --------- | -------------------------------------------------------------------------------------- |
| Script    | `Scripts/game/tutorial_overlay.lua`                                                    |
| Class     | `TutorialOverlay`                                                                      |
| Functions | `update(chart_ms)`, `hit(type, side, chart_ms)`, `gauge(chart_ms)`, `is_finished(chart_ms)`, `draw_back(chart_ms)`, `draw(chart_ms, rim_count)` |
