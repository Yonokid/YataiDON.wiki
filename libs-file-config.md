`src/libs/file/config.{h,cpp}` reads and writes `config.toml`, the only persisted user configuration. The user-facing key reference is [[Configuration|Configuration]]; this page covers the C++ side.

## Config struct

`Config` is a plain aggregate split into one struct per TOML table:

| Member | Type | Table |
| --- | --- | --- |
| `general` | `GeneralConfig` | `[general]` |
| `limits` | `LimitsConfig` | `[limits]` |
| `card_reader` | `CardReaderConfig` | `[card_reader]` |
| `network` | `NetworkConfig` | `[network]` |
| `paths` | `PathsConfig` | `[paths]` |
| `keys` | `KeysConfig` | `[keys]` |
| `keys_1p`, `keys_2p` | `Keys1PConfig`, `Keys2PConfig` | `[keys_1p]`, `[keys_2p]` |
| `gamepad_1p`, `gamepad_2p` | `GamepadConfig` | `[gamepad_1p]`, `[gamepad_2p]` |
| `midi` | `MidiConfig` | `[midi]` |
| `audio` | `AudioConfig` | `[audio]` |
| `volume` | `VolumeConfig` | `[volume]` |
| `video` | `VideoConfig` | `[video]` |

The three drum-binding structs (`Keys1PConfig`, `Keys2PConfig`, `GamepadConfig`) hold `left_kat`, `left_don`, `right_don` and `right_kat`. Keyboard bindings are `std::vector<int>` of `SDL_Scancode`; gamepad bindings are `std::vector<int>` of SDL button numbers.

## Public API

```cpp
Config get_config();
void save_config(const Config& config);
void ensure_config_file(const Config& config);
std::string getKeyString(int key_code);
std::vector<int> parseIntArray(const toml::array& arr);
```

`get_config()` parses `config.toml` from the working directory. A missing file logs and uses defaults; an unparsable one is copied to `config.toml.bak` (or renamed to `config.toml.unparsable` if the copy fails) before defaults are returned, so the next save cannot destroy the user's file. Unknown keys and wrong types fall back per key with `toml::value_or`.

`save_config()` serialises every struct back to `config.toml` through a temporary file and `rename`, so a crash mid-write leaves the old file intact. The platform hook `platform_save_config(config, table)` may add keys; `platform_load_config(config, table)` applies platform overrides after parsing.

`ensure_config_file()` writes the defaults once when `config.toml` does not exist, so the game ships without a bundled config.

## Defaults

Defaults come from the `get_config()` fallbacks, not the in-class initialisers (they differ in a few places):

| Key | Default |
| --- | --- |
| `general.practice_mode_bar_delay` | `1` |
| `general.language` | `"en"` |
| `general.log_level` | `"info"` |
| `general.score_method` | `"shinuchi"` |
| `general.webcam_number` | `-1` |
| `general.touch_input` | `true` on Android/iOS, else `false` |
| `general.skin_updater` | `true` |
| `general.auto_update` | `true` |
| `general.discord_rpc` | `true` |
| `limits.timer_frozen` | `true` |
| `limits.practice_time_limit` | `120` seconds |
| `network.access_code_1`, `_2` | `"0"`, `"1"` |
| `network.auto_login` | `true` |
| `card_reader.enabled` | `false` |
| `card_reader.backend` | `"serial"` |
| `card_reader.port` | `"/dev/ttyUSB0"` |
| `card_reader.baudrate` | `38400` (anything else is coerced to 38400) |
| `paths.tja_path` | `{"Songs"}` |
| `keys.exit_key` / `fullscreen_key` / `borderless_key` | `Q` / `f11` / `f10` |
| `keys.back_key` / `restart_key` | `escape` / `f1` |
| `keys_1p` | `D F J K` |
| `keys_2p` | none |
| `gamepad_1p` | `10 16 17 12` |
| `audio.sample_rate` | `44100` |
| `audio.buffer_size` | `128` (`256` on Android) |
| `video.target_fps` | `-1` (uncapped) |
| `video.vsync` | `true` on iOS, else `false` |
| `video.renderer` | `"auto"` |

## Key names

Keys are written as names, not numbers. Accepted forms:

- A single letter or digit, case-insensitive (`"q"` and `"Q"` are the same).
- A named key from the internal table, including `space`, `escape`, `enter`, `tab`, `backspace`, `insert`, `delete`, the arrows, `page_up`/`page_down`, `home`/`end`, the lock keys, `print_screen`, `pause`, `f1`-`f12`, the modifier keys, `kb_menu`, `kp_0`-`kp_9` and keypad operators, and the punctuation names (`apostrophe`, `comma`, `minus`, `period`, `slash`, `semicolon`, `equal`, `left_bracket`, `backslash`, `right_bracket`, `grave`).
- `code:<n>` to round-trip a scancode with no known name. `getKeyString()` throws for such a code; saving uses an internal safe wrapper that writes the escaped form instead.

An invalid binding logs a warning and falls back to the section's default (or is skipped for array entries).

## Migration

`get_config()` upgrades older files in place:

- `[general] timer_frozen` / `song_limit` are still read when `[limits]` lacks them.
- `[network] access_code` and the integer `[general] player_1_id` / `player_2_id` are folded into `access_code_1` / `access_code_2`.
- 24-digit numeric access codes are truncated to their last 20 digits, matching the server.
- `[gamepad]` is used for `gamepad_1p` when the newer table is absent.

`save_config()` writes the card-reader override back instead of the configured code while a scanned card owns the seat: `global_data.card.overridden[slot] ? global_data.card.prev_code[slot] : config.network.access_code_<slot>`.

`VolumeConfig::global` exists in the struct but is neither read from nor written to `config.toml`; the other five volume keys are.
