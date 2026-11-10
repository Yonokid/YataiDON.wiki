`WarningScreen` is the caution board that plays in the attract loop after the opening video: the warning box slides in, the red X stamps down, the two Don-chan characters animate, and a drumstick hit finishes the sequence. The whole animation is `Scripts/title/warning_screen.lua`; C++ only starts it, advances it and asks when it is done.

## WarningScreen

```cpp
WarningScreen(double current_ms);
```
Loads the `WarningScreen` class with `current_ms`, which the script stores as its start time (the voice-over and swipe sounds fire on an elapsed-time delay from it).

```cpp
void update(double current_ms);
void draw();
bool is_finished();
```
`update` forwards the time; the script advances the board, X, characters, bachi hit and the fade animations. `draw` draws the warning background, board, X, characters, bachi hit, and the movie background at fade-out opacity. `is_finished` is the fade-out flag, defaulting to `true` if the script is missing or errors.

The script composes the pieces itself:

| Part | What it does |
|---|---|
| Board | Three chained move animations slide `title/warning/warning_box` down, up and into the centre; its `y` offsets the characters |
| Warning X | `x_lightred` background plus `x_red` foreground scaling in; plays `error` once past full scale |
| Characters | `chara_0` / `chara_1` frame animations with trailing shadows; drives the shadow fade |
| Bachi hit | `bachi` and `bachi_hit`; plays `bachi_hit` once on its first update |
| Overlays | `title/warning/background` behind, `title/movie/background` at fade-out opacity in front |

The voice-over (`warning_voiceover`) and `bachi_swipe` sounds play once, after the script's elapsed-time delay, while the characters are still animating.

## Role in the title flow

[[scenes-title|Title]] creates the object lazily on entering `TitleState::WARNING` and resets it when it finishes. The attract loop is:

`OP_VIDEO` → `WARNING` → `ATTRACT_VIDEO` → `ATTRACT_CAMERA` → (`TOURNAMENT` if the server reports one) → `OP_VIDEO`.

If the skin has no op videos the loop skips `OP_VIDEO` straight to `WARNING`; if it has no attract videos it skips `ATTRACT_VIDEO` straight to `ATTRACT_CAMERA`.

## Caution board vs. tournament caution

This object is the attract sequence's warning board. Separately, the title draws the `tournament/caution` texture whenever a tournament is configured and the screen is not in `TitleState::TOURNAMENT`: frame `0` while the tournament is online, frame `1` while it is offline. That overlay is drawn directly by `TitleScreen::draw`, not by `WarningScreen`.

Related: [[objects-title-attract-scene|AttractScene]], [[objects-title-attract-announce|AttractAnnounce]].
