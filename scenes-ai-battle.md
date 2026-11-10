AI battle is a single-player mode against a CPU opponent: the player picks a song and a support level, then plays it as a two-player chart split into sections, winning or losing each section by the judgment margin. It ends on a section board that pays out the reward.

Three screens make up the mode, all derived from the normal ones.

| Screen | `Screens` | Base |
|---|---|---|
| `AISongSelectScreen` | `AI_SELECT` | [[scenes-song-select|SongSelectScreen]] |
| `AIGameScreen` | `AI_GAME` | [[scenes-game-2p|Game2PScreen]] |
| `AIResultScreen` | `AI_RESULT` | [[scenes-result|ResultScreen]] |

## AISongSelectScreen

Inherits from `SongSelectScreen`.

| Override | Value |
|---|---|
| `get_game_screen_target()` | `Screens::AI_GAME` |
| `hides_dan()` | `true` |
| `allows_second_player_join()` | `false` |
| `bgm_override()` | `Sounds/ai_select/bgm.ogg`, empty when the skin lacks it |
| `shows_ai_assigned()` | `status.answered && status.rank == AI_ASSIGNED_RANK` (10) |

### Members

| Member | Type | Description |
|---|---|---|
| `menu` | `optional<AISupportMenu>` | Support-level / status panel, see [[objects-song-select-ai-support-menu]] |
| `intro` | `unique_ptr<AIIntro>` | First-visit explanation, see [[objects-song-select-ai-intro]] |
| `ai_chara` | `unique_ptr<Chara3D>` | The opponent model, dressed in `AI_COSTUME` |
| `status` | `AIBattleStatus` | The seat's server status (answered, rank, …) |
| `chosen_course`, `level_cursor`, `choosing_level`, `level_decided` | — | Support-level picker state |

Support levels exist only for courses with more than one level: `FIRST_LEVEL = {1, 2, 6, 10}` and `LEVEL_COUNT = {1, 4, 4, 4}` for Easy/ Normal/Hard/Oni. The level picker times out after `LEVEL_SELECT_SECONDS` (10 s).

### Lifecycle and update

```cpp
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` fetches the seat's AI status from the network (or leaves it empty for a guest), runs the base select start, builds the opponent model and rolls `global_data.ai_condition`, then creates the support menu and resets the level picker. On a first visit with the `ai_intro` script it creates the intro and silences the select music; otherwise it plays the call voice (`ai_select_vo_kadai` for an assigned song, `ai_select_vo_call` otherwise).

While the intro is up, `update()` handles only the intro (left/right/confirm, then its own update) and does not run the select screen at all; when it finishes it restarts `bgm`, plays the call voice and creates the 100 s browse timer. Otherwise the base update runs and the opponent model is advanced. `draw()` draws only the intro while it is up.

### Level picker and selection

```cpp
void handle_input_selecting() override;
void select_song(SongBox* song) override;
void draw_overlays() override;
int hovered_course() const;
void play_call_voice();
```

`handle_input_selecting()` runs the base difficulty input first. When the hovered course has several support levels and the difficulty is decided, it switches into the level picker: kat moves the cursor, don decides, and a 10 s timer decides for the player. While picking, further difficulty input is ignored.

`select_song()` refuses while a level is still undecided. It writes the chosen support level into the seat's `SessionData::subdiff` (`FIRST_LEVEL[course] + level_cursor`, or 0 for the full chart) and marks `ai_assigned` when the song belongs to the assigned collection, then calls the base selection and plays `ai_select_vo_begin`.

`draw_overlays()` draws the opponent model in the free character slot (the P2 slot when the player is P1) and the support menu with the hovered course, level cursor, picking state, branching flag, seat and condition tier, then the base overlays.

## AIGameScreen

Inherits from `Game2PScreen`.

| Override | Value |
|---|---|
| `select_screen()` | `Screens::AI_SELECT` |
| `result_screen()` | `Screens::AI_RESULT` |

### Members

| Member | Type | Description |
|---|---|---|
| `overlay` | `optional<AIBattleOverlay>` | Battle art, see [[objects-game-ai-battle-overlay]] |
| `brain` | `AIBrain` | The opponent's judgment model; adjusts per section |
| `rng` | `mt19937` | Random source for the AI judgments |
| `section_starts`, `section_count`, `current_section` | — | Section boundaries |
| `note_section` | `unordered_map<int, int>` | Note index → section |
| `tallies[2]`, `player_total`, `section_won`, `sections_won` | — | Per-section counts and results |
| `match_recorded` | `bool` | Match already saved and submitted |
| `card_hold` | `bool` | The loading card is holding the chart |
| `ai_hits_seen` | `size_t` | AI input count already credited to the skip row |

`human()` and `ai()` return the two `Player`s by seat: the player occupies their own seat and the AI the other.

### Modifiers and chart

```cpp
Modifiers get_player_modifiers(PlayerNum pn) override;
void initialize_chart(const fs::path& song) override;
void start_match();
void apply_overlay_layout();
```

`get_player_modifiers()` gives the AI seat auto-play, copies the human's `subdiff` (the support level) onto both and disables kusudama.

`initialize_chart()` copies the human's `SessionData` into the other seat so both parse the same chart, then calls the base and runs `start_match()` and `apply_overlay_layout()`.

`start_match()` collects the note and barline times (including branches), splits the chart into sections with `ai_section_count()` / `ai_section_starts()`, maps every note index to its section, resets the tallies and the brain, dresses the AI in `AI_COSTUME`, installs `autoplay_judge` so each AI note is judged by `ai_pick_judgment(brain.rates(...))`, hides the gogo flame and puchi markers, and resets the overlay.

`apply_overlay_layout()` only acts when the overlay is loaded. It drops the background and movie, moves both characters onto the stage, enables the rainbow arc and hides the ending animations, gives the human's gauge the skin's `AIGauge` script (`use_script("AIGauge", "ai_battle")`), and hides the AI's gauge, score counter and lane badges while switching its lane to the AI layout.

### Sections

```cpp
void update_tallies();
void close_finished_sections();
double section_end_ms(int section) const;
int current_territory() const;
void record_match(const SessionData& session);
```

`update_tallies()` recounts both seats' sections from the players' note judgments and drumroll hits every frame, and sums the human's sections into `player_total`.

`current_territory()` returns the margin of the current section from `ai_territory_margin()` over the judged notes of both seats.

`close_finished_sections()` closes every section whose end has passed (plus `Timing::BAD_EASY`): the human wins a section when the margin is not negative and the run was not skipped, the result is stored in `section_won`, the brain is told (`brain.on_section_end(margin)`) and the overlay marks the section. When the last section closes it records the match once.

`record_match()` fills `global_data.ai_match` with the per-section tallies and win flags, `won` (a majority of sections) and `saves` (not auto-play, not a replay, not skipped, no support level). It stores the star count from the chart's level (1–10), resets the pending battle, saves the section wins locally and — when a seat code exists — submits `network.submit_ai_battle()` with a `good:ok:bad:drumroll:won` string per section.

### Update

```cpp
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
void update_loading_hold();
void update_ai_skip();
```

`on_screen_start()` runs the base, creates the overlay, resets it and applies the layout.

`update()` first applies `update_loading_hold()`: with the `ai_wait_loading_card` skin option, the clock is paused while the opening card is up and all input is dropped, so nothing typed during the load reaches the drums. Then the base 2P update runs; if it did not change screens and both players exist, the AI skip row and the tallies are updated and finished sections closed.

`update_ai_skip()` offers the skip row from the AI's lane (the human's own hits are the only ones that cancel it) and forwards the count to `overlay->handle_skip()`.

`draw()` falls back to the normal 2P draw when the overlay is not loaded. Otherwise it clears to black, draws the overlay's back layer with the clamped territory, moves both stage characters to either side of the overlay's border, draws the clash effect, the section progress and the front layer, then the lanes, both scoreboards, the AI's arcs and the finale. `SongInfo` goes to `SC::AI_GAME_SONG_INFO` when the skin defines it, otherwise through the normal overlay.

## AIResultScreen

Inherits from `ResultScreen`.

| Override | Value |
|---|---|
| `select_screen()` | `Screens::AI_SELECT` |
| `allow_retry` | set to `false` in `on_screen_start()` |

### Members

| Member | Type | Description |
|---|---|---|
| `board` | `optional<AISectionBoard>` | The section board, see [[objects-result-ai-section-result]] |
| `flow` | `optional<AIRewardFlow>` | The reward flow after the board, see [[objects-result-ai-reward-flow]] |
| `board_started` | `bool` | The board has taken over input |

### Lifecycle and update

```cpp
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
double reveal_end_ms() override;
void handle_input(double current_ms) override;
```

`on_screen_start()` runs the base and disables retries. It returns to the normal result layout when `global_data.ai_match` has no sections or the skin has no `ai_section_result` script. Otherwise it stops `bgm`, loads the `ai_section_result` sounds, creates the board from the match, drops the background and hides the score panel's stage. A skin without the board falls back to the normal result with `bgm` restored.

`reveal_end_ms()` returns `0` while the board exists, which keeps the base class from accepting input. `handle_input()` also ignores input once `board_started` is set, because the board consumes the drum itself.

`update()` runs the base first. While the board is up and the screen is not exiting it updates the board and waits for the score reveal; it then starts the board with `board->begin(network.ai_battle_progress())` once the network answer has landed (or 5 s have passed), marks `skipped_time` so the first hit is not read as a reveal skip, and clears the input buffers. From then on don calls `board->decide()`, kat calls `board->toggle()`, and the back key fades out. When the board is done, an answered progress creates `AIRewardFlow`; the screen exits when the flow is done or unavailable.

`on_screen_end()` clears the flow and board, resets `global_data.ai_match` and calls the base.

`draw()` falls back to the normal result when there is no board; otherwise it draws the board's background, the song info, the score panel, the board, the reward flow and the shared overlay.
