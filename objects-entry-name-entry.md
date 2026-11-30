The `NameEntry` is the popup that lets a freshly registered player pick a display name without a keyboard. The skin's `name_entry.lua` draws the picker and returns the chosen string; C++ saves it and pushes it to the server.

## Construction

```cpp
explicit NameEntry(bool is_2p);
```

Loads the `NameEntry` class with a flag telling the skin whether this seat is P2 (the picker is laid out on the 2P side). `unavailable()` is true when the skin has no `name_entry` script; the caller then keeps the default name.

## Methods

```cpp
bool unavailable() const;
void update(double current_ms);
void input(Action action);   // no return value
void draw();
bool is_done();
std::string get_name();      // empty: keep the default name
```

| `Action` | Value |
|---|---|
| `NONE` | 0 |
| `LEFT` | 1 |
| `RIGHT` | 2 |
| `DECIDE` | 3 |

Unlike the other entry popups, `input()` ignores Lua's return value; the screen plays the `kat`/`don` sound for every press while the picker is open.

## Flow in the entry screen

`complete_login()` ends every non-guest login, online or offline, and asks for a name when the account is new:

- it was just registered (card or placeholder code), or is a local placeholder code (`0` / `1`),
- its name still starts with `Player`, `Don-chan` or `Kat-chan`,
- and it has no rows in `scores` or `dan_scores`.

A local profile that is migrated to an online account keeps its name and scores, so it is not asked. Names of placeholder codes stay in `scores.db` and are not sent to the server.

`begin_name_entry()`:

- Creates the picker and stores the slot plus a continuation callback.
- Remembers the previous state, switches to `EntryState::NAME_ENTRY`, stops the entry `bgm` and plays `name_select_bgm` and `name_entry_vo`.
- If the skin has no picker, runs the continuation immediately.

`end_name_entry()` reads `get_name()`. A non-empty name is written into the slot's `PlayerData`, saved with `finish_slot()`, pushed with `network.update_username()` on a detached thread, and the seat's `name_fixed_<n>p` voice plays. The music is restored, `EntryPlayer::refresh_from_player_data()` re-equips the nameplate, the previous state is restored and the continuation runs.

A card scanned before a side is chosen defers the picker: the screen remembers `name_pending_` and calls `begin_name_entry()` once the seat exists in `join_player()`.

## Related

- [[scenes-entry|Entry screen]] owns the picker and the login flow.
- [[objects-entry-player|EntryPlayer]] refreshes its nameplate after the rename.
- [[objects-entry-campaign-menu|CampaignMenu]] is the other full-screen entry popup.
