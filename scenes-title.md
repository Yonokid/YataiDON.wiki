The title screen runs the attract loop — opening video, warning board, attract video and the camera/campaign stage — until a player hits a don, scans a card or presses Enter on the tournament gacha. It then fades out to the [[scenes-entry|entry]] screen.

## TitleState

| Value | Description |
|---|---|
| `OP_VIDEO` | A random video from `Videos/op_videos/` is playing |
| `WARNING` | [[objects-title-warning-screen|WarningScreen]] is shown |
| `ATTRACT_VIDEO` | A random video from `Videos/attract_videos/` is playing |
| `ATTRACT_CAMERA` | [[objects-title-attract-scene|AttractScene]] (camera, adverts) |
| `TOURNAMENT` | [[objects-title-tournament-attract|TournamentAttract]] with the gacha |

## TitleScreen

Inherits from `Screen`. Constructed with the screen name `"title"`.

### Members

| Member | Type | Description |
|---|---|---|
| `op_video_list`, `attract_video_list` | `vector<fs::path>` | `.mp4` files found under the skin's `Videos/` folders |
| `state` | `TitleState` | Current attract phase |
| `op_video`, `attract_video` | `optional<VideoPlayer>` | Lazily created players, destroyed when a phase ends |
| `warning_board` | `optional<WarningScreen>` | Created when `WARNING` is entered |
| `attract_scene` | `optional<AttractScene>` | Camera / advert stage |
| `tournament` | `optional<TournamentAttract>` | Gacha stage, only while `network.is_tournament()` |
| `t_caution` | `TextureObject*` | `tournament/caution`, drawn as frame 0 (live) or 1 (offline) |
| `allnet_indicator` | `AllNetIcon` | Online status icon |
| `kinotake_indicator`, `kinotake_on` | `KinotakeIndicator`, `bool` | Kinotake campaign badge, refreshed each frame |
| `announce`, `announce_mode` | [[objects-title-attract-announce|AttractAnnounce]], `string` | Campaign announce banner; mode is `"tournament"`, `"campaign"` or empty |
| `coin_overlay`, `entry_overlay`, `network_msg` | objects | Global HUD and the gacha wait/error banner |
| `gacha_busy`, `gacha_waiting`, `gacha_puchichara`, `msg_until_ms` | — | Gacha request state |
| `hit_taiko_text` | `unique_ptr<OutlinedText>` | Localised "hit taiko to start" label |
| `fade_out`, `text_overlay_fade` | `FadeAnimation*` | Skin animations 13 and 14 |

### Lifecycle

```cpp
void on_screen_start() override;
void load_videos();
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base (loads `"title"` textures and sounds), sets the kinotake indicator to the `"attract"` variant, clears the announce, resets the attract objects, rescans the video folders, sets `OP_VIDEO`, builds `hit_taiko_text` from the `hit_taiko_to_start` label and font info, and takes skin animations 13 and 14 as `fade_out` and `text_overlay_fade` (throwing if either is not a `FadeAnimation`). It then starts `text_overlay_fade`, resolves `tournament/caution` if present, undoes card-login access-code overrides from the previous session, clears guest players (`scores_manager.clear_guests()`, `global_data.guest_credit = false`), drops the credit's account song lists (`set_song_list_account("")`), re-reads the configured access codes into `scores_manager.player_1/2`, requests the card reader on a worker thread when online and enabled, and starts `skin_updater` when `general.skin_updater` is on.

`load_videos()` recursively collects `.mp4` files from `Videos/op_videos/` and `Videos/attract_videos/`, warning when a folder is missing.

`on_screen_end()` resets the attract objects and `global_data.title_state`, stops and resets the card reader, then calls `Screen::on_screen_end()`.

### Update

```cpp
std::optional<Screens> update() override;
void scene_manager(double current_ms);   // private
void update_announce(double current_ms); // private
bool update_gacha(double current_ms);    // private
void start_entry();
```

`update()` advances both fades, the all-net icon, the kinotake indicator, the announce banner and the entry overlay; returns `Screens::ENTRY` once `fade_out` has finished. While the card reader polls, a scanned card starts the fade and plays `don`. It then runs `scene_manager()`; if the gacha did not consume the frame and `menu_confirm_pressed()` is true, `start_entry()` starts the fade and plays `don`.

`scene_manager()` advances one state per frame and creates each object lazily:

- `OP_VIDEO` → `WARNING` when the video ends (or immediately when the list is empty).
- `WARNING` → `ATTRACT_VIDEO` when the board reports finished.
- `ATTRACT_VIDEO` → `ATTRACT_CAMERA` when the video ends (or immediately when the list is empty).
- `ATTRACT_CAMERA` → `TOURNAMENT` when `network.is_tournament()`, otherwise `OP_VIDEO`, once the scene finishes.
- `TOURNAMENT` → `OP_VIDEO` when the attract finishes and no gacha is in flight.

`update_announce()` rebuilds the banner when the active campaign set changes, skipping `"kinotake"` (that one uses its own indicator) and suppressing the banner while kinotake is on.

`update_gacha()` is only active in `TOURNAMENT`. Enter spins the gacha for access code 1 (guarded against empty/placeholder codes), waits for the result, shows `clear_reading_ok` or `error_*` in `network_msg` for two seconds and then asks the tournament to spin. It returns `true` while a spin is busy so the don-to-enter path is suppressed.

### Draw

```cpp
void draw() override;
```

Draws the active phase's content (video, warning board, attract scene or tournament plus its network message), the caution texture outside the tournament stage while a tournament is live or offline, the kinotake badge and announce banner outside `OP_VIDEO`/`TOURNAMENT`, the white fade-out rectangle, the coin overlay, the all-net icon and the entry overlay. Finally `hit_taiko_text` is drawn twice, centred at 25% and 75% of the screen width, faded by `text_overlay_fade`.
