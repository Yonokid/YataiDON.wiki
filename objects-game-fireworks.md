`Fireworks` plays the explosion that marks the start of go-go time. It is created together with
[[objects-game-gogo-time|GogoTime]] by [[objects-game-player|Player]] when a `#GOGOTIME` section begins, drawn in the
lane, and dropped as soon as its frames have played. All art is C++: animation 23 and the `gogo_time/explosion`
texture.

## Fireworks

### Construction

```cpp
Fireworks();
```

Requires animation 23 as a `TextureChangeAnimation` (a wrong type throws) and starts it immediately. The texture is
optional: a skin without `gogo_time/explosion` simply draws nothing.

### Members

| Member           | Type                       | Description                                |
| ---------------- | -------------------------- | ------------------------------------------ |
| `explosion_anim` | `TextureChangeAnimation*`  | Explosion frame cycle (id 23)              |
| `t_explosion`    | `TextureObject*`           | `gogo_time/explosion`                      |

### Methods

```cpp
void update(double current_ms);
void draw();
bool is_finished() const;
```

`update()` advances the frame animation. `draw()` does nothing once the animation finished or when the texture is
missing, so the last frame is not left on screen.

The explosion is drawn once per texture slot, because the skin's `gogo_time/explosion` holds several placements:

| Skin config                    | Effect                                                          |
| ------------------------------ | --------------------------------------------------------------- |
| `game_gogo_explosion_tilt`     | Six slots with a fixed fan of rotations (`2, 1, 0, 0, -1, -2` times the value), the last two mirrored |
| `game_gogo_explosion_slots`    | Number of slots (default 5, max 32); its `y` mirrors every slot from that index on |
| neither                        | Five slots, no mirroring                                        |

`is_finished()` returns true when there is no animation or the animation finished;
`Player::update()` then resets the optional, so the object lives exactly one burst.
