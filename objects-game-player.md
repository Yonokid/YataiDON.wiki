`Player` is the gameplay unit for one lane. It owns the note queues, the lane textures and every gameplay UI element,
while judgment windows, scoring and branch selection live in its base class `JudgeCore` ([[libs-judge|JudgeCore]]).
Most of the UI is drawn by skin Lua objects; `Player` keeps the timing and calls them. One instance per lane, created
by [[scenes-game|GameScreen]] and its subclasses ([[scenes-game-2p|Game2PScreen]], [[scenes-game-dan|DanGameScreen]],
the AI battle screen); [[scenes-game-practice|PracticeScreen]] uses a `PracticePlayer` subclass that overrides
`handle_input` and `spawn_hit_effects`.

## Timing namespace

Defined in `libs/judge.h`; used by `JudgeCore::check_note()`.

| Constant    | Value (ms) | Description                       |
| ----------- | ---------- | --------------------------------- |
| `GOOD`      | 25.025     | Good window for Hard / Oni        |
| `OK`        | 75.075     | Ok window for Hard / Oni          |
| `BAD`       | 108.442    | Bad window (miss) for Hard / Oni  |
| `GOOD_EASY` | 41.708     | Good window for Easy / Normal     |
| `OK_EASY`   | 108.442    | Ok window for Easy / Normal       |
| `BAD_EASY`  | 125.125    | Bad window (miss) for Easy / Normal |

## JudgePos namespace

The judgment line in virtual pixels: `X` and `Y` are `float`s that start at `0` and are set by the scene from the
`game_judge_pos` skin config before the first `Player` is built. `scroll_distance()` returns
`tex.screen_width + 82 * tex.screen_scale - JudgePos::X`, the note travel length.

## Construction

```cpp
Player(std::optional<SongParser>& parser_ref, PlayerNum player_num_param, int difficulty_param, bool is_2p_param,
       const Modifiers& modifiers_param, std::string score_method_param = global_data.config->general.score_method);
```

Builds `Combo` and `ScoreCounter` first, loads the lane and note textures plus the modifier badges, creates the
`Chara3D` and `Nameplate` from the saved `PlayerData`, then `reset_chart()` builds the queues, the visual note list,
the timeline and the gauge. `JudgeCounter` exists only when `general.judge_counter` is on and the lane is not 2P;
`BranchIndicator` only for a branching course.

## Public members

| Member            | Type                              | Description                                              |
| ----------------- | --------------------------------- | -------------------------------------------------------- |
| `end_time`        | `double`                          | Last judgeable note of the chart in ms                   |
| `bpm`             | `float`                           | Current BPM, updated by `#BPMCHANGE`                     |
| `player_num`      | `PlayerNum`                       | `P1`, `P2`, `AI`, ...                                    |
| `input_player`    | `PlayerNum`                       | Whose drums play this lane; `ALL` after `allow_papamama()`|
| `last_note_hit`   | `double`                          | Frame time of the most recent note hit                   |
| `input_log`       | `InputLog`                        | `(ms, InputLogType)` of every physical hit, for replays   |
| `judge_counter`   | `optional<JudgeCounter>`          | GOOD/OK/BAD/drumroll tally, drawn by `judge_counter.lua`  |
| `gauge`           | `optional<Gauge>`                 | This lane's gauge, recreated by `reset_chart()`           |
| `dan_gauge`       | `Gauge*`                          | Shared dan gauge, set by `DanGameScreen`                  |
| `bg_hook`         | `Background*`                     | Background passed to `update()`, used for notifications   |
| `kusudama_partner`| `Player*`                         | The other lane in 2P; shares kusudama hits                |
| `synchro_art` / `partner_times` / `big_times` | `optional<array<SynchroArt, 2>>`, `unordered_set<long long>` | 2P synchro pair textures and the note times that trigger them |
| `autoplay_judge`  | `function<Judgments(const Note&)>`| Optional override of what autoplay lands each note        |
| `on_note_judged`  | `function<void(const Note&, Judgments)>` | Called after every note judgment ([[scenes-enso-battle]]) |

Visibility flags used by other scenes: `hide_gauge`, `hide_gogo_flame`, `hide_score_counter`, `hide_ending_anim`,
`skip_ending_anim` (no clear/FC/fail animation at all, so its sounds and voice don't play either), `hide_judgment` (no ring,
flash or text over the judge circle),
`rainbow_arc` (AI battle's angled arc, no gauge hit effect), `fade_arc` (the arc's note fades out; see [[objects-game-note-arc]]).
`use_lane_cover(name)` swaps the lane cover for `lane/<name>` when the skin has it (battle mode's red/teal covers).

## State inherited from JudgeCore

| Member                    | Type                            | Description                                    |
| ------------------------- | ------------------------------- | ---------------------------------------------- |
| `good_count`/`ok_count`/`bad_count` | `int`                  | Judgment tallies                               |
| `combo` / `max_combo` / `score` | `int`                     | Current streak, best streak, score             |
| `total_drumroll`          | `int`                           | Drumroll, balloon and kusudama hits            |
| `base_score`/`score_init`/`score_diff` | `int`             | Per-note score values (see below)              |
| `note_judgments` / `roll_hits` | `unordered_map<int, ...>`  | Judgment per note index and hits per head index, for the server replay |
| `hit_offset_sum_ms`/`hit_offset_count` | `double`/`int`     | Timing offsets for the result screen           |
| `branch_history`          | `vector<BranchDifficulty>`      | Branch decisions, replayed by the server check |
| `judgeable_note_count` / `gauge_stars` | `int`           | Notes counted for the gauge and crown, course level |

## Note queues

| Member             | Type                     | Description                                             |
| ------------------ | ------------------------ | ------------------------------------------------------- |
| `don_notes`        | `deque<Note>`            | DON notes waiting to be judged, by hit time              |
| `kat_notes`        | `deque<Note>`            | KAT notes waiting to be judged                           |
| `other_notes`      | `deque<Note>`            | Roll, balloon and kusudama heads plus their tails        |
| `branch_m/e/n`     | `deque<NoteList>`        | Unmerged Master / Expert / Normal branch sections        |
| `judge_timeline`   | `deque<TimelineObject>`  | `#SECTION` and `#BRANCHSTART` entries only               |
| `barlines`         | `deque<Note>`            | Bar lines currently on screen                            |
| `draw_note_list`   | `deque<Note>`            | Visual notes not yet loaded, sorted by `load_ms`         |
| `draw_note_buffer` | `vector<Note>`           | Visual notes on screen, sorted by note index             |
| `timeline`         | `deque<TimelineObject>`  | Visual entries (`#BPMCHANGE`, `#GOGOTIME`, ...)          |
| `timeline_buffer`  | `vector<TimelineObject>` | Timeline entries due this frame                          |

## Judgment and scoring

`JudgeCore::begin_frame()` runs the note manager: a note whose hit time plus the bad window has passed is a BAD miss
(combo reset), and roll/balloon heads open or close their section. `check_note()` then applies the windows:

| Result | Condition                              | Score                             |
| ------ | -------------------------------------- | --------------------------------- |
| GOOD   | `abs(ms - hit_ms) <= GOOD`             | `base_score`                      |
| OK     | inside `OK` but outside `GOOD`         | `10 * floor(base_score / 2 / 10)` |
| BAD    | inside `BAD` but outside `OK`          | 0, combo reset                    |

A hit that lands closer to the *next* note of the same lane than to the current one (past the ok window) gives up on
the current note: it is scored BAD and removed before the new note is judged.

Drumroll, balloon and kusudama hits are worth 100 each. With `#GEN3` scoring `base_score` grows with combo
(`score_init + n * score_diff` at combo 10/30/50/100), every 100 combo adds 10000 and a burst balloon adds 5000.
Otherwise `base_score` comes from `calculate_base_score()` over all notes.

## Branch logic

`#BRANCHSTART p,e,m` / `r,e,m` opens a branch section; the condition window ends when the first note of the next
section loads. While it is open `branch_p_count` gains 1 per GOOD and 0.5 per OK, `branch_r_count` counts drumroll
hits and `branch_note_count` counts judged notes. `evaluate_branch()` then picks Expert when `e <= count < m`, Master
when `count >= m`, Normal otherwise. The taken section is merged into the note queues and the visual lists
(`on_branch_merged`), the other two are dropped, and `BranchIndicator` animates the change. `branch_history` lets a
replay or the server check reproduce the same path.

## UI ownership

| Member                | Class                                                  | Drawn by                     |
| --------------------- | ------------------------------------------------------ | ---------------------------- |
| `combo_display`       | `Combo`                                                | `game/combo.lua`             |
| `score_counter`       | `ScoreCounter`                                         | `game/score_counter.lua`     |
| `judge_counter`       | `JudgeCounter`                                         | `game/judge_counter.lua`     |
| `gauge` / `dan_gauge` | `Gauge`                                                | `game/gauge.lua`             |
| `draw_judge_list`     | `Judgment`                                             | C++, `hit_effect/*` textures |
| `draw_arc_list`       | `NoteArc`                                              | `game/note_arc.lua`          |
| `draw_drum_hit_list`  | `DrumHitEffect`                                        | C++                          |
| `lane_hit_effect`     | `LaneHitEffect`                                        | C++                          |
| `gauge_hit_effect`    | `GaugeHitEffect`                                       | C++                          |
| `drumroll_counter`    | `DrumrollCounter`                                      | C++ animations + Lua draw    |
| `balloon_counter`     | `BalloonCounter`                                       | C++                          |
| `kusudama_counter`    | `KusudamaCounter`                                      | `game/kusudama_counter.lua`  |
| `combo_announce`      | `ComboAnnounce`                                        | `game/combo_announce.lua`    |
| `gogo_time`           | `GogoTime`                                             | C++, `gogo_time/*` textures  |
| `fireworks`           | `Fireworks`                                            | C++, `gogo_time/explosion`   |
| `branch_indicator`    | `BranchIndicator`                                      | C++, `branch/*` textures     |
| `ending_anim`         | `variant<FailAnimation, ClearAnimation, FCAnimation>`   | `game/*_animation.lua`       |
| `papamama_popup`      | `PapamamaPopup`                                        | `game/papamama.lua`          |
| `current_lyric`       | `OutlinedText`                                         | C++                          |
| `chara` / `nameplate` | `Chara3D` / `Nameplate`                                | C++ / C++ (skin models)      |

A kusudama that times out plays `kusudama_fail` and a voice: `kusudama_fail_voice` alone, or `kusudama_fail_voice_1p` and `kusudama_fail_voice_2p` when two players share it.

The Don is a [[objects-global-chara-3d|Chara3D]] built from the saved `PlayerData`; the plate is a
[[objects-global-nameplate|Nameplate]] placed at `game_p1` / `game_p2`.

## Public methods

```cpp
void update(double ms_from_start, double current_ms, std::optional<Background>& background);
void draw(double ms_from_start, float x, float y);
void draw_practice(double ms_from_start, float x, float y, bool draw_notes_on);
void draw_overlays(float y);
void draw_lane_cover(float y);
void draw_lyric(float y);
void draw_stage_chara(float scale = 1.0f);
void draw_arcs();
void draw_shared_kusudama();
```

`update()` runs the note manager, updates every UI object and the `Chara3D`, drains the timeline, then `end_frame()`
evaluates an open branch. While a gauge exists it also pushes `handle_gauge`, `handle_gogo`, `handle_score` and
`handle_miss_streak` to the background. `draw()` paints one lane: background, branch indicator, gauge, judgment
circle, go-go flame, lane hit effect, fireworks, lane cover, the judgment effects around the notes (scissored to the
playfield), then `draw_overlays()`. `x` is unused; horizontal positions come from the skin config. `draw_practice()`
skips the gauge, the drum and the song timer and can hide the notes. `draw_overlays()` draws the drum, ending
animation, hit effects, arcs, score counter, combo, combo announce, player icon, difficulty mark and course name,
modifier badges, judge counter, nameplate or auto icon, the balloon Don (shown from the first hit until the success or failure animation ends), the counters and the lyric.
The drum and its hit flashes, score counter, combo, icons, difficulty mark, course name, modifiers, auto icon and
nameplate are drawn at `y` plus `game_lane_panel_offset.y`, so a skin can lift that panel off the lane.

```cpp
ResultData get_result_score();
JudgeParams judge_params() const;
void spawn_ending_anim(Background* background = nullptr);
void reload_for_dan(std::optional<SongParser>& new_parser, int new_difficulty);
void seek_to(double resume_time);
void cut_to_end(double now, int prev_good = 0, int prev_ok = 0, int prev_bad = 0);
void reset_performance();
void set_audio_end(double chart_ms);
void set_is_dan(bool v);
void set_auto_play(bool value);
```

- `get_result_score()` fills a `ResultData`: tallies, hit offsets, `gauge_length = get_length() * 0.87` and
  `cleared` from the gauge (a skipped run reports 0 % and not cleared). `judge_params()` returns the parser start
  delay and player number, the audio end and the dan flag for the server's replay check.
- `spawn_ending_anim()` picks `FailAnimation` when the gauge is not clear, `FCAnimation` when `bad_count == 0`
  (donderful when `ok_count == 0` too) and `ClearAnimation` otherwise; a skipped run gets none. A background with
  `handle_ending`/`draw_ending` can take the ending over.
- `reload_for_dan()` swaps in the next dan chart: clears queues, timeline, judgments and camera, rebuilds the chart,
  discards the per-song gauge (the shared `dan_gauge` stays) and resets `branch_history`.
- `seek_to()` rebuilds the chart, replays the judge timeline up to `resume_time` and drops earlier notes; practice
  mode uses it when scrubbing. `cut_to_end()` empties the queues, marks every unplayed note BAD and sets
  `was_skipped()`. `set_audio_end()` drops notes past the audio end on non-`#NMSCROLL` charts.

Other public helpers: `get_first_note()`, `get_good()/get_ok()/get_bad()`, `get_score()`, `get_combo()`,
`get_max_combo()`, `get_total_drumroll()`, `get_note_judgment(index)`, `get_roll_hits(head)`, `get_scissor_x()`,
`get_modifiers()`, `is_auto_play()`, `is_replay()`, `is_skip_enabled()`, `load_replay()`,
`apply_replay_appearance()`, `use_costume()`, `allow_papamama()`, `hide_puchi()`, `hide_lane_badges()`,
`use_ai_lane()`, `place_chara_on_stage()`, `move_stage_chara()`.

## Judgment hooks

`JudgeCore` calls these back so the visuals and the background stay in sync; they are why `Player` inherits from
`JudgeCore` instead of containing it.

| Hook                                  | What `Player` does                                                        |
| ------------------------------------- | ------------------------------------------------------------------------- |
| `on_judgment`                         | Adds a `Judgment` (BAD only when a drum caused it), starts `LaneHitEffect`, feeds the gauge and `handle_good/ok/bad` |
| `on_note_correct`                     | Resets the miss streak, spawns a `NoteArc`, queues `ComboAnnounce` every 100 combo |
| `on_score_popup`                      | Forwards to `ScoreCounter::add_popup()`                                   |
| `on_drumroll_hit`                     | Spawns a `NoteArc`, restarts `DrumrollCounter`, notifies the background     |
| `on_balloon_start/hit/missed`         | Opens and updates `BalloonCounter`, plays `balloon_pop`, notifies the background |
| `on_kusudama_hit`                     | Updates the owner lane's `KusudamaCounter`, plays `kusudama_pop`           |
| `on_branch_merged`                    | Merges the section's notes and timeline entries into the visual lists      |

## Private helpers

`handle_timeline` drains due visual entries newest first and dispatches them to `handle_bpmchange`, `handle_gogotime`,
`handle_judgeposition`, `handle_lyric` and `handle_camera`; gogo time creates `GogoTime` + `Fireworks`. `update_camera`
runs the `#CAM*` eases into `global_data.camera` (P1 only). `autoplay_manager` simulates hits (one per 1/24 beat for a
roll or balloon) and `handle_input` reads the drums or the replay log. `note_manager` is `begin_frame()` plus
`draw_note_manager()`, which moves notes into `draw_note_buffer` as they load. The `draw_*` helpers paint the lane:
`draw_notes`, `draw_bar`, `draw_drumroll`, `draw_balloon`, `draw_kusudama_stars`, `draw_tetunagi`, `draw_synchro`,
`draw_song_timer`, `draw_modifiers`, `draw_lane_course_name`. `drumroll_counter_manager`, `balloon_counter_manager` and
`kusudama_counter_manager` own the counters' lifetimes; `rest_anim`/`on_miss` pick the Don animation for the current
state (go-go, miss streak of 6 tints the Don and the background, full gauge, clear, balloon). The first kusudama hit plays `DON_KUSU1P_IN` and then waits on `DON_KUSU1P_NOBEAT`; every later hit pumps `DON_KUSU1P_LOOP` once. A pop or a miss ends both players' kusudama motion with `DON_KUSU1P_FAILURE`.
