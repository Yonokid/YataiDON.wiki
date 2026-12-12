The dan result screen shows a finished dan course on two pages: page 1 lists each song's counts, page 2 rolls up the course totals and each exam, then stamps the verdict. It ends with the shoudan celebration or the congrats popup when the skin has that art, and always returns to [[scenes-dan-select|dan select]].

It uses the skin name `"dan_result"` and is drawn almost entirely by the skin's Lua (`objects/result/dan_result_draw`), driven by a timeline computed in C++.

## DanResultScreen

Inherits from `Screen`. Constructed with `"dan_result"`.

### Members

| Member | Type | Description |
|---|---|---|
| `background` | `optional<ResultBackground>` | Background for `PlayerNum::DAN` |
| `draw_seq` | `optional<DanResultDraw>` | Skin-side page drawing, see [[objects-result-dan-result-draw]] |
| `chara`, `nameplate` | `Chara3D`, `Nameplate` | The seat's model and plate |
| `fade_out`, `page2_fade` | `FadeAnimation*` | Skin animations 0 and 1 |
| `is_page2`, `page_start_ms`, `page1_start_ms` | — | Which page is up and when it started |
| `totals_start`, `totals_end`, `rows`, `stamp_at`, `voice_at` | — | Page-2 timeline |
| `page2_skipped` | `bool` | A don skipped the roll-up |
| `se_*` | `bool` flags | One-shot sound triggers (intro, count-up, gauge max, stamp, voice, row fill/judge, advance, shogo, congrats, staffroll) |
| `gauge_exam`, `gauge_value`, `gauge_border` | `int` | Index and values of the course's gauge exam, or −1 |
| `shodan`, `prev_best`, `prev_arrival`, `prev_best_score` | — | Rank-up state from the previous record |
| `celebrating`, `celebrate_start_ms` | — | Shoudan animation |
| `congrats_due`, `congrats_showing`, `congrats_start_ms`, `has_staffroll` | — | Congrats popup and its staff roll |
| `best_score_show` | `bool` | New best score flag |
| `nameplate_last_dan` | `int` | Guards the nameplate refresh during the celebration |

Timeline constants are in 60 fps frames (`FRAME_MS`) or 120 fps frames (`LUA_FRAME_MS`): song plates land at 40/65/90 frames, totals slide 94 frames, rows 29 frames, the stamp 89 frames, digits roll 500 ms, the gauge fills 3 (120 fps) frames per percent, and a row waits 500 ms before the next one.

### Lifecycle

```cpp
DanResultScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, plays `bgm`, the `announce` voice and `partial_intro`, takes animations 0 and 1 as the two fades (throwing if they are not fades), resets both page clocks, builds the dan background, the character model and the nameplate, and finds the gauge exam (`type == "gauge"`) in the stored result to clamp its value and border. It then calls `apply_reward()` and `build_page2_timeline()`, and finally constructs `DanResultDraw` from `dan_result_data` plus the previous record's arrival, best score and gauge values.

`on_screen_end()` resets the session and calls the base.

### Rewards

```cpp
void apply_reward();
```

`apply_reward()` does nothing for a legacy record (no verdict) or a skipped course. Otherwise it looks up the previous dan record for the course id, which gives `prev_best` (rank), `prev_best_score` and `prev_arrival`. It then derives `shodan` (a new pass on a non-gaiden course from a Nijiiro 2021–2026 set; older sets are saved and submitted but never rank up the profile or grant the costume), `best_score_show` and `congrats_due` (a pass on the highest dan index). On a rank-up it raises the stored `PlayerData::dan`, `gold` (rank ≥ 4) and `rainbow` (rank 6). A new pass also equips that dan's costume (dress 145 for dan index 0, otherwise `146 + dan_index`; Hiroba grants the same id in `/submit_dan`): it is saved with `save_player_costume`, and a second `Chara3D` (`reward_chara`) wearing it is swapped in when the celebration starts, standing on the drum. The dan score is then saved, and submits the dan result online when the seat has an access code and is not a guest.

### Timeline

```cpp
void build_page2_timeline();
```

`build_page2_timeline()` sums the songs' counts, sizes the total roll-up from the widest number (`DIGIT_ROLL_MS` per digit, or the gauge fill when the course has a gauge exam), then schedules each exam row: when it lands, when its bar starts filling, how long it fills (from the exam's progress, or the worst per-song progress when it is not a course-wide exam) and when its number rolls in. `stamp_at` and `voice_at` follow the last row. The gauge exam reuses the totals slot instead of getting its own row.

### Input

```cpp
void handle_input(double current_ms);
```

Nothing happens in the first 500 ms of a page. After that the back key ends the credit (`begin_total_result()`, with the game-over overlay over this screen when that is the target). A don — or a 30 s timeout — advances:

- While `congrats_showing`, input is ignored; the popup ends on its own.
- While `celebrating`, a don after 3.5 s (or the timeout) either opens the congrats popup or starts the fade-out.
- On page 1, a don before the plates have finished skips them to the end; otherwise it starts `page2_fade` and page 2.
- On page 2, the first don before the stamp skips the roll-up (totals, rows and stamp collapse to the current time), the next one waits for the stamp and then either starts the shoudan celebration or the congrats popup, or starts the fade-out. A skin without the `shoudan`/`congrats` art skips straight to the fade.

### Update

```cpp
std::optional<Screens> update() override;
void update_sounds(double now);
```

`update()` advances the all-net icon, input, the sound cues, `page2_fade`, `fade_out`, the nameplate and the model. While celebrating, after 3 s it refreshes the nameplate from the just-updated `PlayerData` so the new dan badge appears. The congrats popup ends after `CONGRATS_END_MS`, or after the staff roll when the skin has one, and then starts the fade. A finished `fade_out` returns `Screens::DAN_SELECT`, or the credit-end screen after the back key.

`update_sounds()` plays the page-1 plate sounds, then the page-2 cues: `total_intro`, `count_up_loop`, `achieve_tamashii` for a full gauge, `gauge_up_loop` / `gauge_down_loop` per filling row, `gauge_judgement` per row, the verdict stamp (`stamp_notclear`, `stamp_clear_normal`, `stamp_clear_upper`) and the matching voice line (a failed course also plays `atmos_fail`, a cleared one `atmos_clear`). The celebration adds `advance_intro`, `voice_advance` and `advance_shogo`; the congrats popup adds `voice_glad`, `popup_superlative` and, once the staff roll starts, stops `bgm` and plays `staffroll`.

### Draw

```cpp
void draw() override;
```

1. `background->draw()`.
2. `draw_seq->draw(frame_state)` with the page clocks, timeline, fade attributes and celebration flags.
3. `draw_seq->chara_pos()` and the model.
4. `draw_seq->draw_overlay(frame_state)`.
5. `draw_seq->nameplate_pos()` and the nameplate.
6. The coin overlay and all-net icon.

All panels, plates, bars, digits, stamps and the celebration are the skin's Lua; C++ only supplies the timeline and the values.
