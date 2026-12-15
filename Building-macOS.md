# Building on macOS

The macOS target uses SDL3 with CoreAudio. The release CI builds with the bgfx renderer (Metal); raylib is the default for local builds.

## Prerequisites

```bash
xcode-select --install
```

Install [Homebrew](https://brew.sh), then:

```bash
brew update
brew install \
  cmake ninja pkg-config ccache \
  ffmpeg sdl3 \
  libogg libvorbis flac opus lame mpg123 speex \
  libsndfile libidn2 libnfc
```

- `ccache` is optional but used automatically by the build scripts.
- `libnfc` enables direct MIFARE/FeliCa card reading. Without it, the serial reader still works.
- `dylibbundler` is only needed when packaging a release.

## Clone

```bash
git clone https://github.com/Yonokid/YataiDON
cd YataiDON
```

There are no git submodules.

## Build

```bash
./build_debug.sh
./build_release.sh
./build_re.sh
```

The scripts copy the binary to `./YataiDON`. To build the bgfx backend:

```bash
./build_release.sh --bgfx
```

> The build scripts use `nproc` to pick a job count, which macOS does not provide by default. Either install GNU coreutils and put its `nproc` on `PATH`, or run the CMake commands directly:

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(sysctl -n hw.logicalcpu)"
cp build/bin/YataiDON ./YataiDON
```

`build_debug.sh` and `build_release.sh` delete `build/` first; `build_re.sh` does not.

## Running

Run from the repository root:

```
YataiDON          ← executable
Skins/
Songs/
shader/
config.toml       ← created on first run
```

```bash
./YataiDON
```

## Notes

- **Sanitizers:** Debug builds enable AddressSanitizer and UndefinedBehaviorSanitizer. LeakSanitizer is not supported by Apple Clang and is skipped automatically.
- **FFmpeg:** resolved through Homebrew `pkg-config`. If CMake cannot find it, export `PKG_CONFIG_PATH="$(brew --prefix)/lib/pkgconfig"`.
- **Linking:** Homebrew libraries are resolved from `$(brew --prefix)`; pass `-DCMAKE_PREFIX_PATH="$(brew --prefix)"` and `-DCMAKE_EXE_LINKER_FLAGS="-L$(brew --prefix)/lib"` if a manual configure fails.
- **Dependency cache:** FetchContent downloads are cached in `.cmake-deps/`.
- **Release packaging:** CI uses `dylibbundler` to rewrite non-system dylibs to `@executable_path/lib` and rejects packages that still reference build-machine paths.
