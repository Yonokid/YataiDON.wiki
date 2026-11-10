`AttractAnnounce` draws the badge over the attract loop: the campaign plate with the hopping Don, or the tournament kit icon. It is a thin wrapper over `Scripts/title/attract_announce.lua`.

## AttractAnnounce

```cpp
AttractAnnounce() = default;
explicit AttractAnnounce(const std::string& mode);
```
Loads the `AttractAnnounce` class with `mode`:

| Mode | Drawn |
|---|---|
| `"campaign"` | Campaign plate, hopping Don and the two rotating captions |
| `"tournament"` | The tournament kit icon only |

A skin without the script gets a no-op object.

```cpp
void update(double current_ms);
void draw(float fade = 1.0f);
```
`update` forwards the time; the script derives its frame from it and loops every 180 frames, hopping the Don twice per cycle and fading each caption in and out. `draw` forwards the opacity.

## Mode selection

[[scenes-title|Title]] owns one `AttractAnnounce` and rebuilds it when the mode changes (`update_announce`). Each frame it takes `network.active_campaigns()`, removes `"kinotake"` (that campaign has its own [[objects-global-kinotake-indicator|indicator]]), and picks:

- no campaigns left → no badge;
- tournament → `"tournament"`;
- otherwise `"campaign"`, unless the Kinotake indicator is showing, in which case the badge is suppressed.

The badge is drawn while the title is not in `TitleState::OP_VIDEO` and not in `TitleState::TOURNAMENT` (the tournament attract has its own art), after the Kinotake indicator.
