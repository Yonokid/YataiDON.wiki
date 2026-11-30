`src/libs/network/updater.{h,cpp}` brings local files up to date with a published SHA-256 manifest. Two global `Updater` instances share the code, each with its own worker thread and status and one pass at a time:

| Instance | Updates | Started |
|---|---|---|
| `skin_updater` | installed skins, from their git repositories | startup and each title screen, when `[general] skin_updater` is on |
| `game_updater` | the game itself | startup only, when `[general] auto_update` is on |

The loading screen waits for and reloads after `skin_updater` only.

## Availability

`Updater::available()` returns `false` when the build has no HTTP client (`YATAIDON_HAS_HTTP`, for example Emscripten or the PS5 target). On such builds the class compiles to no-ops, `finished()` is immediately `true`, and `snapshot()` reports a finished pass. The caller is responsible for checking the config keys before starting a pass.

## Interface

```cpp
struct Request {
    std::string name;
    std::string url;
    std::string branch = "main";
};

struct Status {
    bool running;               // a pass is in progress
    bool finished;              // a pass has completed (true even when disabled)
    bool any_updated;           // this pass found at least one file to change
    std::string current_skin;   // "" between skins
    std::string current_file;   // "" while scanning
    int files_updated;          // files written this pass
    int files_done;             // current skin: downloaded or failed
    int files_total;            // current skin: to download, 0 while checking
    std::vector<std::string> failed; // skins download() could not fully fetch
};

static bool available();
void start_game();
void download(std::vector<Request> requests);
void start();
bool in_progress();
bool finished();
bool applying_updates();
bool updated_this_pass();
Status snapshot();
void shutdown();
```

`start()` joins any previous pass and scans `Skins/*` for a `.skin-repo` file. `download()` does the same work but for an explicit list: it creates `Skins/<name>/`, writes `.skin-repo` if absent, then updates that skin; skins that fail are listed in `Status::failed`. `applying_updates()` is `running && any_updated` — the loading screen uses it to decide whether to reload after an update.

## Game updates

`start_game()` does nothing unless the build has an update channel. Both channels are the `updater` release of the project's GitHub repository.

**Desktop** builds configured with `-DYATAIDON_UPDATE_CHECK=ON` (the release workflow sets it; local builds leave it off so they are never overwritten) read `checksums-<linux|windows|macos>.sha256`, covering the executable, `shader/` and `lib/` or the DLLs. When any listed file is missing or differs, `update-<os>.zip` is downloaded into `.update/` and only those files are extracted. Nothing is replaced unless every one of them matches the manifest.

Windows does not allow a running executable or a loaded DLL to be overwritten or deleted, but does allow it to be renamed. Each old file is therefore moved into `.update/old-<time>/` and the new one takes its name; a failed move restores everything already moved. The running game is unaffected, the new build starts on the next launch, and that launch clears `.update/`. The executable gets its exec bit back, since zip extraction drops permissions. Hashes are cached in `cache/game_hashes.txt`.

The toast is `Update installed, restart to apply`, or `Update available` when the files could not be downloaded or written (for example a read-only install folder).

**Android** compares `checksums-android.sha256` with the `update_apk.sha256` marker, downloads the APK to `/sdcard/YataiDON/update.apk`, verifies it and asks the activity to install it.

## Repository metadata

`.skin-repo` is two lines:

```
<repository url>
<branch>
```

The URL is the raw host root (for example `https://git.example/skins/PyTaikoGreen`); a trailing `.git` is stripped. An empty branch means `main`.

## `checksums.sha256`

Each repository root holds a manifest with one line per file:

```
<sha256>  <relative path>
```

The path may contain spaces and may be prefixed with `*` (git's binary marker). `checksums.sha256` itself is skipped. The whole manifest must arrive complete: a non-200, an empty body, a curl error, or a last line without `\n` aborts the skin and leaves every local file untouched. This matters because files missing from the manifest are deleted at the end of the pass.

Files are downloaded from two URL shapes, tried in order:

- `<repo>/media/branch/<branch>/<path>`
- `<repo>/raw/branch/<branch>/<path>`

The body must hash to the manifest's SHA-256; an HTTP 200 with a truncated body is rejected because `cpr::ErrorCode` must also be `OK`.

## Per-file update

1. Every manifest path is normalised and rejected if it escapes the skin directory or lands in the temporary folder.
2. The local file's size and mtime are compared with `cache/skin_hashes/<skin>.txt`. If both match, the cached hash stands in for the file and it is not re-read.
3. A missing or differing file becomes a job. Up to 16 worker threads download, verify, and write each job.
4. Writes go to `Skins/<skin>/.skin-update-tmp/<n>.tmp` and are renamed over the target, so a failed download never leaves a half-written file. The temporary folder is removed at the end of the pass.
5. Files listed in the previous hash cache but absent from the new manifest are removed, but only if their size and mtime still match what was recorded — a locally edited file is kept. Empty parent folders are pruned.
6. The hash cache is rewritten atomically, and the pass logs `N file(s) updated, M removed`.

The manifest's own spelling of each path is used as the cache key, so UTF-8 paths round-trip. A skin whose download is incomplete keeps the old file for each failed path and is reported as not complete.

## Threading and shutdown

`start()`, `start_game()` and `download()` join the previous worker before starting a new one, so two passes never scan together. `snapshot()` copies the status under a mutex. On Windows the worker lowers its thread priority, since a first pass without a hash cache reads every skin file. `shutdown()` stops the pass between files, cancels an archive or APK download, and joins the worker at exit.
