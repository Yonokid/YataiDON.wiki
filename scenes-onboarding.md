The onboarding screen appears once, before the first play, when `global_data.needs_onboarding` is set (no skin configured, or a fresh install). It picks the skins to download, the language, online mode and (with online mode on) the online song root, then applies the choice and continues to the [[scenes-loading|loading]] screen (when started without a skin) or the [[scenes-title|title]] screen.

It has no skin of its own: `on_screen_start()` deliberately skips `Screen::on_screen_start()` because there are no textures or sounds to load, and sets `screen_init` itself. Everything is drawn with plain rectangles and text.

## Skins and languages

The screen ships a fixed table of skins, each with a repository URL and an optional parent skin:

| Skin | Parent |
|---|---|
| `PyTaikoGreen` | — |
| `YataiDON14` | `PyTaikoGreen` |
| `YataiDON8` | `YataiDON14` |
| `YataiDON12Asia` | `YataiDON14` |
| `YataiDONNijiiro` | `PyTaikoGreen` |
| `YataiDONRed` | `PyTaikoGreen` |

Selecting a skin also selects its ancestors; deselecting one is refused while a selected skin inherits from it (`required_by()`), and the error is shown under the list. Languages are `en`, `ja`, `zh` and `ko`.

## OnboardingScreen

Inherits from `Screen`. Constructed with the screen name `"onboarding"`.

### Members

| Member | Type | Description |
|---|---|---|
| `selected` | `vector<bool>` | One flag per skin in the table |
| `installed` | `vector<bool>` | Whether `Skins/<name>/Graphics` exists |
| `online` | `bool` | Chosen online mode |
| `online_songs` | `bool` | Whether Hiroba's song manifest should be a song root |
| `songs_added` | `bool` | `apply()` added the song root, so the loading screen must run again |
| `language` | `string` | Chosen language code |
| `row` | `int` | Highlighted row: skin rows first, then language, online, online songs (only while online is on), continue |
| `downloading` / `download_started` | `bool` | Download phase and whether the request was handed to the updater |
| `error` | `string` | Red line under the list |
| `skinless_start` | `bool` | Boot had no skin, so the loading screen has not run yet |

Row indices come from helpers: `language_row()` is `skin_count()`, `online_row()` is `skin_count() + 1`, `songs_row()` is `skin_count() + 2` while online is on (else `-1`), and `continue_row()` follows the last of them. `toggle_row()` toggles whichever row it is given.

## Online songs

With online mode on, an "Online songs (ESE)" row adds `https://yataidon-hiroba.tjadataba.se/song_manifest` to `paths.tja_path` as an [[libs-online-songs|online song root]]. It starts on when that URL is already a root. `apply()` adds the root when the row is on and online mode is on, and removes it otherwise, leaving every other root alone.

### Lifecycle

```cpp
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` resets the selections, marks which skins are already installed, pre-selects the configured skin (with its ancestors), copies the current online mode, language and online song root, and records `global_data.skinless`. Its touch mode is `SCREEN`: there is no drum, and the screen reads taps itself.

`on_screen_end()` calls `Screen::on_screen_end()`.

### Download and apply

```cpp
void begin_download(); // private
bool apply();          // private
```

`begin_download()` requires at least one selected skin. When `Updater::available()` is false, every selected skin must already be installed or the screen reports where to put them. Otherwise it enters the download phase.

In the download phase `update()` waits for any updater pass started by the loading screen, sends one `skin_updater.download()` request per selected-but-missing skin, then polls `skin_updater.snapshot()` for the current file, the file count and failures. A failure shows the first failed skin and stays on the screen.

`apply()` writes online mode, language, the online song root and the active skin into the config, choosing the configured skin when it is a usable leaf and the first usable leaf otherwise. When the skin or language changed (or the boot was skinless) it drops the other screens, reloads the skin and rebuilds them; a failed load restores the previous values and reports an error. On success it clears `global_data.skinless` and `needs_onboarding`, saves the config and leaves for `Screens::LOADING` (skinless boot, or the online song root was just added, so it is synced and scanned) or `Screens::TITLE`.

### Input

```cpp
void handle_tap(Vec2 tap); // private
```

Taps are converted through the camera into the same 720p-space coordinates `draw()` uses. A tap inside the skin list selects that row and toggles it; the language, online, online songs (only while online is on) and continue bands at y 415–600 do the same as their rows.

Keyboard/D-pad: Up/Down (or the `10000 + 1` / `10000 + 3` key ids) move the highlight, wrapping over every row up to Continue. With `keys.gamepad_menu_layout` on, confirm toggles the current row (or starts the download on Continue) and the back key returns to the title unless the boot was skinless. Otherwise the drum scheme applies: don moves down (and starts the download on Continue), kat toggles the current row, and kat on Continue wraps to the top.

### Draw

```cpp
void draw() override;
void draw_line(const std::string& text, float y, int size, Color color); // private
```

Draws a dark background and centred lines scaled by `screen_height / 720`: the welcome title, the skin checklist with `[x]`/`[ ]`, `(installed)` and `(needed by …)` markers, the language, online mode, the online songs row while online is on, Continue, the error line and an input hint that depends on touch, gamepad layout or drum-only input. While online mode is on, a bottom line points to the [[Privacy]] notice. During the download it shows the current skin, file and download count instead of the list.
