The gauge on the result screens is not a C++ object in `src/objects/result/`. It is drawn by the shared `Gauge` Lua class: [[objects-result-player|ResultPlayer]] passes the finished `gauge_length` to `result_player.lua` at construction and calls its `draw_gauge` function every frame. The same Lua class is driven live during play by the C++ `Gauge` in [[objects-game-gauge|objects/game/gauge]].

## What the result panel receives

The `ResultPlayer` constructor is loaded with, among others:

| Argument | Source |
|---|---|
| gauge length | `SessionData::result_data.gauge_length` |
| difficulty (twice) | `SessionData::selected_difficulty` |
| crown type | computed from `ok` / `bad` |
| score difference | `score - prev_score`, clamped at 0 |
| shinuchi flag | `config->general.score_method == ScoreMethod::SHINUCHI` |
| modifiers | `display`, `inverse`, `random`, `speed` |

`ResultPlayer::draw()` calls the Lua `draw_gauge` with no arguments after the character and `draw_front`; the skin decides where the gauge sits and how it animates in. There is no C++ update or state query for the result gauge.

## Shared gauge state

Both the game and the result use the same art contract. `GaugeCore` (in `libs/judge.h`) holds:

| Field | Meaning |
|---|---|
| `points`, `previous_points` | Current and previous soul value |
| `max_points` | Full gauge (10000) |
| `clear_points` | Clear threshold: 6000 on Easy, 7000 on Normal/Hard, 8000 on Oni and above; in dan mode it equals `max_points` |
| `good_points`, `ok_points`, `bad_points` | Per-hit soul changes from the difficulty table |

Derived queries: `get_is_clear()` (`points >= clear_points`), `get_is_rainbow()` (`points >= max_points`), `get_length()` (`points / max_points * 100`) and `get_percent()`.

## How the game-side Gauge drives the script

```cpp
Gauge(int total_notes, int difficulty, int level, PlayerNum player_num);
static Gauge dan(const std::vector<DanSongEntry>& songs, int total_notes, PlayerNum player_num);
void add_good();  void add_ok();  void add_bad();
void update(double current_ms);
void draw(float y = 0.0f);
void use_script(std::string class_name, std::string file_name);
```

The texture suffix is chosen once: `_easy` for Easy, `_normal` up to Hard, `_hard` above it, and empty for dan mode. Animation 25 supplies the soul-fire frame and animation 10 the gauge update fade; animation 63 is the rainbow fade, started the first time `get_is_rainbow()` becomes true. `rainbow_frac` is `fmod((now - rainbow_start) / 75, 8)`.

`add_bad()` also drops the gauge out of rainbow state when a full gauge loses points, pausing and clearing the rainbow fade. `draw()` loads the script lazily on the first call and passes:

```
y, points, previous_points, max_points, clear_points,
is_clear, is_rainbow, anim_active, anim_alpha,
rainbow_fade, rainbow_frac, fire_frame
```

`use_script()` lets a scene swap in its own Lua child class before the first draw; the AI battle scene uses it for `AIGauge`.

## Related

- [[objects-result-player|ResultPlayer]] owns the result panel and calls `draw_gauge`.
- [[objects-game-gauge|Gauge (game)]] is the live C++ gauge.
- [[scenes-dan-result|Dan result screen]] shows per-song gauge results.
- [[libs-judge|Judge]] documents `GaugeCore` scoring tables.
