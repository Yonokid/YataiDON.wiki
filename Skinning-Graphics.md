# Graphics

Graphical assets live under `Graphics/<screen>/<subset>/`. A subset folder holds one `texture.json` plus the PNGs (or frame folders) it describes. The screen folder also holds the screen's `animation.json` (see [[Skinning-Animations|Animations]]). Positions are edited in game with the [[objects-global-debug-menu|Debug Menu]].

```
Graphics/game/notes/
├── texture.json
└── notes_atlas.png
```

## texture.json

`texture.json` is an object. Each key names a texture inside the same folder:

```json
{
    "background": { "x": 0, "y": 360 },
    "overlay":    { "x": 0, "y": 360 }
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `x`, `y` | number | Destination position in skin pixels |
| `x2`, `y2` | number | Destination width/height; defaults to the image size (or the first crop's size) |
| `file` | string | Use this PNG instead of `<key>.png`; lets several keys share one atlas |
| `crop` | array | List of `[x, y, width, height]` source regions |
| `frame_order` | array | Playback order for an animated texture, as frame indices |

Nothing else is parsed; unknown keys are ignored.

### Multiple placements

A key can be an array of objects. Each entry gets its own `x`, `y`, `x2`, `y2`, and is selected at draw time with `index`:

```json
{
    "lamps": [
        { "x": 690, "y": 490 },
        { "x": 470, "y": 490 }
    ]
}
```

### Atlas and crops

With `file`, one PNG backs many keys; `crop` says which part each key uses:

```json
{
  "0": { "file": "notes_atlas.png", "crop": [[0, 0, 8, 136], [8, 0, 8, 136]] },
  "1": { "file": "notes_atlas.png", "crop": [[0, 136, 128, 128]] }
}
```

`crop` entries are indexed by the draw call's `frame` parameter, so `{ frame = 1 }` draws `crop[1]`. The texture's reported `width`/`height` become the first crop's size, and `x2`/`y2` default to it.

### Animated textures

If a key names a folder instead of a PNG, the folder's numbered files become frames, sorted numerically by file stem (`0.png`, `1.png`, … `10.png`):

```
Graphics/background/bg_normal/bg_0/bg_3/turtle/
    0.png
    1.png
    2.png
```

Draw them with `frame = 0..frame_count-1`. `frame_order` reorders the frames at load without renaming files:

```json
{
    "explosion": { "x": 100, "y": 200, "frame_order": [3, 1, 0, 2] }
}
```

An index outside the loaded frame list is logged and skipped.

## Texture Keys

At runtime a texture is addressed as `<subset-leaf>/<name>` — only the last folder of the subset, not the whole path:

| Call | Meaning |
|------|---------|
| `tex.get_texture("game/notes/1")` | Screen `game`, subset `game/notes`, key `notes/1` |
| `tex.get_texture("background/bg_normal/bg_0/background")` | Subset `bg_normal/bg_0`, key `bg_0/background` |
| `tex.get_texture_keys("bg_0")` | Every key loaded from the `bg_0` subset |
| `tex.get_texture_info("bg_0", "background")` | `x`, `y`, `x2`, `y2`, `width`, `height`, `frame_count`, `name` |

C++ uses the same keys (`tex.get_texture("notes/0")`, `tex.get_texture("gogo_time/fire")`).

## Language Variants

For a named single texture, `<name>_<lang>.png` is preferred over `<name>.png`. If that is missing, `_ja` and `_en` are tried, then the base name:

```
Graphics/game/combo/combo_en.png     used when language is en
Graphics/game/combo/combo.png        used otherwise
```

This applies to lookups by name (`tex.get_texture`, C++ `get_texture`), not to atlas keys.

The note captions (`notes/moji`, the don/ka text under notes) are looked up with the language suffix, so a skin can ship `moji_en`, `moji_ko`, `moji_zh` sheets with the same 12 frames as `moji`.

## Background Layout

The `background` screen is the most structured one:

```
Graphics/background/
├── animation.json
├── bg_normal/
│   ├── bg_0/ … bg_4/        normal stage, picked by song or randomly
├── bg_fever/
│   ├── bg_fever_0/ … bg_fever_3/
├── chibi/
│   ├── chibi_0/ … chibi_N/
├── dancer/
├── renda/
└── collab/<name>/           collab-specific art, loaded on demand
```

Each `bg_N` folder has a `texture.json` with `background` (and usually `overlay`) placed at `y >= 360` so a full-panel layer sits below the HUD. Collab art is loaded by the background script, e.g. `tex.load_folder("background/collab/a3", "bg_normal/bg_0")`.
