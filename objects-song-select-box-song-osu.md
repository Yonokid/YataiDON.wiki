`SongBoxOsu` is the [[objects-song-select-box-song|SongBox]] variant for osu! beatmaps. It exists only to change how the box names itself: an `.osu` file has no localised title/subtitle pair like a TJA chart, so the name comes from the beatmap's difficulty name.

## Construction

```cpp
SongBoxOsu(const fs::path& path, const BoxDef& box_def, SongParser parser,
           std::array<std::string, 5> prepared_hashes);
```

Forwards everything to `SongBox`, then:

- sets `text_name = parser.get_difficulty_name()` — the metadata has already been parsed by the base constructor, so it reads the member instead of keeping a second parser copy;
- forces `is_favorite = false` (osu folders are not part of the favourites list);
- rebinds `diff_fade_in` to animation 12 and throws `std::runtime_error("SongBoxOsu: animation 12 is not a FadeAnimation")` when the skin does not define it, matching the check the song-select screen does for its own animations.

Everything else — scores, hashes, preview audio, difficulty list, `lua_kind() == "song"` — is inherited unchanged, so the skin treats it exactly like a TJA song box.

## Where it is created

`navigator.cpp` has a small `make_song_box()` factory that picks the class from the extension:

```cpp
if (path.extension() == ".osu") {
    return std::make_unique<SongBoxOsu>(path, box_def, std::move(parser), std::move(hashes));
}
```

The loader decides *which* folders are osu folders: `navigation_scan::is_osu_song_folder()` (any `.osu` file directly inside) marks the folder box `is_osu_folder = true`, which makes [[objects-song-select-box-folder|FolderBox]] use the folder's own image as its cover, and the folder's charts are then prepared as ordinary song entries with `.osu` paths.

See [[libs-parsers-osu]] for the parser itself.
