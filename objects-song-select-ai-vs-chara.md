`ai_vs_chara.cpp` keeps the two 3D Dons used by the AI battle's loading "VS" window. The window itself is a Lua transition that runs over both the song select and the game, so the models cannot belong to either screen; they live in this file and are exposed to Lua as three `tex` functions.

## Functions

```cpp
void ai_vs_chara_bind(sol::table tex_table);
void ai_vs_chara_release();
```

`ai_vs_chara_bind()` is called once from `libs/file/script.cpp` and installs:

| Lua function | Effect |
|---|---|
| `tex.ai_vs_chara_load()` | Builds both models ahead of their first frame |
| `tex.ai_vs_chara_draw(side, x, y, scale, rot_y)` | Draws one of them, feet at `x, y`; `side` 0 = player, 1 = AI |
| `tex.ai_vs_chara_release()` | Frees both models |

`ai_vs_chara_release()` is also C-callable, for a screen that wants to drop the models when the battle ends.

## Models

Both are built with `make_chara_from_player_data()`:

- **side 0** — the local player's saved `PlayerData` for the current seat (`global_data.player_num`), with their Don colours and face. With no saved data it falls back to `chara_default_color_1/2(seat)` and the default cream colour. `set_puchi(0)` keeps the window to the Don alone, and the animation is `DON_NORMAL`.
- **side 1** — a synthetic `PlayerData` with `chara_cos_index = AI_COSTUME` (171), so the AI wears the fixed AI costume; also `DON_NORMAL`.

`draw()` calls `load()` first, so a skin may skip the explicit load call. Rotation comes from `tex.chara_3d_config` (`rot_x`, the caller's `rot_y`, `rot_z`) and the model is advanced with `get_current_ms()` on every draw, so the idle loop keeps running while the window is up.

## Lifetime

The models are file-static `std::array<std::unique_ptr<Chara3D>, 2>`; they survive screen changes until something calls release. The engine never draws them: the skin's loading/VS transition calls `tex.ai_vs_chara_load()` / `draw()` / `release()` around the hand-over from [[scenes-ai-battle|AI song select]] to the AI game.

Related: [[objects-global-chara-3d]] for the model wrapper, [[objects-song-select-story-script]] and [[objects-song-select-ai-support-menu]] for the other AI song-select objects.
