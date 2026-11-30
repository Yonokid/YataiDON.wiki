`libs/gfx/text.h` and `libs/gfx/text.cpp` build on the low-level font functions in [[libs-gfx-font|libs-gfx-font]] to provide the two things the game draws text with: a per-size font manager that grows its glyph atlas on demand, and `OutlinedText`, an asynchronous outlined label.

## `FontManager`

```cpp
extern FontManager font_manager;

FontManager();
void init(const fs::path& font_path);
void unload();
Font get_font(const std::string& text, int font_size);
Font copy_font(const std::string& text, int font_size);
void register_text(const std::string& text, int font_size);
uint64_t cache_generation() const;
void load_text_config(const fs::path& skin_root);
std::string get_text_label(const std::string& key);
const SkinInfo* get_text_info(const std::string& key);
SkinInfo* get_text_info_mut(const std::string& key);
const SkinInfo* get_skin_config(SC key) const;
```

One font file is active at a time. It cannot hold every Japanese and English glyph at every size, so `get_font(text, size)` registers only the codepoints in `text` and rasterises the missing ones:

- Each size is a `SizedFont` with its own `Font` (texture, rects, glyph structs) and a per-codepoint glyph cache.
- New codepoints are rasterised once per size, then the atlas is rebuilt and re-uploaded.
- At most `MAX_SIZED_FONTS` (32) sizes are kept; the least recently used is evicted first.
- `copy_font()` returns a deep copy the caller owns (CPU glyphs, no shared texture) for work that must not block the cache.
- The manager is mutex-protected, because `OutlinedText` builds on worker threads.

`init()` loads the skin's `.ttf`; before that, `font_bytes()` falls back to the embedded `default_font_ttf()`. `named_font_manager(name)` gives a separate manager for `Fonts/<name>[.ttf]` (empty name returns the default manager); a font that fails to load logs a warning and falls back to the default. `unload_named_fonts()` releases them.

`load_text_config(skin_root)` reads every object entry from the skin and its ancestors' `Graphics/skin_config.json` and `text_config.json`, farthest skin first and scaled like the rest of the config, and indexes the `SC`-mapped ones. `get_text_label(key)` returns the string for the configured language; `get_text_info()` / `get_text_info_mut()` expose the entry's `x`, `y`, `font_size`, `outline` and `text`; `get_skin_config(SC)` is the typed lookup used by the game; `save_text_position(key)` writes an edited position back to the JSON it came from.

## `OutlinedText`

```cpp
OutlinedText(std::string text, int font_size, Color color, Color outline_color, bool is_vertical,
             float outline_thickness = 5.0f, float spacing = 2.0f, float v_advance = 1.0f,
             const std::string& font_name = "");

bool upload_pending();     // uploads the built image when the worker is done
bool is_ready() const;     // texture exists
void finish();             // wait for the build
void draw(const DrawTextureParams& = {});
const std::string& get_text() const;
```

The label is rasterised off the main thread: the constructor starts a build into an `Image`, `upload_pending()` uploads it once the worker has finished, and `draw()` calls `upload_pending()` itself and returns without drawing while the texture is still missing. `width`, `height`, `x_offset`, `y_offset` and `top_extra` are public so callers can centre or clamp it. `position_key` names the text config entry the label takes its `x`/`y` offset from.

Behaviour worth knowing:

- Vertical text advances by `v_advance` per character; horizontal text uses `spacing`.
- `<c=#RRGGBB>...</c>` inside the string colours that run; `strip_text_markup()` returns the text without the tags, and `TextColorSpan` lists the coloured byte ranges.
- Text with the same key and appearance is reused through an `AssetCache` of built textures.
- `localized_text(values, language, fallback)` picks a string out of a `std::map<std::string, std::string>` with one of four fallbacks: `NONE`, `ENGLISH`, `ENGLISH_OR_FIRST`, `REQUIRED_ENGLISH`.

## When to use which

- Skin labels that never change: `OutlinedText`, created once and drawn each frame.
- Text that changes every frame (score, combo): `font_manager.get_font(text, size)` plus `draw_text_ex()` from [[libs-gfx|libs-gfx]].
- Debug or one-off strings: `draw_text()`.

`font_manager.get_font()` is cheap after the first call for a given string and size, but every new codepoint at a new size costs a rasterisation and an atlas rebuild, so avoid feeding it unbounded strings at unbounded sizes.
