`CampaignEvent` is the Lua-driven campaign animation shown by the [[scenes-campaign|campaign]] screen after entry. The engine only relays input and reads the outcome back; everything visible is in `Scripts/campaign_event.lua`.

## Construction

```cpp
CampaignEvent(const std::string& campaign_id, const std::vector<int>& seats);
```

Loads the `CampaignEvent` object with the campaign id and the list of occupied seats, so one script can show a different scene for 1P and 2P. It caches `update`, `input`, `draw`, `is_done`, `get_reward`, `close`, `get_team` and `get_unlock`.

```cpp
bool unavailable() const;   // no input hook -> the screen skips the event
```

The screen passes `global_data.campaign.name` as the id and builds `seats` from `global_data.entry.resume_seats`, skipping `PlayerNum::ALL`. An empty campaign id means no event at all.

## Methods

```cpp
enum Action { LEFT = 1, RIGHT = 2, DECIDE = 3 };

void update(double current_ms);
bool input(Action action, int player);
void draw();
bool is_done();
int get_reward();
int get_team(int player);
int get_unlock(int player);
```

`input()` returns whether the script accepted the press, which is what decides if the screen plays the kat/don sound. `player` is the seat index (0 or 1).

`get_reward()` returns a costume index to grant to **both** players, or `-1`. `get_team(player)` is written into `global_data.campaign.kinotake_team[seat-1]` and decides which side the player joins in the kinotake tally. `get_unlock(player)` is an extra costume that player earns but does not wear (`-1` for none); the screen reports it to the server with `network.unlock_campaign_costume()`.

The destructor calls the `close` hook, so the script can clean up sounds or timers even when the screen is left early.

## Flow in the screen

1. `CampaignScreen::on_screen_start()` creates the event when `global_data.campaign.name` is set, and drops it if `unavailable()`.
2. Each frame the screen calls `update()`, maps left/right/don per seat (both seats share input in 1P) and calls `input()`.
3. When `is_done()` is true the screen stores the teams, grants the shared costume (`give_reward()` writes `chara_cos_index` / `chara_is_costume`, saves the player and reports the unlock), reports per-seat unlocks, then advances to the next screen.
4. If there is no event the screen advances immediately.

See [[scenes-campaign]] for the screen, and [[objects-kinotake-result]] for where the team choice is used.
