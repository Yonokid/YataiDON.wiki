A `Judgment` is the short-lived hit feedback at the judgment line: a glow over the note lane, optional additive rings,
and the GOOD / OK / BAD text that drifts upward. [[objects-game-player|Player]] keeps live instances in
`draw_judge_list` and drops them once `is_finished()` is true. All art comes from the `hit_effect/*` textures and the
game animation ids below; there is no Lua for this object.

## Judgment

### Construction

```cpp
Judgment(Judgments type, bool big);
```

| Parameter | Description                                     |
| --------- | ----------------------------------------------- |
| `type`    | `GOOD`, `OK` or `BAD`                           |
| `big`     | Whether the judged note was a big (large) note  |

Every animation is started immediately. `big` selects the wider outer effect, but only for GOOD/OK and only when the
skin provides animation ids 68 and 69; otherwise a big note falls back to the normal effect. Rays and the second ray
are used only when the skin ships the matching animation ids and the `hit_effect/outer_effect_good` /
`hit_effect/outer_effect_ok` textures, so skins that reuse those ids for other animations simply get no rings.

### Animation ids

| Id  | Type                     | Use                                                    |
| --- | ------------------------ | ------------------------------------------------------ |
| 27  | `FadeAnimation`          | Outer hit fade (or 69 for a big note)                  |
| 28  | `FadeAnimation`          | Text and effect fade; drives `is_finished()`           |
| 29  | `MoveAnimation`          | Upward drift of the text                               |
| 30  | `TextureChangeAnimation` | Text frame (or 68 for a big note)                      |
| 68  | `TextureChangeAnimation` | Big-note text frames, optional                         |
| 69  | `FadeAnimation`          | Big-note hit fade, optional                            |
| 70  | `TextureResizeAnimation` | Big-note outer scale, optional                         |
| 71 / 72 | `TextureResizeAnimation` / `FadeAnimation` | Ray scale and fade, optional         |
| 73 / 74 | `TextureResizeAnimation` / `FadeAnimation` | Second GOOD ray, optional            |
| 77  | `FadeAnimation`          | Own fade for the hit effect, optional                  |

27, 28, 29 and 30 are required; a wrong type throws. Without id 77 the hit effect fades with the text (28), as it did
before that animation existed.

### Textures

| Key                                    | Used for                    |
| -------------------------------------- | --------------------------- |
| `hit_effect/hit_effect_good[_big]`     | GOOD glow                   |
| `hit_effect/hit_effect_ok[_big]`       | OK glow                     |
| `hit_effect/outer_good[_big]`          | GOOD additive outer effect  |
| `hit_effect/outer_ok[_big]`            | OK additive outer effect    |
| `hit_effect/outer_effect_good` / `_ok` | Rays                        |
| `hit_effect/judge_good` / `_ok` / `_bad`| The word                    |

### Methods

```cpp
void update(double current_ms);
void draw_effect(float judge_x, float judge_y);
void draw_outer_effect(float judge_x, float judge_y);
void draw_ray_effect(float judge_x, float judge_y);
void draw_text(float judge_x, float judge_y);
bool is_finished() const;
```

Drawing is split so the layers land on the right side of the notes:

| Call                 | Blend      | Position                                   |
| -------------------- | ---------- | ------------------------------------------ |
| `draw_effect`        | normal     | `(judge_x, judge_y)`, faded by 77 or 28     |
| `draw_outer_effect`  | additive   | Centred, scaled by 70, frame from 30 or 68  |
| `draw_ray_effect`    | additive   | Centred, two rays for a GOOD when 73/74 exist |
| `draw_text`          | normal     | `judge_y + move_animation`, frame from 30   |

The additive calls do not switch blend mode themselves: `Player::draw` wraps the outer/ray loop for the whole
`draw_judge_list` in one additive pass (when any entry has an outer texture) and then draws the texts normally, so a
busy lane does not toggle the blend and flush the render batch twice per ring.

`is_finished()` is true once the text fade (28) and, when present, the effect fade (77) have both finished.

### Lifetime

`Player::on_judgment()` adds a `Judgment` for every GOOD and OK, but for a BAD only when a drum caused it (a note that
simply scrolled past shows nothing). At most seven GOOD/OK judgments are alive at once; an OK is always added. The
player draws all effects before the notes, then the outer and ray effects, then the text, so the words always sit on
top of the lane.
