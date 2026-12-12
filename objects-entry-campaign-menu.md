The `CampaignMenu` is the optional campaign picker shown once per entry, after the mode carousel is ready and before the player leaves for song select. The list of campaigns comes from the server; the skin's `campaign_menu.lua` decides how they are presented and which one is chosen.

## Construction

```cpp
explicit CampaignMenu(const std::vector<std::string>& campaign_ids);
```

Loads the `CampaignMenu` class with the id list as a Lua table. If the skin has no `campaign_menu` script, `unavailable()` is true and the entry screen shows no menu (campaigns are simply skipped).

## Methods

```cpp
bool unavailable() const;          // no Lua input function
void update(double current_ms);
bool input(Action action);         // false: ignored (still opening or turning)
void draw();
bool is_done();
std::string get_choice();          // "skip" when nothing was picked
```

| `Action` | Value |
|---|---|
| `NONE` | 0 |
| `LEFT` | 1 |
| `RIGHT` | 2 |
| `DECIDE` | 3 |

`get_choice()` defaults to `"skip"` when Lua cannot answer. The screen treats `"skip"` as "no campaign" and stores any other value in `global_data.campaign.name`.

## Flow in the entry screen

`update_campaign()` runs when the screen is in `SELECT_MODE`, a player has joined, no login is pending and the cloud animation is done. It fetches `network.active_campaigns()`, removes `mario` (a costume bonus), `touhou` and `imas15` (play-count campaigns: Hiroba hands out one puchichara every three songs played on the cabinet while they run), none of which are menu entries, and then:

- `kinotake` with a `campaign_event` script set `global_data.campaign.name = "kinotake"` and leave immediately.
- An empty list skips the menu.
- Otherwise the menu opens in `EntryState::CAMPAIGN`. Input is routed to it and it is drawn on its own, in place of the carousel.

When `is_done()` the choice is stored and the screen returns to `SELECT_MODE`. A non-empty choice calls `leave_for_campaign()`, which records the joined seats in `global_data.entry.resume_seats` and sets `entry.campaign_resume`, so the entry screen is rebuilt with the same players after the campaign scene finishes.

## Related

- [[scenes-entry|Entry screen]] owns the menu and the campaign flow.
- [[scenes-campaign|Campaign screen]] is where a chosen campaign runs.
- [[objects-entry-box-manager|BoxManager]] must be ready before the menu can open.
