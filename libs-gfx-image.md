`libs/gfx/image.cpp` is the CPU side of the graphics layer. It is backend-neutral — the same code is compiled for raylib and bgfx — and is built on stb_image / stb_image_write (PNG, JPEG, BMP). GPU upload and framebuffer reads stay in the backend (`load_texture_from_image`, `update_texture`, `load_image_from_screen`).

## Images

```cpp
Image load_image(const char* path);
Image load_image_from_memory(std::span<const unsigned char> data);
void unload_image(Image image);
Image gen_image_color(int w, int h, Color color);
Image image_copy(Image image);
Image image_from_image(Image image, Rect rec);
void image_format(Image* image, int new_format);
void image_rotate_cw(Image* image);
Rect get_image_alpha_border(Image image, float threshold);
int get_pixel_data_size(int width, int height, int format);
bool export_image(Image image, const char* path);
```

| Function | Behaviour |
|----------|-----------|
| `load_image` | Decodes a PNG/JPEG/BMP file; returns a zeroed `Image` (`data == nullptr`) on failure |
| `load_image_from_memory` | Same decode from bytes already in memory |
| `unload_image` | Frees `data`; safe on a zeroed `Image` |
| `gen_image_color` | Filled image, useful as a plain-colour texture |
| `image_copy` | Deep copy; CPU images have a single mip level |
| `image_from_image` | Crops a rectangle out of an image (the F12 result screenshot uses it) |
| `image_format` | Converts between `pixel_format::GRAYSCALE`, `GRAY_ALPHA`, `RGB8` and `RGBA8` |
| `image_rotate_cw` | Rotates 90° clockwise in place |
| `get_image_alpha_border` | Smallest rect containing pixels with alpha above `threshold`; `{0,0,0,0}` when the image is fully transparent |
| `get_pixel_data_size` | Bytes needed for `width × height` in a format, 0 for an unknown format |
| `export_image` | Writes a PNG (`stbi_write_png`, UTF-8 paths on Windows); the extension is not consulted. Returns false on an invalid image |

`load_image` reads through `load_file_bytes()`, so it uses the platform file hook where one exists. `export_image()` writes a PNG through stb_image_write, built with `STBIW_WINDOWS_UTF8` so screenshot names with song titles work on Windows.

## Textures from files

```cpp
Texture load_texture(const char* path);
Texture load_texture_mipmapped(const char* path, int filter = texture_filter::TRILINEAR);
```

Both decode with `load_image` and upload through `load_texture_from_image`; the mipmapped variant also generates mipmaps and applies `filter`. The skin texture loader uses the mipmapped path, and a failed load returns an invalid texture (`is_texture_valid()` is false) rather than throwing.

## File bytes and formatting

```cpp
std::vector<unsigned char> load_file_bytes(const char* path);   // whole file, empty on failure
const char* text_format(const char* fmt, ...);                  // printf-style, rotating buffer
```

`load_file_bytes()` is the shared "read this file" helper: it tries `platform_read_file()` first, then falls back to `fopen`/`fread`. `text_format()` keeps four 1024-byte buffers and rotates through them, so up to four formatted strings stay valid until the fifth call — enough for one draw call's worth of arguments.

## Where the rest lives

- Upload and readback: `gfx_raylib.cpp` / `gfx_bgfx.cpp` (`load_texture_from_image`, `update_texture`, `is_texture_valid`, `load_image_from_texture`, `load_image_from_screen`).
- Font rasterisation and atlases: [[libs-gfx-font|libs-gfx-font]].
- Skin texture objects, positions and animations: [[libs-gfx-texture|libs-gfx-texture]].
