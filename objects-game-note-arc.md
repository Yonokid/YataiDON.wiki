The `NoteArc` is the trail a hit note leaves between the judgment circle and the soul gauge. The engine only owns its timing and lifetime; the curve, the note icon and the trailing fireworks are drawn by the skin's `game/note_arc.lua`. [[objects-game-player|Player]] keeps them in `draw_arc_list`.

## Construction

```cpp
NoteArc(NoteType note_type, double current_ms, PlayerNum player_num, bool big, bool is_balloon,
        float start_x = 0, float start_y = 0, bool rainbow_arc = false, bool synchro = false,
        bool fade = false);
```

| Parameter     | Description                                              |
| ------------- | -------------------------------------------------------- |
| `note_type`   | Note that was hit; picks the icon                        |
| `current_ms`  | Song time of the hit, the arc's start                    |
| `player_num`  | Lane whose gauge the arc flies to                        |
| `big`         | Big note                                                 |
| `is_balloon`  | Balloon head (longer lifetime)                           |
| `start_x/y`   | Judgment-circle position; `0, 0` means "use the default" |
| `rainbow_arc` | Rainbow run: no [[objects-game-gauge-hit-effect|GaugeHitEffect]] afterwards |
| `synchro`     | The 2P partner hit the mirrored note                     |
| `fade`        | The note fades from 1 to 0 over its flight (enso battle) |

Before loading the script the note type is normalised: a big `DON` / `KAT` becomes `DON_L` / `KAT_L`, and a balloon head (or any `is_balloon` arc) becomes `DON_L`.

## Members

| Member                | Type       | Description                                        |
| --------------------- | ---------- | -------------------------------------------------- |
| `note_type`           | `NoteType` | Public; read by `Player` to spawn the gauge effect  |
| `is_big`              | `bool`     | Public; same                                         |
| `is_balloon`          | `bool`     | Balloon arcs live 1.5× as long                       |
| `arc_duration`        | `int`      | Frames, 31 by default                                |
| `current_progress`    | `float`    | 0–1 along the arc                                    |
| `elapsed_ms`          | `double`   | Time since the hit, keeps running after the arc      |
| `start_ms`            | `double`   | Hit timestamp                                        |
| `firework_frames`     | `int`      | Length of the trailing fireworks, read from the script |

## Methods

```cpp
void update(double current_ms);
void draw(float y);
bool is_finished() const;
bool is_note_finished() const;
bool consume_note_finished();
```

`update()` sets `elapsed_ms = max(0, current_ms - start_ms)` and `current_progress = min(1, elapsed / (arc_duration * 16.67))`.

`is_finished()` is `elapsed >= arc_duration * 16.67` (×1.5 for a balloon) plus `firework_frames * 16.67`, so the fireworks can play out after the arc itself has landed.

`is_note_finished()` is `current_progress >= 1.0`; `consume_note_finished()` returns that once and then `false` forever, which is how `Player` spawns exactly one gauge effect per arc.

`draw(y)` forwards `y`, `elapsed_ms` and the arc duration to the script.

## Use by Player

| Where                        | Action                                            |
| ---------------------------- | ------------------------------------------------- |
| `on_note_correct()`          | One arc per hit, except `KUSUDAMA` notes, with `judge_x`/`judge_y` as the start |
| `on_drumroll_hit()`          | One arc per drumroll hit, `DrumType` as the note type |
| `Player::update()`           | On `consume_note_finished()` spawn the `GaugeHitEffect`; erase on `is_finished()` |
| `Player::draw_arcs()`        | Draw every arc at `arc_y`, the lane's offset set in `draw_overlays()` |

Arcs are skipped entirely while `hide_gauge` is set (the AI lane), and the AI battle scene calls `Player::draw_arcs()` itself so the arcs land on the overlay's gauge.

## Lua contract

| Item      | Value                                                                          |
| --------- | ------------------------------------------------------------------------------ |
| Script    | `Scripts/game/note_arc.lua`                                                    |
| Class     | `NoteArc`                                                                      |
| Functions | `new(note_type, big, is_balloon, player_num, start_x, start_y, rainbow_arc, synchro, fade)`, `draw(y, elapsed_ms, duration_ms)` |
| Fields    | `firework_frames` (optional number, read after construction)                    |
