`libs/encoding.h` / `encoding.cpp` normalise the text the game reads from charts and `box.def` files, which may be UTF-8 (with or without a BOM) or Shift-JIS without a BOM.

```cpp
bool is_valid_utf8(std::string_view text);
std::string utf8_from_utf8_or_sjis(std::string_view text);
```

## `is_valid_utf8()`

Validates the whole string byte by byte:

- Multi-byte sequences must have the right lead and continuation bytes.
- Overlong forms are rejected (`0xC0 0x80` is not a valid NUL).
- Surrogate halves (U+D800–U+DFFF) are rejected.
- Anything past U+10FFFF is rejected.
- A truncated sequence at the end is invalid.

It never throws and never allocates.

## `utf8_from_utf8_or_sjis()`

Returns the text unchanged when it is already valid UTF-8. Otherwise it decodes it as Shift-JIS (code page 932) and returns UTF-8:

| Build | Converter |
|-------|-----------|
| Windows | `win32_utf8_from_sjis()` from `platform_windows.h` |
| Builds with `YATAIDON_HAVE_ICONV` | `iconv_open("UTF-8", "CP932")` |
| Anything else | Returns the bytes unchanged |

The iconv path pre-allocates `3 × size + 4` bytes and, for a byte CP932 has no mapping for, writes `?` and moves on rather than failing the whole string. The result is resized down to what was actually written.

Because the function is a *fallback*, a genuinely broken UTF-8 file is decoded as Shift-JIS: that is intended for old charts, and it is why the check is strict rather than lenient.

## Where it is used

`libs/parsers/tja.cpp` reads each chart once, checks the BOM first (`utf-8-sig`, `utf-16-le`, `utf-16-be`) and only in the no-BOM case calls `is_valid_utf8()` and then `utf8_from_utf8_or_sjis()`. From that point the header, the notes and the file names are UTF-8.

`parse_navigation_box_def()` (`objects/song_select/file_navigator/navigation_load.cpp`) applies `utf8_from_utf8_or_sjis()` to every `box.def` line, because folders made for older simulators store them in Shift-JIS.

The same BOM sniffing picks the encoding for the `#WAVE`, `#BGMOVIE` and `#PREIMAGE` paths on Windows (`win32_path_from_encoded()`), so a Shift-JIS chart finds its Shift-JIS-named media files.

## Not the same thing

The font manager and `OutlinedText` assume UTF-8 and decode codepoints with `get_codepoint_next()` ([[libs-gfx-font|libs-gfx-font]]). The song search folds UTF-8 with `han_fold_table.h` in [[libs-song-library|libs-song-library]]. Neither converts encodings; by the time text reaches them it must already be UTF-8.
