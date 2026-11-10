`src/libs/parsers/tja.{h,cpp}` parses the TJA format, following [IID's TJA.md](https://github.com/IepIweidieng/TJAPlayer3/blob/gh-pages/tja.md) plus the TJAPlayer3-Extended commands. It is reached through [[libs-parsers-song-parser|SongParser]] and can also be used directly.

`tja.h`, `tja.cpp` and the judge/encoding files are copied unmodified into `hiroba/tja_lib` by its `build.sh`, so the backend computes the same chart hashes and judges replay input logs with the same code. Keep the client copy and that copy in sync; do not describe or treat it as a separate vendored parser.

## Data model

`Note` is anything visible or hittable: don/kat, big notes, drumrolls, balloons, kusudamas, and barlines. It is sortable by `hit_ms` and hashable.

| Field | Meaning |
| --- | --- |
| `type` | `NoteType`: `BARLINE`, `DON`, `KAT`, `DON_L`, `KAT_L`, `ROLL_HEAD`, `ROLL_HEAD_L`, `BALLOON_HEAD`, `TAIL`, `KUSUDAMA` |
| `hit_ms` | Judgement time, computed at parse time |
| `load_ms`, `unload_ms` | When the note appears/disappears; filled at runtime |
| `bpm`, `scroll_x`, `scroll_y` | Scroll state at the note |
| `sudden_appear_ms`, `sudden_moving_ms` | `#SUDDEN` windows |
| `bar_start`, `index`, `moji`, `is_branch_start`, `partner` | Bar/branch and phoneticisation flags |
| `color`, `roll_intensity`, `count`, `popped` | Drumroll and balloon data |

`TimelineObject` is not hittable but readable over `[start_time, end_time]`: BPM, gogo time, branch parameters, section resets, judge position, scroll deltas, lyrics and camera events.

`NoteList` holds `notes`, `timeline`, a `ScrollType` (`NMSCROLL`, `BMSCROLL`, `HBSCROLL`) and a `TempoMap`. `TempoMap` converts chart milliseconds to beats for beat-scroll charts, including a `lead_bpm` before the first tempo point and the `ms_within(lo, hi)` range used when a negative BPM runs the beat count backwards.

`CourseData` holds one course's `level` (star rating), `balloon` counts, branch-specific `branch_balloon`, `scoreinit`, `scorediff`, `is_branching` and `papamama`. `SCOREINIT` / `SCOREDIFF` are only used by gen 3 scoring.

`TJAMetadata` holds `title` and `subtitle` maps keyed by language (`title["ja"]`, `title["en"]`, …), `audio_tagged_title`, `genre`, `wave`, `demostart`, `offset`, `bpm`, `bgmovie`, `movieoffset`, `preimage`, `scene_preset`, and `course_data` keyed by difficulty.

`TJAEXData` carries what the format itself cannot express: `new_audio`, `old_audio` (derived from `-New Audio-` / `-旧曲-` in the title) and `limited_time` (`限定`).

## TJAParser

```cpp
class TJAParser {
public:
    static const std::map<int, std::string> DIFFS; // 0 easy, 1 normal, 2 hard, 3 oni, 4 edit, 5 tower, 6 dan
    TJAParser() = default;
    TJAParser(std::filesystem::path path, int start_delay = 0, int player_num = 0);

    std::filesystem::path file_path;
    TJAMetadata metadata;
    TJAEXData ex_data;
    bool scroll_disabled = false;
    static inline double jpos_field_width;

    void get_metadata();
    std::string get_difficulty_name();
    std::tuple<NoteList, std::deque<NoteList>, std::deque<NoteList>, std::deque<NoteList>> notes_to_position(int diff);
    std::string get_song_hash();
    std::string get_diff_hash(int difficulty);
};
```

`player_num` is `0` for a shared chart, `1` for `#START P1` / `#END P1`, `2` for the P2 side. `start_delay` shifts every note later. `jpos_field_width` is set by the game screen before parsing so `#JPOSSCROLL` distances given as a fraction of the field width can be resolved.

`notes_to_position(diff)` returns the playable list followed by the Normal, Expert and Master branch deques. `get_song_hash()` hashes every course; `get_diff_hash()` hashes one and returns `""` if it has no notes. Both MD5 the same per-note fields (`bpm`, `hit_ms`, `scroll_x`, `scroll_y`, `type`).

## Commands

Base handlers: `#BPMCHANGE`, `#MEASURE`, `#SCROLL`, `#GOGOSTART`, `#GOGOEND`, `#DELAY`, `#BARLINEOFF`, `#BARLINEON`, `#BRANCHSTART`, `#BRANCHEND`, `#N`, `#E`, `#M`, `#SECTION`, `#NMSCROLL`, `#BMSCROLL`, `#HBSCROLL`, `#SUDDEN`, `#JPOSSCROLL`, `#LYRIC`.

Extended handlers: `#HOFFSET`, `#VOFFSET`, `#ZOOM`, `#ROTATION`, `#HSCALE`, `#VSCALE` (with `*_START` / `*_END` eased forms), `#CAMRESET`, `#BORDERCOLOR`, `#ENABLEDORON`, `#DISABLEDORON`.

`#SCROLL` accepts polar (`speed, rotation-lower, rotation-upper`) and complex-number forms. `#MEASURE` accepts a fraction; a degenerate measure is ignored, except that beat-scroll charts may use a negative or zero-length measure.

## Free functions

```cpp
double get_ms_per_measure(double bpm_val, double time_sig);
int calculate_base_score(const NoteList& notes);
std::string_view test_encodings(const std::filesystem::path& file_path);
std::string strip_comments(const std::string& code);
Interval get_note_interval_type(double interval_ms, double bpm, double time_sig = 4.0);
std::vector<std::pair<int, int>> find_streams(const std::deque<Note>& modded_notes, Interval interval_type);
```

`calculate_base_score()` derives the `SCOREINIT` equivalent used by shinuchi scoring from the note list; it was checked against every official chart.

`test_encodings()` returns the file's encoding: UTF-8 with BOM, UTF-16 LE, UTF-16 BE, or Shift-JIS. `read_file_lines()` uses it to decode the chart.

`get_note_interval_type()` classifies a gap as `QUARTER`, `EIGHTH`, `TWELFTH`, `SIXTEENTH`, `TWENTYFOURTH` or `THIRTYSECOND`; `find_streams()` returns runs of that interval.

## Modifiers

```cpp
void modifier_moji(NoteList& notes);
void modifier_speed(NoteList& notes, float value);
void modifier_display(NoteList& notes);
void modifier_inverse(NoteList& notes);
void modifier_random(NoteList& notes, int value, uint32_t seed);
void modifier_difficulty(NoteList& notes, int level);
void apply_modifiers(NoteList& notes, const Modifiers& modifiers);
```

| Modifier | Effect |
| --- | --- |
| `moji` | Generates 口唱歌 phoneticisation |
| `speed` | Rescales scroll speed (10 = 1.0×) |
| `display` | Hides notes (Doron) |
| `inverse` | Swaps don/kat (Abekobe) |
| `random` | Randomises colours: `1` ≈ 20 % (Kimagure), `2` ≈ 50 % (Detarame) |
| `difficulty` | Sets the level used by gen 3 scoring |
| `apply_modifiers` | Applies the `Modifiers` struct in one pass |

`Modifiers` also carries `auto_play`, `subdiff`, `skip`, `no_kusudama`, the random `seed`, and `shared_kusudamas` — the 2P set of kusudama times that both charts share, so 2P turns the rest into balloons.
