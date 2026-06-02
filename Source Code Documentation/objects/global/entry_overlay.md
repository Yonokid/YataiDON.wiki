`EntryOverlay` draws the card-reader and camera availability graphics shown on the [[entry]] screen. The online/offline state is determined at construction from [[config|fake_online]].

## EntryOverlay

```cpp
EntryOverlay();
```
Reads `fake_online` from the config to set the initial online state.

### Update and Draw

```cpp
void update(double current_ms);
```
No-op.

```cpp
void draw(float x = 0, float y = 0);
```
Draws the Banapass OR, card, and Osaifu-Keitai sprites at `(x, y)`, each switching between an online and offline frame. When offline, additionally draws the `BANAPASS_NO` sprite. Always draws the camera sprite.
