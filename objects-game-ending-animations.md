The end-of-song animation is one of three small Lua-backed classes, held in
[[objects-game-player|Player]] as `optional<variant<FailAnimation, ClearAnimation, FCAnimation>>`. Each is only a
handle: the timing, the bachio characters, the letters and the effects live in `game/fail_animation.lua`,
`game/clear_animation.lua` and `game/fc_animation.lua`.

## Which one plays

`Player::spawn_ending_anim(background)` decides, once, when the song ends:

| Condition                                   | Animation      | `kind` passed to the background |
| ------------------------------------------- | -------------- | ------------------------------- |
| Run was skipped (`was_skipped()`)           | none           | —                               |
| No gauge at all                             | none           | —                               |
| Gauge not clear                             | `FailAnimation`| `fail`                          |
| Clear, `bad_count == 0`, `ok_count > 0`      | `FCAnimation`  | `full_combo`                    |
| Clear, `bad_count == 0`, `ok_count == 0`     | `FCAnimation`  | `donderful`                     |
| Clear, with BADs                            | `ClearAnimation`| `clear`                        |

A full combo also switches the Don to `DON_FULL_COMBO`. If the [[objects-game-background|Background]] implements
`handle_ending()`, it receives that `kind`; if it also implements `draw_ending()`, `Player::draw_overlays()` asks the
background to draw the whole animation instead of the variant. `Player::hide_ending_anim` suppresses it entirely
(AI battle lanes).

## ClearAnimation

```cpp
ClearAnimation(bool is_2p);
void update(double current_ms);
void draw();
```

Loads `("ClearAnimation", "clear_animation", is_2p)` and calls `ClearAnimation:update(current_ms)` /
`ClearAnimation:draw()`. Shown when the gauge cleared but the run had misses: the bachio pair fades in and slides
out, the five CLEAR letters pop up one after another, a highlight flashes and sparkles loop over the word.

## FailAnimation

```cpp
FailAnimation(bool is_2p);
void update(double current_ms);
void draw();
```

Loads `("FailAnimation", "fail_animation", is_2p)`. Shown when the gauge did not reach the clear line: the bachio
drops in, falls over and the FAILED text appears.

## FCAnimation

```cpp
FCAnimation(bool is_2p, bool donderful = false);
void update(double current_ms);
void draw();
```

Loads `("FCAnimation", "fc_animation", is_2p, donderful)`. Shown for a no-BAD clear; `donderful` (no OK either) lets
the skin use the All Perfect variant of the sequence. The CLEAR letters and bachio intro are shared with the clear
animation, then the "full combo" text rises, fans open behind it and confetti fires.

## Notes

- The classes hold no state; `is_2p` and `donderful` are passed once at construction and only matter to the Lua.
- All three are constructed in place inside the `variant`, so switching songs (`reload_for_dan()`) or skipping
  (`cut_to_end()` followed by `spawn_ending_anim()`) simply replaces or drops the value.
- The animations are advanced from `Player::update()` through `std::visit` and drawn from `Player::draw_overlays()`
  after the drum, so they cover the lane and the score counter.
