`AttractAnnounce` draws the badge over the attract loop: the campaign plate with the hopping Don, or the tournament kit icon. It is a thin wrapper over `Scripts/title/attract_announce.lua`.

## AttractAnnounce

```cpp
AttractAnnounce() = default;
AttractAnnounce(const std::string& mode, const std::vector<std::string>& campaigns);
```
Loads the `AttractAnnounce` class with `mode` and the cabinet's active campaign ids (Kinotake removed):

| Mode | Drawn |
|---|---|
| `"campaign"` | Campaign plate, hopping Don and the two rotating captions |
| `"tournament"` | The tournament kit icon only |

A skin without the script gets a no-op object.

YataiDONNijiiro draws the cabinet's event banner (`Graphics/title/banner`) in the top-left corner instead: the 世界大会モード banner in `"tournament"` mode, and in `"campaign"` mode one banner per active campaign that has art (`touhou`: two, `imas15`: one), switching every 200 frames after a 20-frame delay. When none of the active campaigns has a banner it falls back to PyTaikoGreen's plate.

```cpp
void update(double current_ms);
void draw(float fade = 1.0f);
```
`update` forwards the time; the script derives its frame from it and loops every 180 frames, hopping the Don twice per cycle and fading each caption in and out. `draw` forwards the opacity.

## Mode selection

[[scenes-title|Title]] owns one `AttractAnnounce` and rebuilds it when the mode or the campaign list changes (`update_announce`). Each frame it takes `network.active_campaigns()`, removes `"kinotake"` (that campaign has its own [[objects-global-kinotake-indicator|indicator]]), and picks:

- no campaigns left → no badge;
- tournament → `"tournament"`;
- otherwise `"campaign"`, unless the Kinotake indicator is showing, in which case the badge is suppressed.

The badge is drawn while the title is not in `TitleState::OP_VIDEO` and not in `TitleState::TOURNAMENT` (the tournament attract has its own art), after the Kinotake indicator.
