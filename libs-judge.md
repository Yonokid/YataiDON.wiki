`libs/judge.h` / `judge.cpp` own the gameplay rules: when a hit counts, what it scores, how the soul gauge moves, and how branches and drumrolls behave. `Player` derives from `JudgeCore` and overrides the `on_*` hooks to draw what happened; the judge itself draws nothing.

## Hit windows

`namespace Timing`, in milliseconds:

| Constant | Value | Used for |
|----------|-------|----------|
| `GOOD` | 25.025 | Perfect window on Hard, Oni, Ura |
| `OK` | 75.075 | Good window on Hard and above |
| `BAD` | 108.4417 | Bad window on Hard and above |
| `GOOD_EASY` | 41.708 | Perfect window on Easy and Normal |
| `OK_EASY` | 108.4417 | Good window on Easy and Normal |
| `BAD_EASY` | 125.125 | Bad window on Easy and Normal |

`difficulty <= 1` (Easy, Normal) uses the `_EASY` values; everything else uses the standard ones. A note is judged on the **first** drum input in its window:

| Position of the input | Result |
|-----------------------|--------|
| `|t - hit| <= good` | `Judgments::GOOD` |
| `|t - hit| <= ok` | `Judgments::OK` |
| `|t - hit| <= bad` | `Judgments::BAD`, combo resets, the note is consumed |
| later than `bad` | handled as a miss by the next `begin_frame()`: `BAD`, combo resets |
| before the next note's `ok` window | the skipped note is given `BAD` early, so a fast roll cannot hit both |

Inputs in the wrong lane are ignored. `Modifiers::auto_play` skips the skip-ahead logic and the offset recording.

## Input log

```cpp
enum class InputLogType { KAT_L = 0, DON_L = 1, DON_R = 2, KAT_R = 3 };
using InputLog = std::vector<std::pair<double, InputLogType>>;
DrumType drum_of(InputLogType type);
```

`InputLog` is a `(time_ms, side)` list, which is what a replay's `ReplayData::input_log` holds and what the AI battle uses.

## Lane geometry

`namespace Lane`, defined for a 720p screen and scaled by the caller:

```cpp
constexpr float TRAVEL_DISTANCE = 948.0f;
constexpr int NOTE_HALF_W = 64;
constexpr float JUDGE_X = 414.0f;
```

## Judge parameters

```cpp
struct JudgeParams {
    int start_delay = 0;
    int parse_player = 0;                    // TJAParser player_num
    std::optional<double> audio_end_ms;
    bool dan = false;                        // combo and gauge carry across dan songs
};
```

`Player::judge_params()` fills this for score submission (`libs/network`). `dan` marks that combo and gauge carry across a dan course, so `max_combo` and the crown are not per song.

## Preparing a chart

```cpp
void compute_load_time(Note& note, ScrollType scroll_type, const TempoMap& tempo_map);
bool note_unplayable(const Note& note, ScrollType scroll_type, std::optional<double> audio_end_ms);
void prepare_chart(NoteList& notes, std::deque<NoteList>& branch_m, std::deque<NoteList>& branch_e,
                   std::deque<NoteList>& branch_n, const Modifiers& modifiers,
                   std::optional<double> audio_end_ms);
bool is_judge_timeline_entry(const TimelineObject& entry);
```

`prepare_chart()` applies the modifiers to the main list and every branch section, drops notes that start after the audio ends (`note_unplayable()`, skipped for `NMSCROLL`), and computes each note's `load_ms`/`unload_ms` with `compute_load_time()`. A `TAIL` inherits its head's `load_ms`, and the head's `unload_ms` is extended to the tail, so a drumroll stays on screen as one object. Notes are drawn and unloaded on those two times, so this is what makes scroll speed, BPM changes and sudden-appearance notes work.

`is_judge_timeline_entry()` filters the timeline down to the entries the judge cares about: `#BRANCHSTART` (`branch_params`) and `#SECTION` (`section_reset`); BPM, judge-position, gogo-time, lyric and camera entries are ignored.

## Gauge

```cpp
GaugeCore(int total_notes, int difficulty, int level);
static GaugeCore dan(const std::vector<std::pair<int, int>>& songs, int total_notes);

void add_good();  void add_ok();  void add_bad();  void set_fraction(double fraction);
bool get_is_clear() const;  bool get_is_rainbow() const;  bool is_dan() const;
float get_length() const;   int get_percent() const;
```

The gauge is 10000 points. Each difficulty/star pair has a row in a fixed table with a `soul_percent`, an OK multiplier and a BAD multiplier:

```
good_points = 1'000'000 / (total_notes * soul_percent)
ok_points   = good_points * ok_multiplier
bad_points  = good_points * bad_multiplier      // negative
```

`soul_percent` scales how many points a perfect hit is worth (a lower value means more points per note); OK is worth less than a perfect and BAD takes points away. Points are clamped to `[0, 10000]`. The clear line is 6000 for Easy, 7000 for Normal/Hard and 8000 for Oni; a full bar is a rainbow clear. A dan gauge uses `GaugeCore::dan()`, which combines each song's row (harmonically for `soul_percent`, averaged for the multipliers) and sets the clear line to a full bar.

`set_fraction(0..1)` sets the bar directly (used when seeking in practice).

## `JudgeCore`

```cpp
JudgeCore(int difficulty, Modifiers modifiers, bool gen3, bool is_2p = false);

void load_chart(const NoteList& notes, std::deque<NoteList> branch_m, std::deque<NoteList> branch_e,
                std::deque<NoteList> branch_n, std::map<int, CourseData>& course_data,
                std::optional<double> audio_end_ms);
void begin_frame(double ms_from_start);
void check_note(double ms_from_start, DrumType drum_type, double current_ms);
void end_frame(double ms_from_start);

JudgeResult result() const;
int judge_gauge_notes() const;  int judge_gauge_stars() const;  double judge_end_ms() const;
```

`load_chart()` sorts the notes into `don_notes`, `kat_notes` (DON/KAT and their long variants) and `other_notes` (drumroll heads, balloons, kusudama, tails), records `chart_end_ms`, builds the judge timeline, and creates the `GaugeCore` from the judgeable note count and the chart's star level. A star level of 0 is treated as Oni 10.

`begin_frame()` advances the note manager (misses and roll/balloon state) and the timeline; `check_note()` judges one input; `end_frame()` evaluates a pending branch.

`JudgeResult` is the summary handed to the result screen: `score`, `good`, `ok`, `bad`, `max_combo`, `drumroll`, `cleared`, `rainbow`.

## Score

| Event | Score |
|-------|-------|
| `GOOD` | `base_score` |
| `OK` | `10 * floor(base_score / 2 / 10)` |
| `BAD` / miss | 0, combo resets |
| Drumroll, balloon or kusudama hit | 100 each, and they count in `total_drumroll`, not in the combo |
| Every 100 combo, gen3 only | +10000 |

With the **shinuchi** score method, `base_score = calculate_base_score(notes)` (`parsers/tja.h`), which weights note count, drumroll length and balloon hits. With **gen3**, `base_score` comes from the chart's `#SCOREINIT` and `#SCOREDIFF` and grows with the combo: `scoreinit` up to combo 9, then `+1×scorediff` for 10–29, `+2` for 30–49, `+4` for 50–99 and `+8` from 100. A chart without a usable `#SCOREINIT` logs a warning and falls back to shinuchi.

`Modifiers::auto_play` still judges every note, but does not record hit offsets (`hit_offset_sum_ms` / `hit_offset_count`).

## Branches

`#BRANCHSTART p,r/e,m` opens a branch section. The judge accumulates perfect ratio (`p`) or drumroll count (`r`) and decides when the next section's first note reaches `load_ms`: `count >= master` takes `MASTER`, `count >= expert` takes `EXPERT`, otherwise `NORMAL`. The chosen section is merged into the live note lists (`merge_branch_section()`), the other two are dropped. `branch_history` records each choice, so a replay or practice seek takes the same branches; the `on_branch_merged()` hook tells the scene which section was taken.

## Drumrolls, balloons and kusudama

`play_note_manager()` drives the state machine: a `ROLL_HEAD` sets `is_drumroll`, a `BALLOON_HEAD`/`KUSUDAMA` sets `is_balloon` (calling `on_balloon_start()`), and a `TAIL` clears both. While a drumroll is active every input is a drumroll hit (`check_drumroll()`); while a balloon is active only DON inputs count (`check_balloon()`), and the balloon pops when its `count` is reached. A kusudama is a two-player balloon: both judges share a hit count keyed on the note's hit time, and in 2P both notes are cleared when the shared count is reached.

## Hooks

`JudgeCore` is meant to be subclassed. All hooks do nothing here:

```cpp
virtual void on_judgment(const Note& note, Judgments judgment, std::optional<DrumType> hit_drum);
virtual void on_note_correct(const Note& note, double current_ms);
virtual void on_score_popup(int amount, bool tick);
virtual void on_drumroll_hit(DrumType drum_type, double current_ms);
virtual void on_balloon_hit(const Note& balloon, double current_ms, bool popped);
virtual void on_balloon_start();
virtual void on_balloon_missed();
virtual void on_kusudama_hit(JudgeCore* owner, const Note& balloon, double current_ms, bool popped);
virtual void on_branch_merged(BranchDifficulty chosen, const std::deque<Note>& notes, const NoteList& section);
virtual JudgeCore* judge_partner();   // the other lane in 2P, for kusudama
```

`on_judgment()` gets an empty `hit_drum` for a note that passed unhit, so a missed note and a late hit are distinguishable. `Player` ([[objects-game-player|objects-game-player]]) overrides these to update counters, effects and the combo display.

## Practice seeking

`seek_judge(resume_time)` is protected and used by practice mode: it replays the timeline up to the resume point, drops notes before it (1 ms tolerance) and sets `resume_filter_ms`, which `merge_branch_section()` also applies to later branch merges.
