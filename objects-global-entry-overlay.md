`EntryOverlay` draws the card-reader and camera availability graphics (Banapass, Osaifu-Keitai, camera) shown on the [[scenes-entry|entry]] screen and the [[scenes-title|title]] screen. The C++ class only forwards to `Scripts/global/entry_overlay.lua`.

## EntryOverlay

```cpp
EntryOverlay();
```
Loads the `EntryOverlay` class from `Scripts/global/entry_overlay.lua`, passing `network.is_online()` to `EntryOverlay.new`. Without that script every method is a no-op.

| Member | Type | Description |
|---|---|---|
| `online` | `bool` | Last online state seen by `update` |

### Update and Draw

```cpp
void update(double current_ms);
```
Re-reads `network.is_online()` and forwards `(current_ms, online)` to the Lua `update`.

```cpp
void draw(bool title_screen);
```
Calls the Lua `draw` with `title_screen`. The script draws the Banapass OR, card and Osaifu-Keitai sprites, the `banapass_no` sprite when offline, and the camera sprite, all using an online/offline frame. On the title screen the group is shifted right by `155 * screen_scale`; on the entry screen it sits at the left edge.

## Usage

[[scenes-title|Title]] creates a permanent member and draws it every frame with `true`, after the [[objects-global-coin-overlay|CoinOverlay]] and [[objects-global-allnet-indicator|AllNet indicator]]. [[scenes-entry|Entry]] draws it with `false` before its coin and AllNet overlays, next to the [[objects-global-network-msg|NetworkMsg]] banner and the entry [[objects-global-timer|Timer]].
