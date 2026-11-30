`src/YataiDON.cpp` holds `main()`, the command line parser, startup and the frame loop. `main()` only forwards to `platform_run_main(game_main, argc, argv)` so a platform can wrap errors that escape the game (and, on iOS, own `main` for UIKit).

## Command line

`Screens check_args(int argc, char* argv[])` returns the screen to start on. With no arguments it returns `Screens::LOADING`.

```
Usage: YataiDON <song_path> [difficulty] [--auto] [--practice]
  song_path   : Path to the TJA song file
  difficulty  : Difficulty level (optional, defaults to max difficulty)
  --auto      : Enable auto mode
  --practice  : Start in practice mode
```

| Argument | Effect |
|----------|--------|
| `<song_path>` | Required with any argument. Parsed with `SongParser`; the path is made absolute and stored in `session_data[P1].selected_song` |
| `[difficulty]` | Integer course key; must exist in the chart's `course_data` or the game exits. Without it, the highest course in the chart is used (`course_data.rbegin()->first`), or `Difficulty::EASY` when the chart has none |
| `--auto` | Sets `global_data.force_auto_play` |
| `--practice` | Starts on `Screens::GAME_PRACTICE` instead of `Screens::GAME` |
| `--help`, `-h` | Prints the usage above and exits |

Anything starting with `-` that is not a known flag, an unparsable difficulty, a missing file or an extra argument prints an error and exits with status 1 through `exit_now()`, which flushes `stdout`, `stderr` and the spdlog logger first. There are no other options; the old `--skin-viewer` and `--sandbox` flags are gone.

## Startup order

`game_main()` runs these steps in order:

1. `set_working_directory_to_executable()`, then read `config.toml` into `global_data.config` and write it back (`save_config`, `ensure_config_file`).
2. Decide `global_data.needs_onboarding` — true when there was no `config.toml`, or no `scores.db` (or `scores_gen3.db` with the gen3 score method).
3. `check_args()` to pick the initial screen, then `init_scores_manager()`.
4. Window flags: `platform_window_flags(0)` plus `window_flag::VSYNC` when enabled, `set_window_flags()`, `quiet_raylib_log()`, `setup_logging()`.
5. `platform_init_window()`, then `load_skin()`. If the skin cannot load, the game sets `global_data.skinless`, forces onboarding and starts on `Screens::ONBOARDING`.
6. `apply_queued_window_resize()` (the skin may have requested a window size), access-code defaults, `scores_manager` player ids and cached player data.
7. Optional `game_updater.start_game()` and `skin_updater.start()`, `platform_initialize_after_window()`, `platform_apply_target_fps()`.
8. Allocate `LoopState`, set `current_screen`, `populate_screens()`, compute the camera, apply borderless/fullscreen, `set_separate_alpha_blend()`, `disable_exit_key()`, `hide_cursor()`.
9. Start the input thread (`YATAIDON_INPUT_THREAD` builds only), `start_midi_input()`, then loop while `!window_should_close()`.

Teardown joins the input thread, shuts down networking, both updaters and joysticks, deletes `LoopState`, stops the song library loader, closes the webcam, calls `unload_skin()`, deletes the config and closes the window. Assets must be released before `platform_close_window()` because they need a live graphics context.

Web (`emscripten_run_main_loop`) and iOS (`ios_run_main_loop`) hand `run_frame` to the platform instead of looping here.

## Frame loop

`run_frame()` is one frame:

1. Re-apply `video.target_fps` if it changed, update `g_frame_ms` and the FPS counter.
2. `platform_poll_input()`, `poll_input_events()`, skip the frame while `platform_is_suspended()`; poll the keyboard directly when there is no input thread, plus `poll_touch_once()`.
3. Apply a queued window resize, handle the fullscreen / borderless hotkeys, refresh the Lua method cache once a second.
4. `compute_camera2d(tex.screen_width, tex.screen_height)`, update the debug menu, `begin_drawing()`, clear the background only when `camera.border_color` changed, `begin_mode_2d()`, `begin_blend_mode(blend_mode::CUSTOM_SEPARATE)`.
5. Find the active screen; if it is missing, `populate_screens()` again and log the recovery.
6. `network.update()`, then `screen->update()` — or, when `screen->in_game_over()`, keep updating the host and call `update_game_over()`.
7. `sync_text_input()`, handle debug-menu script reload and debug screen jumps (both call `clear_asset_caches()`).
8. Draw the screen (`_do_draw()`), the screen fade, then switch screens if `update()` returned one: `clear_input_buffers()`, start a fade unless `screen_fade_applies(from, to)`, update `global_data.current_screen`, `reset_input_lock()`.
9. Draw the overlays, the outer border, `end_blend_mode()`, `end_mode_2d()`, `end_drawing()`; `swap_screen_buffer()` only when not switching screens.
10. F12 screenshot (cropped on the result screen when `SCO::CROP_RESULT_SCREENSHOT`), then frame pacing: sleep to `next_frame_time` unless the platform paces presentation itself.

## Camera helpers

`libs/gfx/camera_utils.h`:

```cpp
Camera2D compute_camera2d(int virtual_width, int virtual_height);
Camera3D camera2d_to_3d(Camera2D cam);
```

`compute_camera2d()` maps the skin's virtual resolution into the render size with letterboxing, then applies `global_data.camera` (`zoom`, `h_scale`, `v_scale`, `offset`, `rotation`). `camera2d_to_3d()` builds the orthographic camera the 3D character renderer uses. `libs/screen.h` has the inverse mapping for input, `virtual_to_screen_x/y()`.

## Border

```cpp
void draw_outer_border(int screen_width, int screen_height, Color last_color)
```

Fills the eight rectangles around the virtual viewport with `last_color` (the colour the background was cleared with, normally `global_data.camera.border_color`, which `#BORDERCOLOR` changes). It runs after every overlay so nothing draws outside the viewport.

## Screen transitions

Screens are never constructed mid-loop. `populate_screens()` fills `LoopState::screens` with every screen once; a transition only changes `LoopState::current_screen`. `Screen::update()` returns `std::optional<Screens>`; the loop switches on the first frame it has a value, and `on_screen_end()` runs before the switch. `Screen::end_or_game_over()` intercepts a `GAME_OVER` target and plays the overlay instead when the credit is not guests-only. See [[libs-screen|libs-screen]].
