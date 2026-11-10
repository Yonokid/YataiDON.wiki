The `ResultBackground` is the tiled backdrop of the [[scenes-result|result screens]]. It is a thin wrapper over the skin's `result_background.lua`, so the tiling, footer and result title are drawn entirely in Lua.

## Construction

```cpp
ResultBackground() = default;
ResultBackground(PlayerNum player_num, float width);
```

Loads the `ResultBackground` class with `(int)player_num` and the screen width. `player_num` selects the layout: `P1`/`P2` for the single-player screens, `TWO_PLAYER` for [[scenes-result-2p|Result2PScreen]] and `DAN` for [[scenes-dan-result|DanResultScreen]].

## Methods

```cpp
void draw();
```
Calls `ResultBackground:draw` with no arguments; all state lives in the Lua object.

## Where it is used

- [[scenes-result|ResultScreen]] creates it only when the song folder has no `Loading.png`; otherwise the loading art is drawn full-screen instead.
- [[scenes-result-2p|Result2PScreen]] always replaces it with a `TWO_PLAYER` instance.
- [[scenes-dan-result|DanResultScreen]] creates a `DAN` instance.
- [[scenes-ai-battle|AI result]] reuses the single-player background.

The screen draws the background first, then the song info and player panels on top.

## Related

- [[objects-result-fade-in|FadeIn]] draws the same backdrop while it fades in on the normal result screens.
- [[Skinning-Graphics|Skinning graphics]] covers the texture names the Lua script uses.
