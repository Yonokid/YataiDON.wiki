# Debug Menu

Skins are positioned with the in-game editor rather than by guessing numbers: press **F7** over any screen to slide the panel in.

The editor itself — its tabs, fields, verdicts and saving — is documented on [[objects-global-debug-menu|Debug Menu]]. This page only covers what it means for skin files.

## What It Writes

| Selection | Button | File |
|-----------|--------|------|
| A texture from `texture.json` | save to texture.json | That texture's own `texture.json`, at the selected placement index |
| A text element | save to text config | `text_config.json`, or `Graphics/skin_config.json` when the entry lives there |

Only `x`, `y`, `x2` and `y2` are written, converted back into the skin's own coordinates. Values that still match the file are left untouched; missing keys are added.

## What It Does Not Write

* **Frame order.** The `<` / `>` buttons reorder a framed texture in memory. The save button writes positions only, so copy the order into `frame_order` by hand (see [[Skinning-Graphics|Graphics]]).
* **`skin_config.json` values** other than text-entry `x`/`y`.
* **Animations.** `animation.json` is never edited; preview animation changes by editing the file and using **reload scripts**.

## Reloading

The Lua tab's **reload scripts** ends the current screen, unloads its textures and sounds, rebuilds the screens and starts a fresh Lua state. It re-reads `.lua`, `texture.json` and `animation.json` from disk. It does **not** re-read `skin_config.json` or `text_config.json`, because those are parsed when the skin loads — restart the game after editing them.

The menu needs `Fonts/debug_ui.ttf` and `Fonts/debug_code.ttf` in the skin (or a parent), and a keyboard.
