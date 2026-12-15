`AISectionBoard` is the AI battle result board: per-section judgments, the won/lost verdict and, once the server answers, the rank/token/reward panel. It is drawn by `ai_section_result.lua`; C++ supplies the match tallies, forwards input and tells it when the answer has arrived.

## Construction

```cpp
explicit AISectionBoard(const AIMatchResult& match, bool players_page = false);
```

Requires a Lua state. It builds a table with:

| Key | Content |
|---|---|
| `sections[]` | Per section: `good`, `ok`, `bad`, `drumroll`, `won` |
| `won` | Whether the match was won |
| `players_page` | Kat also reaches a `players` mode (online battle) |

and loads the `AISectionBoard` class with it. A missing script leaves `unavailable()` true and the screen falls back to the normal result layout.

## Methods

```cpp
bool unavailable() const;            // no Lua update function
void begin(const AIBattleProgress& progress);
void update(double current_ms);
bool decide();
bool toggle();
bool showing_players();       // Lua `mode` is "players"
void draw_background();
void draw();
bool is_done();
```

`decide()` and `toggle()` return whether Lua consumed the press (default `false`); `is_done()` defaults to `true`.

In `players` mode the script draws only its button hints; the screen draws both score panels under them.

`begin()` is called once, when the result score has been revealed and the server answer is available (or after a 5 s timeout). It passes either `nil` or a table:

| Key | Content |
|---|---|
| `rank_before`, `rank_after` | Rank movement |
| `tokens_before`, `tokens_after` | Token balance |
| `next_rank_tokens` | Tokens for the next rank, `-1` when maxed |
| `wins_before`, `wins_after` | Win counts |
| `fulfilled`, `first`, `challenge` | Progress flags from `AIBattleProgress` |
| `next_reward_wins`, `reward_kind` | Next milestone and the reward kind |
| `bests[]` | Per section: `good`, `ok`, `bad`, `drumroll` |

The bests table is built from `AIBattleProgress::bests` and is always present, even when the answer is not.

## Flow in the AI result screen

The board is created only when `ai_match.sections` is non-empty and the skin has the script; it then hides the player panel with `hide_stage()` and stops the BGM. The screen keeps `reveal_end_ms()` at 0 while the board is up, so the base screen cannot skip or auto-advance.

Input starts only after the board is begun: Don calls `decide()`, Kat calls `toggle()`. When `is_done()`, an answered match creates an [[objects-result-ai-reward-flow|AIRewardFlow]]; otherwise the screen exits. The board draws its own background first, then the song info and score panel, then itself, then the reward flow.

## Related

- [[scenes-ai-battle|AI battle screens]] own the board.
- [[objects-result-ai-reward-flow|AI reward flow]] follows it.
- [[objects-result-player|ResultPlayer]] draws the score panel behind it.
