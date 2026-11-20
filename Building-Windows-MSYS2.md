# Building on Windows (MSYS2 MinGW64)

MinGW64 is the supported Windows toolchain. MSVC is not currently supported; see [Windows (MSVC)](Building-Windows-MSVC).

## Prerequisites

Install [MSYS2](https://www.msys2.org/), then open the **MSYS2 MinGW64** shell (not MSYS, UCRT64, or CLANG64) and install the toolchain:

```bash
pacman -Syu
pacman -S --needed \
  mingw-w64-x86_64-gcc \
  mingw-w64-x86_64-cppwinrt \
  mingw-w64-x86_64-cmake \
  mingw-w64-x86_64-ninja \
  mingw-w64-x86_64-pkg-config \
  mingw-w64-x86_64-ccache \
  mingw-w64-x86_64-opus \
  git \
  make
```

- `ccache` is optional but speeds up rebuilds; the build scripts use it automatically when present.
- FFmpeg is downloaded by CMake as a prebuilt package; you do not need `mingw-w64-x86_64-ffmpeg`.
- SDL3, raylib, libsndfile, libsamplerate, SQLite, Lua, sol2, CPR/curl, RtAudio, PortAudio, and libremidi are fetched or built by CMake.
- Direct MIFARE/FeliCa card reading (libnfc) is not enabled on Windows; a serial reader is still supported.

All following commands run inside the **MSYS2 MinGW64** shell.

## Clone

```bash
git clone https://github.com/Yonokid/YataiDON
cd YataiDON
```

There are no git submodules.

## Build

```bash
./build_debug.sh     # Debug, wipes build/
./build_release.sh   # Release, wipes build/, regenerates skin checksums
./build_re.sh        # incremental rebuild
```

The scripts copy `YataiDON.exe` to the repository root. FFmpeg and MinGW runtime DLLs are copied to `build/bin/` by the build; copy them next to the executable in the root directory before running.

The default renderer is raylib. `./build_release.sh --bgfx` builds the bgfx backend. Its `auto` order is OpenGL, Vulkan, OpenGL ES; set `video.renderer` to `direct3d11` or `direct3d12` to use Direct3D.

## Running

Keep this layout beside the executable:

```
YataiDON.exe
*.dll              ← FFmpeg and MinGW runtime DLLs
Skins/
Songs/
shader/
config.toml        ← created on first run
```

```bash
./YataiDON.exe
```

If audio latency is high, change `[audio] device_type` in `config.toml` to `7` (WASAPI), `8` (ASIO), or `9` (WDM-KS). See [Configuration](Configuration).

## Notes

- **Static runtime:** the executable is linked with `-static -static-libgcc -static-libstdc++`. Only FFmpeg and a few MinGW runtime DLLs ship beside it.
- **Sanitizers:** Debug builds do not enable sanitizers on Windows.
- **Dependency cache:** FetchContent downloads are cached in `.cmake-deps/`. Delete it to force a clean dependency fetch.
- **Updater:** release packages include `update.ps1` and `update.bat`.

## Developing with Zed

[Zed](https://zed.dev) works well for this codebase. To use the MinGW clangd instead of Zed's default, add this to `settings.json`:

```json
"lsp": {
  "clangd": {
    "binary": {
      "path": "C:\\msys64\\mingw64\\bin\\clangd.exe"
    }
  }
}
```
