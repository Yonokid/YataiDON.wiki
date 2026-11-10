The `Gauge` class is the soul gauge: a fill value plus the Lua that draws it. Fill rules live in `GaugeCore`
(`libs/judge.h`), so a replay can be judged without any drawing; `Gauge` adds the animations and hands everything to
the skin's `game/gauge.lua` (`Gauge` class). [[objects-game-player|Player]] owns one per lane; dan courses share a
single `Gauge::dan()` built by [[scenes-game-dan|DanGameScreen]].

## GaugeCore

The numbers are points out of `max_points = 10000`.

| Member           | Type     | Description                                              |
| ---------------- | -------- | -------------------------------------------------------- |
| `points`         | `double` | Current fill, clamped to `[0, max_points]`                |
| `previous_points`| `double` | Value before the last change, for the Lua animation       |
| `max_points`     | `int`    | 10000                                                     |
| `clear_points`   | `int`    | 6000 on Easy, 7000 on Normal/Hard, 8000 on Oni; dan = max |
| `good_points`    | `double` | Fill for one GOOD                                         |
| `ok_points`      | `double` | `good_points * ok_multiplier`                             |
| `bad_points`     | `double` | `good_points * bad_multiplier` (negative)                 |
| `dan_mode`       | `bool`   | Set by `GaugeCore::dan()`                                 |

```cpp
void add_good();
void add_ok();
void add_bad();
void set_fraction(double fraction);
float get_length() const;      // points / max_points * 100
int get_percent() const;       // floor of the same, 0-100
bool get_is_clear() const;     // points >= clear_points
bool get_is_rainbow() const;   // points >= max_points
bool is_dan() const;
```

The per-difficulty table (`GaugeCore::table_row(difficulty, level)`) holds one row per difficulty and star level:

| Field            | Description                                        |
| ---------------- | -------------------------------------------------- |
| `soul_percent`   | Percent of the bar one GOOD is worth               |
| `ok_multiplier`  | Fraction of a GOOD given for an OK                 |
| `bad_multiplier` | Fraction of a GOOD removed on a BAD (negative)     |

`good_points` is `1000000 / (total_notes * soul_percent)`, so a full set of GOODs fills the bar exactly once.
`GaugeCore::dan()` averages the ok/bad multipliers of the course's songs and combines the soul percentages with an
inverse sum, then sets `clear_points = max_points`.

## Gauge

### Construction

```cpp
Gauge(int total_notes, int difficulty, int level, PlayerNum player_num);
static Gauge dan(const std::vector<DanSongEntry>& songs, int total_notes, PlayerNum player_num);
```

`difficulty` is 0-3 (Easy, Normal, Hard, Oni) and `level` the star count; both index the table. `total_notes` is
`Player::judgeable_note_count`. The constructor also picks the texture suffix the Lua uses for the unfilled bar:
`""` in dan mode, `_easy` for Easy, `_normal` up to Hard and `_hard` above. `Gauge::dan()` builds the combined core
from the course entries (`difficulty`, `level` per song).

### Animations

| Id  | Type                      | Use                                         |
| --- | ------------------------- | ------------------------------------------- |
| 10  | `FadeAnimation`           | Flash started by `add_good()` / `add_ok()`  |
| 25  | `TextureChangeAnimation`  | Tamashii fire sprite                        |
| 63  | `FadeAnimation`           | Rainbow fade-in, started when the bar fills |

Ids 10 and 25 are required and throw when missing or of the wrong type; 63 is optional (no rainbow animation without
it). `add_bad()` also drops the rainbow state when the bar falls below full.

### Methods

```cpp
void add_good();
void add_ok();
void add_bad();
void update(double current_ms);
void draw(float y = 0.0f);
void use_script(std::string class_name, std::string file_name);
```

`update()` starts the rainbow fade on the frame the gauge first reads as full, advances all animations and computes
`rainbow_frac = fmod((current_ms - rainbow_start_ms) / 75.0, 8.0)`, the shimmer phase the Lua uses.

`draw()` loads the script lazily on the first call, then calls `Gauge:draw` with
`(y, points, previous_points, max_points, clear_points, is_clear, is_rainbow, anim_active, anim_alpha, rainbow_fade,
rainbow_frac, fire_frame)`. `anim_active`/`anim_alpha` come from animation 10, `rainbow_fade` from 63 (`-1` when it
never ran) and `fire_frame` from 25. A skin without `game/gauge.lua` logs an error and draws nothing.

`use_script()` points the gauge at another Lua class/file; [[scenes-ai-battle|AIBattleScreen]] uses it for
`("AIGauge", "ai_battle")`. Call it before the first draw, since the script is resolved only once.

### Placement

`Player::draw()` calls `gauge->draw(y)`, or `y + game_gauge_2p_offset` when the gauge belongs to the bottom lane in
2P, and skips it when `hide_gauge` is set. In dan mode `Player::gauge` is empty and the scene draws the shared
`dan_gauge` itself. `handle_gauge()` is pushed to [[objects-game-background|Background]] every frame with
`progress = get_length() / 100`.
