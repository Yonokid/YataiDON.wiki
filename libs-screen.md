`libs/screen.h` is a header-only library: the `Screens` enum, the `Screen` base class every scene derives from, and the helpers that convert between virtual and window coordinates.

## Adding a screen

1. Add the value to `enum class Screens`.
2. Add its name to the `names` array in `screens_to_string()` (and bump the array size). The name is also what `tex.load_screen_textures()` and `audio.load_screen_sounds()` use as the folder name.
3. Derive a class from `Screen`, passing the folder name to the constructor.
4. Create it in `populate_screens()` in `YataiDON.cpp`. The loop holds it as a `std::unique_ptr<Screen>` in `LoopState::screens`.

Screen logic must not run in the constructor; it belongs in `on_screen_start()`.

## Screen IDs

| Value | Screen | Value | Screen |
|-------|--------|-------|--------|
| `TITLE` | Title / attract | `GAME_OVER` | Game over advertisement |
| `ENTRY` | Mode select and login | `INPUT_TEST` | Input test |
| `SONG_SELECT` | Song select | `RETRY_GAME` | Retry credit |
| `SONG_SELECT_2P` | 2P song select | `ONBOARDING` | First-run setup |
| `WAIWAI_SONG_SELECT` | Waiwai song select | `TUTORIAL` | Tutorial |
| `GAME` | 1P gameplay | `CAMPAIGN` | Campaign |
| `GAME_2P` | 2P gameplay | `KINOTAKE_RESULT` | Kinotake result |
| `GAME_PRACTICE` | Practice gameplay | `TOTAL_RESULT` | Credit total result |
| `GAME_DAN` | Dan gameplay | `REWARD_SHOP` | Reward shop |
| `PRACTICE_SELECT` | Practice song select | `WAIWAI_GAME` | Waiwai gameplay |
| `RESULT` | 1P result | `WAIWAI_RESULT` | Waiwai result |
| `RESULT_2P` | 2P result | `WAIWAI_TUTORIAL` | Waiwai tutorial |
| `DAN_SELECT` | Dan select | `WAIWAI_RETRY_GAME` | Waiwai retry |
| `DAN_RESULT` | Dan result | `AI_SELECT` | AI battle song select |
| `SETTINGS` | Settings | `AI_GAME` | AI battle gameplay |
| `LOADING` | Startup loading | `AI_RESULT` | AI battle result |
| `INPUT_CALI` | Input calibration | `BATTLE_SELECT` | Enso battle song select |
| | | `BATTLE_GAME` | Enso battle gameplay |
| | | `BATTLE_RESULT` | Enso battle result |

`screens_to_string()` returns `"UNKNOWN"` for an out-of-range value, and a `fmt::formatter<Screens>` is specialised so screens log by name.

## Lifecycle

```cpp
Screen(std::string name);                       // name = skin folder, e.g. "game"
virtual void on_screen_start();
virtual Screens on_screen_end(Screens next_screen);
virtual std::optional<Screens> update();
virtual void draw();
```

- `on_screen_start()` runs once per entry into the screen. The base implementation sets `audio.set_two_player_mode(two_player_audio())`, then loads the screen's textures and sounds. Overrides normally call `Screen::on_screen_start()` first and then grab texture pointers and build objects.
- `skipped_texture_subsets()` returns the subfolders of the screen's graphic folder that the screen never uses. The base implementation passes it to `load_screen_textures()`, so shared gameplay folders can omit mode-specific subsets; the mode that needs one loads it with `tex.load_folders()`.
- `on_screen_end(next_screen)` runs before the switch: it clears `screen_init`, resets the game-over overlay, unloads all sounds, music and textures, returns free allocator pages to the OS (`platform_trim_heap()`) and returns `next_screen`.
- `update()` returns `std::optional<Screens>`: `std::nullopt` stays, a value requests a switch. The base implementation calls `_do_screen_start()` first, which is what runs `on_screen_start()` lazily and clears buffered input afterwards. If `on_screen_start()` throws, the base logs it, unloads the assets and returns `Screens::SONG_SELECT`.
- `draw()` is the drawing half; the base does nothing.

### Touch input

```cpp
enum class TouchInput { DRUM, SCREEN, TAPS_AS_DRUM };
virtual TouchInput touch_input() const; // TAPS_AS_DRUM unless overridden
```

`_do_screen_start()` applies the screen's mode before `on_screen_start()`, and drops any finger gesture and tap left from the previous screen:

| Mode | Screens | Touch drum | Taps |
|---|---|---|---|
| `DRUM` | gameplay: `GameScreen` and every screen built on it (2P, dan, practice, AI, enso battle, waiwai, tutorial, input calibration), the retry mini-games, input test, waiwai tutorial | shown and played | not used |
| `SCREEN` | settings, entry, every song select, every result, onboarding | hidden | read by the screen (`take_touch_pointer()`, `take_touch_tap()`) |
| `TAPS_AS_DRUM` | everything else (title, dan select, total result, ...) | hidden | each finger press is a left kat, don or right kat by screen third |

A screen may still switch the drum itself afterwards; practice turns it off while paused. On a dual-screen device the drum on the second screen ignores these modes, see [[libs-input#touch|input]].

The loop never calls `on_screen_start()`/`draw()` directly:

```cpp
void _do_draw();          // draw() + game_over.draw() while screen_init
bool in_game_over() const;
std::optional<Screens> update_game_over();
```

`screen_init` is a public `bool`; a screen that finishes drawing itself can clear it to hide.

## Game-over overlay

The base class owns a `GameOverOverlay game_over` and offers:

```cpp
static bool game_over_overlay();                       // !global_data.credit.guest
std::optional<Screens> end_or_game_over(Screens next);
```

Instead of switching to `GAME_OVER`, a screen returns `end_or_game_over(Screens::GAME_OVER)`: when the credit is not guests-only the overlay starts and the call returns `std::nullopt`, so the host screen stays current. While `in_game_over()` is true the loop keeps calling the host's `update()` (so it does not freeze) and then `update_game_over()`, which advances the overlay and ends the screen with `Screens::TITLE` when it finishes. A guests-only credit gets the `GAME_OVER` screen's advertisement as before.

## Coordinate helpers

```cpp
int virtual_to_screen_x(float virtual_x);
int virtual_to_screen_y(float virtual_y);
```

Convert a position in the skin's virtual resolution to window pixels, matching `compute_camera2d()`: letterbox scale, `global_data.camera.zoom`, `h_scale` / `v_scale` and `offset`. Needed wherever a window-pixel rect is required rather than a virtual one — scissor rectangles (`begin_scissor_mode()`), the lane-cover clipping in `Player`, the practice progress bar, the input test and the debug menu. Both return 0 before the skin has set `tex.screen_width`/`screen_height`.
