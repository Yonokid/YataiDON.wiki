# Building for the Web (Emscripten)

The web build compiles the game to WebAssembly with Emscripten. It is useful for testing UI and skins in a browser; video decoding and online play are not available.

## Prerequisites

- [Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html), with `emcmake` on `PATH`
- CMake 3.24 or newer
- Ninja
- Python 3 (for the local server)

`build_web.sh` expects the SDK at `$HOME/Documents/GitHub/emsdk` by default. Override it with `EMSDK`:

```bash
export EMSDK=/path/to/emsdk
```

## Build

```bash
git clone https://github.com/Yonokid/YataiDON
cd YataiDON
./build_web.sh
```

Output in the repository root: `YataiDON.html`, `YataiDON.js`, `YataiDON.wasm`, `YataiDON.data`.

The `.data` bundle preloads:

- `shader/`
- `Songs/`
- `Skins/PyTaikoGreen/` (excluding `Videos/`)

## Run

Browsers refuse to load WebAssembly and threaded builds from `file://`, and the build uses pthreads, so serve the directory over HTTP:

```bash
python3 tools/serve_web.py
```

Then open the printed address (typically `http://localhost:8000/YataiDON.html`).

The server must send the COOP/COEP headers the threaded build needs; `tools/serve_web.py` does this for you.

## Limitations

| Feature | Web status |
| --- | --- |
| Rendering | raylib with WebGL 2 |
| Audio | SDL3 / Web Audio |
| Video playback (FFmpeg) | Disabled |
| Online play (Hiroba) | Disabled |
| Card reader | Not available |
| Profiler (Tracy) | Not available |
| Input thread | Not used; input is polled per frame |

The CMake configuration compiles with `-sUSE_SDL=3`, `-sMAX_WEBGL_VERSION=2`, `-sALLOW_MEMORY_GROWTH=1`, and a 32-thread pool, and preloads the assets listed above.
