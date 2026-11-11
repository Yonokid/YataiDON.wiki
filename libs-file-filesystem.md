`src/libs/file/filesystem.{h,cpp}` holds path setup, archive extraction, chart scanning, cached JSON, the asynchronous `song_list.txt` writer, and the skin parent chain.

## Process setup and archives

```cpp
void set_working_directory_to_executable();
void extract_osz(const fs::path& osz_path);
void ensure_skin_extracted(const std::string& skin_name);
std::vector<std::string> list_available_skins();
```

`set_working_directory_to_executable()` asks the platform for the executable's directory and makes it the working directory, so relative `Skins/`, `Songs/` and `config.toml` paths resolve the same from any launch directory.

`extract_osz()` unpacks an `.osz` next to itself into a folder named after the archive. Entries that would escape the destination are skipped, and the `.osz` is deleted only when every entry extracted successfully.

`ensure_skin_extracted()` unpacks `Skins/<name>.zip` into `Skins/<name>/` once, writing a `.extracted` marker; after that the archive is not opened again. A single common top-level folder in the archive is stripped.

`list_available_skins()` returns sorted skin names: directories under `Skins/` that contain `Graphics/`, plus every `Skins/*.zip` stem. It does not extract.

## Chart scanning

```cpp
std::vector<fs::path> get_song_files(const std::vector<fs::path>& root_path);
std::optional<std::vector<fs::path>> get_scanned_song_entries(const fs::path& directory);
std::optional<ScannedFolderState> get_scanned_folder_state(const fs::path& directory);
```

`get_song_files()` walks every root and collects `.tja` and `.osu` files, `.bin` files under a `fumen` folder, and `.osz` archives (extracted, then rescanned). Results are de-duplicated by path. With Fumen support compiled in, a root that is a gen 3 or gen 4 data folder is skipped here and scanned by its own library instead.

The same walk records `song_list.txt` and `box.def` navigation files. The completed snapshot backs `get_scanned_song_entries()` and `get_scanned_folder_state()`: the scanned files under a folder (charts and navigation files), and whether that folder has its own `box.def` or has descendant folders (a descendant `box.def`, or an osu chart's parent folder), without walking the disk again. Both return `nullopt` for a path outside the last scan.

## JSON

```cpp
rapidjson::Document read_json_file(const fs::path& file_path);
bool write_json_file(const fs::path& file_path, const rapidjson::Document& doc);
```

`read_json_file()` rejects non-`.json` paths and throws on missing files or parse errors. Files under `Skins/` are cached by normalised path (16 MiB budget); each call returns a deep copy, so callers may mutate the result. `write_json_file()` pretty-prints with four spaces and single-line arrays, then invalidates the cache entry. It returns `false` on a write failure.

## `song_list.txt`

`SongListEntry` is `{hash, title, subtitle}`; one line is `hash|title|subtitle`. A UTF-8 BOM on the first field and CRLF endings are handled.

```cpp
struct SongListSnapshot {
    std::vector<SongListEntry> entries;
    uint64_t revision;
};

SongListSnapshot read_song_list_snapshot(const fs::path& path);
std::vector<SongListEntry> read_song_list(const fs::path& path);
void queue_song_list_write(const fs::path& path, const std::vector<SongListEntry>& entries);
void normalize_song_list(const fs::path& path, SongListSnapshot expected,
                         std::vector<SongListEntry> entries, std::stop_token cancellation);
void init_song_list_writer();
uint64_t song_list_write_revision();

// Favorites and Recently Played: the cabinet's list, or an account's own on a guest_mode cabinet
void set_song_list_account(const std::string& access_code);
std::string song_list_account();
void set_song_list_folders(const fs::path& favorites, const fs::path& recent);
fs::path song_list_file(const fs::path& folder);
bool is_song_list_file(const fs::path& file);
void write_account_song_lists(const std::string& access_code, const std::vector<std::string>& favorites,
                              const std::vector<std::string>& recent);
```

Writes go through a single background writer. `queue_song_list_write()` bumps the path's revision and returns immediately; `read_song_list_snapshot()` returns the pending or in-flight entries before touching the disk, so readers never see a half-written list. `normalize_song_list()` writes only if the revision still matches the snapshot the caller read, and is cancelled by its stop token — this is how a slow chart scan avoids overwriting a newer list. `song_list_write_revision()` is the last revision actually flushed. `init_song_list_writer()` starts the worker at boot.

`Navigator::preload()` registers the `#COLLECTION:FAVORITE` and `RECENT` folders with `set_song_list_folders()`. From then on `song_list_file()` returns `song_list_<access_code>.txt` instead of `song_list.txt` in those two folders while `set_song_list_account()` has an account, and `is_song_list_file()` ignores the other one, so a guest and a card holder never share a list. `write_account_song_lists()` switches to an account and replaces both files with the hashes the server sent. The title screen calls `set_song_list_account("")` with `clear_guests()`, which brings the cabinet's own lists back.

## Skin chain

```cpp
fs::path resolve_parent_graphics_path(const fs::path& graphics_path);
std::vector<fs::path> resolve_skin_chain(const fs::path& graphics_path);
void set_skin_graphics_path(const fs::path& graphics_path);
std::vector<fs::path> skin_ancestor_roots();
bool skin_has_parent();
fs::path parent_skin_root();
fs::path resolve_skin_path(const fs::path& relative_path);
```

A skin names its parent in `skin_config.json` as `screen.parent`. `resolve_skin_chain()` follows that up to eight levels, rejecting unsafe names outside `Skins/` and stopping on a cycle. `set_skin_graphics_path()` stores the resolved chain for the active skin; `skin_ancestor_roots()` returns the ancestors' skin roots nearest first.

`resolve_skin_path()` looks a relative path up in the active skin first and then in each ancestor, returning the first that exists (or the child's path if none does). This is the fallback used for fonts and other files, mirroring how textures and scripts inherit.

Song folder scanning also collects `box.def` files; see [[Box-Def-Format|box.def format]].
