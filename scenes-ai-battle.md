AI battle is a single-player mode against a CPU opponent: the player picks a song and a support level, then plays it as a two-player chart split into sections, winning or losing each section by the judgment margin. It ends on a section board that pays out the reward.

Three screens make up the mode, all derived from the normal ones.

| Screen | `Screens` | Base |
|---|---|---|
| `AISongSelectScreen` | `AI_SELECT` | [[scenes-song-select|SongSelectScreen]] |
| `AIGameScreen` | `AI_GAME` | [[scenes-section-battle|SectionBattleGame]] |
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
| `picker` | `SubdiffPicker` | Support-level picker and its status panel, see [[objects-song-select-subdiff-picker]] |
| `intro` | `unique_ptr<StoryScript>` | First-visit explanation (`AIIntro`), see [[objects-song-select-story-script]] |
| `ai_chara` | `unique_ptr<Chara3D>` | The opponent model, dressed in `AI_COSTUME` |
| `status` | `AIBattleStatus` | The seat's server status (answered, rank, …) |

The support levels and their timeout are described in [[objects-song-select-subdiff-picker]].

### Lifecycle and update

```cpp
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` fetches the seat's AI status from the network (or leaves it empty for a guest), runs the base select start, builds the opponent model and rolls `ai_condition`, then resets the picker and hands the status to its support menu. On a first visit with the `ai_intro` script it creates the intro and silences the select music; otherwise it plays the call voice (`ai_select_vo_kadai` for an assigned song, `ai_select_vo_call` otherwise).

While the intro is up, `update()` handles only the intro (left/right/confirm, then its own update) and does not run the select screen at all; when it finishes it restarts `bgm`, plays the call voice and creates the 100 s browse timer. Otherwise the base update runs and the opponent model is advanced. `draw()` draws only the intro while it is up.

### Level picker and selection

```cpp
void handle_input_selecting() override;
void select_song(SongBox* song) override;
void draw_overlays() override;
void play_call_voice();
```

`handle_input_selecting()` gives the input to the picker while it is open; otherwise it runs the base difficulty input and then `picker.open_if_decided(...)`.

`select_song()` refuses while a level is still undecided. It writes `picker.subdiff()` into the seat's `SessionData::subdiff` and marks `ai_assigned` when the song belongs to the assigned collection, then calls the base selection and plays `ai_select_vo_begin`.

`draw_overlays()` draws the opponent model in the free character slot (the P2 slot when the player is P1) and the picker with the hovered course, the current song, the seat and the condition tier, then the base overlays.

## AIGameScreen

Inherits from [[scenes-section-battle|SectionBattleGame]], which owns the sections, tallies, overlay and drawing. This class supplies the AI opponent.

| Override | Value |
|---|---|
| `select_screen()` | `Screens::AI_SELECT` |
| `result_screen()` | `Screens::AI_RESULT` |

### Members

| Member | Type | Description |
|---|---|---|
| `brain` | `AIBrain` | The opponent's judgment model; adjusts per section |
| `rng` | `mt19937` | Random source for the AI judgments |
| `ai_hits_seen` | `size_t` | AI input count already credited to the skip row |

### Hooks

`get_player_modifiers()` takes the base modifiers and gives the AI seat auto-play.

`on_screen_start()` re-rolls `ai_condition` after a pause-menu mode switch, then runs the base.

`start_match()` resets `ai_match` and the brain and dresses the AI in `AI_COSTUME`. It installs `autoplay_judge`, so each AI note is judged by `ai_pick_judgment(brain.rates(player_total))`.

`on_section_closed(margin)` tells the brain (`brain.on_section_end`). `opponent_angry()` is `brain.anger > 0`.

`update_opponent()` offers the skip row from the AI's lane and forwards the count to `overlay->handle_skip()`. Only the player's own hits cancel the skip.

`on_match_over()` calls `record_match()`. It fills `ai_match` with the per-section tallies and win flags, `won` (a majority of sections) and `saves` (not auto-play, not a replay, not skipped, no support level). It also stores the star count from the chart's level (1–10) and resets the pending battle. When the match saves, it saves the section wins locally. When a seat code also exists, it submits `network.submit_ai_battle()` with a `good:ok:bad:drumroll:won` string per section.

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

`on_screen_start()` runs the base and disables retries. It returns to the normal result layout when `ai_match` has no sections or the skin has no `ai_section_result` script. Otherwise it stops `bgm`, loads the `ai_section_result` sounds, creates the board from the match, drops the background and hides the score panel's stage. A skin without the board falls back to the normal result with `bgm` restored.

`reveal_end_ms()` returns `0` while the board exists, which keeps the base class from accepting input. `handle_input()` also ignores input once `board_started` is set, because the board consumes the drum itself.

`update()` runs the base first. While the board is up and the screen is not exiting it updates the board and waits for the score reveal; it then starts the board with `board->begin(network.ai_battle_progress())` once the network answer has landed (or 5 s have passed), marks `skipped_time` so the first hit is not read as a reveal skip, and clears the input buffers. From then on don calls `board->decide()`, kat calls `board->toggle()`, and the back key fades out. When the board is done, an answered progress creates `AIRewardFlow`; the screen exits when the flow is done or unavailable.

`on_screen_end()` clears the flow and board, resets `ai_match` and calls the base.

`draw()` falls back to the normal result when there is no board; otherwise it draws the board's background, the song info, the score panel, the board, the reward flow and the shared overlay.
