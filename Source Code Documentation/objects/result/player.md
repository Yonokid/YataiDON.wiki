Renders a single player's result panel: nameplate, 3D character, score counters, gauge, crown, high-score indicator, bottom characters, and modifier icons. Used by [[result|ResultScreen]] (single player) and [[result|Result2PScreen]] (two player).

## CrownType

Determined at construction from the session's result data.

| Value         | Condition                       | Description            |
| ------------- | ------------------------------- | ---------------------- |
| `CROWN_CLEAR` | `bad > 0`                       | Song cleared           |
| `CROWN_FC`    | `bad == 0`, `ok > 0`            | Full combo             |
| `CROWN_DFC`   | `bad == 0` and `ok == 0`        | Double full combo      |

## ResultPlayer

### Construction

```cpp
ResultPlayer(PlayerNum player_num, bool has_2p, bool is_2p);
```

| Parameter    | Description                                               |
| ------------ | --------------------------------------------------------- |
| `player_num` | Which player this panel belongs to                        |
| `has_2p`     | Whether a second player is present (affects layout)       |
| `is_2p`      | Whether this panel is the 2P side (affects texture index) |

On construction:
- Creates a [[chara_3d|Chara3D]] set to `DON_NORMAL`.
- Creates a [[nameplate|Nameplate]] from config (`nameplate_1p` or `nameplate_2p`).
- Initialises a `ScoreAnimator` targeting the session score.
- Builds `update_list`: an ordered sequence of `(field_name, value)` pairs — score, good, ok, bad, max_combo, total_drumroll — which the score animation works through one entry at a time.
- Determines `crown_type` from ok/bad counts.

### Members

| Member                  | Type                           | Description                                               |
| ----------------------- | ------------------------------ | --------------------------------------------------------- |
| `player_num`            | `PlayerNum`                    | Player identity                                           |
| `has_2p`                | `bool`                         | Whether the other player is present                       |
| `is_2p`                 | `bool`                         | Whether this is the P2 panel                              |
| `nameplate`             | `Nameplate`                    | Player name/title/dan display                             |
| `chara`                 | `unique_ptr<Chara3D>`          | 3D animated character                                     |
| `fade_in_finished`      | `bool`                         | True once the screen-level `FadeIn` has completed         |
| `fade_in_bottom`        | `FadeAnimation*`               | Fade-in for the score area; starts ~1883 ms after gauge finishes |
| `score_delay`           | `optional<double>`             | Timestamp after which score animation begins              |
| `update_index`          | `int`                          | Index into `update_list` for the current animated field   |
| `update_list`           | `vector<tuple<string, int>>`   | Ordered list of score fields and target values            |
| `state`                 | `optional<ResultState>`        | Current clear state; set from gauge after bottom chars finish |
| `score`, `good`, `ok`, `bad`, `max_combo`, `total_drumroll` | `string` | Current displayed values (animated) |
| `bottom_characters`     | `BottomCharacters`             | Two bottom characters with enter/clear/fail animations    |
| `gauge`                 | `optional<ResultGauge>`        | Clear gauge; created when `fade_in` finishes              |
| `crown`                 | `optional<ResultCrown>`        | Crown graphic; created after bottom chars finish on clear |
| `high_score_indicator`  | `optional<HighScoreIndicator>` | New-record indicator; appears once score animation starts |
| `score_animator`        | `optional<ScoreAnimator>`      | Drives the digit-roll animation for the current field     |
| `crown_type`            | `CrownType`                    | Clear / FC / DFC, determined at construction              |

### Update

```cpp
void update(double current_ms, bool fade_in_finished, bool is_skipped);
```

Event sequence each frame:

1. When `fade_in_finished` becomes true for the first time, `gauge` and `bottom_characters` are started.
2. If `state` is known, it is forwarded to `bottom_characters`.
3. `update_score_animation()` advances the digit-roll animation (or snaps all values immediately when `is_skipped` is true).
4. When `bottom_characters.is_finished()` and `gauge->is_clear()`, `crown` is created.
5. When `gauge->is_finished()`, `score_delay` is set to `current_ms + 1883`.
6. When `score_delay` elapses, `fade_in_bottom` starts and `state` is read from `gauge`.
7. `crown`, `high_score_indicator`, `nameplate`, and `chara` are updated every frame.

#### Score animation detail

`update_score_animation` works through `update_list` in order. For each entry it calls `score_animator->next_score()` at ~60 fps (16.67 × 3 ms steps). When a field's animator finishes, a `don` sound plays, a 750 ms gap is inserted, `update_index` advances, and a new `ScoreAnimator` is created for the next field. `HighScoreIndicator` is created the first time `update_index > 0` and a new high score is detected.

### Draw

```cpp
void draw();
```

Renders in this order:

1. Clear/fail gradient background (clamped to 40% opacity).
2. Score area overlay and difficulty badge.
3. `bottom_characters` (1P only; hidden in 2P layout).
4. Judge labels (Good / OK / Bad / Max Combo / Drumroll).
5. `draw_score_info()` — per-judge digit counters.
6. `draw_total_score()` — score label and main score digits (hidden until `fade_in_finished`).
7. `crown->draw(crown_type)` if present.
8. `draw_modifiers()` — modifier icons (Doron, Abekobe, Kimagure, Detarame, speed multiplier).
9. `high_score_indicator->draw()` if present.
10. `chara->draw()` at the configured result character position.
11. `gauge->draw()`.
12. `nameplate->draw()` at the configured result nameplate position.
