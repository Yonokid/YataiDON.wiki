The `EntryOverlay` draws the BANAPASS card, payment, and mobile indicators in the corner of the [[entry]] screen. It toggles between an online layout (when `fake_online` is enabled in config) and an offline layout, and always draws the camera overlay on top.

## EntryOverlay

```cpp
EntryOverlay();
```
Loads the overlay textures from the active skin.

### Update and Draw

```cpp
void update(double current_time);
```
Advances any animated overlay frames.

```cpp
void draw();
```
Reads the `fake_online` config flag and draws either the online or offline indicator frame. Draws the BANAPASS "no card" indicator when in offline mode. Always draws the CAMERA overlay in both modes.
