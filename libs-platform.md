`src/platform/` provides the services every platform must supply. CMake compiles exactly one platform's sources together with `platform_defaults.cpp`, so shared code includes `platform/platform.h` and calls these functions with no platform `#ifdef`s.

| File | Provides |
|------|----------|
| `platform.h` | The hook declarations below |
| `platform_defaults.cpp` | The fallback for hooks only some platforms override (currently PS5) |
| `platform_desktop.cpp` | Never-suspended OSes: Windows, Linux, macOS, web |
| `platform_posix.cpp` | Crash handling shared by Linux and macOS (cpptrace) |
| `platform_linux.cpp`, `platform_macos.cpp`, `platform_windows.cpp` (+ `.h`) | Native window/driver work, Windows UTF-8 path helpers |
| `platform_android.cpp`, `platform_ios.cpp` / `.mm` / `.h`, `platform_mobile.cpp` / `.h` | Mobile lifecycle, native keyboards, suspend/resume |
| `platform_emscripten.cpp` / `.h` | The web main loop |
| `platform_ps5.cpp` / `.h`, `platform_ps5_audio.cpp`, `platform_ps5_video.cpp`, `ps5_*` headers | Console audio, H.264 decoding, frame pacing |
| `platform_switch.cpp` | Switch |

## Lifecycle

```cpp
std::filesystem::path platform_get_working_directory();
void platform_install_crash_handlers();
int platform_run_main(int (*game_main)(int, char**), int argc, char** argv);
void platform_init_window();
void platform_initialize_after_window();
void platform_close_window();
```
`platform_run_main()` wraps `game_main` where the platform must own `main` (iOS/UIKit, web) or wants to report exceptions. `platform_get_working_directory()` prepares the directory the game runs from (assets, config, scores); an empty path keeps the current directory. `platform_install_crash_handlers()` installs signal/exception handlers that report a crash before exiting. `platform_init_window()` creates the window — on desktop it also sets the IME hint before `init_window` and installs the IME watcher after. `platform_initialize_after_window()` runs once the window exists, for mobile app-lifecycle hooks. `platform_close_window()` destroys the window with the platform's driver-teardown workaround.

## Frame and time

```cpp
double platform_game_time_ms();      // monotonic, frozen while suspended
bool platform_is_suspended();
int platform_apply_target_fps(int fps);
bool platform_present_paces_frames();
bool platform_threaded_renderer();
float platform_supersample();
```

`platform_game_time_ms()` is what `get_current_ms()` (`libs/time.h`) returns, so the whole game clock stops while a mobile app is backgrounded. `platform_apply_target_fps()` returns the rate actually in effect (a console display may switch refresh rates) and `-1` means unlimited. When `platform_present_paces_frames()` is true the main loop does not sleep. `platform_threaded_renderer()` makes the bgfx backend run its own render thread (Linux, PS5, Switch), so the backend submit and present overlap the next frame's game work; other platforms render on the game thread. `platform_supersample()` is the offscreen 3D supersampling factor before FXAA.

## Input, audio, video

```cpp
void platform_poll_input();
void platform_initialize_animation_worker();
unsigned platform_window_flags(unsigned flags);
PlatformAudioDevice* platform_open_audio(PlatformMixCallback mix, void* context,
                                         double& sample_rate, unsigned long& frames);
void platform_close_audio(PlatformAudioDevice* device);
std::unique_ptr<PlatformVideoDecoder> platform_open_video_decoder(const std::filesystem::path& path,
                                                                 const std::atomic<bool>& stop);
```

`platform_poll_input()` runs on the main thread before SDL events are published. `platform_window_flags()` adds window flags (it adds `window_flag::RESIZABLE` by default) before the window exists. `platform_open_audio()` returns null when the platform has no output of its own, in which case the engine uses SDL/RtAudio/PortAudio; a non-null device reports its real sample rate and buffer size. `platform_open_video_decoder()` returns null to fall back to the software decoder.

## Files, text and assets

```cpp
bool platform_file_stamp(const std::filesystem::path& path, int64_t& mtime, int64_t& size);
void platform_begin_file_scan();
bool platform_list_directory(const std::filesystem::path& path, std::vector<PlatformFileEntry>& entries);
bool platform_read_file(const char* path, std::vector<unsigned char>& out);
bool platform_resolve_file_path(const std::filesystem::path& path, std::filesystem::path& resolved);
bool platform_offers_setting(std::string_view path, std::string_view value);
bool platform_preload_song_previews();
bool platform_retains_assets();
bool platform_touch_back_button();
void platform_set_portrait(bool portrait);
bool platform_async_text_build();
bool platform_take_text_replacement();
```

Each returns `false` (or an empty result) to mean "use the portable implementation". `platform_file_stamp()` feeds the chart cache in `scores.db`; `platform_list_directory()` and `platform_begin_file_scan()` speed up the library walk; `platform_read_file()` bypasses the portable reader. `platform_offers_setting()` hides settings entries a platform cannot offer. `platform_preload_song_previews()` makes song select decode previews whole on a worker instead of streaming them. `platform_retains_assets()` enables the `AssetCache` budgets (`libs/asset_cache.h`) that keep skin assets between screens. `platform_touch_back_button()` is true only on iOS, where the OS has no back gesture; [[libs-input|input]] then draws its touch back button. `platform_set_portrait()` runs on every skin load with whether the canvas is taller than wide; Android sets the activity's requested orientation (sensor portrait / sensor landscape), iOS changes `SDL_HINT_ORIENTATIONS` and asks UIKit to rotate, and other platforms ignore it. `platform_async_text_build()` and `platform_take_text_replacement()` are for platforms where per-label threads are too expensive and where a native on-screen keyboard returns finished text.
