`ScoreHistory` is the score panel that appears under an open [[objects-song-select-box-song|SongBox]] after a few seconds. It is a Lua object (`Scripts/score_history.lua`): the engine passes the saved scores and the online ranking request, the skin draws the panel.

## Construction

```cpp
ScoreHistory(const std::array<std::optional<Score>, 5>& scores,
             const std::array<std::string, 5>& hashes,
             double current_ms);
```

- builds a Lua array of the difficulties that actually have a score, each entry `{diff, score, good, ok, bad, drumroll}`;
- passes the current score method as `is_shinuchi` (`ScoreMethod::SHINUCHI` vs normal);
- picks the charts used for the online ranking: every difficulty that has both a score and a hash. When nothing is scored it picks the highest non-Ura one with a hash, or Ura if that is the only chart.

The object is created lazily by `SongBox::update()` once all chart hashes exist, and dropped by `reset()` / `close_box()`.

## Methods

```cpp
void update(double current_ms);
void draw(double open_ms);
```

`update()` fetches the leaderboards of the chosen charts one at a time. As each arrives it calls the module's `set_ranking` with `{diff, entries}`, where `entries` is up to three `{name, score}` rows, then calls the module's `update` with the frame time. `draw(open_ms)` calls the module's `draw` with the milliseconds since the box opened; the skin decides when to show the panel (PyTaikoGreen and Simple wait 3000 ms). PyTaikoGreen cycles through each ranking board and the personal best every 5 s; Nijiiro shows the Oni and Ura best scores, alternating when both are played.

## When it is drawn

`SongBox::draw_score_history()` — reached through `Navigator::draw_score_history()` — only draws once the yellow box is fully open; the open-time delay is left to the skin.

The module receives no layout from the engine: positions and fonts are entirely the skin's. See [[scenes-song-select]] for the screen and [[objects-song-select-box-song]] for the owner.
