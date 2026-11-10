`src/libs/optional/fumen.{h,cpp}` parses the binary Fumen chart format used by gen 3 and gen 4 song data. It is selected by [[libs-parsers-song-parser|SongParser]] for a song folder, or a `.bin` path, when Fumen support is compiled in.

## Compile gate

The whole `src/libs/optional/` folder is excluded from the build unless `SUPPORT_FUMEN` is on. CMake enables it only when both `DATATABLE_SEED` and `FUMEN_SEED` are set (from `.env` or CMake) and the target is not Emscripten. Without them, `.bin` and song folders are not recognised as charts, and the gen 3 / gen 4 libraries are not built.

`DATATABLE_SEED` decrypts gen 4 `datatable/*.bin`; `FUMEN_SEED` decrypts gen 4 chart files. Gen 3 charts are read as plain big- or little-endian binary.

## FumenParser

```cpp
class FumenParser {
public:
    fs::path file_path;
    TJAMetadata metadata;
    TJAEXData ex_data;

    FumenParser() = default;
    explicit FumenParser(const fs::path& path, int start_delay = 0);
    void get_metadata() {}
    std::string get_difficulty_name();
    std::tuple<NoteList, std::deque<NoteList>, std::deque<NoteList>, std::deque<NoteList>> notes_to_position(int diff);
    std::string get_song_hash();
    std::string get_diff_hash(int difficulty);
    bool is_library_song() const;
};
```

A folder path uses its folder name as the song id and looks the id up in a gen 4 library first, then gen 3. A file path is read directly as a chart. For a library song, metadata comes from the library:

- gen 4: localised `title`/`subtitle` from `wordlist.bin`, star ratings and branch flags from `musicinfo.bin`, `wave` as `<root>/<songFileName>.nus3bank`.
- gen 3: the Japanese `musicname` as both `ja` and `en`, star ratings from `tuning.bin`, `wave` as `<root>/sound/bgm/nub/SONG_<ID>.nub`.

A path that is neither a known library song nor a readable chart falls back to a single course named after the file. `is_library_song()` reports whether a gen 3 or gen 4 library recognised the folder.

## Chart decoding

`read_chart(diff)` returns the raw bytes:

- gen 4: `Library::load_chart()` decrypts (AES-256-CBC, IV in the first block) and gunzips the file, falling back to the raw file if it is not encrypted.
- gen 3: reads `fumen/<id>/solo/<id>_<suffix>.bin` (with the `ex_` ura variant).
- otherwise: decrypts with `FUMEN_SEED`, or reads the file as-is.

`build_notes(diff)` parses the fixed-size `FumenHeader`, then per measure `FumenMeasureData` and its note blocks. It detects big-endian data and swaps fields accordingly. Note types map to `NoteType`:

| Fumen type | Note |
| --- | --- |
| 1, 2 | `DON` |
| 3, 4, 5 | `KAT` |
| 6 | `ROLL_HEAD` |
| 7 | `DON_L` |
| 8 | `KAT_L` |
| 9 | `ROLL_HEAD_L` |
| 10 | `BALLOON_HEAD` |
| 12 | `KUSUDAMA` |

Only the normal branch is emitted; branch blocks are skipped. Rolls and balloons get a `TAIL` at `hit_ms + length`. Measures contribute BPM and gogo `TimelineObject`s and one barline. Notes are sorted by `hit_ms`, reindexed, and given 口唱歌 via `modifier_moji()`.

A truncated or corrupt chart logs a warning and keeps the notes parsed so far.

## Hashes and difficulty

`notes_to_position(diff)` ignores branches and returns the cached `NoteList` plus three empty deques. `get_diff_hash()` MD5s each note's `Note::hash()`, like the other parsers. `get_song_hash()` uses the oni chart (difficulty 3), on the assumption that every song has one.

`get_difficulty_name()` maps the cached difficulty through `TJAParser::DIFFS` (`easy`, `normal`, `hard`, `oni`, `edit`, …).

## Audio

`metadata.wave` points at a `.nus3bank` (gen 4) or `.nub` (gen 3) file. Those are decoded by [[libs-optional-gen4|gen4::decode_nus3bank]] and [[libs-optional-nub|gen3::decode_nub]]; the audio layer uses them when Fumen support is on. Without it, charts still parse but these containers are not played.

A fumen chart can also be opened directly from the command line by passing its song folder (inside a gen 3 or gen 4 data root) or a `.bin` chart file as `<song_path>`; see [[Source-Entry-Point|Source Entry Point]] for the argument handling.
