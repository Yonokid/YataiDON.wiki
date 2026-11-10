`TournamentAttract` is the tournament (taikai) attract screen shown after the camera scene when the server reports a tournament. It also runs the prize-capsule gacha: the player presses Enter, the client asks the server for a puchichara, and the result spins on screen. All animation is `Scripts/title/tournament_attract.lua`.

## TournamentAttract

```cpp
explicit TournamentAttract(double current_ms);
~TournamentAttract() override;
```
Loads the `TournamentAttract` class with `current_ms` so the script can start its clock at the right point. The destructor calls `close`, which stops the gacha background music. Copying is deleted.

The script has two phases: `title` (info slides and banner, 20 seconds) and `gacha` (capsule machine animation), then `done`.

```cpp
void update(double current_ms);
void draw();
bool is_finished();
```
`update` advances the phase and fires the scripted sound cues (`gacha_*` sounds, voice lines) at fixed frames. `draw` draws the info/banner in `title`, or the capsule scene in `gacha`. `is_finished` is true in the `done` phase, defaulting to `true` if the script is missing or errors.

```cpp
bool can_spin();
void spin(int puchichara);
```
- `can_spin` is true while the script is in the `title` phase, i.e. the machine is idle and ready for another request.
- `spin` starts the capsule animation for a puchichara id. The script maps the id into its 0-14 capsule range.

## Gacha flow in the title screen

[[scenes-title|Title]] creates the object lazily on entering `TitleState::TOURNAMENT` and drops it when `is_finished()` is true and no gacha is in flight; the loop then returns to `TitleState::OP_VIDEO`.

`update_gacha` runs every frame:

1. A pending `network.take_gacha_result()` is consumed. A valid puchichara shows `clear_reading_ok` on the [[objects-global-network-msg|NetworkMsg]] banner; an error shows `error_<code>` and plays the error sound.
2. After the two-second message, the banner hides and `spin(puchichara)` starts the capsule (if the result was valid).
3. `gacha_busy` stays set until the request finished, the message is gone, and `can_spin()` is true again.

Pressing `Enter` when `can_spin()` is true and the network is a tournament starts a request. An empty/placeholder access code (`""`, `"0"`, `"1"`) shows `error_not_play` without contacting the server; otherwise `network.spin_gacha(code)` runs with `clear_reading` on screen. While `gacha_busy`, the title ignores the confirm input that would otherwise enter the game.

The tournament state also changes the title's caution board: `tournament/caution` is drawn with frame `0` when the tournament is online and frame `1` when it is offline.
