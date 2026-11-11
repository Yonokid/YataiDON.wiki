`DanBox` is the [[objects-song-select-box-base|BaseBox]] for one dan course. It is built from a dan `.json` definition rather than a folder, and is used by two screens: the dan folder inside [[scenes-song-select]] (which opens [[scenes-dan-select]]) and the ribbon in [[scenes-dan-select]] itself.

## Construction

```cpp
DanBox(const fs::path& path, const std::string& title, int color,
       const std::vector<DanSongEntry>& songs, const std::vector<Exam>& exams, int total_notes);
```

The base `BoxDef` is synthesised: `box_color` = the colour list for `color` 1, 2 and 5 (empty for 0; more than one colour is a gradient); colours 3 and 4 use the painted skin textures (`texture_index` 1 and 2), `genre_index = GenreIndex::DAN`, no collection. The constructor stores the course and sets `text_name = title`.

## Members

| Member | Type | Description |
|---|---|---|
| `dan_title` | `std::string` | Localised course title |
| `dan_color` | `int` | Colour index (also the box texture frame) |
| `songs` | `std::vector<DanSongEntry>` | Ordered charts in the course |
| `exams` | `std::vector<Exam>` | Pass conditions |
| `total_notes` | `int` | Notes summed over every chart |
| `song_masked` | `std::vector<bool>` | Songs still hidden (`"？？？"`) |
| `clear_mark` | `int` | 0 none, 1 passed, 2 perfect |
| `dan_rank` | `int` | `rank_art` from the definition, `-1` when unearned |
| `dan_index` | `int` | Course number, `-1` when unselected |
| `gaiden` / `gen3` | `bool` | Extra course; force gen3 scoring |
| `is_back` | `bool` | The "back" entry: leaves to song select |
| `song_titles` | `vector<pair<string, string>>` | Pre-localised titles/subtitles |
| `hori_name` | `unique_ptr<OutlinedText>` | Horizontal title |
| `song_texts` | `vector<pair<unique_ptr<OutlinedText>, ...>>` | Per-song title/subtitle text |

## Lifecycle

```cpp
void load_text() override;
void update(double current_ms) override;
```

`load_text()` returns immediately for the back box. Otherwise it builds the vertical chip name (font from `DAN_SELECT_CHIP_NAME`, falling back to `SONG_SELECT_BOX_NAME`, shrunk for long names; `DAN_CHIP_NAME_BLACK` switches to black-on-white), the horizontal title, and one text pair per song.

Hidden songs are resolved here: the saved dan record for `dan_course_id(songs, exams)` gives `arrival` (how far the player has got) and `rank`; every song past that point whose entry is `hidden` is masked. A record with `rank >= 7` is a perfect clear, `>= 2` a pass.

`update()` promotes the box to diff-select once its yellow box has finished opening, so a dan box never shows a separate open state.

## Where the data comes from

[[objects-dan-select-navigator|DanNavigator]] reads each course `.json`: `title` (string or `{language: text}`), `color`, `rank_art`, `dan_index` (or the leading number of the directory name), `charts`, `exams`, `gaiden`, `gen3`. Exam values that are per song are realigned to the charts that actually loaded. `total_notes` is computed by parsing each chart's notes.

## Lua surface

Bound as a `BaseBox` subclass with `dan_title`, `dan_color`, `dan_rank`, `clear_mark`, `dan_index`, `gaiden`, `is_back`, `total_notes`, `song_masked(i)`, `song_count()`, `song_genre(i)`, `song_difficulty(i)`, `song_level(i)`, `chip_name`, `hori_name`, `song_title_text(i)`, `song_subtitle_text(i)`, and the exam accessors `exam_count()`, `exam_type(i)`, `exam_red(i)`, `exam_gold(i)`, `exam_range(i)`, `exam_gothrough(i)`, `exam_per_song(i)`, `exam_song_count(i)`, `exam_song_red(i, j)`, `exam_song_gold(i, j)`, `exam_caption(i)` and `exam_song_caption(i, j)`. The captions come from [[objects-game-exam-caption]]'s `exam_border_text()`, so the box and the in-game exam display use the same wording.
