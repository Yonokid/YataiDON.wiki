The `AIBattleOverlay` is the HUD for an AI battle: the two lanes sit side by side, a border slides between them with the current territory, and the skin draws the scoreboards, section progress, clash and finale. It is a [[libs-file-script|LuaScript]] wrapper — every pixel comes from `game/ai_battle.lua`. [[scenes-ai-battle|AIGameScreen]] owns it as an `optional<AIBattleOverlay>`.

## Construction

```cpp
AIBattleOverlay();
bool loaded() const;
```

Loads the skin script `ai_battle` (class `AIBattleOverlay`) and caches ten functions. `loaded()` is `lua_object.valid()`; when it is false the scene draws a normal 2P game instead of the battle HUD, so a skin without `ai_battle.lua` still plays the mode.

## Methods

```cpp
void reset();
void set_section_result(int section, bool won);
void draw_back(double ms, int territory);
void draw_front(double ms, int section, int section_count, float progress);
void draw_scoreboard(bool is_ai, int good, int ok, int bad, int drumroll);
void draw_clash(double ms, int territory, bool angry);
void draw_finale(double ms);
void set_match_result(bool won, bool full_combo);
float border_x(int territory);
bool wants_skip() const;
void handle_skip(int count, int total, bool skipped);
```

| Method | Lua | Fed with |
| ------ | --- | -------- |
| `reset` | `reset()` | called on screen start and on every match start |
| `set_section_result` | `set_section_result(section, won)` | one call per section as it closes |
| `draw_back` | `draw_back(ms, territory)` | before the lanes; `territory` is `-9..9` |
| `draw_front` | `draw_front(ms, section, section_count, progress)` | after the lanes; `progress` is 0–1 through the shown section |
| `draw_scoreboard` | `draw_scoreboard(is_ai, good, ok, bad, drumroll)` | once per side, from that side's section tally |
| `draw_clash` | `draw_clash(ms, territory, angry)` | `angry` is `AIBrain::anger > 0` |
| `draw_finale` | `draw_finale(ms)` | after the AI lane's arcs |
| `set_match_result` | `set_match_result(won, full_combo)` | when the last section closes; `won` is a majority of sections, `full_combo` is "no BADs at all" |
| `border_x` | `border_x(territory)` | returns the x the lanes are split at; `640` when the script has no such function |
| `handle_skip` | `handle_skip(count, total, skipped)` | only if `wants_skip()` — the script defines the function |

`wants_skip()` is simply "the script defines `handle_skip`", so the skip prompt is opt-in per skin.

## Data the scene feeds it

| Value | Source |
| ----- | ------ |
| `territory` | `ai_territory_margin(course, human, ai)` clamped to `±AI_TERRITORY_MAX` (9) |
| `section_count` | `ai_section_count(song_length)` — 5 sections for songs of 100 s or more, otherwise 3 |
| `section` / `progress` | `current_section`, and the clock's position between that section's start and `section_end_ms()` |
| scoreboard rows | `AITally` per side per section, recounted from `Player::get_note_judgments()` and `get_roll_hits()` |
| `won` | `margin >= 0 && !skipped` — a tie goes to the player, a skip gives the rest to the AI |
| `angry` | `AIBrain::anger` (0–2) |

The arithmetic lives in `ai_match.h`: `ai_territory_points()` weights GOOD/OK per course, `ai_territory_margin()` compares only the notes both sides have judged, `ai_section_starts()` snaps section boundaries to barlines, and `AIBrain` decides the AI's Good/OK rates from the player's tally, its own anger (started from `global_data.ai_condition`) and a losing streak.

`AIBattleStatus` ([[libs-network|network.h]]) and `AIMatchResult` ([[libs-global-data|global_data.h]]) are not read by the overlay itself:

- `AIBattleStatus` (`answered`, `rank`, `tokens`, `next_rank_tokens`, `wins`, `next_reward_wins`) is fetched by the AI song select to show the player's rank and rewards.
- `AIMatchResult` (`sections[]` with per-section `AITally` and `won`, plus `won`, `saves`, `stars`) is filled by `AIGameScreen::record_match()` when the match ends and consumed by the result screen's section board.

## Draw order in AIGameScreen::draw()

1. `draw_back(ms, territory)` — background, border, territory bar.
2. Both stage characters are placed around `border_x(territory)` (human `-101 px`, AI `+50 px`, scale `0.5`).
3. `draw_clash(ms, territory, brain.anger > 0)`.
4. `draw_front(ms, section, section_count, progress)`.
5. The lanes (`draw_players()`).
6. `draw_scoreboard()` for the human, then the AI.
7. The AI lane's arcs, then `draw_finale(ms)`.
8. Song info at `ai_game_song_info` if the skin defines it, then the usual overlays.

## Layout the scene forces

`apply_overlay_layout()` runs once the overlay is loaded:

- background and movie are dropped, both characters are moved onto the stage and scaled `0.5`, arcs become rainbow and the ending animations are hidden;
- the human gauge is switched to the `AIGauge` script (`use_script("AIGauge", "ai_battle")`);
- the AI lane hides its gauge, score counter, lane badges and difficulty mark, and uses `lane/ai_lane_cover` via `Player::use_ai_lane()`;
- both lanes hide the gogo flame and the puchi.

The song clock is held while the `ai_wait_loading_card` option is on and the screen transition has not finished.
