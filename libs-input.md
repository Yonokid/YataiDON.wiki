`libs/input/` reads the keyboard, mouse, gamepads, touch, the touch drum and MIDI. It is deliberately separate from the graphics layer so keyboard polling can run on its own thread. All key values are **SDL scancodes** (what `config.toml` stores, e.g. `f11` → `SDL_SCANCODE_F11`).

## Polling

```cpp
extern std::atomic<bool> input_thread_running;
extern std::thread input_thread;

void input_polling_thread();
void poll_keyboard_once();
void poll_touch_once();
void poll_input_events();
```

Every build except iOS and web defines `YATAIDON_INPUT_THREAD`: `game_main()` starts `input_polling_thread()`, which calls `poll_keyboard_once()` every 500 µs and buffers press/release events. iOS and web do not have the thread, so the main loop calls `poll_keyboard_once()` itself once per frame. Either way the main thread calls `poll_input_events()` at the top of `run_frame()` to snapshot the buffered state (pressed edges, typed characters, wheel) and `poll_touch_once()` for touch events.

`poll_keyboard_once()` compares the current SDL keyboard state with the previous one (on Windows through `win32_is_key_down_native()`), skips everything while input is locked or a modal on-screen keyboard is up, and pushes into the shared buffers.

## Raw state

```cpp
bool key_down(int scancode);
bool key_pressed(int scancode);
int key_pressed_next();     // next scancode pressed this frame, 0 when none; consumes it
int char_pressed();         // next typed codepoint, 0 when none; consumes it
float mouse_wheel();
Vec2 mouse_position();
bool mouse_down(int button);   // SDL_BUTTON_LEFT etc.
bool mouse_pressed(int button);
void show_cursor();
void hide_cursor();
```

These read the per-frame snapshot, so they are only meaningful on the main thread.

## Buffered keys

```cpp
bool check_key_pressed(int key, float* strength = nullptr);
bool check_key_released(int key);
void clear_input_buffers();
```

`check_key_pressed()` / `check_key_released()` consume the event they report, so a press is seen once. `strength` receives the pressure when the backend reports one. With `keys.gamepad_menu_layout` on, `check_key_pressed()` remaps the restart and back keys to gamepad buttons on gameplay screens. `clear_input_buffers()` drops everything buffered; the loop calls it on every screen change and after a screen starts, so hits made during a fade do not carry over.

## Gamepads

```cpp
int take_gamepad_button_pressed();                          // -1 when none; 0 is a real button
void submit_gamepad_button_press(int button, float strength = 1.0f);
void shutdown_sdl_joysticks();
```

Button numbers are the ones `config.toml` stores. `take_gamepad_button_pressed()` covers mapped gamepads and plain SDL joysticks alike; `submit_gamepad_button_press()` injects a discrete press into the same buffer (used by the input test and calibration screens).

## Drum, menus and MIDI

```cpp
bool is_input_key_pressed(const std::vector<int>& keys, const std::vector<int>& gamepad_buttons,
                          float* strength = nullptr);
bool is_l_don_pressed(PlayerNum player_num = PlayerNum::ALL, float* strength = nullptr);
bool is_r_don_pressed(PlayerNum player_num = PlayerNum::ALL, float* strength = nullptr);
bool is_l_kat_pressed(PlayerNum player_num = PlayerNum::ALL, float* strength = nullptr);
bool is_r_kat_pressed(PlayerNum player_num = PlayerNum::ALL, float* strength = nullptr);
bool is_kat_held(bool left, PlayerNum player_num = PlayerNum::ALL);
bool menu_left_pressed(PlayerNum player_num = PlayerNum::ALL);
bool menu_right_pressed(PlayerNum player_num = PlayerNum::ALL);
bool menu_confirm_pressed(PlayerNum player_num = PlayerNum::ALL);

void start_midi_input(const MidiConfig& config);
void process_midi_events();
void shutdown_midi_input();
double get_last_input_ms();
```

The four `is_*_pressed()` helpers check one side of one player's drum against that player's keyboard and gamepad bindings and report the strongest source. Menu helpers accept the drum plus arrow keys / Enter, and ignore P2. `start_midi_input()` matches `midi.device` against the port names (MIDI is compiled out without libremidi); `process_midi_events()` runs once per frame in the loop. `get_last_input_ms()` is when input was last seen, used for idle timeouts.

## Touch

```cpp
extern std::atomic<bool> touch_drum_pressed;
void set_touch_drum_enabled(bool enabled);
std::optional<Vec2> take_touch_tap();     // latest finger press, 0..1 across the window; consumes it
void draw_touch_drum(Camera2D camera);    // draws the on-screen drum (main screen's camera)
void push_second_screen_touch(bool down, int id, float x, float y, int w, int h);
```

Touches on the drum are turned into virtual key codes (`TOUCH_L_KAT`, `TOUCH_R_KAT`, `TOUCH_L_DON`, `TOUCH_R_DON`) so they flow through the same buffers as keys. `draw_touch_drum()` is called by the loop after the screen draws, and `take_touch_tap()` gives raw taps to screens that need them even with the drum hidden.

### Second screen (dual-screen handhelds)

On Android with the bgfx backend, the drum moves to a second display when the device has one. `YataiDONActivity` shows an `android.app.Presentation` with a `SurfaceView` on the first display that is not its own, and hands the surface to native code (`nativeDrumSurface`) and its touches to `push_second_screen_touch()` (`nativeDrumTouch`). The platform exposes the window through `platform_second_screen()` / `platform_hold_second_screen()`.

## Text fields

```cpp
enum class TextEditAction { None, Confirm, Cancel };
TextEditAction poll_text_edit(std::string& text, const std::function<bool(int)>& accept = nullptr);
void sync_text_input();
void set_keyboard_visible(bool visible, const std::string& initial_text = {});
bool is_text_input_key(int key);
```

`poll_text_edit()` edits `text` for one frame: Backspace removes one UTF-8 codepoint, Ctrl+V pastes the first line of the clipboard, typed characters are appended as UTF-8 (`accept` may reject a codepoint), and Enter/Escape (or a typed newline) return `Confirm`/`Cancel`. `sync_text_input()` must run once per frame after the screen update: it keeps SDL text input (and with it the OS IME) on only while a field is being edited. `set_keyboard_visible()` opens the platform's on-screen keyboard on mobile. `is_text_input_key()` tells the main loop whether a key press is being consumed by an edit, so the exit key does not quit the game while typing.

The IME candidate overlay has its own page: [[libs-input-ime|libs-input-ime]].
