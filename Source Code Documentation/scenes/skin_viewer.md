The skin viewer is a developer tool for inspecting and editing the textures of the active skin. It is accessible from the [[settings]] screen and operates entirely with keyboard and taiko drum inputs.

## SvEntry

Represents a single texture entry parsed from a `texture.json` file.

| Field | Description |
|---|---|
| `name` | The key name from `texture.json` |
| `is_framed` | `true` if the entry is backed by a directory of numbered PNGs rather than a single file |
| `tex_path` | Path to the `.png` file, or to the directory of frames |
| `frame_order` | Optional logical-to-file-index mapping read from the `frame_order` JSON field |
| `crops` | Optional list of sub-regions read from the `crop` JSON field (for sprite sheets) |
| `current_frame` | The currently displayed logical frame index |

```cpp
int total_frames() const;
```
Returns the number of logical frames: the length of `frame_order` if set (for framed entries), otherwise the number of loaded frame textures; or the number of crop regions for single-PNG sprite sheets; or `1` for a plain texture.

```cpp
void load();
```
Loads GPU textures. For framed entries, scans the directory for `.png` files, sorts them numerically by filename stem, and loads each into `frame_textures` with trilinear filtering and mipmaps. For single-PNG entries, loads into `single_tex`. Does nothing if already loaded.

```cpp
void unload();
```
Unloads all GPU textures and clears the texture containers. `current_frame` is intentionally preserved so callers can restore it after a reload.

```cpp
std::pair<ray::Texture2D*, std::optional<ray::Rectangle>> frame_info();
```
Returns the texture pointer and optional crop rectangle for the current frame. For framed entries, respects `frame_order` if present to resolve the logical frame to a file index. Returns `{nullptr, nullopt}` if not loaded.

---

## SvFolder

Represents a graphics subfolder that contains a `texture.json` file.

| Field | Description |
|---|---|
| `display_name` | Path relative to `Graphics/`, shown in the folder list |
| `folder_path` | Absolute path to the directory |
| `entries` | Parsed `SvEntry` list, populated lazily by `parse()` |

```cpp
void parse();
```
Reads `texture.json` from `folder_path` and builds the `entries` list. For each key, checks whether a same-named subdirectory exists (framed) or a `.png` file exists (single). Reads `frame_order` and `crop` arrays if present. Skips entries where neither a directory nor a PNG can be found. Only runs once; subsequent calls are no-ops unless `parsed` is reset.

```cpp
void reload();
```
Clears `entries`, resets `parsed`, and calls `parse()` again.

---

## SkinViewerScreen

Inherits from `Screen`. Has three internal modes:

| Mode | Description |
|---|---|
| `FOLDERS` | Browsing the list of all folders that contain a `texture.json` |
| `TEXTURES` | Browsing the texture entries within the selected folder |
| `EDIT_FRAME_ORDER` | Building and saving a `frame_order` sequence for a framed entry |

### Lifecycle

```cpp
void on_screen_start() override;
```
Scans `Skins/<skin>/Graphics/` recursively for every `texture.json` file, creates an `SvFolder` for each, and sorts them alphabetically by display name. Resets all indices and starts in `FOLDERS` mode. No textures are loaded at this point.

```cpp
Screens on_screen_end(Screens next_screen) override;
```
Unloads the currently loaded entry, clears the folder list, and resets `screen_init`.

### Navigation and loading

Only one entry's GPU textures are held in memory at a time. `ensure_loaded` unloads the previous entry before loading the next. The `loaded_idx` field tracks which entry index is currently loaded within the active folder.

`navigate_textures(delta)` — moves `tex_idx` by `delta` (wrapping), unloads the old entry, loads the new one, and resets `current_frame` to 0. Adjusts `tex_scroll` to keep the selection visible.

`navigate_frames(delta)` — increments or decrements `current_frame` on the current entry, wrapping around `total_frames()`.

`reload_current_folder()` — unloads the current entry, calls `SvFolder::reload()`, attempts to restore the cursor to the same entry by name, clamps the frame position to the (possibly changed) frame count, and re-loads the entry.

`reload_all_folders()` — re-scans the Graphics directory from scratch, rebuilds the folder list, and attempts to restore `folder_idx` to the same folder by display name.

### Edit frame order mode

Only available for framed entries (`is_framed == true`). Entered with **F2** from `TEXTURES` mode.

`enter_edit_mode()` — copies the entry's existing `frame_order` into `edit_seq` as the starting point, resets the file cursor and status message.

`save_frame_order()` — reads the current `texture.json`, updates the `frame_order` array for the entry in-place using RapidJSON, writes it back with pretty-printing (2-space indent), and updates `e->frame_order` in memory. Shows "Saved!" in green for 2 seconds on success, or an error message in red on failure.

`leave_edit_mode()` — discards `edit_seq` and returns to `TEXTURES` mode without saving.

### Input

All inputs accept either taiko drum hits or keyboard equivalents:

**`FOLDERS` mode**

| Input | Action |
|---|---|
| Kat / ↑↓ | Navigate folder list |
| Don / Enter | Open selected folder |
| F1 | Rescan all folders |
| Escape | Exit to [[settings]] |

**`TEXTURES` mode**

| Input | Action |
|---|---|
| Kat / ↑↓ | Navigate texture list |
| Don / ←→ | Step through frames |
| F1 | Reload current folder from disk |
| F2 | Enter frame order edit mode (framed entries only) |
| Escape | Return to folder list |

**`EDIT_FRAME_ORDER` mode**

| Input | Action |
|---|---|
| Kat / ↑↓ | Select which file index to append |
| Right Don / → | Append selected file index to sequence |
| Left Don / ← | Remove last entry from sequence |
| Enter | Save sequence to `texture.json` |
| Escape | Cancel and return to texture view |

### Draw

`draw_folders()` — full-screen scrollable list of folder display names. Top bar shows the current position; bottom bar shows input hints.

`draw_textures()` — split layout: a 300px-wide scrollable texture name list on the left, and a scaled image preview on the right. The preview renders on a checkerboard background (to make transparency visible) and draws a yellow crop-region overlay with dimensions when a crop is active. The top bar shows the folder and entry name, plus the current frame number and resolved file index if a `frame_order` is in use.

`draw_edit_mode()` — split layout: the file index list on the left with a preview of the currently selected file on the right (top 60% of content area). The bottom 40% shows the `frame_order` sequence as a grid of numbered boxes, scrolling to keep the end of the sequence visible. The next-to-be-appended index is shown in a yellow-outlined cursor box. A status message ("Saved!" or an error) is shown in the top-right corner.
