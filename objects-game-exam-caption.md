`src/objects/game/exam_caption.h` is a header-only helper for the text under a dan exam bar: it picks the skin's wording for the exam type and range, fills in the number, and caches the rendered outlines. The dan box on the song select and the dan game both use the same skin text keys.

## exam_threshold_text

```cpp
std::string exam_threshold_text(const TextureWrapper& tex, const std::string& type, const std::string& range,
                                const std::string& num, const std::string& lang);
std::string exam_threshold_text(const TextureWrapper& tex, const std::string& type, const std::string& range,
                                int value, const std::string& lang);
```

| Argument | Meaning                                                         |
| -------- | --------------------------------------------------------------- |
| `type`   | `Exam::type`; only `"gauge"` is special, everything else is a count |
| `range`  | `"less"` for a "below" border, anything else is "at least"      |
| `num`    | The border value, already formatted (`"154/28/0"` for per-song) |
| `lang`   | `global_data.config->general.language`                          |

The text key is chosen from `type` and `range`:

| `type`   | `range` | Key                       | Built-in fallback |
| -------- | ------- | ------------------------- | ----------------- |
| `gauge`  | `less`  | `dan_exam_text_gauge_less`| `%s ％未満`       |
| `gauge`  | other   | `dan_exam_text_gauge`     | `%s ％以上`       |
| other    | `less`  | `dan_exam_text_less`      | `%s 未満`         |
| other    | other   | `dan_exam_text_more`      | `%s 以上`         |

Resolution is `tex.skin_text(key, lang, tex.skin_text(key, "ja", fallback))`: the selected language, then Japanese, then the built-in string. Only `%s` (substituted with `num`) and `%%` (a literal `%`) are interpreted; every other character is copied through.

## exam_border_text

```cpp
std::string exam_border_text(const TextureWrapper& tex, const Exam& exam, const std::string& lang);
```

- Course-wide exam → `exam_threshold_text(..., exam.red, lang)`.
- Per-song exam (`exam.per_song()`) → the song borders joined with `/`, e.g. `"154/28/0 以上"`.

Only the red border is printed; the gold border is a bonus tier and never appears in the caption.

## ExamCaptionCache

```cpp
OutlinedText* get(const std::string& s, int size, float outline, Color fill = Color::WHITE,
                  Color ol = Color::BLACK);
void clear();
static float pad_for(float outline, float screen_scale);
```

`get()` returns a cached `OutlinedText` for the text, size, outline width and both colours, creating it on first use; it returns `nullptr` for empty text or a non-positive size. `clear()` drops every cached entry. `pad_for()` is the margin an outlined caption needs at a given screen scale (`outline * scale`, rounded up, plus 2).

## Where it is used

The dan box on the song select exposes the caption to Lua in `box_lua_bindings.cpp`:

| Field              | Call                                                    |
| ------------------ | ------------------------------------------------------- |
| `exam_caption`     | `exam_border_text(tex, exams[i], language)`             |
| `exam_song_caption`| `exam_border_text(tex, exams[i].for_song(j), language)` |

The game's own dan panel reads the same four `dan_exam_text_*` keys from `game/dan_game_draw.lua`, so a skin only has to translate them once. The `ExamCaptionCache` class itself is not instantiated anywhere in `game/src` today; the free functions are the part in use.

Related: [[objects-game-dan-game-lua|DanGameLua]], [[scenes-dan-result|Dan result]].
