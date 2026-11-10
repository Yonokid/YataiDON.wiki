The `EntryInfo` is a one-off explanation popup shown the first time a logged-in player opens the reward shop from the [[scenes-entry|entry screen]]. It is entirely skin-drawn: the C++ side only creates it, forwards confirm presses and reports when Lua is done.

## Construction

```cpp
EntryInfo();
```

Loads the `EntryInfo` class from `entry_info.lua`. `unavailable()` is true when the script is missing or defines no `input` function.

## Methods

```cpp
bool unavailable() const;
void update(double current_ms);
bool input();      // false: ignored
void draw();
bool is_done();
```

`input()` takes no direction argument — the popup only reacts to Don. `is_done()` defaults to `true` if Lua cannot answer, so a broken script cannot trap the player on the popup.

## Flow in the entry screen

`open_reward_shop()` shows the popup only when all of these hold:

- A seat has joined with a non-empty access code and the network is online.
- The skin has an `entry_info` script.
- `scores_manager.first_visit(player_id, "reward_info_seen")` is true, so it appears once per account.

The screen enters `EntryState::ENTRY_INFO`, and while there draws the carousel behind it plus the popup. When `is_done()` the popup is destroyed, the state returns to `SELECT_MODE` and `enter_reward_shop()` plays `mode_shop` and starts the carousel fade-out. If the script is missing or unavailable the shop opens directly.

## Related

- [[scenes-entry|Entry screen]] owns the popup and the first-visit check.
- [[objects-entry-bncoin-popup|BanaCoinPopup]] handles the "no card, no shop" case instead.
- [[scenes-reward-shop|Reward shop]] is the destination.
