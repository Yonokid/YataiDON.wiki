The `DanGameLua` hands the dan course's live exam state to the skin, which draws the exam panel above the lane. It replaces any C++ layout: the whole panel comes from `game/dan_game_draw.lua`, and this class only marshals a table into it.

## Construction

```cpp
DanGameLua() = default;
explicit DanGameLua(const std::string& title);
```

The titled constructor does nothing when there is no Lua state, then loads the skin script `dan_game_draw` (class `DanGameDraw`) with `title` — the course title, so the script can pick per-course art. Without the script the object stays inert and `draw()` returns immediately.

## Drawing

```cpp
void draw(const DanInfoCache& cache, const std::vector<bool>& exam_failed, int song_index, int dan_color,
          int dan_rank, double frame_ms);
```

`DanInfoCache` (declared in [[scenes-game-dan|game_dan.h]]) holds `remaining_notes` and one `DanExamInfo` per exam. Each row is flattened into a Lua table:

| Field | Meaning |
| ----- | ------- |
| `exam_type`, `exam_range` | e.g. `"combo"`, `"more"` / `"less"` |
| `red_value`, `counter_value` | Border and the value so far |
| `progress` | 0–1 towards the border |
| `bar_width`, `bar_texture`, `bar_state` | Bar geometry, texture name and state (`empty`, `max`, `max_soon`, ...) |
| `gothrough`, `song_count` | Course-wide exam flag, songs finished before this one |
| `failed` | From `exam_failed` |
| `song_state[1..3]`, `song_value[1..3]`, `song_progress[1..3]` | Per-song state for a per-song exam |

Plus the top-level `song_index`, `dan_color`, `dan_rank`, `frame_ms` and `remaining_notes`. The script receives one argument:

```lua
function DanGameDraw:draw(t)
```

`DanGameScreen::draw()` calls it first, before the gauge and the lane, and only when `dan_info_cache` and `draw_seq` both exist:

```cpp
draw_seq->draw(*dan_info_cache, exam_failed, song_index, dan_color, sd.dan_rank, get_frame_ms());
```

`dan_info_cache` is rebuilt every frame in `DanGameScreen::update()` from `calculate_dan_info()`, so the table always reflects the current note and gauge state.

## Lua contract

| Item      | Value                              |
| --------- | ---------------------------------- |
| Script    | `Scripts/game/dan_game_draw.lua`   |
| Class     | `DanGameDraw`                      |
| Functions | `new(title)`, `draw(t)`            |
