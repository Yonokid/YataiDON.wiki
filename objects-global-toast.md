`Toast` shows short on-screen notifications over any screen. It is a thin wrapper over `Scripts/global/toast.lua`; the main loop in `YataiDON.cpp` owns one instance, creates it once the skin provides a `toast` script, and drops it on every skin reload.

## notify

```cpp
void notify(std::string text);
```
Declared in `libs/notify.h`. Safe to call from any thread: the text is queued and `Toast::update` hands it to the script on the main thread. Without a `toast` script the messages are dropped.

Current senders:

| Message | Source |
|---|---|
| `Added to favorites` / `Removed from favorites` | `Navigator::toggle_favorite` |
| `Song list refreshed` | `SongSelectPlayer`, every time F5 reloads the current folder |
| `Skin updates installed` | Main loop, when a `skin_updater` pass that wrote files ends without failures |
| `Update available, downloading` | `NetworkClient::update`, Android build only, when a newer APK is found |
| `Update available` | `NetworkClient::update`, once per session, when the server's `min_client_version` is newer than this build or (release desktop builds) the published binary checksum differs |

## Toast

```cpp
Toast();
```
Loads the `Toast` class from `Scripts/global/toast.lua` with no arguments. `available` is `true` only when the load succeeded.

```cpp
void update(double current_ms);
void draw();
```
`update` forwards each queued message to `Toast:show(message)`, then `Toast:update(current_ms)`. `draw` calls `Toast:draw()`. The script owns position, timing, stacking and fade; PyTaikoGreen shows one banner at the top left, built from the costume-menu box slices copied to `Graphics/global/toast/` (so a child skin that restyles the costume menu keeps a working toast) (red `1p` set, or blue `2p` set when the user plays as P2), and a new message replaces the current one.
