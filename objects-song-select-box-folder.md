`FolderBox` is the [[objects-song-select-box-base|BaseBox]] for a song directory. It shows the folder's name, song count and best crown, plays the genre voice when it opens, and is the box the navigator replaces while an inline song list is expanded.

## Construction

```cpp
FolderBox(const fs::path& path, const BoxDef& box_def);
```

Takes its name from `box_def.name` and creates the 166 ms `enter_fade`. The song count and crowns are not scanned here — the navigator's `scan_folder()` fills them in asynchronously and `apply_entry()` writes the `FolderSummary` into the box (`tja_count`, `crown`, `crown_p2`). The destructor unloads the optional `box.png` / `box_icon.png` textures.

## Members

| Member | Type | Description |
|---|---|---|
| `tja_count` | `int` | Songs in the folder (`song_list.txt` entries or `.tja`/`.osu` files, recursive) |
| `is_osu_folder` | `bool` | The folder holds osu! beatmaps |
| `crown` / `crown_p2` | `std::map<int, Crown>` | Best crown per difficulty for P1 / P2 |
| `entered` | `bool` | The folder has been entered |
| `genre_voice_started` | `bool` | The hover voice is playing |
| `custom_voice` | `std::string` | Sound name of `box.ogg`, loaded in `load_text()`; empty when absent |
| `enter_fade` | `unique_ptr<FadeAnimation>` | Entry fade |
| `box_texture` / `box_icon` | `std::optional<Texture>` | Folder art from disk |

## Lifecycle

```cpp
void load_text() override;
void update(double current_time) override;
void enter_box() override;
void exit_box() override;
```

`load_text()` calls the base name builder, then loads `box.png` (or, for an osu folder, the first `.jpg`/`.png` in the directory) as the cover and `box_icon.png` as the icon. Both are optional.

`update()` watches the yellow-box state: on the frame the box becomes fully open it plays `hover_voice()` unless the enter voice is already playing, and it stops that voice when the box closes.

```cpp
std::string hover_voice() const;
```

Returns `voice_waiwai_open` / `voice_waiwai_exit` for the waiwai collection folders, then `custom_voice` when the folder has a `box.ogg`, otherwise `genre_voice_<genre index>`.

`enter_box()` sets `entered`, starts `enter_fade` and stops the hover voice; `exit_box()` clears `entered` and resets the fade.

## Folder summaries

`scan_folder(path, player_1, player_2, stop)` in `folder_scan.cpp` produces the `FolderSummary`:

- `.tja` / `.osu` files count one each; a `song_list.txt` counts its entries and resolves their hashes to paths;
- crowns are the minimum crown per difficulty across the folder, and a difficulty with any song lacking a crown is disqualified;
- a Ura crown is only kept when every Oni chart in the folder is also crowned;
- gen3/gen4 (Fumen) folders take their count from the library listing instead of a disk walk.

The scan runs on the navigator's loader thread and is re-requested whenever the score revision or the access codes change.

## Lua surface

Bound as a `BaseBox` subclass with `tja_count`, `entered`, `enter_fade`, `highest_crown` (`{crown, frame}` or `nil`), `highest_crown_p2`, `explanation` (three strings), `kind` (`"dan"`, `"sort"` for any collection folder, else `"genre"`), `has_box_texture()` / `draw_box_texture(params)`, and `has_box_icon()` / `draw_box_icon(params)`. `draw_folder_image()` in `box_lua_bindings.cpp` handles the `x`/`y`/`cx`/`cy`/`scale`/`max_w`/`max_h`/`fade` parameters for both images.

The folder's title, genre, colours and explanation come from its `box.def`; see [[Box-Def-Format|box.def format]].
