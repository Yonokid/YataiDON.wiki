The `EntryOverlay` is the corner graphic on the [[scenes-entry|entry screen]] and the [[scenes-title|title screen]] that reports card-reader and camera state. It lives in `src/objects/global/` because both screens share it; the class is a thin wrapper over the skin's `entry_overlay.lua`.

## Construction

```cpp
EntryOverlay();
```

Loads the `EntryOverlay` class with the current `network.is_online()` value, so the first frame is already correct.

## Members

| Member | Type | Description |
|---|---|---|
| `online` | `bool` | Last known network state, refreshed by `update()` |

## Methods

```cpp
void update(double current_ms);
void draw(bool title_screen);
```

`update()` refreshes `online` from `network.is_online()` and passes both the time and the flag to Lua. `draw()` forwards `title_screen` so the skin can place the overlay differently on the title screen (`true`) and on entry (`false`).

On the entry screen it is drawn after the name picker and popups; the coin and AllNet overlays follow it.

The default skin's script draws the BANAPASS OR, card and Osaifu-Keitai icons plus the camera icon, all switching frame with the online flag, and adds the "no card" icon while offline. On the title screen it shifts the group right (`x = 155 * scale`) instead of sitting at the left edge.

## Related

- [[scenes-entry|Entry screen]] draws it with `title_screen = false`.
- [[scenes-title|Title screen]] draws it with `title_screen = true`.
- [[objects-global-entry-overlay|EntryOverlay (global)]] covers the same object from the shared-object side.
