`src/libs/optional/gen3.{h,cpp}` reads a gen 3 song library (the PS3-era data layout). It supplies song metadata, chart paths and sound paths to [[libs-optional-fumen|FumenParser]] and to song-select navigation. It is built only with `SUPPORT_FUMEN`.

## Data layout

A gen 3 data root is a folder containing `fumen/` and a `config/` folder with `musicinfo.xml`. `find_data_root()` walks up from a chart path to the first folder matching that shape. The config folder is named for a version (`<game><version>100-<revision>` style); `load()` picks the highest version, then highest revision, then largest `musicinfo.xml`.

The game name is read from `PARAM.SFO` (`TITLE`) two levels above the data root, falling back to the folder name.

## Library

```cpp
struct SongEntry {
    std::string id;
    int unique_id = 0;
    std::string title;
    std::string genre;
    bool secret = false;
    int stars[5] = {};
    bool has_chart[5] = {};
    bool charts_known = false;
};

class Library {
public:
    bool load(const fs::path& data_root);
    bool loaded() const;
    const fs::path& root() const;
    const std::string& game_name() const;
    const SongEntry* find(const std::string& id) const;
    const std::vector<SongEntry>& songs() const;
    fs::path chart_path(const std::string& id, int difficulty) const;
    bool has_difficulty(const std::string& id, int difficulty) const;
    fs::path sound_path(const std::string& id) const;
};
```

`load()` parses `musicinfo.xml` (`musicid`, `musicname`, `genrename`, `secret`, `uniqueid`), then `fumen/tuning.bin` for star ratings and chart presence. If `tuning.bin` is missing, songs load but every star rating stays `0` and `charts_known` stays `false`; `has_difficulty()` then falls back to checking the chart file on disk. A failed `load()` may leave partial state, so check `loaded()` first.

`difficulty` is a 0-based index: 0 easy, 1 normal, 2 hard, 3 oni, 4 ura. Chart files live under `fumen/<id>/solo/`:

| Difficulty | File |
| --- | --- |
| 0–3 | `<id>_e.bin`, `_n`, `_h`, `_m` |
| 4 | `<id>_x.bin`, or `fumen/ex_<id>/solo/ex_<id>_m.bin` |

`sound_path()` returns `sound/bgm/nub/SONG_<ID>.nub`; that container is decoded by [[libs-optional-nub|gen3::decode_nub]].

## Genres

```cpp
std::vector<std::string> genres_present(const Library& library);
int genre_index_for(const std::string& genre);
fs::path genre_path(const fs::path& data_root, const std::string& genre);
std::string genre_of_path(const fs::path& path);
```

Genres are the fixed Japanese names (`J-POP`, `アニメ`, `ボーカロイド`, `童謡`, `バラエティ`, `クラシック`, `ゲームミュージック`, `ナムコオリジナル`; `メドレー` shares the variety index). `genre_index_for()` maps a name to its display index and falls back to the default genre index for unknown names. Song-select represents a genre as a folder named `@genre@<name>`: `genre_path()` builds that name and `genre_of_path()` parses it back.

## Caching

```cpp
const Library* library_for(const fs::path& path);
fs::path find_data_root(const fs::path& path);
```

`library_for()` resolves the root and returns a pointer into a process-lifetime cache keyed by root. A root is loaded once and never mutated afterwards, so the pointer stays valid for the rest of the run; a failed load is not cached, so a later call can retry. A missing library returns `nullptr`.

`is_root_dir()` caches its per-folder answer, which keeps repeated navigation scans from re-checking `config/` for every folder.
