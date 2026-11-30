`ResultPlayer` is one player's result panel: the character, nameplate, the count-up score rows and the gauge, all drawn by `result_player.lua`. It is used by [[scenes-result|ResultScreen]] (one instance) and [[scenes-result-2p|Result2PScreen]] (one per seat), and also by the AI result screen.

## CrownType

Defined in `result_crown.h` and computed from the session result:

| Value | Condition |
|---|---|
| `CROWN_DFC` (2) | `ok == 0` and `bad == 0` |
| `CROWN_FC` (1) | `bad == 0` (but not DFC) |
| `CROWN_CLEAR` (0) | `bad > 0` |

## Construction

```cpp
ResultPlayer() = default;
ResultPlayer(PlayerNum player_num, bool has_2p, bool is_2p);
```

The constructor reads the seat's `PlayerData` and `SessionData::result_data` and:

- Builds the `Chara3D` with the saved colours and face, playing `DON_RESULT_IN` into `DON_RESULT_LOOP`.
- Builds the `Nameplate`.
- Builds `update_list`, the count-up order: `good`, `ok`, `bad`, `total_drumroll`, `max_combo`, `score`.
- Starts a `ScoreAnimator` on the first field (`good`).
- Computes `CrownType` and `score_diff = max(0, score - prev_score)`.
- Preloads the Lua classes `Gauge`, `BottomCharacters`, `ResultCrown`, `ResultCrownMessage`, `ResultBasin`, `ResultRanking` and `HighScoreIndicator` when their scripts exist.
- Loads the `ResultPlayer` class with `(int(player_num), is_2p, has_2p, gauge_length, difficulty, difficulty, crown_type, score_diff, is_shinuchi, display, inverse, random, speed)`.
- Reads the optional count-up knobs `count_up_instant`, `count_up_row_ms`, `count_up_score_ms`, `count_up_row_sound`, `count_up_score_sound` and `count_up_sound_1p_only`.

`selected_difficulty` is passed twice in the same call; the arguments also include the gauge length, the crown type, the score difference, the shinuchi flag and the four modifier flags (`display`, `inverse`, `random`, `speed`).

## Lua functions

| C++ method | Lua function | Arguments |
|---|---|---|
| `update` | `update` | current time, fade-in done, score, good, ok, bad, max combo, drumroll, skipped |
| `draw` | `draw` | — |
| `draw` | `draw_front` | — (after the character) |
| `draw` | `draw_gauge` | — |
| `draw` | `chara_pos(x, y)` | receives the default position, returns x, y, scale |
| `draw` | `chara_mirror` | returns bool |
| `draw` | `nameplate_pos` | returns x, y, fade |
| `draw_song_info` | `draw_song_info` | table `{title, subtitle, number}` |

## Count-up

```cpp
void update(double current_ms, bool fade_in_finished, bool is_skipped);
```

The count-up starts when Lua sets `fade_in_started`; the timestamp is stored in `score_delay`. Then, per field:

- **Skipped** (`is_skipped`): every remaining field is written at once.
- **Instant** (`count_up_instant`): one field per `count_up_row_ms` (default `416.667`), the last one after `count_up_score_ms` (default `833.333`), each with its sound.
- **Animated**: `ScoreAnimator::next_score()` is called every `16.67 * 3` ms. A changed value plays `num_up`; finishing a field plays `don`, waits 750 ms, then starts a new animator for the next field.

`rows_done_ms` records when the last field finished. Once the score is displayed and it beats `prev_score`, `high_score_voice_<n>p` plays once.

```cpp
double reveal_end_ms();
```
Returns the Lua `reveal_end_ms` when it is positive, otherwise `rows_done_ms`. The result screen uses it to enable skipping and auto-advance.

## Medals

When the score was submitted and the player is logged in, the constructor records `network.medal_seat(seat).submitted`. `update_medals()` waits until that many claims have resolved; if the latest answered claim is this song's and paid something, it sets the Lua table `medals = { add, daily, weekly, monthly, month, total }` once (`daily`/`weekly`/`monthly` say which bonus was included; `month` is the local calendar month, 1-12; `total` is the balance after this claim). A failed or offline claim sets nothing. Once the crown has shown, the Nijiiro skin opens the Don medal counter from it: a panel in the current season's colour that counts from `total - add` to `total`, shows `+add`, and closes about a second later.

## Ranking

When the score was submitted and the player has a name, `update_ranking()` fetches `network.song_leaderboard(song_hash)` once, inserts or updates the player's own entry, sorts by score and exposes the top three to Lua as `ranking = { entries = {...}, rank_in = n }` (`rank_in` is `-1` when the player is not in the top three). Lua decides how to draw it. PyTaikoGreen fades its ranking panel out after 5 s.

## Character and nameplate

`update()` plays the outcome once Lua sets `chara_reveal` (when the crown or the fail message appears): `DON_RESULT_FULL` for a full combo, `DON_RESULT_CLEAR` for a clear, `DON_RESULT_PERCIOUS` for a near miss (failed with at least half the gauge) and `DON_RESULT_FAILURE` otherwise (`DON_RESULT2P_FAILURE` on the 2P panel), each followed by its `_LOOP`. `hide_stage()` sets `hide_stage = true` in Lua, which the AI result screen uses to clear the stage for its own board.

`draw()` calls the Lua `draw` first, then draws the character at `tex.chara_xy("result")` — offset down by half the screen height on the 2P panel — overridden by `chara_pos` when present. PyTaikoGreen uses it to fly the Don in from the left during `DON_RESULT_IN`, on the same arc as the reward shop. It then calls `draw_front`, `draw_gauge`, and finally draws the nameplate at `tex.nameplate_xy(is_2p ? "result_2p" : "result", "result")`, overridden by `nameplate_pos`.

## Related

- [[scenes-result|Result screen]] and [[scenes-result-2p|Result 2P screen]] own the instances.
- [[objects-result-gauge|Result gauge]] explains the gauge drawn by `draw_gauge`.
- [[objects-result-score-animator|ScoreAnimator]] drives the digit roll.
- [[objects-result-fade-in|FadeIn]] gates the start of the count-up.
