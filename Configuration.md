# Configuration

## `config.toml`

The game reads `config.toml` from its working directory. If the file is missing, a default is written on startup. Settings changed in the in-game **Settings** screen are saved back to this file.

The file is split into tables:

| Table | Controls |
| --- | --- |
| `[general]` | Language, offsets, score method, counters, skin updater, touch input |
| `[audio]` | Output backend, device, sample rate, buffer size |
| `[volume]` | Master and per-category volumes |
| `[video]` | Fullscreen, borderless, FPS cap, vsync, renderer (bgfx), song videos |
| `[paths]` | Active skin and song folders |
| `[limits]` | Credit length, practice time limit, frozen timer |
| `[keys]`, `[keys_1p]`, `[keys_2p]` | Keyboard bindings |
| `[gamepad_1p]`, `[gamepad_2p]` | Controller bindings |
| `[midi]` | MIDI drum input |
| `[network]` | Hiroba account and online behaviour |
| `[card_reader]` | Arcade card reader |

### `[general]`

| Key | Description |
| --- | --- |
| `audio_offset` | Global audio offset in milliseconds |
| `visual_offset` | Global visual offset in milliseconds |
| `language` | UI language code (`en`, `ja`, `zh`, …) |
| `score_method` | Scoring method, e.g. `shinuchi` |
| `log_level` | `off`, `debug`, `info`, `warning`, `error`, `critical` |
| `fps_counter` | Draw the FPS counter |
| `judge_counter` | Draw the GOOD/OK/BAD counter during play |
| `discord_rpc` | Show the current mode and song as Discord Rich Presence (desktop, default on) |
| `show_timing_offset` | Show per-hit timing |
| `song_timer` | Draw the song progress timer |
| `display_bpm` | Show the current BPM |
| `practice_mode_bar_delay` | Delay before practice playback starts |
| `skin_updater` | Check skin repositories for updates |
| `auto_update` | Release builds download and install game updates at startup; restart to apply. On Android, download the new APK and prompt to install it |
| `fast_transitions` | Shorten screen transitions |
| `ignore_account_appearance` | Keep this cabinet's skin and language even for accounts that picked their own (`false` by default) |
| `touch_input` | Enable touch drum input (Android/iOS) |
| `touch_drum_size` | Touch drum scale |
| `webcam_number` | Camera index for webcam backgrounds; `-1` disables |

### `[audio]`

`device_type` selects the output backend:

| Value | Backend |
| --- | --- |
| `1` | ALSA |
| `2` | PulseAudio |
| `3` | JACK |
| `4` | OSS |
| `5` | CoreAudio |
| `6` | DirectSound |
| `7` | WASAPI |
| `8` | ASIO |
| `9` | WDM-KS (PortAudio) |
| `10` | MME (PortAudio) |
| anything else | SDL3 default |

`device` is the output device name (`''` uses the system default). `buffer_size` is in frames; lower values reduce latency but can underrun.

### `[paths]`

```toml
[paths]
skin = 'PyTaikoGreen'
tja_path = [ '/path/to/songs' ]
start_path = '/path/to/start/folder'
```

`tja_path` is a list of song roots. An entry that is a URL is an online song manifest: its charts are mirrored locally and each song downloads when first opened (see [online_songs](libs-online-songs)). `start_path` is the folder song select opens first. The active skin must exist under `Skins/`.

### Per-account settings

An online account can set a skin, a language, its modifiers and neiro, and its favorites on the website, next to its title and costume. On a shared cabinet the client applies the skin and language when that account's credit starts and reloads the skin, then goes back to this file's `paths.skin` and `general.language` at the title screen, so the next player gets the cabinet's own setup.

- A skin the cabinet does not have under `Skins/` is ignored; the cabinet's skin is used instead.
- A credit never writes these values back to `config.toml`.
- With two seats the first account to log in decides; the second seat's preference is ignored.
- `[general] ignore_account_appearance = true` turns the whole thing off: every account plays with this cabinet's skin and language.
- The skin reload costs a transition, so accounts that keep the cabinet's values see no reload at all.

Modifiers and neiro are applied at login for every online account, and the panel pushes the account's values back when it closes, so the website and the cabinet stay in step. A neiro index the cabinet's skin does not have is clamped to the last sound it does have.

Favorites and recently played stay local (`Songs/14 Favorites/song_list.txt` and `Songs/15 Recently Played/song_list.txt`, shared by everyone on the cabinet) unless `guest_mode` is on, where a carded account gets its own lists from the server instead. See `[network]` below.

### `[network]`

| Key | Description |
| --- | --- |
| `access_code_1`, `access_code_2` | Arcade access codes for the two seats; leave empty to register |
| `online_play` | Send requests to the backend at runtime |
| `sync_scores` | Download scores and dan results at login |
| `auto_login` | Log in automatically on launch |
| `guest_mode` | Seats joined without a card play as guests and save nothing. A carded account here keeps its favorites and recently played on the server (`song_list_<access_code>.txt`) and syncs them both ways; guests still see no collection folders |

Online features also require a build configured with `NETWORK_URL` and `NETWORK_AUTH_KEY` (below).

### `[limits]`

`song_limit` is the number of songs per credit, `timer_frozen` freezes the song timer, and `practice_time_limit` is the practice section length in seconds (`0` = unlimited).

### `[card_reader]`

Set `enabled = true` and pick a port. `backend = 'serial'` talks to a serial reader; builds with libnfc support also read MIFARE/FeliCa cards directly.

## Build-time `.env`

The repository root may contain an untracked `.env`. CMake reads it at configure time and caches the values:

```dotenv
NETWORK_URL=https://your-backend.example
NETWORK_AUTH_KEY=your-backend-key
DATATABLE_SEED=...
FUMEN_SEED=...
```

| Variable | Effect |
| --- | --- |
| `NETWORK_URL`, `NETWORK_AUTH_KEY` | Compiles in online play, card reader support, and the Hiroba client. Without both, the offline implementation is built. |
| `DATATABLE_SEED`, `FUMEN_SEED` | Compiles in gen-4 Fumen chart and datatable decryption |

Changing `.env` requires reconfiguring (the values are CMake cache entries). Never commit `.env`.

## Files written at runtime

| File | Purpose |
| --- | --- |
| `config.toml` | Settings |
| `latest.log` | Rotating log file |
| `scores.db` | Local SQLite score, profile, and unlock database |
| `Skins/<name>/checksums.sha256` | Per-file checksums written by the release/rebuild scripts, used by the skin updater |

## Controls

Defaults from `config.toml`:

| Action | Key |
| --- | --- |
| Don (left) | `F`, `D` |
| Kat (left) | `E`, `R` |
| Don (right) | `J`, `K` |
| Kat (right) | `U`, `I` |
| Pause | `Space` |
| Restart | `F1` |
| Back | `Escape` |
| Fullscreen | `F11` |
| Borderless | `F10` |
| Exit | `Q` |

Player 2 has no keyboard bindings by default; set them in Settings. Bindings accept key names such as `escape`, `f11`, `comma`, `space`, single letters, and digits.

See [Command line](Home#command-line) for launching a chart directly.
