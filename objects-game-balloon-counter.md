The `BalloonCounter` shows the balloon that is being hit: the graphic grows stage by stage with every hit, the hits still needed sit in a bubble above it, and the balloon pops with a shake when the last hit lands. [[objects-game-player|Player]] owns it as an `optional<BalloonCounter>`.

## Construction

```cpp
BalloonCounter(int count, bool is_2p);
```

| Parameter | Description                                        |
| --------- | -------------------------------------------------- |
| `count`   | `#BALLOON` hit count from the chart (the total)    |
| `is_2p`   | Draw in the P2 lane position                       |

The constructor takes two shared animations and three textures and throws `std::runtime_error` if an animation has the wrong type:

| Resource  | Id / key                  | Used for                       |
| --------- | ------------------------- | ------------------------------ |
| animation | `6` (`TextStretchAnimation`) | digit squash on each hit    |
| animation | `7` (`FadeAnimation`)     | fade-out after the pop         |
| texture   | `balloon/pop`             | balloon frames                 |
| texture   | `balloon/bubble`          | bubble behind the digits       |
| texture   | `balloon/counter`         | digit frames `0`–`9`           |

## Members

| Member          | Type                    | Description                                     |
| --------------- | ----------------------- | ----------------------------------------------- |
| `balloon_count` | `int`                   | Hits registered so far                          |
| `balloon_total` | `int`                   | Total needed to pop                             |
| `is_popped`     | `bool`                  | Last hit landed; the pop frame is showing       |
| `stage`         | `int`                   | 0–5, `balloon_count * 6 / balloon_total`        |
| `stage_ms`      | `double`                | When the current stage started                  |
| `now_ms`        | `double`                | Latest `update()` timestamp                     |

## Methods

```cpp
void update(double current_ms, int count);
void update_count(int count);
void draw(float y);
bool is_finished() const;
bool has_popped() const;
```

`update()` stores `current_ms`, advances the stretch animation, advances the fade **only** after the pop, then forwards `count` to `update_count()`. `update_count()` clamps the count to `[0, balloon_total]`, recomputes `stage`, restarts the stretch and fade animations on any change, and sets `is_popped` when the count reaches the total. The stage timer also restarts when the count hits `1`, so the first hit always plays the stage-0 frames.

`draw(y)` skips the balloon body until at least one hit has landed, then:

- **Popped** — `balloon/pop` frame `7`.
- **Growing** — `balloon/pop` frames from `STAGE_ART = {2, 3, 4, 5, 6, 6}`. Stage 0 plays art `0`, `1` (83 ms each) then `2`; later stages hold the previous stage's art for the first 167 ms. With `game_balloon_pop_shake` on, the balloon jitters between `-2 * screen_scale` and `+1 * screen_scale` every 67 ms of a 133 ms cycle.
- **Bubble and digits** — the bubble plus `balloon_total - balloon_count` in `balloon/counter`, centred with `game_balloon_counter_margin` (falling back to `game_drumroll_counter_margin`), each digit pushed by the stretch value.

`is_finished()` reports the fade, `has_popped()` whether the last hit landed.

## Skin config keys

| Key                              | Effect                                             |
| -------------------------------- | -------------------------------------------------- |
| `game_balloon_counter_2p_offset` | P2 bubble/digit position. Without it P2 falls back to a legacy `230 * screen_scale` offset with a vertically mirrored bubble |
| `game_balloon_counter_margin`    | Digit spacing; `0` or missing uses `game_drumroll_counter_margin` |
| `game_balloon_pop_shake`         | Enables the jitter before the pop                  |

## Use by Player

Created on the first hit of a balloon (`on_balloon_hit`) with `balloon.count`, then driven every frame by `Player::balloon_counter_manager()`:

- still on the balloon → `update(current_ms, curr_balloon_count)`
- balloon ended without popping → the counter is reset and the `DON_BALLOON_FAILURE` animation plays
- fade finished → reset; with the GEN3 score method the pop also awards `5000` points and a score popup
