The `BanaCoinPopup` is the small modal the [[scenes-entry|entry screen]] shows around practice mode: paying the practice fee, warning about a short balance, refusing practice in 2P, and explaining why the reward shop cannot be opened. It is a thin wrapper around the `BanaCoinPopup` Lua class in `bncoin_popup.lua`; every visual decision lives in the skin.

## Construction

```cpp
BanaCoinPopup(const std::string& kind, int balance, int cost);
```

Loads the class with `(kind, balance, cost)`. The `kind` strings the entry screen uses:

| Kind | Shown when |
|---|---|
| `practice` | 1P, balance covers `BNCOIN_PRACTICE_COST` |
| `shortage` | 1P, balance is below the practice cost |
| `onlyplay` | 2P, where practice is not available |
| `cantshop` | The reward shop was picked without a card/online login (balance is passed, cost `0`) |

## Methods

```cpp
bool unavailable() const;    // no Lua input function
void update(double current_ms);
bool input(Action action);   // false: ignored
void draw();
bool is_done();
bool paid();                 // practice: the player paid `cost`
```

| `Action` | Value |
|---|---|
| `NONE` | 0 |
| `LEFT` | 1 |
| `RIGHT` | 2 |
| `DECIDE` | 3 |

`input()` returns whatever the Lua `input` function returns, so the screen only plays the `kat`/`don` sound when the popup actually consumed the press. `is_done()` and `paid()` default to `true` / `false` when Lua cannot answer; `paid()` is true only when `get_result()` returns `"pay"`.

## Flow in the entry screen

- Confirming the practice tile sets `BoxManager::bncoin_request`; the screen creates the popup and enters `EntryState::BNCOIN`, playing `mode_practice` for 1P.
- Each frame the popup is updated; when `is_done()` the screen deducts `BNCOIN_PRACTICE_COST` if `paid()`, returns to `SELECT_MODE`, and calls `start_practice()` on payment.
- Confirming the reward shop without a card creates a `cantshop` popup with cost `0` instead of opening the shop.

## Related

- [[scenes-entry|Entry screen]] owns the popup and the balance.
- [[objects-entry-practice-help|PracticeHelp]] is shown after a successful payment.
- [[objects-entry-box-manager|BoxManager]] raises `bncoin_request`.
