`src/libs/network/online_songs.{h,cpp}` lets a song root come from a server manifest instead of a folder on disk. The manifest carries what song select needs (each chart's header lines and course hashes, and every `box.def`), so the root can be browsed without downloading any charts. A song's real chart, audio, movie and images are downloaded the first time it is played.

## Adding an online root

The [[scenes-onboarding|onboarding]] screen's "Online songs (ESE)" row adds Hiroba's manifest. Otherwise put the manifest URL in `tja_path` next to (or instead of) local folders:

```toml
[paths]
tja_path = [ 'Songs', 'https://yataidon-hiroba.tjadataba.se/song_manifest' ]
```

Any entry starting with `http://` or `https://` is a manifest. At config load it is replaced by its mirror folder, `cache/songs/<host>` (for the example, `cache/songs/yataidon-hiroba.tjadataba.se`), so each server holds one online root, and every song-root consumer sees that folder. Saving the config writes the URL back.

## Manifest

`GET <url>?since=<version>` returns JSON. When `since` is the current version the answer is only `{"version": "..."}` and the client keeps its stored copy. Otherwise:

```json
{
  "version": "21656ebd...",
  "commit": "fc89bfad...",
  "repo": "https://ese.tjadataba.se/ESE/ESE",
  "files": { "01 Pop/Himawari/Himawari.ogg": "<git blob id>", "...": "..." },
  "stubs": { "01 Pop/Himawari/Himawari.tja": "TITLE:Himawari\nCOURSE:Oni\nLEVEL:5\n#START\n#END\n...", "01 Pop/box.def": "..." },
  "hashes": { "01 Pop/Himawari/Himawari.tja": ["<easy>", "<normal>", "<hard>", "<oni>", "<ura or empty>"] }
}
```

- `files` lists every file in the repository at `commit` with its blob id. Files are fetched from `<repo>/media/commit/<commit>/<path>` (Gitea's media route, which serves LFS objects and plain files alike). Blob ids are only compared for changes, never checked against the download. Paths that are absolute, climb out with `..` or name a dotfile are skipped.
- `stubs` holds each chart with only what `TJAParser::get_metadata` reads: header lines plus `#START`, `#END`, `#BRANCHSTART` and `#PAPAMAMA`, comments removed, as UTF-8. A `box.def` is sent whole.
- `hashes` are the course hashes of the real chart (empty for a missing course), computed with the same parser the client uses, so scores, crowns and online leaderboards match before the real chart is downloaded.

Hiroba serves this at `GET /song_manifest` (no signature, gzip-compressed). It is built from its ESE checkout (`fetch_ese.sh`) with `tja_lib`, cached per checkout commit, and takes about 15 seconds to build after the checkout moves.

## Sync

`online_songs::sync(config.paths.song_manifests, progress)` runs at the top of the loading screen's scan thread. A manifest is synced once per process; one added later (by onboarding) is synced on the next loading screen. For each manifest it:

1. Fetches the manifest, sending the stored copy's version. A full answer replaces `<mirror>/.manifest`; if the fetch fails the stored copy is used, so the root still works offline with whatever was downloaded.
2. Deletes every file in the mirror whose blob id changed or that the manifest no longer lists.
3. Writes every stub and `box.def` that is missing or changed.
4. Downloads, 16 at a time and on the loading bar, any `.tja` or `.def` the server sent no stub for.

`<mirror>/.downloaded` records `<blob id> <path>` for each file the mirror holds; a stub's blob id is prefixed with `~`, so it is replaced by the real chart when the song is played.

The loading scan takes a mirrored chart's hashes from `online_songs::chart_hashes` instead of hashing the file, since a stub has no notes.

## Playing a song

`online_songs::fetch_song(chart)` downloads every listed file in the chart's folder (not subfolders) that is missing, changed or still a stub, and returns `false` if any failed. It does nothing for charts outside a mirror, and shows a "Downloading song" toast when it has files to get.

Song select (1P, 2P and Waiwai) starts it on a worker thread when a song is picked, and holds the game transition on its last frame until it finishes. A replay jump waits for the same download before song select starts the replay. Dan select does the same for every song of a course once it is confirmed (by the player or the select timer), holding on the confirm screen until all of them are in. The game screens never download anything.

Browsing downloads nothing, so a song that has never been played has no preview, and dan select counts no notes for it.

Without an HTTP client (`YATAIDON_HAS_HTTP`) the functions do nothing and an online root only shows what an earlier build already mirrored.
