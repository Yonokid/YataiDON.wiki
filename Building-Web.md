# Building for the Web (Emscripten)

The web build compiles the game to WebAssembly with Emscripten. It runs the public browser demo at [yataidon.tjadataba.se/play](https://yataidon.tjadataba.se/play/) and is useful for testing UI and skins in a browser; video decoding and online play are not available. The demo needs a desktop browser: the asset bundle is several hundred MB and is held in memory.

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

`build_web.sh` builds Release by default. Set `BUILD_TYPE=Debug` for `-O0`, debug info and `-sASSERTIONS=1`:

```bash
BUILD_TYPE=Debug ./build_web.sh
```

Output in the repository root: `YataiDON.html`, `YataiDON.js`, `YataiDON.wasm`, `YataiDON.data`.

The `.data` bundle preloads:

- `shader/`
- `Songs/`
- `Skins/PyTaikoGreen/` (excluding `Videos/`, `.git/` and `checksums.sha256`)

## Saves

`config.toml` and `scores.db` stay in the virtual filesystem root, where the game expects them. `platform/web/persist.js` (linked with `--pre-js`) mounts IndexedDB at `/persist`, copies both files from it into `/` before `main` runs (on a first visit it writes a `config.toml` that selects `PyTaikoGreen`, the only bundled skin, so the game skips the skin picker), and copies them back every 10 seconds and when the tab is hidden or closed. Clearing the site's data in the browser resets settings and scores.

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
| First-run onboarding | Skipped; the game boots straight to the entry screen |
| Window | The canvas fills the browser window (`SDL_SetWindowFillDocument`) and follows its size |
| Fullscreen | On touch devices a button in the top-right corner of `platform/web/shell.html` enters fullscreen and locks landscape where the browser allows it; it hides while fullscreen |

The CMake configuration compiles with `-sUSE_SDL=3`, `-sMAX_WEBGL_VERSION=2`, `-sALLOW_MEMORY_GROWTH=1`, `-lidbfs.js` and a 32-thread pool, and preloads the assets listed above.

## Hosting

`deploy_web.sh` uploads an existing build (run `build_web.sh` first) to `/srv/yataidon-play` on the `hiroba` host. It renames `YataiDON.html` to `index.html` and adds `.zst` and `.gz` copies of the JS, wasm and data files, so the server never compresses on the fly.

```bash
./build_web.sh
./deploy_web.sh
```

Caddy serves it under `/play` on the site domain. The block sits before the site's own `handle`, whose `try_files` fallback would otherwise send `/play/*` to the website's `index.html`:

```caddy
yataidon.tjadataba.se {
	redir /play /play/
	handle_path /play/* {
		root * /srv/yataidon-play
		header Cross-Origin-Opener-Policy same-origin
		header Cross-Origin-Embedder-Policy require-corp
		header Cache-Control no-cache
		file_server {
			precompressed zstd gzip
		}
	}
	handle {
		# website
	}
}
```

| Header | Why |
| --- | --- |
| `Cross-Origin-Opener-Policy`, `Cross-Origin-Embedder-Policy` | Make the page cross-origin isolated, which browsers require for `SharedArrayBuffer` and so for pthreads. Scoped to `/play` because they would block the website's cross-origin requests |
| `Cache-Control: no-cache` | Browsers revalidate every file, so a repeat visit costs a 304 and a redeploy never mixes old and new `.wasm` / `.data` |

