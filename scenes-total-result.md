The total result screen closes a credit: it shows the Don points the seats earned from the gauges they played, then decides whether the credit continues to the [[scenes-reward-shop|reward shop]] or to the [[scenes-game-over|game over]] screen.

The entry point is not the screen but the free function `begin_total_result()`, which is what [[scenes-result|ResultScreen]] calls when a credit ends.

## begin_total_result

```cpp
Screens begin_total_result(); // total_result.h
```

1. Resets `global_data.songs_played` and the pending Don points.
2. For each seat records `global_data.credit_seats[seat]` (whether that seat played anything) and submits the seat's collected gauge lengths with `network.submit_don_points()` when it has an access code.
3. Returns `Screens::TOTAL_RESULT` when the `disable_total_result` skin option is off and the skin has a `total_result` script.
4. Otherwise clears the credit tally (the screen would normally do it on exit — leaving it would pay the same songs again next credit) and returns `after_total_result()`.

`after_total_result()` returns `Screens::REWARD_SHOP` when the `disable_reward_shop` option is off, the skin has a `reward_shop` script, and a medal answer exists or `network.reward_shop_pending()` is set; it clears `global_data.reward_shop_from_entry` first. Otherwise it resets the medals and returns `Screens::GAME_OVER`.

## TotalResultScreen

Inherits from `Screen`. Constructed with `"total_result"`; the content is drawn by [[objects-total-result|TotalResult]].

### Members

| Member | Type | Description |
|---|---|---|
| `tally` | `unique_ptr<TotalResult>` | The skin-side tally; created once the points answer has landed |
| `nameplates[2]` | `optional<Nameplate>` | One per answering seat |
| `charas[2]` | `unique_ptr<Chara3D>` | One per answering seat |
| `allnet_indicator`, `coin_overlay` | objects | HUD |
| `wait_since` | `double` | Start of the wait for the server answer |

### Lifecycle

```cpp
TotalResultScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, clears the tally and records `wait_since`.

`on_screen_end()` clears the tally, nameplates and models, clears the credit tally (`global_data.credit_gauges` / `credit_titles`), resets the Don points and calls the base.

### Update

```cpp
std::optional<Screens> update() override;
void start();
```

While there is no tally it waits up to 5 s (`kAnswerTimeoutMs`) for `network.don_points_pending()`. It then calls `start()`, which builds a nameplate and a looping character model for every seat whose Don points were answered, and creates `TotalResult`. A skin without the screen's Lua goes straight to `after_total_result()` through `end_or_game_over()`.

Once the tally exists it is updated together with the nameplates and models; a don calls `tally->skip()` (playing `don` when consumed), and `tally->is_done()` ends the screen through `end_or_game_over(after_total_result())`.

### Draw

```cpp
void draw() override;
```

Draws the tally, then — once `tally->nameplate_fade()` is above zero — each seat's model at `tex.chara_xy("total_result")`, the second seat 610 × `screen_scale` to the right (the width of one panel), and each nameplate at `tex.nameplate_xy("total_result_2p")` for P2 or `tex.nameplate_xy("total_result")` for P1. The coin overlay and all-net icon follow.
