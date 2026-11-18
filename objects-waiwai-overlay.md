`WaiwaiOverlay` is the Lua overlay used by every waiwai (party mode) screen. One class serves the song select intro, the tutorial, the in-game gauge and the result board — the caller passes the Lua class and script names.

## Construction

```cpp
WaiwaiOverlay(const std::string& class_name, const std::string& script_name);
```

Loads that object and caches `update`, `draw`, `draw_front`, `set_result`, `set_gauge` and `is_finished`. `loaded()` is false when the skin has no such script; every screen checks it before using the overlay.

| Screen | Class / script |
|---|---|
| Waiwai song select | `WaiwaiSongSelect` / `waiwai_song_select` |
| Waiwai tutorial | `WaiwaiTutorial` / `waiwai_tutorial` |
| Waiwai game | `WaiwaiGame` / `waiwai_game` |
| Waiwai result | `WaiwaiResult` / `waiwai_result` |

## Methods

```cpp
void update(double ms, int state);
void draw(double ms);
void draw_front(double ms);
void set_result(int gauge_point, int duet_percent, int message, bool revive, const std::string& collab,
                int rare_total, unsigned rare_hits);
void set_gauge(int point);
int motion() const;
bool is_finished();
```

`update(ms, state)` takes a per-screen `state`: the song-select overlay receives the number of don hits made during the intro, the tutorial the kat hits, the game `0` while playing and `1` once the clock has passed the end, and the result `1` when the player skipped.

`draw()` paints behind the screen's own elements, `draw_front()` in front of them. The game and result screens use both: the overlay's back layer, the characters, then the front layer.

`set_result()` is the result board's data: gauge points, duet percentage, a message id, whether a retry is pending, the song's collab art set, the number of rare notes and a bitmask of the rare notes hit (bit n = the n-th rare note, by either player). `set_gauge(point)` is called every frame by the game with the combined gauge value, so the overlay can animate the shared gauge.

`motion()` reads the script's `motion` field (`-1` when unset); the result screen waits for it before revealing the rest of the screen. `is_finished()` defaults to `false`, which is what keeps the intro and tutorial overlays blocking input until the script says it is done.

## Usage

The overlay is a `std::optional<WaiwaiOverlay>` on each waiwai screen:

- the intro overlay swallows all input (counting don hits) until `is_finished()`;
- the tutorial overlay does the same with kat hits;
- the game overlay is updated with the chart clock and given the gauge each frame;
- the result overlay gets `set_result()` once and is skipped with the confirm button.

See [[scenes-waiwai]] for the screen classes and [[objects-game-gauge]] for the gauge the overlay mirrors.
