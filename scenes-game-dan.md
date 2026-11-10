The dan game screen plays a whole dan (ranking) course — up to three songs in a row — against shared exams and one shared gauge, then exits to [[scenes-dan-result|the dan result screen]]. It uses the `"game"` skin like the other gameplay screens and reuses [[scenes-game|GameScreen]]'s clock, audio, hit sounds and transitions.

## DanGameScreen

Inherits from `GameScreen`. Constructed with `"game"`.

### Members

| Member | Type | Description |
|---|---|---|
| `song_index` | `int` | Course song currently playing (0-based) |
| `total_notes` | `int` | Note count of the whole course, for the exam bars |
| `dan_color` | `int` | Course colour index from the dan box |
| `dan_gauge` | `optional<Gauge>` | Shared `Gauge::dan(...)`; created in `init_dan()`, once textures exist |
| `exam_failed` | `vector<bool>` | Per-exam failure flags |
| `exam_song_failed` | `vector<array<bool, 3>>` | Per-exam, per-song failure flags |
| `failed_out`, `failed_out_at` | `bool`, `double` | Course ended early and when |
| `dan_info_cache` | `optional<DanInfoCache>` | Per-frame exam display data |
| `between` | `DanBetween` | Inter-song card (`objects/game/dan_between.h`) |
| `draw_seq` | `optional<DanGameLua>` | Skin-side exam/gauge drawing, see [[objects-game-dan-game-lua]] |
| `song_stats`, `song_note_counts` | vectors | Per-song tallies and note counts |
| `prev_good`, `prev_ok`, `prev_bad`, `prev_drumroll`, `prev_score` | `int` | Cumulative totals before the current song |
| `song_max_combo` | `int` | Best combo of the current song |
| `current_song_title` | `string` | Localised title of the current song |

`DanExamInfo` is one exam's display state: `progress`, `bar_width`, `counter_value`, `red_value`, `bar_texture` (`exam_red` / `exam_gold` / `exam_max`), `bar_state`, the three `song_state`s, `exam_type`, `exam_range`, `gothrough`, `song_count`, and per-song `song_value` / `song_progress`. `DanInfoCache` holds `remaining_notes` plus a `vector<DanExamInfo>`.

### Lifecycle

```cpp
DanGameScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
Modifiers get_player_modifiers(PlayerNum pn) override;
```

`on_screen_start()` resets playback and sets `start_delay` to 4000 ms (the inter-song card), resets `song_index` and the cumulative counters, reads `JudgePos` and the TJA field width, then calls `init_dan()` and `load_hitsounds()`. It builds the opening transition with `set_dan(dan_color, title)`, creates a `ResultTransition(PlayerNum::DAN)` and an all-net icon.

`get_player_modifiers()` clears the kusudama flag: a dan course has no kusudama notes.

### Course setup

```cpp
void init_dan();
void change_song();
void begin_song_presentation(const DanSongEntry& entry, int song_number);
```

`init_dan()` truncates a course longer than three songs (logging a warning), counts the notes of every song into `song_note_counts` and `total_notes`, resets the failure state, and creates the shared `Gauge::dan(selected_dan, total_notes, player_num)`. It parses the first song, builds the single `Player` with `set_is_dan(true)` and its own gauge replaced by `dan_gauge`, initialises the skip row, creates the `"DAN"` background and the `DanGameLua` sequence, and starts the first song presentation.

`change_song()` stops the audio, parses the next entry, reloads the player for its difficulty (`reload_for_dan()`), re-points it at `dan_gauge`, re-initialises the skip row and presents the song.

`begin_song_presentation()` builds `SongInfo` from the parsed metadata, starts `DanBetween` and resets the clock with `DanBetween::SONG_OPEN_MS` of opening delay, so the next chart starts when the card is gone.

### Exams

```cpp
Exam exam_for(const Exam& exam, int song_idx) const;
int get_exam_progress(const Exam& exam);
int get_exam_progress_song(const Exam& exam, int song_idx);
DanInfoCache calculate_dan_info();
void check_exam_failures(bool course_finished = false, bool song_finished = false);
static int exam_tier(const Exam& exam, int value);
```

`exam_for()` resolves the exam as judged for a song (`-1` = course-wide), turning the `GOLD_FULL` marker into a concrete gold value: 1 for "less" ranges, 100 for the gauge, the song's note count for perfect/hit/combo, and the red value otherwise (no gold tier for score or drumroll).

`get_exam_progress()` returns the course-wide value for the exam's type (`gauge`, `judgeperfect`, `judgegood`, `judgebad`, `hit`, `score`, `combo`, `renda`); `get_exam_progress_song()` returns the same for one song, using the finished-song tallies or the live player minus the previous songs' totals.

`calculate_dan_info()` rebuilds the display data every frame: the progress fraction (inverted for "less" ranges), the counter value, the bar width and texture, the bar state, and for per-song exams the three song values, progress and states. `remaining_notes` drives the bar state's near-end and just-before-end warnings.

`check_exam_failures()` marks an exam failed as soon as a "less" exam uses up its allowance, and a "more" exam at the course or song boundary. It plays `exam_failed` or `dan_failed` and records the per-song failure.

`exam_tier()` maps a value to 0 (failed), 1 (red) or 2 (gold).

### Ending and verdict

```cpp
void trigger_fail_out(double current_ms);
void save_song_score(DanResultSong& song_res);
void save_result_data(bool all_failed);
void fill_unplayed_songs();
void push_dan_state();
```

`trigger_fail_out()` stops the audio, movie and card, records the current song if it has not been stored, and writes the result data with `all_failed` set when the course did not reach its last song.

`save_song_score()` saves one song's `Score` (crown from the ok/bad counts and the fail-out flag, rank from the score) locally and submits it online unless gen3 scoring applies.

`save_result_data()` copies the course identity and totals into `SessionData::dan_result_data`, converts every cached exam into a `DanResultExam` with its tier, resolves the missing per-song gold borders, fills the songs that were never played (`fill_unplayed_songs()`), and derives `odai_result`: 0 for a failed course (or a skip), 1–3 for a red pass, 4–6 for a gold pass, with the exact value depending on bad and ok counts.

`push_dan_state()` hands the skin's background a Lua table with `dan_color`, `dan_title`, `song_index`, `song_count`, `total_notes`, `remaining_notes`, `gauge`, `gauge_max` and one row per exam (`type`, `range`, `red`, `gold`, per-song `song_red`/`song_gold`, `value`, `progress`, `bar`, `failed`) through `background->handle_dan()`.

### Update

```cpp
std::optional<Screens> update() override;
```

Per frame: the all-net icon, the opening transition, the inter-song card, the clock; then the song starts once the transition is over and the card allows it; the background and drift resync follow. While not failed out it updates the player, tracks `song_max_combo`, updates `SongInfo`, polls the skip row, recalculates the exam cache, checks failures and pushes the state.

`Screens::DAN_RESULT` is returned when the result transition is over and its `dan_transition` voice has finished.

At the end of each song it checks the exams for that boundary. If an exam failed and this is not the last song, the course fails out immediately. Otherwise it saves the song, clears the player's input log (each song is submitted with its own inputs) and either finishes the course (saving the result, spawning the ending animation, then starting the transition after 2800 ms when skipped or 8533.34 ms) or waits for the song's audio to end (capped at 20 s of tail), rolls the counters into `prev_*`, advances `song_index` and calls `change_song()`.

The back key returns `Screens::DAN_SELECT`; the restart key rebuilds the whole course from `init_dan()`.

### Draw

```cpp
void draw() override;
```

1. `background->draw_back()`.
2. `draw_seq->draw(cache, exam_failed, song_index, dan_color, dan_rank, frame_ms)` — the skin's exam rows and course header.
3. `dan_gauge->draw()`, then `background->draw_gauge(PlayerNum::P1)`.
4. The single lane at 184 × `screen_scale`.
5. `between.draw(184 × screen_scale)` — the inter-song card.
6. `background->draw_fore()`, then `draw_overlay()`.

The exam rows, gauge and inter-song card are drawn by the skin's Lua; the screen only computes the values.
