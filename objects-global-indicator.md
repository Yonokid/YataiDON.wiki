`Indicator` draws the drum-input prompt for a player slot. It is a thin wrapper over `Scripts/global/indicator.lua`; the state selects which text and drum graphics the skin shows.

## State

```cpp
enum class State { SKIP = 0, SIDE = 1, SELECT = 2, WAIT = 3, CANCEL = 4 };
```
The value is passed to `Indicator.new` and the script maps it to a text key:

| Value | Lua text key |
|---|---|
| `SKIP` | `indicator_text_skip` |
| `SIDE` | `indicator_text_skip` |
| `SELECT` | `indicator_text` |
| `WAIT` | `indicator_text_wait` |
| `CANCEL` | `indicator_text_cancel` |

The C++ enum only carries the value; the meaning and art for each state come from the script.

## Indicator

```cpp
Indicator(State state);
```
Loads the `Indicator` class from `Scripts/global/indicator.lua` with the state as an integer. Every call site currently uses `State::SELECT`: [[objects-entry-player|entry player]], [[scenes-song-select|song select]], [[scenes-dan-select|dan select]] and [[scenes-settings|settings]].

### Update and Draw

```cpp
void update(double current_ms);
```
Forwards `current_ms` to the Lua `update`, which advances the prompt's animations.

```cpp
void draw(float x, float y, float fade = 1.0f);
```
Calls the Lua `draw` with the position and opacity. The script draws the background, the state's text, the drum face and, in `SELECT`, the animated kat/don graphics and pulsing blue arrows.

```cpp
void draw_on(const std::string& screen, float fade = 1.0f);
```
Asks the script where the indicator belongs on a named screen (`screen_pos(screen)` returns `{x, y}`), then calls `draw` there. If the skin does not define `screen_pos`, nothing is drawn. Used with `"song_select"` by song select and settings, and `"dan_select"` by dan select.

```cpp
void draw_top();
```
Calls the optional Lua `draw_top` hook, for art that must sit above the screen's own layers. Dan select calls it after its top overlay; the shipped script does not define it, so it is a no-op there.

## Notes

The C++ side stores no layout: positions, text keys and animations all live in the skin script. A skin that does not script `indicator` gets an object that draws nothing.
