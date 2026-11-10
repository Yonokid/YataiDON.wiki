`BackBox` is the [[objects-song-select-box-base|BaseBox]] that walks up one directory. It is the first item of every directory listing (except a song root, which has nothing above it) and is repeated every ten songs inside an expanded inline folder.

## Construction

```cpp
BackBox(const fs::path& path, const BoxDef& box_def);
```

Sets `text_name = "BACK_BOX"` and otherwise behaves exactly like a base box. The skin decides what a back box looks like — usually a small arrow board drawn from the `BACK_BOX` label rather than the item name.

`make_back_box()` in `navigator.cpp` builds the `BoxDef`:

| Field | Value |
|---|---|
| `back_color`, `fore_color` | `BackBox::COLOR` — `Color(170, 115, 35)` |
| `texture_index` | `TextureIndex::NONE` (the recoloured folder board) |
| `genre_index` | The genre of the folder being left, or `GenreIndex::NAMCO` |

Passing the folder's genre is what keeps the repeated inline back boxes the same colour as the folder they belong to.

## Placement

- `Navigator::setup_back_box(path, has_children)` pushes one at the front of a new directory listing, unless `path` is a song root or the configured `start_path`.
- For an inline load the loader inserts a back box every ten songs, all carrying `inline_back_def`.
- The gen3 root under `USRDIR/data` has its back box re-pointed three levels up in `request_directory()`, so leaving an arcade data root returns to the folder the user actually picked.

`lua_kind()` returns `"back"`, which is how a skin distinguishes the arrow from a folder. No other behaviour is overridden: it has no scores, no preview and no children.
