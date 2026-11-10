The input calibration screen measures the player's drum latency and writes it back to `config.general.audio_offset`. It plays a fixed calibration chart on auto-play and compares each don hit with the note the auto-play just hit.

It inherits the `"game"` skin and screen from [[scenes-game|GameScreen]], and is reached from [[scenes-settings|settings]] with F1.

## InputCaliScreen

Inherits from `GameScreen`. Constructed with `"game"`.

### Members

| Member | Type | Description |
|---|---|---|
| `latencies` | `vector<double>` | Every sample, kept sorted after each hit |
| `average_latency` | `double` | Median of the samples |
| `average_latency_text` | `optional<OutlinedText>` | The current median, rebuilt after each hit |

`latencies` starts empty and `average_latency` stays `0.0` until the first hit. `NO_AUTOPLAY_HIT_YET` is a sentinel written into the player's `last_note_hit` so a hit before any note is ignored.

### Lifecycle

```cpp
InputCaliScreen();
Modifiers get_player_modifiers(PlayerNum pn) override;
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`get_player_modifiers()` takes the normal modifiers and forces `auto_play`, so the chart plays itself while the player drums along.

`on_screen_start()` points the session at `Songs/Calibration.tja` on difficulty 2 (Hard), runs `GameScreen::on_screen_start()`, then replaces the chart background with the `"TUTORIAL"` preset at 150 BPM, clears the samples and sets `players[0]->last_note_hit` to the sentinel.

`on_screen_end()` writes `average_latency * -1` into `config.general.audio_offset` — but only when at least one sample was collected, so leaving without drumming keeps the old offset — then calls the game end.

### Update

```cpp
std::optional<Screens> update() override;
```

The back key leaves immediately to `Screens::SETTINGS`.

Otherwise it delegates to `GameScreen::update()` and translates the result: `Screens::SONG_SELECT` (the chart ended) is swallowed so the loop keeps running, and `Screens::RESULT` (calibration finished) becomes `Screens::SETTINGS`.

On every left or right don press with a real `last_note_hit`, the latency is `last_note_hit - current_ms` — negative when the player hit early — and is appended to `latencies`. The list is sorted and the median taken (the mean of the two middle values for an even count). The text is rebuilt as `Average Latency: %.2f ms` with the sign flipped so it reads as the offset to apply.

### Draw

```cpp
void draw() override;
```

Draws a black clear, `background->draw_back()`, the lane at 232 × `screen_scale`, the median text centred near the bottom of the screen when a sample exists, `background->draw_fore()` and finally `draw_overlay()` (song info, skip counter, transitions, all-net icon).
