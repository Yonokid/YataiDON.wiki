`src/libs/parsers/osu.{h,cpp}` parses osu!standard beatmaps. It is selected by [[libs-parsers-song-parser|SongParser]] for `.osu` files; `.osz` archives are unpacked first by `extract_osz()` (see [[libs-file-filesystem|Filesystem]]).

```cpp
class OsuParser {
public:
    fs::path file_path;
    TJAMetadata metadata;
    TJAEXData ex_data;
    std::string difficulty_name;

    OsuParser() = default;
    explicit OsuParser(const fs::path& path);
    void get_metadata() {}
    std::string get_difficulty_name();
    std::tuple<NoteList, std::deque<NoteList>, std::deque<NoteList>, std::deque<NoteList>> notes_to_position(int diff);
    std::string get_song_hash();
    std::string get_diff_hash(int difficulty);
};
```

## What is read

| Section | Used for |
| --- | --- |
| `[General]` | `AudioFilename` (resolved next to the `.osu`), `PreviewTime` |
| `[Metadata]` | `Title`/`TitleUnicode` → `title["en"]`/`title["ja"]`, `Artist`/`ArtistUnicode` → `subtitle`, `Version` → `difficulty_name` |
| `[Difficulty]` | `SliderMultiplier` (default 1.4) |
| `[TimingPoints]` | `{time, beat_length, meter, effects}`, sorted by time with uninherited (positive beat length) points first at equal times |
| `[HitObjects]` | Kept as raw comma-separated fields and converted lazily |
| `[Events]` | First `Video` or background line sets `bgmovie` or `preimage` |

`metadata.offset` is fixed at `-30 ms`, `metadata.bpm` comes from the first uninherited timing point, and `metadata.demostart` is `PreviewTime / 1000`. Only `course_data[0]` is filled: an osu file is treated as one chart, and every difficulty query resolves to that same chart.

A beatmap with no `AudioFilename` has an empty `wave`, so it plays silently unless the caller supplies audio.

## Notes and sliders

`notes_to_position(diff)` ignores `diff` and returns the cached `NoteList` plus three empty branch deques. `get_notes()` builds it once from the hit objects:

- Circles become notes: whistle/clap hit sounds map to kat, the finish bit makes them big (`DON_L` / `KAT_L`).
- Sliders become rolls (`ROLL_HEAD` / `ROLL_HEAD_L`); slider duration is derived from pixel length, `SliderMultiplier`, the current slider-velocity multiplier from the timing points, the beat length at that time, and the repeat count.
- Spinners become a balloon head with `count = 20` and a tail at the spinner's end time.
- `get_scroll_multiplier()` treats a `SliderMultiplier` in the usual 1.37–1.47 range as 1.0×, otherwise scales relative to 1.40.
- `get_bpm_at()` walks the timing points for the beat length in effect at a timestamp.

Unknown or malformed hit-object lines are skipped rather than failing the whole file.

## Hashes

```cpp
std::string get_diff_hash(int difficulty); // "" when the chart has no notes
std::string get_song_hash();               // same as get_diff_hash(0)
```

Both MD5 the `Note::hash()` of every note, so they depend on parsed timing and scroll, not on the `.osu` file bytes. Changing slider conversion changes every osu hash.
