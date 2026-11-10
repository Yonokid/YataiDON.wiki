`src/libs/parsers/song_parser.{h,cpp}` is the front end that picks a chart parser and exposes one API for all formats. Scenes and the scores manager use `SongParser` instead of naming a format.

```cpp
class SongParser {
public:
    TJAMetadata metadata;
    TJAEXData ex_data;
    fs::path file_path;
    int start_delay = 0;
    PlayerNum player_num = PlayerNum::ALL;

    SongParser() = default;
    SongParser(const fs::path& path, int start_delay = 0, PlayerNum player_num = PlayerNum::ALL);
    void get_metadata() {}
    std::string get_difficulty_name();
    std::tuple<NoteList, std::deque<NoteList>, std::deque<NoteList>, std::deque<NoteList>> notes_to_position(int diff);
    std::string get_song_hash();
    std::string get_diff_hash(int difficulty);
};
```

The implementation is a `std::variant<TJAParser, OsuParser>` — plus `FumenParser` when `SUPPORT_FUMEN` is compiled in. The constructor chooses by path:

| Path | Parser |
| --- | --- |
| `.tja` | `TJAParser` |
| `.osu` | `OsuParser` |
| directory, or `.bin`, with Fumen support | `FumenParser` (gen 4 song folder, or a raw chart file) |
| anything else | `TJAParser`, with a warning |

Without Fumen support, a directory or `.bin` is treated as a TJA path and will fail to parse. `SUPPORT_FUMEN` requires `DATATABLE_SEED` and `FUMEN_SEED` at configure time; see [[libs-optional-fumen|Fumen]].

After construction, `metadata`, `ex_data` and `file_path` are copied out of the chosen parser. `get_metadata()` is a no-op kept for source compatibility — metadata is ready as soon as the object exists.

`notes_to_position(diff)` returns the playable `NoteList` followed by three branch deques in Normal, Expert, Master order. Only TJA produces branches; the other parsers return empty deques.

`get_difficulty_name()` is the parser's course name (`easy` … `dan` from `TJAParser::DIFFS` for TJA, the `Version` field for osu, the mapped difficulty for Fumen). `get_song_hash()` is the chart-set hash (for TJA every course; for osu and Fumen the single chart, using the oni course for Fumen). `get_diff_hash(difficulty)` hashes one course and returns `""` when that course has no notes. All three parsers use MD5 over the parsed notes, so the hashes are stable for the same chart but are not a hash of the file's bytes.

`start_delay` is added to every note time, which is how practice mode and dan charts shift a chart later. `player_num` selects the 1P/2P chart in a TJA file that has separate sides.

For format details see [[libs-parsers-tja|TJA]], [[libs-parsers-osu|osu!]] and [[libs-optional-fumen|Fumen]].
