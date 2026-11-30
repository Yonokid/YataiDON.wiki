`Nameplate` draws a player's identity plate: title background, dan emblem, player badge, name and title. Layout and art come from `Scripts/global/nameplate.lua`; the C++ class only passes the player data.

## Nameplate

```cpp
Nameplate() = default;
Nameplate(const std::string& name, const std::string& title, PlayerNum player_num, int dan, bool is_gold,
          bool is_rainbow, int title_bg);
```
Loads the `Nameplate` class with `(name, title, seat, dan, is_gold, is_rainbow, title_bg, team)`. The extra `team` argument is taken from `global_data.campaign.kinotake_team[seat - 1]` for the P1/P2 seats and is `-1` for every other seat; the script uses it to swap in the Kinotake team frame and art.

| Argument | Description |
|---|---|
| `name` | Player name |
| `title` | Player title |
| `player_num` | Seat (`ALL`, `P1`, `P2`, `TWO_PLAYER`, `DAN`, `AI`) |
| `dan` | Dan emblem frame, or `-1` for none |
| `is_gold` | Use the gold dan emblem |
| `is_rainbow` | Use the animated rainbow title frame |
| `title_bg` | Title background frame; the script also uses it for the shimmer/sparkle treatment |

The class keeps no state of its own; it forwards to the Lua object.

### Update and Draw

```cpp
void update(double current_ms);
```
Forwards `current_ms`; the script advances the rainbow and shimmer animations.

```cpp
void draw(float x, float y, float fade = 1.0f);
```
Forwards the position and opacity. The script draws the title frame (rainbow variant when `is_rainbow`), the dan emblem background and emblem (gold variant when `is_gold`), the player badge, the team art when a team is set, the name and the title, scaling long text down to fit the plate.

## Usage

The plate is rebuilt whenever the player data changes, so callers construct a fresh `Nameplate` rather than mutating one. It appears on [[scenes-entry|entry]] (the active account), [[scenes-song-select|song select]] and dan select (per player), the [[scenes-game|game]] players, the result screens, settings' account options, and the reward shop / total result / kinotake result pair of plates.
