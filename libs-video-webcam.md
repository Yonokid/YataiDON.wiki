`src/libs/video/webcam.h` and `webcam.cpp` expose the optional camera used by the title screen's attract background. A single global `WebCamera webcam` is available.

```cpp
class WebCamera {
public:
    WebCamera() = default;
    ~WebCamera();

    WebCamera(const WebCamera&) = delete;
    WebCamera& operator=(const WebCamera&) = delete;
    WebCamera(WebCamera&& other) noexcept;
    WebCamera& operator=(WebCamera&& other) noexcept;

    bool open(int device_index = 0);
    void close();
    void update();

    bool is_open() const;
    bool is_ready() const;
    const Texture& get_texture() const;
    int width() const;
    int height() const;
};
```

`open()` initialises SDL's camera subsystem, enumerates devices, and opens the one at `device_index`. The index is normally `[general] webcam_number` (`-1` disables the camera); the Lua `camera.open()` binding passes that value directly. Out-of-range indices and a missing camera return `false` and release the subsystem.

`update()` must be called every frame. It checks the permission state first:

- pending (`0`) — do nothing yet;
- denied (`-1`) — log once, drop any texture, and stay closed-looking;
- granted — acquire the newest frame, convert it to RGBA, and upload it.

The first frame creates the texture; a change in frame size recreates it; otherwise the existing texture is updated. Frames are converted to a packed RGBA8 buffer when SDL's surface pitch has padding. The texture uses bilinear filtering.

`is_open()` is true while a device handle exists. `is_ready()` is true once a texture has been uploaded; `get_texture()` asserts that and returns the gfx texture. `width()` and `height()` are the current frame size (`0` before the first frame). Moving the object transfers the handle and texture, so the global can be replaced safely.

`close()` unloads the texture, closes the camera, quits the SDL camera subsystem, and resets the size.

## SDL2 fallback

`src/libs/gfx/sdl_compat.h` sets `YATAIDON_SDL_CAMERA` to `0` when the build uses SDL2 (or a translation unit is compiled against SDL2 headers). In that configuration `open()` logs `WebCamera: unsupported on SDL2`, returns `false`, and `update()` is empty; `close()` still releases any texture. Camera support therefore requires the SDL3 build.

## Lua

The `camera` table in [[libs-file-script|Lua]] wraps the global:

```lua
camera.open()                 -- opens [general] webcam_number
camera.close()
camera.update()
camera.draw(x, y, w, h)       -- draws the current frame into the rectangle
camera.detect_faces(true)     -- start face detection (false or camera.close() stops it)
camera.faces()                -- {x, y, w, h} per face, fractions of the frame, latest result
```

`camera.draw` does nothing until `is_ready()`; the script should call `camera.update()` once per frame before drawing.

## Face detection

`detect_faces(true)` creates the camera's face tracking state (`WebCamera::FaceTracking` in `webcam.cpp`), which runs [libfacedetection](https://github.com/ShiqiYu/libfacedetection) on a `LatestWorker` thread. Every frame `update()` offers the RGBA frame; while a detection is running the frame is dropped, otherwise it is shrunk to 320 px wide BGR (nearest neighbour) and handed to the worker. Faces under confidence 70 are dropped. `faces()` returns the last result, so a slow detector only lowers the update rate, never the frame rate.

The library is built from source by `cmake/deps.cmake` (its own CMake forces AVX2 and OpenMP): NEON on 64-bit ARM, plain C++ elsewhere. The game defines `YATAIDON_HAS_FACE_DETECTION` when it links it; builds without it get an empty `faces()`.

