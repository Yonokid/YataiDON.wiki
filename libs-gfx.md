`libs/gfx.h` is the backend-neutral graphics facade: everything the game draws goes through it. It declares free functions and value types only; the implementations are `libs/gfx_raylib.cpp` (raylib, the default) and `libs/gfx_bgfx.cpp` (bgfx). No raylib or bgfx type appears in the header, and scenes and objects must not include either backend's headers.

## Types

`libs/gfx/gfx_types.h`:

| Type | Contents |
|------|----------|
| `Texture` | `id`, `width`, `height`, `mipmaps`, `format` |
| `Image` | `data` (malloc'd), `width`, `height`, `mipmaps`, `format` |
| `GlyphInfo` | `value`, `offsetX`, `offsetY`, `advanceX`, `Image image` |
| `Font` | `baseSize`, `glyphCount`, `glyphPadding`, `Texture texture`, `Rect* recs`, `GlyphInfo* glyphs` |
| `Camera2D` | `offset`, `target`, `rotation`, `zoom` |
| `Camera3D` | `position`, `target`, `up`, `fovy`, `projection` |
| `Shader` | `id`, `int* locs` |
| `RenderTarget` | `id`, `texture`, `depth` |
| `Transform`, `BoneInfo`, `Mesh`, `MaterialMap`, `Material`, `ModelSkeleton`, `Model`, `ModelAnimation` | 3D data; arrays are malloc'd and freed by the matching `unload_*` |

`libs/gfx/color_utils.h` has `Color` (with `WHITE`, `BLACK`, `BLANK`, `BLUE`, `GRAY`, `GREEN`, `LIGHTGRAY`, `LIME`, `ORANGE`, `RED`, `SKYBLUE`, `YELLOW`), `parse_hex_color()` and `fade(Color, float)` (in `gfx.h`). `libs/math/math_types.h` has `Vec2`, `Vec3`, `Vec4`, `Rect` and `Mat4`. All of them convert implicitly to and from a same-layout backend struct, which is how the backends stay invisible.

## Constants

| Namespace | Values |
|-----------|--------|
| `window_flag` | `RESIZABLE`, `VSYNC`, `ALWAYS_RUN` |
| `texture_filter` | `BILINEAR`, `TRILINEAR` |
| `texture_wrap` | `CLAMP` |
| `blend_mode` | `ADDITIVE`, `CUSTOM_SEPARATE` |
| `shader_uniform` | `FLOAT`, `VEC2`, `VEC3` |
| `pixel_format` | `GRAYSCALE`, `GRAY_ALPHA`, `RGB8`, `RGBA8` |
| `cull_face` | `FRONT`, `BACK` |
| `material_map` | `DIFFUSE` |
| `camera_projection` | `PERSPECTIVE`, `ORTHOGRAPHIC` |
| `deg2rad` | `pi / 180` |

## Window

```cpp
void set_window_flags(unsigned flags);
void init_window(int width, int height, const char* title);
void close_window();
bool window_should_close();
void poll_window_events();
void disable_exit_key();
void toggle_fullscreen();
void toggle_borderless_windowed();
bool is_window_fullscreen();
void set_window_size(int width, int height);
int get_screen_width();  int get_screen_height();
int get_render_width();  int get_render_height();
int get_monitor_refresh_rate();
void quiet_raylib_log();
```

The loop never calls `poll_window_events()`: input has its own path ([[libs-input|libs-input]]). `get_render_*` is the size actually being drawn into (it differs from `get_screen_*` when the backend renders at another resolution).

## Frames, 2D and text

```cpp
void begin_drawing();
void end_drawing();
void swap_screen_buffer();
void clear_background(Color color);

void begin_mode_2d(Camera2D camera);
void end_mode_2d();
void begin_mode_3d(Camera3D camera);
void end_mode_3d();
Vec2 get_screen_to_world_2d(Vec2 position, Camera2D camera);
Vec2 get_world_to_screen_2d(Vec2 position, Camera2D camera);

void draw_rectangle(int x, int y, int w, int h, Color color);
void draw_rectangle(Rect rec, Color color);
void draw_rectangle_rounded(Rect rec, float roundness, int segments, Color color);
void draw_rectangle_rounded_lines_ex(Rect rec, float roundness, int segments, float thickness, Color color);
void draw_rectangle_lines(int x, int y, int w, int h, Color color);
void draw_rectangle_lines_ex(Rect rec, float thickness, Color color);
void draw_line(int x0, int y0, int x1, int y1, Color color);

void draw_texture_pro(Texture tex, Rect src, Rect dst, Vec2 origin, float rotation, Color tint);
void draw_text_ex(Font font, const char* text, Vec2 pos, float font_size, float spacing, Color tint);
void draw_text(const char* text, int x, int y, int font_size, Color color);
int measure_text(const char* text, int font_size);
Vec2 measure_text_ex(const Font& font, const char* text, float font_size, float spacing);

void begin_scissor_mode(int x, int y, int width, int height);
void end_scissor_mode();
void begin_blend_mode(int mode);
void end_blend_mode();
void set_separate_alpha_blend();
void set_backface_culling(bool enabled);
void set_cull_face(int face);
```

`set_separate_alpha_blend()` sets the factors for `blend_mode::CUSTOM_SEPARATE`: colour `src_alpha`/`one_minus_src_alpha`, alpha `one`/`one_minus_src_alpha`, which keeps a render target's alpha correct. The main loop enables it once per frame.

`text_format(fmt, ...)` is a printf-style helper returning a rotating static buffer (like raylib's `TextFormat`), used to build draw strings inline.

## Textures and images

```cpp
Texture load_texture(const char* path);
Texture load_texture_mipmapped(const char* path, int filter = texture_filter::TRILINEAR);
Texture load_texture_from_image(Image image, bool mipmaps = false);
void unload_texture(Texture tex);
void set_texture_filter(Texture tex, int filter);
void set_texture_wrap(Texture tex, int wrap);
void update_texture(Texture tex, const void* pixels);
bool is_texture_valid(Texture tex);

Image load_image(const char* path);
Image load_image_from_memory(std::span<const unsigned char> data);   // PNG/JPEG/BMP
Image load_image_from_texture(Texture tex);
Image load_image_from_screen();
Image gen_image_color(int w, int h, Color color);
Image image_copy(Image image);
Image image_from_image(Image image, Rect rec);
void image_format(Image* image, int new_format);
void image_rotate_cw(Image* image);
Rect get_image_alpha_border(Image image, float threshold);
int get_pixel_data_size(int width, int height, int format);
void unload_image(Image image);
bool export_image(Image image, const char* path);
std::vector<unsigned char> load_file_bytes(const char* path);
```

CPU-side image work lives in `libs/gfx/image.cpp` for both backends; only the GPU upload (`load_texture_from_image`, `update_texture`) and the framebuffer read (`load_image_from_screen`) are backend code. See [[libs-gfx-image|libs-gfx-image]].

## bgfx renderer selection

`gfx_bgfx.cpp` tries OpenGL first, then Vulkan, then OpenGL ES, and uses the first that initialises. Shaders in `shader/bgfx/` are built for SPIR-V, GLSL 430, ESSL 300 and (Windows builds only) DXBC; the active renderer picks the matching binary. Set `video.renderer` in `config.toml` (`auto`, `vulkan`, `opengl`, `opengles`, `direct3d11`, `direct3d12`) to force one. The chosen renderer is logged at startup (`bgfx: <name> renderer`).

## Render targets and shaders

```cpp
RenderTarget load_render_texture(int width, int height);
void unload_render_texture(RenderTarget target);
void begin_texture_mode(RenderTarget target);
void end_texture_mode();

Shader load_shader(const char* vs_path, const char* fs_path);
void unload_shader(Shader shader);
bool is_shader_valid(Shader shader);
int get_shader_location(Shader shader, const char* name);
void set_shader_value(Shader shader, int loc, const void* value, int uniform_type);
void begin_shader_mode(Shader shader);
void end_shader_mode();
```

`set_shader_value()` takes a pointer to a `float`, `Vec2` or `Vec3` depending on `uniform_type` (`shader_uniform::FLOAT`, `VEC2`, `VEC3`). `libs/color_shader.h` caches the colour-transform shader (`load_color_shader()`) that recolours a texture, which is what `tex.begin_recolor` exposes to Lua.

## Fonts

```cpp
Font load_font(const char* path, int font_size);            // printable ASCII, else the default font
Font load_font_from_memory(std::span<const unsigned char> data, int font_size);
Font get_font_default();
std::span<const unsigned char> default_font_ttf();          // embedded CJK + Latin TTF
std::vector<GlyphInfo> load_font_data(std::span<const unsigned char> data, int font_size,
                                      std::span<const int> codepoints);
Image gen_image_font_atlas(const GlyphInfo* glyphs, Rect** recs, int glyph_count, int font_size, int padding);
void unload_font(Font font);
int get_glyph_index(const Font& font, int codepoint);
int get_codepoint_next(const char* text, int* codepoint_size);
const char* codepoint_to_utf8(int codepoint, int* utf8_size);
```

`load_font_data()` rasterises only the codepoints the font actually has; each glyph's `GRAYSCALE` image belongs to the caller and is freed with `unload_image()`. `gen_image_font_atlas()` packs them and writes a malloc'd rect array to `*recs`. `unload_font()` skips the shared default font. Higher-level text lives in [[libs-gfx-font|libs-gfx-font]] and [[libs-gfx-text|libs-gfx-text]].

## Models

```cpp
Model load_model(const char* path);
void unload_model(Model model);
ModelAnimation* load_model_animations(const char* path, int* count);
void unload_model_animations(ModelAnimation* anims, int count);
void update_model_animation(Model model, ModelAnimation anim, float frame);
bool get_mesh_bounds(const Mesh& mesh, Vec3& lower, Vec3& upper);
void draw_model(Model model, Vec3 pos, float scale, Color tint);
void draw_mesh(Mesh mesh, Material material, Mat4 transform);
void update_mesh_buffer(Mesh mesh, int index, const void* data, int data_size, int offset);
void set_material_texture(Material* material, int map_type, Texture texture);
```

Used by the 3D character renderer and the title screen; see [[objects-global-chara-3d|objects-global-chara-3d]].

### Batching statistics

Start the game with `YATAIDON_BGFX_STATS=1` to log, every 120 frames, the per-frame averages of submits, sprites and vertices, plus bgfx's last-frame `numDraw`, CPU time, `waitSubmit` and `waitRender`. The `flushes:` list counts what ended each batch: `texture`, `lines`, `draw_kind` (sprites versus plain triangles), `texture_overflow` (more than 8 textures in one sprite batch), `blend`, `scissor`, `camera`, `shader`, `uniform`, `mesh`, `pass` and `end` (the final flush of a frame). The biggest counter shows which state change to reduce first.
