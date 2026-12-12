Welcome to the YataiDON wiki. It covers building the game, configuring it, skinning, and the source code.

## Getting started

Build and run the game on your platform:

- [Linux](Building-Linux)
- [macOS](Building-macOS)
- [Windows (MSYS2 MinGW64)](Building-Windows-MSYS2) — supported Windows toolchain
- [Windows (MSVC)](Building-Windows-MSVC)
- [Android](Building-Android)
- [iOS](Building-iOS)
- [Web (Emscripten)](Building-Web)

Prebuilt releases are on the [releases page](https://github.com/Yonokid/YataiDON/releases). See [Configuration](Configuration) for `config.toml`, `.env`, controls, and online services.

## Command line

```
YataiDON [song_path] [difficulty] [--auto] [--practice]
YataiDON --help
```

| Argument | Description |
| --- | --- |
| `song_path` | Path to a `.tja`, `.osu`, or `.bin` chart file |
| `difficulty` | Optional difficulty index `0`–`4`; defaults to the chart's highest difficulty |
| `--auto` | Enable autoplay |
| `--practice` | Start the song in [practice mode](scenes-game-practice) |
| `--help`, `-h` | Print usage and exit |

Running with no arguments opens the title screen.

## Game modes

| Mode | Description |
| --- | --- |
| 1 Player | Standard single-player play. |
| 2 Player | Two players on one cabinet; each player selects a chart. |
| Dan Dojo | Back-to-back courses with shared pass/fail exams. |
| Practice | Scrub through a chart, set a loop, and play a section. |
| AI Battle | Race a CPU opponent over the same chart. |
| Online Battle | Race another player over Hiroba on a song you both own. |
| Enso Battle | Hit notes to damage monsters and fire special moves. |
| Waiwai | Two-player party mode with shared art and its own tutorial. |

A credit runs through song select, gameplay, the result screen, and the coin/campaign screens (kinotake tally, total result, reward shop) before returning to the title.

## Song library

Songs are read from the folders in `[paths] tja_path`. A folder can carry a `box.def` that names it, assigns a genre, colours it, or turns it into a dynamic collection.

- [box.def format](Box-Def-Format) — directives, genres, collections, colours

## Skinning

Skins replace graphics, sounds, fonts, 3D models, and per-screen Lua scripts.

- [File Structure](Skinning-File-Structure) — folder layout and parent-skin inheritance
- [Graphics](Skinning-Graphics) — `texture.json` positions, atlases, animated frames
- [Animations](Skinning-Animations) — `animation.json` reference
- [Skin Config](Skinning-Skin-Config) — `skin_config.json` key reference
- [Skin Options](Skinning-Skin-Options) — optional engine behaviour flags
- [Sounds](Skinning-Sounds) — hit sounds (neiro) and screen audio
- [Lua Scripting](Skinning-Lua-Scripting) — `tex`, `anim`, `text`, `audio` APIs
- [Debug Menu](Skinning-Debug-Menu) — in-game texture browser, frame order, and Lua reload

## Source code

The client is split into layers:

- **`src/libs/`** — engine subsystems: audio, graphics facade (`gfx.h`), input, parsing, scripting, score storage, networking, video
- **`src/objects/`** — drawable UI and gameplay components grouped by screen
- **`src/scenes/`** — one screen per file pair, composed from objects
- **`src/platform/`** — one implementation of `platform.h` per target

Start with [Architecture](Source-Architecture) for the layering, or [Entry Point](Source-Entry-Point) for startup and the frame loop. The sidebar lists every subsystem, object, and scene.

## Contributing

- Check the [issues](https://github.com/Yonokid/YataiDON/issues) before starting.
- Format with the repository `.clang-format`; lint with `run-clang-tidy -p build`.
- User-facing documentation belongs in this wiki, not in the client README.

Join the [Discord](https://discord.gg/XHcVYKW) for help and development discussion.
