The game screen plays one chart: it owns the song clock, the players, the hit sounds, the background and the exit to the result screen. It is the base class for [[scenes-game-2p|two-player play]], [[scenes-game-dan|dan courses]], [[scenes-game-practice|practice]], [[scenes-tutorial|the tutorial]], [[scenes-input-cali|input calibration]] and the AI battle.

It is constructed with the name `"game"`, so every variant shares the `"game"` skin.

## GameScreen

Inherits from `Screen`. The protected `GameScreen(const std::string& name)` lets a subclass pick another skin name; the public default constructor uses `"game"`.

### Members

| Member | Type | Description |
|---|---|---|
| `clock` | `PlaybackClock` | Chart position, pause and drift correction |
| `start_delay` | `double` | Lead-in before the chart starts; 1000 ms, 0 for `.osu` |
| `song_started` | `bool` | Audio and movie have been started |
| `score_saved` | `bool` | Scores and `songs_played` already recorded for this run |
| `bpm` | `float` | Current BPM, refreshed from the player each frame |
| `movie` | `optional<VideoPlayer>` | `BGMOVIE`, when the chart has one |
| `song_music` | `optional<string>` | Audio key of the loaded song file |
| `parser` | `optional<SongParser>` | Parsed chart; released in `unload_song()` |
| `scene_preset` | `string` | Lua background preset from the chart |
| `players` | `vector<unique_ptr<Player>>` | One `Player` per lane |
| `song_info` | `SongInfo` | Title/genre banner |
| `transition` | `optional<Transition>` | Opening card |
| `result_transition` | `ResultTransition` | Slide into the result screen |
| `background` | `optional<Background>` | Lua background; absent while a movie plays |
| `allnet_indicator` | `AllNetIcon` | Online status icon |
| `skip_lane`, `skip_count`, `skip_last`, `skip_play_hits`, `skipped`, `skip_text` | — | Skip-row state (`SKIP_HITS` = 10) |
| `paused_audio_time`, `pending_song_load` | private | Resume position and the async audio load |

### Lifecycle

```cpp
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` resets playback, sets `start_delay` to 1000 ms, reads `JudgePos` and the TJA field width from `SC::GAME_JUDGE_POS`, and falls back to the first song of `tja_path` (with its highest difficulty) when the session has no playable song. It then calls `initialize_chart()`, loads the hit sounds, builds `SongInfo` and `ResultTransition`, stores `bpm` and `scene_preset`, creates the Lua background (only when there is no movie), starts the opening `Transition` with the song folder's `Loading.png` if present, resets the clock and `init_skip()`. Finally it pulls the clock back by the first note's travel time when the chart offset needs a longer lead-in.

`on_screen_end()` unloads the song (audio, movie, players, chart resources), drops the background and transition, resets `global_data.camera` so TJA camera commands do not leak into the next screen, then calls `Screen::on_screen_end()`.

### Chart and audio

```cpp
virtual void initialize_chart(const fs::path& song);
virtual void create_players();
void load_hitsounds();
void load_song_audio(AudioLoadMode mode);
void poll_pending_song();
double audio_start_ms() const;
void reset_song_clock(double opening_delay_ms = 0.0);
void start_song(double chart_ms);
void stop_song_audio();
void unload_song();
virtual void release_chart_resources();
```

`initialize_chart()` parses the chart (dropping `start_delay` to 0 for `.osu`), picks the movie, writes the localised title and subtitle into the seat's `SessionData`, starts the audio load and creates the players.

`load_song_audio()` loads the chart's `WAVE` as the `"song"` sound, either synchronously or on a worker thread (`pending_song_load`); `poll_pending_song()` collects the result and, if the song already started, seeks the stream to the current chart position.

`start_song(chart_ms)` starts the audio and the movie (muted) once the chart position reaches `audio_start_ms()` and the clock is not paused. `audio_start_ms()` is the chart offset in ms plus `start_delay` minus the configured `audio_offset`.

`reset_song_clock()` puts the clock at the chart offset plus `audio_offset`, optionally minus an opening delay.

`create_players()` builds one `Player` for `global_data.player_num` with `get_player_modifiers()`, enables papamama and, when the session carries a replay, loads the input log and the replay player's appearance. `apply_personal_best(player)` then hands the saved best score for the chart to the score counter (`GameScreen` and `Game2PScreen`).

`get_player_modifiers(pn)` converts the seat's `PlayerData` into `Modifiers`, forces auto-play for `--auto` and seeds random when the random modifier is on.

`load_hitsounds()` loads `Sounds/hit_sounds/<neiro>/don.ogg` and `ka.ogg` for both seats, using each seat's neiro index.

### Playback control

```cpp
void restart_song();
void pause_playback();
void resume_playback(std::optional<double> chart_ms = std::nullopt);
void resync_song(double current_ms);
void set_players_audio_end();
```

`restart_song()` unloads the song, re-initialises the chart from the session (the restart seat is `restart_player_num()`), clears miss streaks on the background, rebuilds `ResultTransition`, plays `restart` and resets the clock.

`pause_playback()` pauses the clock and the stream, remembering the played position; `resume_playback()` optionally seeks first, then resumes the clock and replays the stream from the remembered position. The back key opens the pause menu (`open_pause_menu()`), which pauses and sets `pause_used`; `save_score()` then saves and submits nothing for that run. `restart_song()` clears the flag.

`resync_song()` compares the stream position with the clock and lets the clock correct small drift against the monitor refresh rate; it does nothing while paused or before the audio starts.

`set_players_audio_end()` gives every player the audio's end time so notes after the file are not expected.

### Skip row

```cpp
void init_skip();
void update_skip();
void poll_skip();
void push_skip_state();
void do_skip();
void draw_skip();
```

When the skin enables the `skip_row` option and a player has the skip modifier, `init_skip()` reserves the other seat's lane for the alternating kat hits. Ten alternating hits call `do_skip()`, which marks `skipped`, cuts every player to the end and stops the audio and movie. The counter is either drawn by the screen (`SC::SKIP_COUNTER`, `SC::SKIP_USED_TEXT`) or handed to the background with `background->handle_skip()`, and `global_data.live_skip_count` / `live_skip_used` mirror it for Lua.

### Ending

```cpp
void end_song(double end_time, double transition_delay, BackgroundNotification notification);
void save_score(const std::string& player_id, PlayerNum player_num);
```

One second after the chart end, `end_song()` copies each player's `ResultData` into `SessionData`, saves the score, spawns the ending animations, optionally tells the background (`handle_song_end`), increments `global_data.credit.songs_played` and sets `score_saved`. The result transition starts `transition_delay` after the end: `kFastResultTransitionDelayMs` (3000) with fast transitions, 2800 when skipped, otherwise 8533.34.

`save_score()` skips auto-play and replay runs and sub-difficulties (only the previous score is carried over). Otherwise it builds a `Score` with crown (DFC / FC / CLEAR / NONE) and rank, saves it locally, and — unless gen3 scoring is configured — submits the score with its input log and modifiers, the gauge length and judge params, the credit gauge/title lists, the medal submission and, for Kinotake seats, the Kinotake submission.

### Update

```cpp
std::optional<Screens> update() override;
std::optional<Screens> global_keys();
void update_gameplay(double current_ms);
void update_background(double current_ms);
```

Each frame: `Screen::update()`, the all-net icon, the clock, the opening transition, then `update_gameplay()` — collect a pending audio load, start the song and unlock input once the transition is done, resync, update the background or movie, update every player and `SongInfo` — then the skip row and the result transition. It returns `result_screen()` (default `Screens::RESULT`) when the result transition has finished and its voice line is over, and calls `end_song()` once the clock passes the player's end time. While the song limit is not in force, `global_keys()` handles restart and the back key, which opens the [[objects-game-pause-menu|pause menu]]; quitting from it goes to `select_screen()`.

### Draw

```cpp
void draw() override;
virtual void draw_players();
void draw_overlay(bool with_song_info = true);
```

1. The movie frame, `background->draw_back()` or a black clear.
2. `draw_players()`: one lane at y = 184 × `screen_scale`; two lanes with P2 at `SC::GAME_P2_Y` and the shared kusudama drawn over both; three or more lanes evenly spread.
3. `background->draw_fore()`.
4. `draw_overlay()`: song info, the skip counter, the opening transition, the all-net icon (marked as drawn over a transition) and the result transition.

The lane art, notes, gauge, combo and hit effects all belong to `Player` and the skin's Lua; the screen only places them.
