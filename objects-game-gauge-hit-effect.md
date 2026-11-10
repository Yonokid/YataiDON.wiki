The `GaugeHitEffect` is the burst that flies from the lane into the soul gauge after a note is hit: the note's own icon expands, turns into a coloured ring and fades out. [[objects-game-player|Player]] keeps live ones in `gauge_hit_effect` and erases them when `is_finished()`.

## Construction

```cpp
GaugeHitEffect(NoteType note_type, bool big, bool is_2p);
```

| Parameter   | Description                                              |
| ----------- | -------------------------------------------------------- |
| `note_type` | Selects the note icon (`notes/<n>`)                      |
| `big`       | Big notes use `gauge/hit_effect_circle_big`              |
| `is_2p`     | Draw index for the 2P gauge colour and position          |

Animations, all started in the constructor (a missing or mistyped one throws):

| Id  | Type                     | Role                                |
| --- | ------------------------ | ----------------------------------- |
| `2` | `TextureChangeAnimation` | Frame change; `>= 2` means the ring |
| `31`| `FadeAnimation`          | Circle fade-in                      |
| `32`| `TextureResizeAnimation` | Ring scale                          |
| `33`| `FadeAnimation`          | Fade-out                            |
| `34`| `FadeAnimation`          | Repurposed as the ring's rotation   |

Textures: `gauge/hit_effect` (required), `notes/<note_type>` and `gauge/hit_effect_circle` or `gauge/hit_effect_circle_big`.

## Members

| Member          | Type                     | Description                          |
| --------------- | ------------------------ | ------------------------------------ |
| `note_type`     | `NoteType`               | Icon to draw                         |
| `is_big`        | `bool`                   | Big-note variant                     |
| `is_2p`         | `bool`                   | 2P colours and draw index            |
| `color`         | `Color`                  | Current ring tint                    |
| `width`         | `float`                  | Source texture width                 |
| `dest_width`    | `float`                  | Scaled width                         |
| `dest_height`   | `float`                  | Scaled height                        |
| `x2_pos`        | `float`                  | `x2` offset so the icon grows from its centre |
| `y2_pos`        | `float`                  | Same for `y2`                        |
| `origin`        | `Vec2`                   | Rotation origin                      |
| `rotation_angle`| `float`                  | Ring rotation, degrees               |

## Methods

```cpp
void update(double current_ms);
void draw(float y);
bool is_finished() const;
```

`update()` advances all five animations, then derives the ring tint from the two drivers:

| Condition                            | Colour              |
| ------------------------------------ | ------------------- |
| frame `< 2` or scale `<= 0.70`        | white               |
| scale `<= 0.80`                       | yellow              |
| scale `<= 0.90`                       | orange (1P) / green (2P) |
| larger                                | red (1P) / cyan (2P) |

It also switches the scale and rotation on only once the ring frame is reached, so the note icon itself stays upright.

`draw(y)` draws three layers at the lane offset `y`: the expanding icon (`gauge/hit_effect`, tinted by `color` and the fade-out), the note icon at `game_gauge_hit_effect_note` (shifted by one row on the 2P lane), and the circle, yellow while fading in and white afterwards, multiplied by the fade-out.

`is_finished()` reports the fade-out.

## Use by Player

A `GaugeHitEffect` is spawned when a [[objects-game-note-arc|NoteArc]] finishes its note (`consume_note_finished()`), not at hit time — the arc carries the note to the gauge first:

```cpp
NoteType note_type = it->note_type;
bool is_big = it->is_big;
if (is_big) {
    if (note_type == NoteType::DON) {
        note_type = NoteType::DON_L;
    } else if (note_type == NoteType::KAT) {
        note_type = NoteType::KAT_L;
    }
}
if (note_type == NoteType::BALLOON_HEAD || is_balloon) {
    note_type = NoteType::DON_L;
}
if (!rainbow_arc) {
    gauge_hit_effect.emplace_back(note_type, is_big, arc_player() == PlayerNum::P2);
}
```

Big DON/KAT are promoted to `DON_L` / `KAT_L`, balloon heads become `DON_L`, and rainbow-arc runs skip the effect entirely. `Player::draw_overlays()` draws the effects right after the arcs, at the lane offset; unlike the arcs they are not suppressed by `hide_gauge`.
