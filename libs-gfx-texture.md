The texture system turns the PNGs in a skin's `Graphics/` folder into `TextureObject`s with rest positions, animations and per-screen loading. It is the most opinionated part of the engine, so read the ownership rules carefully.

## Objects

A texture is stored as a `TextureObject`:

| Member | Meaning |
|--------|---------|
| `std::string name` | Skin key: `<subset>/<name>`, e.g. `"notes/note_1"` |
| `int width`, `int height` | Real pixel size of the image |
| `std::vector<int> x`, `y` | Rest position per index (0 by default) |
| `std::vector<int> x2`, `y2` | Right/bottom edge per index (the image size by default) |
| `std::optional<std::vector<Rect>> crop_data` | Sub-rects when several keys share one atlas PNG |
| `json_path`, `json_key`, `json_scale` | Where the values came from, so the debug menu can write them back |
| `float opaque_right` | Cached alpha border, used for scissoring |

`TextureObject` is abstract. Two subclasses exist:

- `SingleTexture` — one `std::shared_ptr<Texture>`; `frame_texture()` ignores the frame.
- `FramedTexture` — a vector of textures, all the same size; `frame_texture(frame)` throws for an out-of-range frame.

Both set `texture_wrap::CLAMP` on load. Mipmaps and filtering are chosen when the texture is created.

## Wrappers

Textures are only created through a `TextureWrapper`:

| Instance | Lifetime |
|----------|----------|
| `tex` | Per screen: filled by `load_screen_textures()`, emptied by `unload_textures()` |
| `global_tex` | Global: `global` folder, loaded once at startup |
| `script_manager.tex` | A reference to `tex`, for Lua (`tex.get_texture`, ...) |

```cpp
void init(const fs::path& skin_path);            // reads skin_config.json, texture.json, ancestors
void load_screen_textures(const std::string& screen_name, std::span<const std::string> skip_subsets = {});
void unload_textures();
void load_animations(const std::string& screen_name);
void load_folders(const std::string& screen_name, const std::vector<std::string>& subsets);
void unload_folder(const std::string& screen_name, const std::string& subset);
BaseAnimation* get_animation(int id, bool is_copy = false);
BaseAnimation* get_animation(int id, const std::string& screen_name);
TextureObject* get_texture(const std::string& name);
std::shared_ptr<TextureObject> get_texture_shared(const std::string& name);
bool has_texture(const std::string& name);
bool has_animation(int id) const;
void draw_texture(TextureObject* tex_obj, const DrawTextureParams& = {});
void clear_screen(const Color& color);
void read_tex_obj_data(const Value& tex_mapping, TextureObject* tex_obj, float scale = 1.0f);
```

Public state: `textures`, `options`, `texture_scale`, `chara_3d_config`, `chara_positions`, `nameplate_positions`, `font_path`, `screen_width`, `screen_height`, `canvas_height`, `screen_scale`, `draw_offset_x/y`. `screen_scale` is `screen_width / 1280`. `canvas_height` is `screen.canvas_height` (default `screen_height`): the camera and window use it, layouts use `screen_height`. `design_canvas_height` keeps the configured value while the main loop grows `canvas_height` to the window's shape. `full_canvas_screens` and `background_bands` hold the matching `screen` entries. Skin config entries are read through `get_skin_config(SC)`, which delegates to `FontManager`.

`load_screen_textures(name, skip_subsets)` looks for `Graphics/<name>/` in the skin and each ancestor, then loads every subfolder of it as a *subset*: each subset has its own `texture.json`, and its keys become `<subset>/<name>` (`game/notes/` → `notes/note_1`). Subfolders named in `skip_subsets` are left out; `Screen::on_screen_start()` passes the screen's `skipped_texture_subsets()`, so a shared screen folder such as `game/` can leave mode-specific subsets (AI battle, enso battle, dan, practice, tutorial) unloaded until the mode that uses them calls `load_folders()`. A subset already loaded for this screen is skipped. The PNGs are decoded in parallel and prefetched ahead of the JSON pass, then uploaded; `animation.json` for the screen is loaded too. A screen with no folder logs a warning and loads nothing. Uploaded textures go through an `AssetCache` keyed by PNG path, so a revisit can skip decoding when `platform_retains_assets()` allows it.

Lua's `tex.get_texture("screen/subset/name")` loads a missing subset on first use, so script-driven art does not need to be part of the eager load.

`unload_folder(screen_name, subset)` drops one subset; `load_screen_textures()` is the loop over all of a screen's subsets.

`load_folders(screen_name, {subset, ...})` loads one or more subsets, and is the only entry point: `load_screen_textures()` uses it for the whole screen, Lua's `tex.load_folder(screen, subset)` delegates to it as a one-element list, and the per-subset worker is private. The PNGs of *all* the subsets are queued for the worker pool before the first folder is uploaded, so decoding runs across folders and overlaps the uploads instead of being serialised folder by folder; decoded-image memory stays bounded by the prefetch budget because the workers only decode ahead while the uploads free images. From Lua: `tex.load_folders(screen, { "t14_upper/don_03", ... })`.

`get_animation(id, is_copy)` returns a pointer into the animations of the current screen (the last `load_animations()` call); with `is_copy = true` the copy is owned by the wrapper. `get_animation(id, screen_name)` reads that screen's `animation.json` on first use. Missing ids throw `std::runtime_error`.

`get_texture(name)` returns the exact key; for a key ending in `_<lang>` it then tries `_ja`, `_en` and finally the bare name, and if nothing matches logs a warning and returns the `kidou/warning` texture or null. `has_texture()` is the non-throwing check, and `get_texture_shared()` returns the owning pointer.

## `DrawTextureParams`

| Field | Default | Effect |
|-------|---------|--------|
| `Color color` | `WHITE` | Tint |
| `int frame` | `0` | Frame for `FramedTexture` |
| `float scale` | `1.0` | Scales size about the origin |
| `bool center` | `false` | Centre the origin |
| `Mirror mirror` | `NONE` | `HORIZONTAL` or `VERTICAL` flip (`mirror_from_string`) |
| `float x, y, x2, y2` | `0` | Added to the rest position / edges |
| `Vec2 origin` | `{0, 0}` | Origin directly; rarely needed |
| `float rotation` | `0` | Radians, about the origin |
| `double fade` | `1.1` | Opacity, clamped by `fade()` |
| `int index` | `0` | Which rest position entry to use |
| `std::optional<Rect> src` | none | Source rect override |
| `std::optional<int> blend` | none | Blend mode override (`blend_mode::ADDITIVE`) |

The debug menu records every draw into `debug_draw_log` when `debug_log_draws` is set, including the Lua source line for script-driven draws. `save_texture_position(obj, index)` writes an edited `x`/`y`/`x2`/`y2` back into the `texture.json` it came from.

## Skin config and inheritance

`init()` reads `screen`, `options`, `nameplate` and `chara_3d` from the skin and its ancestors. Positioned values in `skin_config.json` are loaded once by `FontManager::load_text_config()`; ancestors are scaled by `screen_width / ancestor_width` and loaded farthest-first, so nearer ancestors and finally the skin itself override them. See [[libs-skin-config|libs-skin-config]] for the keys and [[Skinning-Skin-Config|Skinning-Skin-Config]] for the JSON.

`texture_scale` (skin_config, subset leaf name → factor) marks art baked below its layout size: `load_folder` keeps `x/y/x2/y2` and `width/height` in layout pixels, scales the crop rects into the baked texture's pixels and sets `TextureObject::texture_scale`, which `draw_texture` uses for the source rect. Layout, hit boxes and the Lua `get_texture_info` sizes are unchanged.

`resolve_skin_path(relative)` (`libs/file/filesystem.cpp`) looks a path up in the skin and then each ancestor and rejects absolute paths and `..`. `skin_root()` and `all_graphics_roots()` expose the chain.

## Lifetime rules

- Never construct a `TextureObject` outside a wrapper; the wrapper owns it and unloads it.
- A screen caches raw `TextureObject*` in its members. `load_screen_textures()` is called in `on_screen_start()`, and `unload_textures()` in `on_screen_end()`, so pointers are valid only between those.
- After a skin reload the screens are rebuilt (`reload_skin_screens()`), because those pointers are gone.
