This will outline the functions used for creating and displaying text.

The font manager exists as a global `font_manager`. This can only handle one font at a time. The font manager automates the process of adding new codepoints to load into the font. raylib cannot handle all japanese and english characters at the same time, so they must be manually added as they are discovered.

```cpp
ray::Font get_font(const std::string& text, int font_size);
```
Can be used on the font manager to get a reference to the working font at a specific size.


The `OutlinedText` object is used to draw text, outlined or not. This is a threaded library.

The interface is simple:

```cpp
OutlinedText(std::string text, int font_size,
                 ray::Color color, ray::Color outline_color,
                 bool is_vertical,
                 int outline_thickness = 5,
                 float spacing = 2.0f);
```
Creates an `OutlinedText` object with the given string, font size, text color, and outline color. This can be vertical or not, and can optionally customize the outline thickness and spacing between characters.

```cpp
void draw(const DrawTextureParams& = {});
```
Draws the `OutlinedText` object based on the optional parameters given. See [[texture]] for additional details on parameters.