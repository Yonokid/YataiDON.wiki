The `LaneHitEffect` is the flash in the judgment circle each time the player hits a drum: a red frame for DON, a blue frame for KAT, plus an extra frame for good timing. [[objects-game-player|Player]] owns exactly one as `optional<LaneHitEffect>` and replaces it on every hit.

## Construction

```cpp
LaneHitEffect(DrumType type, Judgments judgment);
```

| Parameter  | Description                                    |
| ---------- | ---------------------------------------------- |
| `type`     | `DON` or `KAT`; picks frame `0` or `1`         |
| `judgment` | `GOOD` / `OK` add frame `2`; `BAD` does not    |

Takes animation `0` (`FadeAnimation`, started immediately) and the texture `lane/lane_hit_effect`. A mistyped animation throws `std::runtime_error`.

## Members

| Member     | Type             | Description                       |
| ---------- | ---------------- | --------------------------------- |
| `type`     | `DrumType`       | Which drum colour flashed         |
| `judgment` | `Judgments`      | Whether the timing frame is drawn |
| `fade`     | `FadeAnimation*` | Opacity over the effect's life    |
| `t_effect` | `TextureObject*` | `lane/lane_hit_effect`            |

## Methods

```cpp
void update(double current_ms);
void draw(float y);
bool is_finished() const;
```

`draw(y)` draws frame `0` for DON or frame `1` for KAT (an unexpected `DrumType` logs a warning), then frame `2` when the judgment is `GOOD` or `OK`. `y` is the lane's vertical offset.

## Use by Player

```cpp
void Player::spawn_hit_effects(DrumType drum_type, Side side) {
    lane_hit_effect = LaneHitEffect(drum_type, Judgments::BAD); // judgment parameter workaround
    ...
}
```

The judgment is hard-coded to `BAD` there, so in game only the drum-colour frame is drawn — the timing frame is not used today. `Player::update()` advances the effect and resets it when finished; `Player::draw_overlays()` draws it over the lane cover, under the drum pad flash of [[objects-game-drum-hit-effect|DrumHitEffect]].
