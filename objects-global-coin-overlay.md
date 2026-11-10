`CoinOverlay` draws the "Free Play" label at the bottom of the screen. The C++ class is a thin wrapper; the label and its position come from `Scripts/global/coin_overlay.lua`.

## CoinOverlay

```cpp
CoinOverlay();
```
Loads the `CoinOverlay` class from `Scripts/global/coin_overlay.lua` with no arguments. A skin without that script gets a no-op object.

### Update and Draw

```cpp
void update(double current_ms);
```
Forwards `current_ms` to the Lua `update`. The shipped script does nothing there; the label is static.

```cpp
void draw(float x = 0, float y = 0);
```
Calls the Lua `draw` with `(x, y)`. The script centres the text using the screen width and the `free_play` text config's `x` offset; `y` comes from the text config, so the arguments are effectively ignored.

## Usage

A plain member of the screens that keep the arcade HUD: [[scenes-title|title]], [[scenes-entry|entry]], [[scenes-song-select|song select]], dan select, game over, retry, campaign, reward shop, settings and the result screens. It is drawn next to the [[objects-global-allnet-indicator|AllNet indicator]].
