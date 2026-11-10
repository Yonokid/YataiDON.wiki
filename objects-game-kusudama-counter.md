The `KusudamaCounter` is the shared counter for a `#KUSUDAMA` note in a 2P / waiwai chart: both lanes feed one kusudama, and the skin decides how it looks. All counting, animation and drawing live in `game/kusudama_counter.lua`; the C++ side is a thin [[libs-file-script|LuaScript]] wrapper that forwards state and reads flags back. [[objects-game-player|Player]] owns it as an `optional<KusudamaCounter>`.

## Construction

```cpp
KusudamaCounter(int total);
```

Loads the skin script `kusudama_counter` (class `KusudamaCounter`) with `total` — the `#KUSUDAMA` hit count — and caches its functions. It also reads an optional field from the script:

```lua
self.fx = true   -- the skin has the effect layers
```

## Members

| Member           | Type                      | Description                                  |
| ---------------- | ------------------------- | -------------------------------------------- |
| `fx`             | `bool`                    | Script advertised the effect layers          |
| `fn_update`      | `sol::protected_function` | `update(current_ms, count)`                  |
| `fn_miss`        | `sol::protected_function` | `miss(current_ms)`                           |
| `fn_draw`        | `sol::protected_function` | `draw()`                                     |
| `fn_popped`      | `sol::protected_function` | `has_popped()`                               |
| `fn_missed`      | `sol::protected_function` | `has_missed()`                               |
| `fn_finished`    | `sol::protected_function` | `is_finished()`                              |

## Methods

```cpp
void update(double current_ms, int count);
void draw();
void miss(double current_ms);
bool is_finished();
bool has_popped();
bool has_missed();
bool can_miss() const;
```

| Method         | Behaviour                                                        |
| -------------- | ---------------------------------------------------------------- |
| `update`       | Forwards the shared hit count (`Player::kusudama_shared_hits`)    |
| `miss`         | Tells the script the kusudama was not popped in time              |
| `has_popped`   | `has_popped()` from the script, `false` when absent               |
| `has_missed`   | `has_missed()` from the script, `false` when absent               |
| `is_finished`  | `is_finished()` from the script, **`true`** when absent, so a broken script never leaves a counter stuck on screen |
| `can_miss`     | `fx` — only skins with the effect layers keep the counter alive after a failed kusudama |

## Use by Player

`Player::on_kusudama_hit()` creates the counter on the owner lane (`kusudama_owner()` — the partner lane in 2P) with the note's count and updates it with `kusudama_shared_hits`, so hits from both players land in the same counter.

`Player::kusudama_counter_manager()`:

| State                                | Action                                      |
| ------------------------------------ | ------------------------------------------- |
| kusudama ended, not popped, `can_miss()` | `miss(current_ms)` — the ball falls       |
| kusudama ended, not popped, no `fx`  | reset                                       |
| alive                                | `update(current_ms, kusudama_shared_hits)`; reset once `is_finished()` |

Drawing: a counter without a partner is drawn by its own `Player::draw_overlays()`; a shared one is drawn by `Player::draw_shared_kusudama()`, which `GameScreen::draw_players()` calls for both lanes after the 2P lane so the kusudama covers both.

## Lua contract

| Item      | Value                                                                    |
| --------- | ------------------------------------------------------------------------ |
| Script    | `Scripts/game/kusudama_counter.lua`                                      |
| Class     | `KusudamaCounter`                                                        |
| Functions | `new(total)`, `update(current_ms, count)`, `miss(current_ms)`, `draw()`, `has_popped()`, `has_missed()`, `is_finished()` |
| Fields    | `fx` (boolean on the instance, optional)                                  |

All textures, stages and timings are the script's; the C++ side uses no animation ids or skin-config keys.
