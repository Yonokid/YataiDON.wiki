`src/libs/optional/gen4.{h,cpp}` reads a gen 4 (Nijiiro-era) song library: encrypted datatables, encrypted Fumen charts and `NUS3BANK` audio. It is built only with `SUPPORT_FUMEN`, and its datatables need `DATATABLE_SEED` while charts need `FUMEN_SEED`.

## Decryption

```cpp
std::vector<uint8_t> derive_key(const std::string& seed);
std::vector<uint8_t> load_encrypted(const fs::path& path, const std::vector<uint8_t>& key);
bool looks_encrypted(const std::vector<uint8_t>& raw);
std::vector<uint8_t> sha256(const uint8_t* data, size_t len);
std::vector<uint8_t> aes256_cbc_decrypt(const std::vector<uint8_t>& key, const uint8_t* iv, const uint8_t* data,
                                        size_t len);
std::vector<uint8_t> gzip_inflate(const uint8_t* data, size_t len);
```

`derive_key()` expands a seed string into the 32-byte AES-256 key. `load_encrypted()` requires a whole number of 16-byte blocks, treats the first block as the IV, decrypts the rest with AES-256-CBC, and gunzips the plaintext. It returns an empty vector on any failure. Both the seed and the crypto are local implementations, not OpenSSL.

## Data layout

A gen 4 data root contains `datatable/musicinfo.bin` and a `fumen/` folder. `find_data_root()` walks up from a path to the first folder matching that shape. Charts live at `fumen/<id>/<id><suffix>.bin`:

| Difficulty | Suffix |
| --- | --- |
| 0 easy | `_e` |
| 1 normal | `_n` |
| 2 hard | `_h` |
| 3 oni | `_m` |
| 4 ura | `_x` |

## Library

```cpp
struct SongEntry {
    std::string id;
    int unique_id = 0;
    int genre_no = 0;
    std::string sound_file;
    int stars[5] = {};
    bool branch[5] = {};
    std::map<std::string, std::string> title;
    std::map<std::string, std::string> subtitle;
};

struct OrderEntry {
    int genre_no = 0;
    std::string id;
};

class Library {
public:
    bool load(const fs::path& data_root);
    bool loaded() const;
    const fs::path& root() const;
    const SongEntry* find(const std::string& id) const;
    const std::vector<SongEntry>& songs() const;
    const std::vector<OrderEntry>& order() const;
    std::vector<uint8_t> load_chart(const std::string& id, int difficulty) const;
    bool has_difficulty(const std::string& id, int difficulty) const;
};
```

`load()` reads three datatables with the `DATATABLE_SEED` key:

- `musicinfo.bin` — ids, `uniqueId`, `genreNo`, `songFileName`, `starEasy`…`starUra`, `branchEasy`…`branchUra`.
- `wordlist.bin` — localised titles and subtitles keyed `song_<id>` and `song_sub_<id>`; columns map to `ja`, `en`, `zh-tw`, `ko`, `zh-cn`.
- `music_order.bin` — the running order (`id`, `genreNo`) that decides what each genre contains. Without it, songs fall back to their own `genreNo` in table order.

A failed `load()` may leave partial state, so check `loaded()`. Song ids are validated before building paths; an id containing `/`, `\`, `.` or `..` is rejected.

`load_chart()` decrypts and gunzips a chart, falling back to the raw bytes if the file is not encrypted; `has_difficulty()` checks that the file exists.

## Genres

```cpp
int genre_index_for(int genre_no);
std::string genre_name(int genre_no, const std::string& language);
std::vector<int> genres_present(const Library& library);
fs::path genre_path(const fs::path& data_root, int genre_no);
int genre_of_path(const fs::path& path);
```

`genre_no` 0–7 correspond to pops, anime, kids, vocaloid, game, namco, variety and classic; `genre_index_for()` maps them into the game's display order (out-of-range maps to the end). `genre_name()` returns Japanese, English or Chinese according to the language prefix. `genre_path()` builds the navigation folder `@genre_<n>` and `genre_of_path()` parses it back. `genres_present()` lists the genre numbers used by the running order.

## Audio: `NUS3BANK`

`src/libs/optional/nus3bank.cpp` decodes the container:

```cpp
struct DecodedAudio {
    int channels = 0;
    int sample_rate = 0;
    int preview_ms = 0;
    std::vector<float> samples; // interleaved, -1..1
    int frame_count() const;
};

bool decode_nus3bank(const fs::path& path, DecodedAudio& out);
```

The reader checks the `NUS3` / `BANKTOC` header, reads the `TONE` chunk for the preview time, and locates the `PACK` payload. Two payload shapes are supported:

- `IDSP` — the Japanese builds' ADPCM; decoded locally.
- `BNSF` — the Chinese builds' G.719 stream, tagged `IS22`. Its `sfmt` fields give channels, sample rate, sample count, block size and block samples, and `sdat` holds the payload. Each channel is decoded separately with the bundled `g719` decoder.

`preview_ms` comes from the tone metadata when a plausible preview time is present. Output is interleaved float samples, which the audio layer converts to its own stream. A container that is not `NUS3`, has no `PACK`/`sfmt`, has an unsupported shape, or decodes to nothing logs a warning and returns `false`.

## Caching

`library_for(path)` returns a pointer into a process-lifetime cache keyed by the data root string. A loaded library is never mutated, so the pointer stays valid; a failed load returns `nullptr` and is not cached. Loading happens outside the cache lock so concurrent cache hits are not serialised behind file I/O.
