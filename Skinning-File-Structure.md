# File Structure

A skin is a folder inside `Skins/`. The active skin is the `skin` entry in the game's config; the folder name is the skin name.

```
Skins/
└── YourSkin/
    ├── Graphics/
    │   ├── skin_config.json
    │   └── <screen>/
    │       ├── animation.json
    │       └── <subset>/
    │           ├── texture.json
    │           ├── <name>.png
    │           └── <frames>/          (animated texture)
    │               ├── 0.png
    │               └── 1.png
    ├── Scripts/
    │   └── <script>/<script>.lua
    ├── Sounds/
    │   ├── don.wav
    │   ├── ka.wav
    │   ├── hit_sounds/
    │   │   ├── neiro_list.txt
    │   │   └── <index>/don.ogg
    │   └── <screen>/...
    ├── Fonts/
    │   ├── font.ttf
    │   ├── font_<lang>.ttf
    │   ├── debug_ui.ttf
    │   └── debug_code.ttf
    ├── Models/                        (3D characters)
    ├── Videos/
    │   ├── op_videos/
    │   └── attract_videos/
    ├── text_config.json
    ├── .skin-repo
    └── checksums.sha256
```

| Path | What the engine reads |
|------|-----------------------|
| `Graphics/skin_config.json` | Native resolution, parent skin, options, `chara_3d`, `nameplate`, and named position/text entries |
| `text_config.json` | Localised text entries (`x`, `y`, `font_size`, `width`, `height`, `outline`, `text`) |
| `Graphics/<screen>/<subset>/` | Textures, `texture.json` positions, and `animation.json` per screen |
| `Scripts/` | Lua, one folder per script name (see [[Skinning-Lua-Scripting\|Lua Scripting]]) |
| `Sounds/` | Hit sounds and per-screen sound effects (see [[Skinning-Sounds\|Sounds]]) |
| `Fonts/font.ttf` | Main text font; `font_<lang>.ttf` is preferred for that language (`jp`, `cn`, `kr`, `tw`), `font.ttf` is the fallback |
| `Fonts/debug_ui.ttf`, `debug_code.ttf` | Fonts for the [[objects-global-debug-menu\|Debug Menu]] |
| `Models/` | `cos/<name>.glb`, `head/<name>.glb`, `body/<name>.glb`, `animations.glb`, `face/`, `paint/<n>.png`, `acce/`, `costume_*.json` |
| `Videos/op_videos/`, `Videos/attract_videos/` | Every `.mp4` is collected for the title screen, in directory order |
| `.skin-repo` | First line: repository URL, second line: branch (`main` when absent). Read by the skin updater |
| `checksums.sha256` | Written by `build_release.sh`; the skin updater downloads only files that differ |

Screens with their own folder include `global`, `title`, `entry`, `song_select`, `dan_select`, `game`, `game_over`, `result`, `dan_result`, `retry_game`, `loading`, `settings`, `campaign`, `kinotake_result`, `total_result`, `reward_shop`, `ai_section_result` and the `waiwai_*` screens. `Graphics/global` is loaded once when the skin loads and shared by every screen; the other screens load when they start.

## Parent Skins

A skin can inherit from another by naming it under `screen` in `Graphics/skin_config.json`:

```json
{
  "screen": {
    "width": 1280,
    "height": 720,
    "parent": "BaseSkin"
  }
}
```

The parent must be a folder under `Skins/`; the chain may be up to 8 deep, and cycles are rejected. Ancestor values are scaled by `screen.width / ancestor.width`, so a 1920-wide parent works on a 1280-wide child.

## Portrait Skins

`screen.canvas_height` makes the drawable canvas taller than the layout. Every screen still lays out in `width` × `height` at the top of the canvas; the rest is free for the touch drum. The window, letterboxing and touch mapping use the full canvas, and phones and tablets lock to portrait while such a skin is loaded.

```json
{
  "screen": {
    "parent": "YataiDONNijiiro",
    "width": 1920,
    "height": 1080,
    "canvas_height": 3413
  }
}
```

Keep `width` / `height` at the parent's own size: its layout then loads unscaled, including pixel values written straight into its Lua.

`canvas_height` is the design height. On a taller window the canvas grows to the window's shape, adding rows at the bottom, so phones get no bars; the touch drum stays on the bottom edge.

Screens named in `screen.full_canvas_screens` (screen ids such as `"GAME"`) are laid out over the whole canvas. Every other screen keeps the 16:9 layout on top, and whatever it draws below `height` is hidden. On song select, `song_select_row_center` places the list and `song_select_diff_offset` moves the difficulty select; the list keeps drawing rows down to the canvas bottom. `screen.song_list_scale` draws the list and the difficulty select larger around the selected row, and taps are mapped back through the same scale. For the game screens, `game_p1_y` places the 1P lane and `game_lane_panel_offset` lifts the drum panel off it. `screen.lane_scale` draws the players larger around the 1P lane's top left (lane, notes, judgments, drum panel, character); the gauge, and the note arcs and hit effects flying into it, stay at canvas size so the gauge still spans the screen.

`screen.background_bands` draws the song background into stacked parts of the canvas. Each band maps background rows `src_y` .. `src_y + src_height` onto canvas rows `y` .. `y + height` (`height` `0` runs to the canvas bottom), scaled to cover and centred horizontally:

```json
"background_bands": [
  {"src_y": 0, "src_height": 274, "y": 0, "height": 712},
  {"src_y": 540, "src_height": 540, "y": 976, "height": 0}
]
``` Move the drum with a position-only `touch_drum` entry in `Graphics/global/overlay/texture.json` (`x`, `y`, `x2`, `y2`; give all four, since `x2` / `y2` otherwise default to the PNG's own size). The don face that takes touches follows the drum's drawn rectangle.

A child skin can also wrap an ancestor's script: load the ancestor's copy, then replace methods on the table it defines. `package.path` lists the skin's own `Scripts` first, so dropping its first two entries leaves the ancestors:

```lua
local ancestors = package.path:gsub("^[^;]*;[^;]*;", "", 1)
dofile(assert(package.searchpath("song_select/song_select", ancestors)))

local draw_overlays = SongSelect.draw_overlays
function SongSelect:draw_overlays(state)
    tex.push_view(0, 1900)
    draw_overlays(self, state)
    tex.pop_view()
end
```

## Resolution Order

The child always wins, then the nearest ancestor.

| Resource | Rule |
|----------|------|
| Any file outside `Graphics/` (`Sounds`, `Fonts`, `Models`, `Videos`) | `resolve_skin_path`: child skin root first, then each ancestor |
| `texture.json` entry | Child entry wins when the child has the PNG or frame folder of that name; otherwise the nearest ancestor that has it |
| `animation.json` | The child's file replaces the ancestor's entirely (no per-animation merge); ancestor distances are scaled |
| `skin_config.json` / `text_config.json` | Every ancestor is loaded farthest first and the child last, so each key is overridden individually |
| Lua script name | The child's `Scripts` is indexed first; a parent only fills names the child lacks |
| `require("...")` | Searched in the calling script's own `Scripts` folder first, then deeper ancestors, then `package.path` |
| Sounds | Ancestor `Sounds` folders are scanned nearest first; the first file to claim a name keeps it |

Skin folders are separate git repositories; commit skin changes there, never from `game/`.
