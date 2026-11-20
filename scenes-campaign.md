The campaign screen plays a limited-time campaign event between the [[scenes-entry|entry]] screen and the mode carousel — currently the Kinotake team pick. It awards the campaign costume and records the picked teams, then returns to the entry screen with the same seats joined.

It uses the skin name `"campaign"`; the event art is [[objects-campaign-event|CampaignEvent]].

## CampaignScreen

Inherits from `Screen`. Constructed with `"campaign"`.

### Members

| Member | Type | Description |
|---|---|---|
| `event` | `unique_ptr<CampaignEvent>` | The skin-side event, created only when a campaign is active |
| `allnet_indicator`, `coin_overlay` | objects | HUD |

The screen never chooses its own exit: `next()` reads `global_data.campaign.next`, which the entry screen set to `Screens::ENTRY` when it left.

### Lifecycle

```cpp
CampaignScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, clears the event and, when `global_data.campaign.name` is not empty, collects the seats from `global_data.entry.resume_seats` and builds `CampaignEvent(campaign, seats)`. A skin without the campaign script (`event->unavailable()`) drops it, and the screen leaves on its first update.

`on_screen_end()` clears the event and calls the base.

### Input

```cpp
void handle_input();
```

Input is read per seat from the resume seats. With two seats joined each seat uses its own keys; with one seat the input is read with `PlayerNum::ALL`. Left/right/confirm are forwarded to `event->input(action, player)` and play `kat`/`don` when the event consumed them.

### Update

```cpp
std::optional<Screens> update() override;
```

1. `Screen::update()` and the all-net icon.
2. With no event, leave through `on_screen_end(next())`.
3. Update the event and read input.
4. When the event is done: copy both teams into `global_data.campaign.kinotake_team` (`get_team()` per seat), award the reward (`give_reward(event->get_reward())`) when one was chosen, and send each seat's unlock with `network.unlock_campaign_costume()` when the event reports one (`get_unlock(seat)`).
5. Leave through `on_screen_end(next())`.

### Rewards

```cpp
void give_reward(int cos_index);
```

For every non-empty seat id in `scores_manager.player_1/2` it sets `chara_cos_index` and `chara_is_costume`, unlocks the costume on the server when that seat has an access code, saves the costume with `save_player_costume()` and refreshes `scores_manager.player_*_data`.

### Draw

```cpp
void draw() override;
```

Draws the event, then the coin overlay and the all-net icon.
