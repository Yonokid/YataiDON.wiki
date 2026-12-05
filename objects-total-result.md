`TotalResult` is the end-of-credit tally ("total result") shown before the reward shop. The engine collects each seat's song points, titles and presents, loads the reward icons, and the Lua module `Scripts/total_result.lua` draws and animates the whole screen.

## Reward art

```cpp
struct RewardArt {
    std::string name;    // from Models/costume_names.json
    fs::path icon;       // Models/<dir>/<id>.png
    int frames;          // frames stacked in the sheet, icon is the top one
};
RewardArt reward_art(int type, int id);
```

| Type | Icon directory | Names key |
|---|---|---|
| 2 | `Models/costume_icon` | `costume` |
| 3 | `Models/costume_head_icon` | `head` |
| 4 | `Models/costume_body_icon` | `body` |
| 5 | `Models/acce` (two frames) | `puchichara` |
| 7 | `Models/paint` (twelve frames) | `paint` |

Anything else returns an empty `RewardArt`. The name comes from the `costume` / `head` / `body` / `puchichara` / `paint` object in `costume_names.json`, keyed by the id; a missing or malformed file only logs a warning. This helper is shared with [[objects-reward-shop]].

## Construction

```cpp
TotalResult();
```

For each answered `DonSeat` it builds:

| Key | Contents |
|---|---|
| `songs` | `{title, points}` per song, from the seat's Don point answer (`network.don_seat(i).songs`) |
| `titles` | `{name, points}` per earned title |
| `presents` | `{type, id, name, icon, next_aim}` per present, `icon` being the key for `draw_icon` |
| `current` / `aim` | Progress toward the next reward track |

plus the top-level `month` (1…12) so the module can pick seasonal art. Each present's icon is loaded once into an internal map and drawn through the `draw_icon(key, cx, cy, size, alpha)` closure. The destructor unloads them.

If there is no Lua state the constructor returns early and `unavailable()` is true.

## Methods

```cpp
bool unavailable() const;
void update(double current_ms);
bool skip();
void draw();
bool is_done();
float nameplate_fade();
```

`skip()` cuts the animation short. `nameplate_fade()` returns the opacity the screen should use for its nameplates (default `0`), so the skin can fade them in with the tally. `is_done()` defaults to `true` when the hook is missing.

## Flow

`begin_total_result()` (in the scene) skips the screen when the `DISABLE_TOTAL_RESULT` skin option is set or the script is missing, and otherwise returns `Screens::TOTAL_RESULT`. [[scenes-total-result|TotalResultScreen]] builds the object, forwards update/skip input, draws it with the seat nameplates and characters on top, and on finish goes to [[scenes-reward-shop]] (unless `DISABLE_REWARD_SHOP` or no medals) or through `end_or_game_over()` — see [[objects-game-over-overlay]].
