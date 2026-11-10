`GogoTime` draws the go-go time effect at the judgment line: the animated fire and, in newer skins, a glowing lane
strip. It is created and destroyed by [[objects-game-player|Player]] when the timeline crosses a `#GOGOTIME` entry
(`is_gogo_time`). All of it is drawn in C++ from `gogo_time/*` textures.

## GogoTime

### Construction

```cpp
GogoTime();
```

| Id  | Type                     | Use                                                |
| --- | ------------------------ | -------------------------------------------------- |
| 24  | `TextureResizeAnimation` | Fire pulse; required, throws when missing          |
| 25  | `TextureChangeAnimation` | Fire frames; `game_gogo_fire_anim` overrides the id |
| 76  | `TextureResizeAnimation` | Lane strip grow-in, optional                       |

The fire fade defaults to `0.5` and can be changed with the `game_gogo_fire_fade` skin config (clamped to 0-1). The
lane strip is used only when animation 76 exists *and* `gogo_time/lane_effect` is in the skin; otherwise there is no
strip. Both fire animations are started in the constructor.

### Members

| Member           | Type                       | Description                                  |
| ---------------- | -------------------------- | -------------------------------------------- |
| `fire_resize`    | `TextureResizeAnimation*`  | Pulse applied to the fire sprite             |
| `fire_change`    | `TextureChangeAnimation*`  | Fire frame cycle                             |
| `fire_fade`      | `float`                    | Fire alpha                                   |
| `lane_resize`    | `TextureResizeAnimation*`  | Lane strip scale, `nullptr` when unavailable |
| `t_fire`         | `TextureObject*`           | `gogo_time/fire`                             |
| `t_lane_effect`  | `TextureObject*`           | `gogo_time/lane_effect`                      |

### Methods

```cpp
void update(double current_ms);
void draw(float judge_x, float judge_y);
```

`update()` advances the fire and, when present, the lane strip.

`draw()` paints the lane strip first, growing vertically only: the height is cut by `(1 - scale)` and shifted down by
half of that so it stays centred, at a fixed 0.5 fade. Then the fire is drawn centred on `(judge_x, judge_y)` with the
current frame, the pulse scale and `fire_fade`.

### Lifetime

`Player::handle_gogotime()` constructs a `GogoTime` and a [[objects-game-fireworks|Fireworks]] when go-go time starts,
and resets the `GogoTime` when it ends; the Don animation follows (`DON_SABI` / `DON_SABI_START`, back to the resting
animation after). `Player::draw()` skips it when `hide_gogo_flame` is set, and `seek_to()` drops it before rebuilding
the chart.
