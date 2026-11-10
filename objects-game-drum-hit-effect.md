The `DrumHitEffect` is the flash on the drum pad graphic when a key is pressed — DON lights the red face, KAT lights the blue rim, and the left and right halves have their own art. [[objects-game-player|Player]] keeps live ones in `draw_drum_hit_list` and removes them once `is_finished()`.

## Construction

```cpp
DrumHitEffect(DrumType type, Side side);
virtual ~DrumHitEffect() = default;
```

| Parameter | Description                              |
| --------- | ---------------------------------------- |
| `type`    | `DON` or `KAT`                           |
| `side`    | `LEFT` or `RIGHT` half of the pad        |

The constructor takes animation `1` (`FadeAnimation`, started immediately) and one of four textures:

| `type` | `side`  | Texture             |
| ------ | ------- | ------------------- |
| `DON`  | `LEFT`  | `lane/drum_don_l`   |
| `DON`  | `RIGHT` | `lane/drum_don_r`   |
| `KAT`  | `LEFT`  | `lane/drum_kat_l`   |
| `KAT`  | `RIGHT` | `lane/drum_kat_r`   |

A missing or mistyped animation throws `std::runtime_error`.

## Members

| Member     | Type             | Access    | Description                    |
| ---------- | ---------------- | --------- | ------------------------------ |
| `type`     | `DrumType`       | protected | Which face to light            |
| `side`     | `Side`           | protected | Which half of the pad         |
| `fade`     | `FadeAnimation*` | protected | Opacity over the effect's life |
| `t_effect` | `TextureObject*` | protected | The chosen flash texture       |

The members are protected because scenes subclass this effect for their own drum layouts.

## Methods

```cpp
void update(double current_ms);
virtual void draw(float y);
bool is_finished() const;
```

`update()` advances the fade. `draw(y)` is virtual: the base draws `t_effect` at `y` with the current fade; `y` is the lane's vertical offset, so 2P and dan layouts place the pad themselves.

## Subclasses

| Class | Scene | What it changes |
| ----- | ----- | --------------- |
| `PracticeDrumHitEffect` | [[scenes-game-practice|Practice]] | Draws the big `practice/large_drum_*` pad instead, tinted by `player_index` |
| `InputTestDrumEffect` | [[scenes-input-test|Input test]] | Draws `practice/large_drum_don` scissored to the hit half, so left and right DON look different |

## Use by Player

```cpp
virtual void spawn_hit_effects(DrumType drum_type, Side side);
```

The default implementation resets `lane_hit_effect` and appends a new `DrumHitEffect`, capped at four live entries so a mashed pad cannot grow the list without bound. `TutorialPlayer` overrides it to also record the hit for [[objects-game-tutorial-overlay|TutorialOverlay]], `PracticePlayer` to spawn the big-pad variant.

Every `Player::update()` advances the list and erases finished entries; `Player::draw_overlays()` draws them over the lane cover.
