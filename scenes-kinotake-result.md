The Kinotake result screen tallies a team's Kinotake submissions at the end of a credit, before the credit-end screen it was standing in for. It is inserted by [[scenes-result|ResultScreen::credit_end_screen()]] when the server still owes a Kinotake answer, and it returns to whichever screen the credit would have gone to.

It uses the skin name `"kinotake_result"` and is drawn by [[objects-kinotake-result|KinotakeResult]].

## KinotakeResultScreen

Inherits from `Screen`. Constructed with `"kinotake_result"`.

### Members

| Member | Type | Description |
|---|---|---|
| `tally` | `unique_ptr<KinotakeResult>` | The skin-side tally screen; created once the answer has landed |
| `nameplates[2]` | `optional<Nameplate>` | One per seat that played |
| `allnet_indicator`, `coin_overlay` | objects | HUD |
| `wait_since` | `double` | Start of the wait for the server answer |

The screen never chooses its own exit: `next()` reads `global_data.campaign.kinotake_next`, which the result screen stored when it redirected here.

### Lifecycle

```cpp
KinotakeResultScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, clears the tally and records `wait_since`.

`on_screen_end()` clears the tally and both nameplates, resets the network tally with `network.reset_kinotake_tally()`, then calls the base.

### Update

```cpp
std::optional<Screens> update() override;
void start();
```

While there is no tally it waits up to 5 s (`kAnswerTimeoutMs`) for `network.kinotake_pending()`. When the wait is over it leaves through `end_or_game_over(next())` — so the game-over overlay can still play — if nothing was answered. Otherwise `start()` builds a nameplate for every seat that has at least one play and creates `KinotakeResult` from `network.kinotake_tally()`; a skin without the screen's Lua also leaves immediately.

Once the tally exists it is updated with the nameplates, a don calls `tally->skip()` (playing `don` when it consumed the press), and `tally->is_done()` ends the screen through `end_or_game_over(next())`.

### Draw

```cpp
void draw() override;
```

Draws the tally screen, then both nameplates at `tex.nameplate_xy("kinotake_result")`, the second seat offset 640 × `screen_scale` to the right, each with the vertical offset and fade the tally reports. The coin overlay and all-net icon follow.
