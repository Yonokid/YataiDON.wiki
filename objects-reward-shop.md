`RewardShop` is the Lua shop where medals are exchanged for costumes, accessories and titles. It is opened either from entry (`from_entry`) or after the tally, and the engine supplies the lineup, each seat's balance and the purchase callbacks.

## Construction

```cpp
struct Hooks {
    std::function<void(int seat, int type, int id)> buy;
    std::function<void(int seat, int type, int id)> preview;
    std::function<void(int seat, float x, float y)> draw_chara;
};
RewardShop(bool from_time, const bool joined[2], Hooks hooks);
```

`from_time` is true when the shop was reached from the tally (medal award time) rather than from entry. `joined[seat]` says whether that seat is present.

Both seats get the same lineup — taken from the first answered `ShopSeat` — while ownership is per seat. For every good it resolves `reward_art(type, id)` and loads the icon (puchichara and makeup sheets stack several frames; only the top one is shown). The Lua table it builds:

| Key | Contents |
|---|---|
| `from_time` | The flag above |
| `season` | 1…4 by calendar month, for the art variant |
| `goods` | `{type, id, cost, name, icon}` per item, `icon` being the key for `draw_icon` |
| `players` | Per seat: `{joined, card, now, add, max, daily, weekly, monthly, owned}` |

`now` is the balance *before* this credit's claim (`seat.medals - medals.add` when `from_time`), so the panel can count the award up; `add` is the claim, and `daily` / `weekly` / `monthly` mark which bonus was earned.

The table also gets four closures: `draw_icon(key, cx, cy, size, alpha)`, `buy(seat, type, id)`, `preview(seat, type, id)` and `draw_chara(seat, x, y)`. The first draws from the engine's icon map; the others forward to the hooks.

The destructor unloads every icon.

## Methods

```cpp
bool unavailable() const;         // no update hook
void update(double current_ms);
void input(int seat, Action action);   // LEFT = 1, RIGHT = 2, DECIDE = 3
void on_buy(const ShopBuyResult& result);
void draw();
bool is_done();
bool wants_input(int seat);
bool in_shop();
void time_up();
```

`input()` passes a 1-based seat. `on_buy()` reports `{seat, status, medals}` back to the script after the server answers, so it can show success, "not enough medals" or "already owned" and update the balance. `wants_input(seat)` lets the script lock a seat while its purchase is in flight; `in_shop()` tells the screen whether the shop floor is up (it then starts the shop timer); `time_up()` is called when that timer expires.

## Flow

[[scenes-reward-shop|RewardShopScreen]] decides when to build the shop, requests the lineup (`network.request_reward_shop`), waits for both seats' answers, then:

1. builds nameplates and 3D characters from each seat's `PlayerData`;
2. creates `RewardShop` with hooks that call `network.buy_shop_good()`, re-dress the preview character, and draw it;
3. starts a timer once `in_shop()` is true and forwards `time_up()`;
4. feeds `network.take_shop_buy_result()` into `on_buy()`;
5. forwards left/right/don for every seat that `wants_input()` (both seats share input when only one is present);
6. leaves when `is_done()` — to entry when it came from entry, otherwise through `end_or_game_over()`.

Related: [[objects-total-result]] for `reward_art()` and the icon/name lookup both screens share.
