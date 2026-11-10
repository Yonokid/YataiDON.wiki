The two-player result screen shows both seats' score panels side by side after a two-player song, then returns to [[scenes-song-select-2p|two-player song select]] — or ends the credit exactly like the single-player screen.

## Result2PScreen

Inherits from [[scenes-result|ResultScreen]] and shares its `"result"` skin name.

### Members

| Member | Type | Description |
|---|---|---|
| `player_1` | `optional<ResultPlayer>` | P1's panel, built with `has_2p = true` |
| `player_2` | `optional<ResultPlayer>` | P2's panel, built with `has_2p = true, is_2p = true` |

### Lifecycle

```cpp
Result2PScreen();
bool two_player_audio() const override; // true
void on_screen_start() override;
std::optional<Screens> update() override;
void draw() override;
double reveal_end_ms() override;
```

`on_screen_start()` calls the base and then forces the two-player layout: `allow_retry` is set to `false` (no revive mini-game after a two-player run), any `Loading.png` background is unloaded, and `background` and `fade_in` are rebuilt for `PlayerNum::TWO_PLAYER` before both `ResultPlayer`s are created.

### Reveal

```cpp
double reveal_end_ms() override;
```

Returns `0` until both panels have finished revealing, then the later of the two reveal ends. Because `ResultScreen` treats `0` as "still revealing", the skip press and the exit gate wait for the slower player.

### Update

```cpp
std::optional<Screens> update() override;
```

1. `Screen::update()`, `fade_in`.
2. Both players update with the same revealed/skipped flags.
3. `update_input_and_timeout()`.
4. The fade-out; when finished it returns `credit_end_screen()` if the player quit or the credit ended, otherwise `Screens::SONG_SELECT_2P` after setting `global_data.returned_from_result`.

The retry branch is not reached because `allow_retry` is false, so `begin_exit()` always fades out.

### Draw

```cpp
void draw() override;
```

Draws the background, the shared song info header, then `player_1` and `player_2`, then the shared overlay (fade-in, fade-out, retry message — never used here — coin overlay and all-net icon).
