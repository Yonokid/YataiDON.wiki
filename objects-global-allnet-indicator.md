`AllNetIcon` draws the AllNet (online status) indicator that most screens show in a corner. The C++ class only owns the Lua object; the sprite frames live in `Scripts/global/allnet_indicator.lua`.

## AllNetIcon

```cpp
AllNetIcon();
```
Loads the `AllNetIcon` class from `Scripts/global/allnet_indicator.lua`, passing `network.is_online()` to `AllNetIcon.new`. If the skin has no such script, `load` returns `false` and every method below becomes a no-op.

| Member | Type | Description |
|---|---|---|
| `online` | `bool` | Last online state seen by `update` |

### Update and Draw

```cpp
void update(double current_ms);
```
Re-reads `network.is_online()` and forwards `(current_ms, online, network.is_outdated())` to the Lua `update`. `is_outdated()` is true when the server's `min_client_version` is newer than this build.

```cpp
void draw(float x = 0, float y = 0);
```
Calls the Lua `draw` with the position. The skin picks the frame: online, offline, or the "outdated client" frame when the update reported `is_outdated()`.

## News Ticker

`Scripts/global/news_telop.lua` draws a bar with the message from `network.news()` scrolling right to left along the bottom of the title and entry screens. The `allnet_indicator.lua` scripts call `NewsTelop.draw()` before the icon. The message is set on the News tab of the website's admin page (200 characters at most; line breaks show as wide spaces; empty hides the bar). Bar position, size and scroll speed are the constants at the top of the script.

## Usage

The object is a plain member of nearly every screen: [[scenes-title|title]], [[scenes-entry|entry]], [[scenes-song-select|song select]], the game screens, the result screens, settings, campaign, reward shop and the loading screen. Each screen calls `update` once per frame and `draw` in its HUD pass, usually next to the [[objects-global-coin-overlay|CoinOverlay]].
