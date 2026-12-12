`NetworkMsg` shows the network status banner used while the client talks to hiroba: reading a card, logging in, probing the server, or reporting a gacha/shop error. It is a thin wrapper over `Scripts/global/network_msg.lua`.

## NetworkMsg

```cpp
NetworkMsg();
```
Loads the `NetworkMsg` class from `Scripts/global/network_msg.lua` with no arguments. `available` is set to `true` only when the load succeeded, so callers can fall back to their own timing when a skin has no banner.

| Member | Type | Description |
|---|---|---|
| `available` | `bool` | Whether the skin provides the banner |

### Show, hide, update, draw

```cpp
void show(const std::string& label, bool lock_input = true);
void hide();
```
Forward the label / hide request to the script. With `lock_input`, hold the engine input lock while the banner is up (via `set_modal_input_lock` in `libs/math/animation.h`), so presses made during a network wait are dropped instead of buffering for the screen behind it. The label is a key into the script's `NetworkMsg.LABELS` table; each key selects a bar frame, dots animation and text:

| Label | Meaning |
|---|---|
| `clear_reading` | Waiting for the server (card read, login, probe) |
| `clear_reading_ok` | Request succeeded |
| `error_reading_ng`, `error_disconnect` | Read or connection failure |
| `error_not_play`, `error_already_gasha`, `error_offline_gasha` | Gacha refused |
| `error_shop_*`, `shop_get_OK` | Reward shop outcomes |
| `notice_pickup_card`, `error_lost_card`, `error_userdata`, ... | Card and account notices |

Unknown keys draw the bar without text.

```cpp
void update(double current_ms);
```
Forwards the time; the script advances the scrolling dot strip and fade.

```cpp
void draw();
```
Draws the banner. The script owns position, bar frames and the fade in/out.

## Usage

- [[scenes-entry|Entry]] shows `clear_reading` while a login is pending or `network.probing()` is true, and hides it otherwise. The banner is part of the entry flow: the mode select does not become ready while a login is pending.
- [[scenes-title|Title]] uses it for the tournament gacha: `clear_reading` while the request is in flight, then `clear_reading_ok` or `error_<code>` for two seconds before the capsule spins (or the tournament keeps playing). A missing access code shows `error_not_play` locally without contacting the server.
- [[scenes-online-battle|Online Battle]] song select shows `online_searching` and `online_choosing` without the input lock, so back and quit still leave the queue.

Related: [[libs-network|network]], [[objects-title-tournament-attract|TournamentAttract]].