`KinotakeResult` is the Lua tally screen shown after a kinotake (team battle) credit. The engine hands it one `KinotakeTally` and reads back only the done flag, the skip flag and two nameplate coordinates; the layout, counters and animation live in `Scripts/kinotake_result.lua`.

## Data handed to Lua

```cpp
explicit KinotakeResult(const KinotakeTally& tally);
```

Builds a table with:

| Key | Contents |
|---|---|
| `players` | One entry per seat that played and has a team: `{seat (1-based), team, base, total, mine, assist, duet}` |
| `before.kinoko` / `before.takenoko` | Today's team totals minus what this credit's players contributed (`max(0, ...)`) |
| `after.kinoko` / `after.takenoko` | Today's totals after the credit |

The `before` values are what make the counters start from the pre-credit total and count up through this credit's points. `own[team]` accumulates each seat's `total`, so a 2P credit with both seats on the same team subtracts both.

If there is no Lua state the constructor returns without loading; `unavailable()` is then true and the screen advances.

## Methods

```cpp
void update(double current_ms);
bool skip();
void draw();
bool is_done();
std::pair<float, float> nameplate(int seat);
```

`skip()` lets the player cut the animation short. `nameplate(seat)` calls the module's `nameplate` hook with a 1-based seat and returns `{x, y}`; the default is `{0, 0}` when the hook is missing or returns fewer than two values. The screen draws its own `Nameplate` objects at those coordinates, so the skin decides where the players stand.

`is_done()` defaults to `true` when the hook is missing.

## Flow

[[scenes-kinotake-result|KinotakeResultScreen]] waits for the network tally, constructs the object, and each frame updates it, forwards the confirm/skip input, and draws it before the nameplates. When it finishes (or there is nothing to show — `KinotakeTally::any()` is false) the screen resets the tally and moves on, possibly through `end_or_game_over()` (see [[objects-game-over-overlay]]).

Related: [[objects-campaign-event]] for where `global_data.campaign.kinotake_team` is chosen, and [[scenes-kinotake-result]] for the screen.
