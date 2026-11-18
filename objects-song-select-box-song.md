`SongBox` is the [[objects-song-select-box-base|BaseBox]] for one playable chart file (`.tja`, or `.osu` via [[objects-song-select-box-song-osu|SongBoxOsu]]). It holds the parsed metadata, the five chart hashes and scores, the preview audio, and the [[objects-song-select-score-history|score history]] panel.

## Construction

```cpp
SongBox(const fs::path& path, const BoxDef& box_def, SongParser parser,
        std::array<std::string, 5> prepared_hashes);
```

Takes the already-parsed `SongParser` and the hashes computed on the loader thread, localises the title and subtitle (`localized_text`, English-or-first fallback), queues the song's loudness for analysis, grabs the shared `diff_fade_in` animation (id 12) and calls `refresh_scores()`.

## Members

| Member | Type | Description |
|---|---|---|
| `parser` | `SongParser` | Metadata, course data, `ex_data`, wave path |
| `hashes` | `std::array<std::string, 5>` | Chart hash per difficulty slot (Easy…Ura) |
| `scores` / `scores_p2` | `std::array<std::optional<Score>, 5>` | Loaded scores for P1 / P2 |
| `is_favorite` | `bool` | In the favourites list |
| `text_subtitle` | `std::string` | Localised subtitle |
| `bpm_text` | `unique_ptr<OutlinedText>` | `"BPM\n<n>"`, built in `load_text()` |
| `preimage` | `std::optional<Texture>` | The song folder's preview image, mipmapped |
| `music_playing` | `bool` | The preview stream is playing |
| `preview_load` | `shared_ptr<PreviewLoad>` | Off-thread decode state (`done`, `cancelled`, `ok`, `pcm`) |
| `wave_kind` | `WaveKind` | `UNKNOWN` → `MISSING` / `BANK` / `STREAM`, probed once |
| `score_history` | `unique_ptr<ScoreHistory>` | The history panel |
| `box_opened_at` | `double` | When the box last opened |
| `diff_fade_in` | `FadeAnimation*` | Difficulty panel fade, started by `enter_box()` |
| `is_ura` | `bool` | Ura is the active difficulty |
| `oni_locked` | `bool` | `hidden_oni` skin option: Oni stays hidden until opened |
| `popular_rank` | `int` | Place in Hiroba's ten most played songs (best of the box's chart hashes); 0 = not ranked or offline, -1 = list not loaded yet. PTG draws the 人気 NO.x tag under the closed-box crown |
| `song_genre_index` / `song_genre_label` | `GenreIndex` / `std::string` | The song's own genre (a `box.def` in its folder wins) |
| `holds_preview_slot` | `bool` | This box owns the single BGM slot |

## Lifecycle

```cpp
void load_text() override;   // name + BPM text + preimage
void reset() override;       // stop preview, drop history and caches
void update(double current_time) override;
void expand_box() override;
void close_box() override;
void enter_box() override;
void draw_score_history() override;
```

`update()` returns early for boxes that are closed and silent. For an open box it:

1. probes `parser.metadata.wave` once (`MISSING`, `BANK` for `.nus3bank`/`.nub`, otherwise `STREAM`),
2. decodes banks (and streams on platforms where `platform_preload_song_previews()` is true) on a `LatestWorker`, 250 ms after opening,
3. starts the stream directly after ~350 ms for non-preloaded streams, seeking to `metadata.demostart`,
4. creates the `ScoreHistory` once all chart hashes exist, then updates it.

`expand_box()` records `box_opened_at` and claims the shared preview slot when the song has an audio file. `close_box()` cancels a pending decode, releases the slot and, if a preview was playing, stops it and schedules the BGM to resume 330 ms later. `SongBox::service_bgm_resume()` (called by the navigator every frame) does the resume once no box holds the slot; `reset_bgm_slot()` clears that state when a screen starts.

`draw_score_history()` only draws after the box has been open for 3 s and the yellow box is fully open — the panel is painted by the skin's `ScoreHistory` module.

## Scores and difficulties

```cpp
void refresh_scores();
std::string hash_for(int difficulty);
std::vector<Difficulty> get_diffs();
```

`refresh_scores()` prefers hashes cached by the scores manager, loads `scores[diff]` for the current access code and `scores_p2[diff]` when `navigator.is_2p`, then drops the history panel. `hash_for()` lazily computes a missing chart hash through the parser and records the path→hashes binding.

`get_diffs()` returns the difficulties that exist in `parser.metadata.course_data`; the [[objects-song-select-player|player]] uses it for `curr_diffs`.

```cpp
struct CourseInfo {
    bool has_course; int level; bool is_branching; int crown; int rank; bool is_papamama;
};
CourseInfo course_info(int diff) const;
```

`course_info()` merges the parsed level/branching/papamama flags with the saved crown and rank.

## Metadata helpers

| Helper | Use |
|---|---|
| `has_ura()` | The parser has a Ura chart |
| `ex_data_flag()` | 1 new audio, 2 old audio, 3 limited time, 4 new song, 0 none |
| `horizontal_subtitle()` / `horizontal_subtitle_large()` | Lazily built subtitle text |
| `preregister_text()` | Registers name, subtitle and BPM glyphs |

## Lua surface

`SongBox` is bound as a `BaseBox` subclass with `text_subtitle`, `subtitle`, `subtitle_large`, `bpm_text`, `is_ura`, `oni_locked`, `popular_rank`, `is_favorite`, `diff_fade_in`, `has_ura`, `ex_data_flag`, `course_info(diff)` (plus `has_score`), `course_info_p2(diff)`, `has_preimage()` and `draw_preimage(x, y, w, h, fade)`. The skin draws the whole box, including the difficulty strip, from these fields.
