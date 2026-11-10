The client is one C++23 executable built from `game/src`, split into four layers: engine libraries, drawable objects, scenes, and platform services. Everything above the graphics layer talks to `libs/gfx.h`, never to raylib or bgfx directly.

| Directory | Layer | What lives there |
|-----------|-------|------------------|
| `src/libs/` | Engine | `gfx/` (textures, text, images), `audio/`, `input/`, `math/`, `parsers/`, `file/` (config, scores, Lua), `network/`, `video/`, `optional/` |
| `src/objects/` | Objects | Drawable pieces owned by a scene, grouped per screen (`game/`, `song_select/`, `result/`, ...) plus `global/` shared by every screen |
| `src/scenes/` | Scenes | One `Screen` subclass per screen (`title`, `song_select`, `game`, `result`, ...) |
| `src/platform/` | Platform | One implementation of `platform.h` per platform; CMake compiles exactly one |
| `src/YataiDON.cpp` | Entry | Command line, startup, the frame loop |

## Layers in one picture

```
main()                          src/YataiDON.cpp
 └─ platform_run_main()         src/platform/*
     └─ game_main()             config, window, skin, screens
         └─ run_frame()         once per frame
             ├─ input           platform_poll_input() + poll_input_events()
             ├─ update          Screen::update() -> optional<Screens>
             ├─ draw            Screen::_do_draw()
             └─ present         end_drawing() + swap_screen_buffer()

scene (Screen subclass) ──owns──> objects (unique_ptr / std::optional members)
                        └──uses──> libs: tex, global_tex, audio, font_manager,
                                        script_manager, gfx.h functions
```

A scene never draws another scene. Objects never own a scene, and only the main loop switches screens.

## The graphics facade

`libs/gfx.h` is the whole public graphics API: window control, 2D drawing, textures, render targets, shaders, cameras, images, fonts, models. `libs/gfx/gfx_types.h` holds the value types (`Texture`, `Image`, `Font`, `Camera2D`, `Camera3D`, `Shader`, `RenderTarget`, `Model`, ...) and `libs/gfx/color_utils.h` / `math/math_types.h` hold `Color`, `Vec2`, `Vec3`, `Rect`, `Mat4`.

Two files implement that header, and CMake adds exactly one:

- `libs/gfx_raylib.cpp` — default backend (`-DYATAIDON_GFX_BACKEND=raylib`).
- `libs/gfx_bgfx.cpp` — Linux desktop and Android/SDL3 (`-DYATAIDON_GFX_BACKEND=bgfx`).

Both build on shared, backend-neutral code in `libs/gfx/`: `image.cpp` (stb_image CPU work), `font.cpp` (stb_truetype), `text.cpp` (font manager, `OutlinedText`), `texture.cpp` (skin texture loading, `TextureWrapper`). The project types are layout-compatible with raylib's so the raylib backend can bit-cast them; that is an implementation detail and never leaks into callers. See [[libs-gfx|libs-gfx]] for the API and [[libs-platform|libs-platform]] for the platform hooks.

## Scenes and the `Screen` base class

`libs/screen.h` declares `enum class Screens` (one entry per screen) and `class Screen`. The base class handles the parts every screen repeats:

- `on_screen_start()` loads the textures and sounds named after `screen_name`.
- `on_screen_end(next_screen)` unloads them and returns the screen to switch to.
- `update()` returns `std::optional<Screens>`; `draw()` draws.
- `_do_screen_start()` and `_do_draw()` are the loop's entry points; they guard on `screen_init`.
- A `GameOverOverlay` can play over the live host screen instead of switching to the `GAME_OVER` screen.

Details and the screen ID table are on [[libs-screen|libs-screen]].

## The main loop

`game_main()` in `YataiDON.cpp` owns a `LoopState`:

| Member | Role |
|--------|------|
| `std::unordered_map<Screens, std::unique_ptr<Screen>> screens` | Every screen instance, created once by `populate_screens()` |
| `Screens current_screen` | The one being updated and drawn |
| `Camera2D camera` | Recomputed every frame by `compute_camera2d()` |
| `target_duration`, `next_frame_time` | Frame pacing at `video.target_fps` |
| `FPSCounter fps_counter` | The optional on-screen counter |
| `last_color`, `screen_fade_start` | Border clear colour and the screen fade timer |

`run_frame()` polls input, updates the active screen (or its game-over overlay), draws it, draws the overlays (touch drum, FPS counter, skin update status, debug menu, IME UI), draws the outer border, presents, handles the F12 screenshot, then sleeps until the next frame. See [[Source-Entry-Point|Source-Entry-Point]].

Screens are kept alive in the map; switching screens does not construct anything. `drop_other_screens_for_skin_reload()`, `reload_skin_screens()` and `reload_current_screen_scripts()` in `global_data.cpp` rebuild them when the skin changes, because screens cache texture pointers and Lua tables.

## Input thread

Every build except iOS and web defines `YATAIDON_INPUT_THREAD`. `game_main()` starts `input_polling_thread()`, which calls `poll_keyboard_once()` every 500 µs and buffers press/release events. The main thread snapshots them with `poll_input_events()`. Without the thread (iOS, web) `run_frame()` calls `poll_keyboard_once()` itself. See [[libs-input|libs-input]] and [[libs-input-ime|libs-input-ime]].

## Per-screen assets

`Screen::on_screen_start()` calls `tex.load_screen_textures(screen_name)` and `audio.load_screen_sounds(screen_name)`. Both walk the skin and its ancestors, so a skin inherits its parent's files:

- Textures come from `Graphics/<screen>/` (PNGs plus `texture.json`) and `animation.json`.
- Sounds come from `Sounds/<screen>/`; `Sounds/global/` and the don/kat hitsounds load regardless of screen.

`on_screen_end()` unloads both, and the uploaded textures may still be retained in an `AssetCache` (bounded by `platform_retains_assets()`) so revisiting a screen skips decoding. Global assets loaded once at startup live in `global_tex`, `script_manager`, `font_manager` and the audio engine.

## Objects

Objects are plain classes under `src/objects/<screen>/`. A scene holds them as direct members, `std::optional<T>` for ones created later, or `std::unique_ptr<T>` when it wants to rebuild them; `GameScreen`, for example, holds `std::vector<std::unique_ptr<Player>>`, an `std::optional<Background>`, a `SongInfo`, a `Transition` and a `ResultTransition`. Objects read `tex`/`audio` themselves; they do not load assets for the screen.
