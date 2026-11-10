`libs/gfx/font.cpp` is the low-level TrueType layer, ported from raylib's `rtext.c` and built on stb_truetype. It produces `Font` values (texture, rects, glyph structs) and knows nothing about skins, sizes or caching; that is [[libs-gfx-text|libs-gfx-text]].

## Loading

```cpp
Font load_font(const char* path, int font_size);
Font load_font_from_memory(std::span<const unsigned char> data, int font_size);
Font get_font_default();
std::span<const unsigned char> default_font_ttf();
void unload_font(Font font);
```

`load_font()` reads the file and calls `load_font_from_memory()`. Both rasterise printable ASCII (codepoints 32–126) only; anything else is added later by the font manager. A file that cannot be read, or yields no glyphs, logs a warning and returns `get_font_default()` instead of failing. (`get_font_default()` itself is supplied by the graphics backend.)

`default_font_ttf()` returns the built-in CJK + Latin TTF embedded at build time, so text works before a skin font is loaded and in skinless mode.

The resulting `Font` has `baseSize = font_size`, `glyphPadding = 4` (`TTF_GLYPH_PADDING`), a `glyphCount` matching the rasterised codepoints, and an RGBA atlas texture. `unload_font()` frees every glyph image, the `glyphs` and `recs` arrays and the texture — except for the shared default font, which it leaves alone.

## Rasterising

```cpp
std::vector<GlyphInfo> load_font_data(std::span<const unsigned char> data, int font_size,
                                      std::span<const int> codepoints);
Image gen_image_font_atlas(const GlyphInfo* glyphs, Rect** recs, int glyph_count, int font_size, int padding);
```

`load_font_data()` returns one `GlyphInfo` per codepoint the font actually contains (`stbtt_FindGlyphIndex > 0`); missing codepoints are skipped. Each glyph image is `pixel_format::GRAYSCALE` and owned by the caller — free it with `unload_image()`. Blank glyphs such as the space keep `width`/`height` 0 and only carry `advanceX`. `offsetY` includes the font ascent.

`gen_image_font_atlas()` packs the glyph images with raylib's row packer into one `GRAY_ALPHA` atlas and allocates the rect array at `*recs` (`malloc`). It is the caller's job to free both.

## Measuring and codepoints

```cpp
Vec2 measure_text_ex(const Font& font, const char* text, float font_size, float spacing);
int get_glyph_index(const Font& font, int codepoint);
int get_codepoint_next(const char* text, int* codepoint_size);
const char* codepoint_to_utf8(int codepoint, int* utf8_size);
```

`measure_text_ex()` handles `\n`, scales the font's base metrics to `font_size` and adds `spacing` between glyphs; it is what `OutlinedText` uses to size its canvas. `get_glyph_index()` returns the index for a codepoint, or `'?'` as a fallback, and 0 for an invalid font. `get_codepoint_next()` decodes one UTF-8 codepoint and reports its byte length; `codepoint_to_utf8()` encodes one back (rotating static buffer, so copy it if it must outlive the call).

## `GlyphLookup`

`libs/gfx/glyph_lookup.h` is a small per-string helper: constructed from a font and a text it caches the 128 ASCII glyph indices for that one string, so a hot draw loop does not binary-search the glyph array per character. It holds a reference to the font and no global state.

## Related

- `Font`/`GlyphInfo`/`Image` layout: [[libs-gfx|libs-gfx]].
- Atlas growth per size, `OutlinedText`: [[libs-gfx-text|libs-gfx-text]].
- CPU image ops used by the atlas: [[libs-gfx-image|libs-gfx-image]].
