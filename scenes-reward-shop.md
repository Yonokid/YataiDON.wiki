The reward shop spends medals on costumes, heads, bodies, accessories and makeup after a credit — or, when opened from the entry screen, as a standalone visit. The shop itself is [[objects-reward-shop|RewardShop]]; this screen owns the server exchange, the seats, the 60 s timer and the exit.

It uses the skin name `"reward_shop"`.

## RewardShopScreen

Inherits from `Screen`. Constructed with `"reward_shop"`.

### Members

| Member | Type | Description |
|---|---|---|
| `shop` | `unique_ptr<RewardShop>` | The skin-side shop, created once the lineup has landed |
| `timer` | `unique_ptr<Timer>` | 60 s shopping countdown (`kShopSeconds`) |
| `nameplates[2]`, `charas[2]` | `optional<Nameplate>`, `unique_ptr<Chara3D>` | One per participating seat |
| `from_entry` | `bool` | Opened from the entry screen instead of the credit end |
| `joined[2]` | `bool` | Seats taking part, from the resume seats or the credit seats |
| `time_up`, `lineup_requested` | `bool` | Timer fired / lineup request already sent |
| `allnet_indicator`, `coin_overlay` | objects | HUD |
| `wait_since` | `double` | Start of the wait for a server answer (5 s cap) |

### Lifecycle

```cpp
RewardShopScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, reads and clears `global_data.credit.reward_shop_from_entry`, and derives `joined[]` from `global_data.entry.resume_seats` (entry visit) or `global_data.credit.seats` (credit end). It clears the shop, timer and flags and records `wait_since`. An entry visit resets the medals and requests the lineup immediately.

`on_screen_end()` clears the shop, timer, nameplates and models, resets the medals and calls the base.

### Server exchange

```cpp
void request_lineup();
void start();
void dress_chara(int seat, int type, int id);
Screens next_screen() const;
```

`request_lineup()` sends `network.request_reward_shop(seat, code)` for every joined seat with an access code.

`start()` builds a nameplate and model for each seat whose shop answer arrived, then creates `RewardShop` with `(!from_entry, joined, hooks)`. The hooks are the three server/skin bridges: `buy` sends `network.buy_shop_good()`, `preview` calls `dress_chara()` so the model updates while browsing, and `draw_chara` draws the seat's `Chara3D`.

`dress_chara()` applies the item to the seat's `PlayerData` (type 2 = costume, 3 = head, 4 = body, 5 = accessory), rebuilds the model and starts its `DON_GENERAL_LOOP` animation.

`next_screen()` is `Screens::ENTRY` for an entry visit and `Screens::GAME_OVER` after a credit.

### Update

```cpp
std::optional<Screens> update() override;
```

1. `Screen::update()` and the all-net icon.
2. While there is no shop: wait up to 5 s for `network.reward_shop_pending()`. After a credit, the lineup is requested only once the claim has landed, so the balance is fresh. If no seat answered, leave through `end_or_game_over(next_screen())`; otherwise `start()`, and leave the same way if the skin cannot draw the shop.
3. Update the shop, the nameplates and the models.
4. Create the 60 s timer the first time the shop reports `in_shop()`; when it fires, `shop->time_up()`.
5. Apply a finished purchase with `network.take_shop_buy_result()` and `shop->on_buy()`.
6. Feed input to every seat that answered and wants input: left/right/confirm go to `shop->input()`, using that seat's keys when both seats answered and `PlayerNum::ALL` when only one did.
7. `shop->is_done()` leaves through `end_or_game_over(next_screen())`.

### Draw

```cpp
void draw() override;
```

Draws the shop, then each seat's nameplate at `tex.nameplate_xy("reward_shop_2p")` for P2 or `tex.nameplate_xy("reward_shop")` for P1, the countdown timer, the coin overlay and the all-net icon.
