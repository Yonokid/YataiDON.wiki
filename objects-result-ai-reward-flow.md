`AIRewardFlow` is the reward sequence shown after an AI battle result board: rank movement, tokens, win milestones and the reward that was earned. It is drawn by `ai_reward_flow.lua` and driven by the AI result screen.

## Construction

```cpp
explicit AIRewardFlow(const AIBattleProgress& progress);
```

Returns immediately when there is no Lua state or no `ai_reward_flow` script. Otherwise it builds a table and loads the `AIRewardFlow` class with it:

| Key | Source |
|---|---|
| `rank_before`, `rank_after` | Rank before and after the match |
| `tokens_after` | Token balance after the match |
| `next_rank_after_tokens` | Tokens still needed for the next rank, `-1` when maxed |
| `wins_after` | Win count after the match |
| `next_reward_wins` | Wins needed for the next milestone, `-1` when all are earned |
| `next_reward_name` | Name of the next milestone reward |
| `reward_kind` | `song`, `head`, `body` or `title`; empty when this win gave nothing |
| `reward_name` | Name of the reward |
| `all_rewards` | Whether every milestone reward has been earned |

## Methods

```cpp
enum Action { KATSU = 1, DON = 2 };

bool unavailable() const;   // no Lua update function
void update(double current_ms);
bool input(Action action);
void draw();
bool is_done();
```

`input()` returns whether Lua consumed the press, so the screen only plays `kat`/`don` when something happened. `is_done()` defaults to `true` when Lua cannot answer.

## Flow in the AI result screen

The flow is created only after the [[objects-result-ai-section-result|section board]] is done **and** the server answered (`progress.answered`). Until then the board stays up. While the flow exists, Don and Kat are forwarded as `DON` / `KATSU`; when `is_done()` reports true the screen clears the flow and begins its exit.

If the flow is unavailable or already done when created, the screen skips it and exits directly.

## Related

- [[scenes-ai-battle|AI battle screens]] own the flow.
- [[objects-result-ai-section-result|AI section board]] is the screen before it.
- [[objects-result-player|ResultPlayer]] draws the underlying score panel.
