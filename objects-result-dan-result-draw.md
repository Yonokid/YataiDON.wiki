`DanResultDraw` owns every drawing call of the [[scenes-dan-result|dan result screen]]: the two result pages, the totals, the celebration and the congrats branch all live in `dan_result_draw.lua`. C++ keeps the timeline, input, sounds and score persistence, builds a state table each frame and hands it to the script.

## Construction

```cpp
DanResultDraw(const DanResultData& rd, int prev_arrival, int prev_best_score, bool best_score_show,
              int gauge_exam, int gauge_value, int gauge_border);
```

Loads the `DanResultDraw` class with the dan result table (see below), the previous arrival and best score, the best-score flag, and the gauge exam/value/border (`gauge_border` is clamped to at least 1). It binds `draw`, `draw_overlay`, `chara_pos` and `nameplate_pos`.

## Dan result table

| Key | Content |
|---|---|
| `dan_color`, `dan_rank`, `dan_index`, `dan_index_max`, `is_gaiden` | Dan identity |
| `dan_title` | Localised dan name |
| `score`, `gauge_length`, `max_combo`, `odai_result`, `skipped` | Run summary |
| `player_num` | Current seat (`global_data.player_num`) |
| `songs[]` | Per song: `selected_difficulty`, `diff_level`, `song_title`, `genre_index`, `good`, `ok`, `bad`, `drumroll`, `hidden`, `unreached` |
| `exams[]` | Per exam: `type`, `red`, `gold`, `range`, `gothrough`, `song_red[]` |
| `exam_data[]` | Per exam: `progress`, `counter_value`, `failed`, `song_value[]`, `song_progress[]`, `song_state[]`, `song_count`, `tier`, `bar_state` |

## Frame state

```cpp
struct DanResultRowSchedule {
    double land = 0, fill0 = 0, filld = 0, numin = 0;
};

struct FrameState {
    double now = 0;
    double fade_out_attr = 0, page2_fade_attr = 0;
    double page_start_ms = 0, page1_start_ms = 0;
    bool page2_skipped = false;
    double totals_start = 0, totals_end = 0;
    std::vector<DanResultRowSchedule> rows;
    double stamp_at = 0, voice_at = 0;
    bool celebrating = false;
    double celebrate_start_ms = 0;
    bool congrats_showing = false;
    double congrats_start_ms = 0;
};
```

`state_table()` converts it to a Lua table with the same names (`now`, `fade_out`, `page2_fade`, `page_start_ms`, `page1_start_ms`, `page2_skipped`, `totals_start`, `totals_end`, `stamp_at`, `voice_at`, `celebrating`, `celebrate_start_ms`, `congrats_showing`, `congrats_start_ms`) plus `rows[]` with `land`, `fill0`, `filld`, `numin`.

## Methods

```cpp
void draw(const FrameState& s);
void draw_overlay(const FrameState& s);
bool chara_pos(float& x, float& y, float& scale);
bool nameplate_pos(float& x, float& y, float& fade);
```

`draw()` and `draw_overlay()` are no-ops when Lua is missing. `draw_overlay()` is optional in skins and runs after the character, so the clear/fail stamp sits above it.

`chara_pos()` and `nameplate_pos()` let the active draw branch (page 2, celebration, congrats) override the screen's default position. They return false and leave the values untouched when Lua has nothing to say; scale and fade are optional in the returned table.

## Draw order in the screen

1. `ResultBackground` (`PlayerNum::DAN`).
2. `draw_seq->draw(state)`.
3. The character at `tex.chara_xy("dan_result", "result")`, overridden by `chara_pos()`.
4. `draw_seq->draw_overlay(state)`.
5. The nameplate at `tex.nameplate_xy("dan_result", "result")`, overridden by `nameplate_pos()`.
6. Coin overlay and AllNet icon.

## Related

- [[scenes-dan-result|Dan result screen]] owns the object and the timeline.
- [[objects-result-background|ResultBackground]] draws the backdrop.
- [[objects-result-result-crown|ResultCrown]] is the normal result screen's crown; the dan screen draws its own page and stamp art through this script.
