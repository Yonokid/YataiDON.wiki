`ScoreAnimator` produces the digit-roll count-up used on the result screen. It is plain C++ (no Lua) and is driven by [[objects-result-player|ResultPlayer]], one animator per result field.

## Construction

```cpp
ScoreAnimator(int target);
```

Converts `max(target, 0)` to a string to get the digit count, fills `current_score_list` with `{digit, counter}` pairs all at zero, and points `digit_index` at the last (least significant) digit. `is_finished` starts false.

## Members

| Member | Type | Description |
|---|---|---|
| `target_score` | `string` | Target value as text |
| `current_score_list` | `vector<pair<int,int>>` | Per-digit current value and tick counter |
| `digit_index` | `int` | Digit being counted, `-1` once all are locked |
| `is_finished` | `bool` | Set on the call after the last digit locks |

## next_score

```cpp
std::string next_score();
```

Each call advances the counter by one step:

- If `digit_index == -1`, marks `is_finished` and returns the final value.
- Otherwise, while `digit_index != -1`: if the current digit's counter is below 9, increment it and roll the digit by one, then stop; if it has reached 9, snap that digit to its target, move to the next more significant digit and continue.

The result is rebuilt from the per-digit values. A still-zero value returns a zero-padded string whose length shrinks as digits lock (`"000"`, `"00"`, …); once the value is non-zero it is returned as a plain integer string, so leading zeros are suppressed.

## Use in ResultPlayer

[[objects-result-player|ResultPlayer]] calls `next_score()` every `16.67 * 3` ms while a field is counting. A value change plays `num_up`; when `is_finished` becomes true it plays `don`, waits 750 ms, and creates a new animator for the next field. Fields are counted in the order `good`, `ok`, `bad`, `total_drumroll`, `max_combo`, `score`. With `count_up_instant` set, the animator is bypassed and whole values are assigned at fixed intervals instead.

## Related

- [[objects-result-player|ResultPlayer]] owns the animators and the field order.
- [[objects-result-high-score-indicator|HighScoreIndicator]] reacts to the revealed score.
