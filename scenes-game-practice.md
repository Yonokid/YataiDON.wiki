The practice screen is a full gameplay screen with a scrubbable timeline: the player can pause anywhere, jump by bar, change the playback speed, mark bars and play the session back in review. It uses the `"game"` skin plus the `practice/` texture folder and runs on the `PRACTICE` background preset.

## PracticeGameScreen

Inherits from [[scenes-game|GameScreen]]. Constructed with `"game"`.

### Members

| Member | Type | Description |
|---|---|---|
| `practice_player` | `PracticePlayer*` | Non-owning pointer into `players[0]` |
| `base_chart` | `NoteList` | The un-branched chart |
| `branch_m_all`, `branch_e_all`, `branch_n_all` | `vector<NoteList>` | All branch sections, kept so the timeline can be rebuilt |
| `branch_display_synced` | `size_t` | Number of branch decisions already applied to the timeline |
| `scrobble_note_list`, `bars`, `markers` | vectors | Timeline notes, one entry per barline, and gogo-start markers |
| `scrobble_index`, `scrobble_time` | `int`, `double` | Selected bar and its chart time |
| `scrobble_move` | `unique_ptr<MoveAnimation>` | Bar-to-bar cursor animation |
| `phase` | `Phase` | `PRACTICE`, `LAST_PLAY` or `REVIEW` |
| `song_speed` | `int` | Playback speed × 10, `MIN_SONG_SPEED` 5 … `MAX_SONG_SPEED` 99, default 10 |
| `now_ms`, `tempo_change_ms`, `seek_limit_ms`, `review_start_ms` | `double` | Timing for feedback and the review countdown |
| `max_progress` | `double` | Furthest point reached, for the review panel |
| `menu` | `PracticeMenu` | The pause menu, see [[objects-game-practice-menu]] |
| `jump_bars` | `array<int, MARK_SLOTS>` | Up to five marked bars |
| `jump_arrow_bar`, `jump_arrow_anim` | — | Mark-placed arrow |
| `t_*` | `TextureObject*` | The `practice/` art and note textures, resolved once in `on_screen_start()` |
| `*_anim` | `TextureResizeAnimation*` | Button press feedback, all skin animation 67 |

`Phase::REVIEW` lasts `REVIEW_SECONDS` (30) seconds of review time.

### Lifecycle

```cpp
PracticeGameScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
std::string background_scene_preset() const override; // "PRACTICE"
bool is_paused() const;
```

`on_screen_start()` runs the base `GameScreen::on_screen_start()` (chart, hit sounds, background, transition), then resolves every `practice/` texture, initialises the menu's textures, grabs the resize animations, starts the [[objects-global-practice-timer|PracticeTimer]] session, hides the cursor, enables the touch drum and builds the practice timeline.

`on_screen_end()` ends the practice session unless the next screen is `GAME_PRACTICE` or `PRACTICE_SELECT`, resets the phase, scrobble, marks and menu, clears the timeline and calls the base.

### Timeline

```cpp
void create_players() override;
void initialize_practice_chart();
void sync_branch_display();
void release_chart_resources() override;
```

`create_players()` builds a `PracticePlayer` (auto-play aware, its own judge counter) and stores the non-owning `practice_player`.

`initialize_practice_chart()` takes the chart's note list and branch sections, disables TJA scroll commands, applies the player's modifiers to every list, and stores them as `base_chart` and `branch_*_all`. `sync_branch_display()` then rebuilds the visible timeline: each branch checkpoint uses the branch the player actually took (`branch_history`), or the master branch for sections not played yet, and the result is sorted into `scrobble_note_list`, `bars` (barlines) and `markers` (gogo starts). The cursor and mark positions are preserved by time.

`release_chart_resources()` clears `practice_player` before the base unloads the players.

### Pause, resume and speed

```cpp
void pause_practice();
void resume_practice();
void open_practice_menu();
void change_practice_speed(bool down, bool up);
void restart_practice();
std::optional<Screens> handle_menu_action(PracticeMenu::Action action);
std::optional<Screens> handle_mouse_input();
```

`pause_practice()` pauses the playback clock and the stream, freezes the player, disables the touch drum, shows the cursor and parks the bar cursor one bar before the nearest bar.

`resume_practice()` seeks the player to the selected bar (`seek_to()` plus `reset_performance()`) and resumes playback `practice_mode_bar_delay` bars earlier, so the player hears a lead-in. It clears the pause, plays a scrobble effect, re-enables the touch drum and hides the cursor.

`change_practice_speed()` steps `song_speed` by one and pitches the stream to `song_speed / 10`, which is also `song_playback_rate()`.

`restart_practice()` restarts the song, rebuilds the timeline, clears `max_progress`, hides the cursor and closes the menu.

`handle_menu_action()` handles the menu's actions: end the game (expiring the session first when time is not up, otherwise returning `Screens::ENTRY`), another song (`Screens::PRACTICE_SELECT`), restart, auto-play on/off, jump to a mark and set a mark.

`handle_mouse_input()` maps clicks to the pause-menu buttons and the on-screen drum buttons while paused.

### Input

```cpp
std::optional<Screens> global_keys_practice();
```

While running, the other seat's drums pause (`pause_don_anim`, `pause_kat_anim`). While paused:

- The other seat's don opens the menu; the other seat's kats change the speed.
- The player's don resumes; the player's kats step the bar cursor (`scrobble_step_bar()`) and play `seek_limit` feedback at either end.
- With the menu open, either seat's kats step and don confirms.
- In the mark editor the player's kats move the cursor, don toggles a mark at the current bar (removing it if already set), and the other seat's don closes the editor.
- In jump mode the player's kats cycle between marks and don closes the menu.

During `REVIEW`, the player's kats step bars and don opens the end-of-review dialog; the other seat's drums jump to the start (`review_jump(0)`), the middle (`1`) and the last bar (`2`).

The restart key restarts during `PRACTICE`; the back key returns `Screens::PRACTICE_SELECT`.

### Update

```cpp
std::optional<Screens> update() override;
```

The clock follows the audio stream (`clock.follow_audio()`), the transition starts the song, the background and the player update, and the timeline resyncs after every branch decision. `max_progress` tracks the furthest position. When the last play ends (`Phase::LAST_PLAY` and the clock passes the end + 1000 ms) the screen switches to `REVIEW`.

The practice session timer runs while practising and unpaused (or while the timer itself is up) and during review while the panel and menu are closed. A finished session starts the last play (`start_last_play()` restarts the song and hides the timer); an expired review returns `Screens::ENTRY`.

### Draw

```cpp
void draw() override;
```

1. Black clear, then the movie or `background->draw_back()`.
2. `players[0]->draw_practice()` — lane, notes and the player's own overlays.
3. `background->draw_fore()`.
4. While paused: the scrobble overlay (`draw_notes_scrobble()`, `draw_bar_scrobble()`, `draw_drumroll_scrobble()`, `draw_balloon_scrobble()`, `draw_renda_marker()`), the mark-editing frame and the mark arrow.
5. Both large drums, then the button art for the current state: pause prompts, review cards, mark editor or menu arrows, resume/menu/speed prompts.
6. Tempo feedback dots, the `playing` badge and the lyric line.
7. The progress bar (with the `max_progress` marker, gogo and jump markers), the speed digits and the `current / total` bar count.
8. The `paused` badge plus the menu or dialog, the seek-limit flash, the review panel, the practice timer and `draw_overlay(false)`.

The lane, notes and gauge come from `Player` and the skin; the practice chrome is drawn by this screen from the `practice/` textures.
