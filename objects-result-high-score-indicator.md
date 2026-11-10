`HighScoreIndicator` is the wrapper for `high_score_indicator.lua`, the badge shown when a run beats the player's previous best. C++ only computes the score difference and passes it in; placement and animation are Lua's.

## Construction

```cpp
HighScoreIndicator() = default;
HighScoreIndicator(int old_score, int new_score, bool is_2p);
```

Computes `score_diff = new_score - old_score` and loads the `HighScoreIndicator` class with `(score_diff, is_2p)`. A negative difference is passed through as-is, so the script decides whether to show anything.

## Methods

```cpp
void update(double current_ms);
void draw();
```

Both call the matching Lua function. There is no finished query; the badge is drawn for as long as the script wants it.

## Who uses it

No C++ screen constructs `HighScoreIndicator`; [[objects-result-player|ResultPlayer]] preloads `high_score_indicator.lua` so the result player script can create it once the score is revealed. `ResultPlayer` also plays the `high_score_voice_<n>p` voice itself when the displayed score beats `prev_score`.

## Related

- [[objects-result-player|ResultPlayer]] owns the result panel and preloads the script.
- [[objects-result-score-animator|ScoreAnimator]] reveals the score that triggers the badge.
- [[objects-result-result-crown|ResultCrown]] is the other award graphic.
