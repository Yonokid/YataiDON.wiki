`KinotakeIndicator` draws the Kinotake Battle team panel: which team (kinoko or takenoko) is leading, and an assist badge for the costume a player is wearing. The C++ class works out the state; `Scripts/global/kinotake_indicator.lua` draws it.

## KinotakeIndicator

```cpp
KinotakeIndicator() = default;
explicit KinotakeIndicator(const std::string& mode);
```
Loads the `KinotakeIndicator` class with `mode`. Two layouts exist: `"attract"` (title screen, bottom right) and `"entry"` (entry screen, top centre). A skin without the script gets a no-op object.

```cpp
void set(int leader, int assist);
```
Forwards the team state to the script.

| Argument | Values |
|---|---|
| `leader` | `0` kinoko leading, `1` takenoko leading, `-1` even |
| `assist` | Badge frame from the player's costume, `-1` for none |

```cpp
bool refresh();
```
Recomputes the state and calls `set`. Returns `false` when the Kinotake campaign is not active (`network.active_campaigns()` does not contain `"kinotake"`), so callers can skip drawing. When it is active it looks at the P1 and P2 seats in order; a player wearing a Kinotake costume (`kinotake_costume_team` on `chara_cos_index`) sets the assist badge to `0` for kinoko or `4` for takenoko, and the scan stops at the first match. The leader comes from `network.kinotake_leader()`, which is derived from the server's kinoko/takenoko totals.

```cpp
void update(double current_ms);
void draw(float fade = 1.0f);
```
`update` forwards the time (the panel's sparkles pulse on it). `draw` forwards the opacity; the script draws the panel, the VS pill for the current leader, the pulsing sparkles on the leading half, and the assist badge when one is set.

## Usage

- [[scenes-title|Title]] creates it with `"attract"` and calls `refresh()` every frame. It is drawn only while a campaign is active and the screen is not showing the op video or the tournament attract.
- [[scenes-entry|Entry]] creates it with `"entry"` and only calls `refresh()` when `global_data.campaign.kinotake_team[0]` or `[1]` is set (the entry campaign flow filled them), so the panel does not appear for a player who is not in the campaign.

`global_data.campaign.kinotake_team` is also passed to [[objects-global-nameplate|Nameplate]], which draws the team frame and team art on the player plate during the event.
