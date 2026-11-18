# Building on Linux

The Linux target uses **SDL3** for windowing, input, and audio, **raylib** for rendering (default), and **FFmpeg** for video and audio decoding. CMake fetches most dependencies; a few system libraries must be installed first.

## Prerequisites

Package names below are for **Ubuntu 24.04/Debian**; adjust for your distribution.

```bash
sudo apt-get update
sudo apt-get install -y \
  git cmake ninja-build build-essential python3 pkg-config \
  libssl-dev \
  libavformat-dev libavcodec-dev libavutil-dev libswscale-dev libswresample-dev \
  libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libxext-dev \
  libxtst-dev libxfixes-dev libxss-dev libxkbcommon-dev \
  libgl1-mesa-dev libegl1-mesa-dev libgles2-mesa-dev \
  libdrm-dev libgbm-dev \
  libasound2-dev libpulse-dev libjack-jackd2-dev \
  libdbus-1-dev libibus-1.0-dev libudev-dev libpipewire-0.3-dev \
  libwayland-dev wayland-protocols libdecor-0-dev liburing-dev
```

Optional but recommended:

```bash
sudo apt-get install -y ccache mold
```

- `ccache` is picked up automatically by the build scripts.
- `mold` is used automatically when `/usr/bin/mold` exists.
- `libnfc-dev` enables direct MIFARE/FeliCa card reading. Builds without it still support a serial reader.
- `patchelf` is only needed when packaging a portable release.

> **FFmpeg** is required as a system dependency unless you pass a static prefix (see below). **SDL3**, **raylib**, **libsndfile**, **libsamplerate**, **SQLite**, **Lua**, **sol2**, **CPR/curl**, **RtAudio**, **PortAudio**, **libfacedetection**, and **libremidi** are fetched or built by CMake when a system copy is not found.

## Clone

```bash
git clone https://github.com/Yonokid/YataiDON
cd YataiDON
```

There are no git submodules; `--recurse-submodules` is unnecessary.

## Build

```bash
./build_debug.sh     # Debug, sanitizers on, wipes build/
./build_release.sh   # Release, wipes build/, regenerates skin checksums
./build_re.sh        # incremental rebuild, no reconfigure
```

Each script copies the binary to `./YataiDON` in the repository root.

### Graphics backends

raylib is the default. A bgfx backend is available for Linux desktop and Android/SDL3 only:

```bash
./build_release.sh --bgfx
```

bgfx compiles its shaders during the build and requires the shader toolchain from the fetched `bgfx.cmake` tree. For cross-compiled Android builds, a host `shaderc` must exist first (see [Android](Building-Android)).

### Static dependencies and FFmpeg

The release CI builds a portable binary with `-DYATAIDON_STATIC_DEPS=ON` and a statically built FFmpeg:

```bash
bash tools/build_ffmpeg_linux.sh          # writes .linux-ffmpeg/
YATAIDON_FFMPEG_PREFIX="$PWD/.linux-ffmpeg" YATAIDON_STATIC_DEPS=ON ./build_release.sh
```

`tools/build_ffmpeg_linux.sh` requires `nasm`. A normal local build does not need it.

## Running

Run from the repository root; the game expects these paths next to the binary:

```
YataiDON          ← executable
Skins/
Songs/
shader/
config.toml       ← created on first run
```

```bash
./YataiDON
./YataiDON "/path/to/song.tja" 3 --auto
```

See [Configuration](Configuration) for `config.toml`, `.env`, and controls.

## Notes

- **Sanitizers:** Debug builds on Linux enable AddressSanitizer, LeakSanitizer, and UndefinedBehaviorSanitizer. Configure with `-DCMAKE_CXX_FLAGS=""` if you need a Debug build without them.
- **Dependency cache:** FetchContent downloads are cached in `.cmake-deps/` in the repository root. Delete it to force a clean dependency fetch. The scripts remove only per-dependency subbuild directories, not the downloads.
- **Incremental builds:** `./build_re.sh` is the only script that does not delete `build/`.
- **Audio backends:** ALSA, PulseAudio, JACK, and OSS are available through RtAudio; SDL3 is the fallback. Choose one with `[audio] device_type` in `config.toml`.
- **Offline builds:** without a `.env` containing `NETWORK_URL` and `NETWORK_AUTH_KEY`, online play, the Hiroba client, and card-reader support are compiled out.
