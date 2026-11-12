`libs/global_data.h` holds the state that outlives a single screen, plus the small enums and structs shared by every scene.

```cpp
extern GlobalData global_data;
```

`global_data` is a single global object, created at static-init time. `global_data.config` is a raw `Config*` that `game_main()` allocates and deletes, so it is null before startup and after shutdown.

## Enums

| Enum | Values |
|------|--------|
| `PlayerNum` | `ALL`, `P1`, `P2`, `TWO_PLAYER`, `DAN`, `AI` |
| `Difficulty` | `BACK = -3`, `MODIFIER = -2`, `NEIRO = -1`, `EASY = 0`, `NORMAL = 1`, `HARD = 2`, `ONI = 3`, `URA = 4`, `TOWER = 5`, `DAN = 6` |
| `Crown` | `NONE`, `CLEAR`, `FC`, `DFC` |
| `Rank` | `_NONE`, `_WHITE`, `_BRONZE`, `_SILVER`, `_GOLD`, `_PINK`, `_PURPLE`, `_RAINBOW` (underscored to avoid clashing with `Color` constants) |
| `ScoreMethod` (namespace) | `GEN3 = "gen3"`, `SHINUCHI = "shinuchi"` |

## `GlobalData`

| Member | Meaning |
|--------|---------|
| `Config* config` | The loaded `config.toml` |
| `PlayerNum player_num`, `first_login_player` | Active seat and which seat owns access code 1 |
| `std::vector<SessionData> session_data` | Per-seat session state, three entries |
| `std::vector<int> last_difficulty`, `std::vector<fs::path> dan_folder` | Per-seat song-select memory |
| `std::string current_screen`, `previous_screen` | Set by the loop from `screens_to_string()` |
| `CameraConfig camera` | Zoom, scales, offset, rotation, border colour |
| `bool force_auto_play`, `skinless`, `needs_onboarding` | Startup and debug switches |
| `bool in_transition`, `returned_from_result` | Screen-flow flags |
| `std::string title_state`, `double title_state_start_ms` | Title screen state |
| `int live_skip_count`, `bool live_skip_used` | Skip counter shared by the game screens |
| `int songs_played`, `total_songs`, `bncoin` | Counters |
| `std::string campaign`, `int campaign_next`, `bool entry_campaign_resume` | Campaign flow |
| `PlayerNum entry_join_pending`, `entry_joined_seat`, `entry_resume_seats[2]` | Entry screen join/resume |
| `std::vector<int> credit_gauges[2]`, `credit_titles[2]`, `bool credit_seats[2]`, `guest_credit` | The credit that just ended (total result, game over) |
| `int kinotake_team[2]`, `kinotake_next` | Kinotake flow |
| `AIMatchResult ai_match`, `double ai_condition` | AI battle |
| `bool reward_shop_from_entry` | Mode select opened the shop: no reward time, back to entry |
| `std::shared_ptr<PracticeTimer> practice_timer` | Countdown spanning practice select and practice game |
| Card reader fields (`card_reader_card_id_hex`, `card_reader_card_valid`, `card_prev_code[2]`, `card_override[2]`) | Optional card reader |

## `SessionData`

One entry per seat (`static_cast<int>(PlayerNum::P1)` = 1, `P2` = 2); `session_data[0]` is unused. A session is the time between song select and the result screen.

| Member | Meaning |
|--------|---------|
| `fs::path selected_song`, `std::string song_hash` | Chart to play and its hash |
| `std::string selected_collection` | Folder it was picked from, sent with the score |
| `int selected_difficulty`, `subdiff` | Course key and sub-difficulty |
| `fs::path selected_dan_folder`, `selected_tutorial` | Dan / tutorial source |
| `std::vector<DanSongEntry> selected_dan`, `std::vector<Exam> selected_dan_exam` | Dan songs and their exams |
| `dan_color`, `dan_rank`, `dan_index`, `dan_index_max`, `dan_gaiden`, `dan_gen3` | Dan plate and exam mode |
| `song_title`, `song_subtitle`, `song_subtitle_full_display`, `genre_index`, `genre_label` | What the transition and song info show |
| `ResultData result_data`, `DanResultData dan_result_data` | Handed from gameplay to result |
| `ai_sections_won`, `ai_sections_total`, `ai_assigned` | AI battle |
| `replay_input_log`, `replay_username`, `replay_title`, `replay_chara_*` | Replay playback |

`ResultData` carries `score`, `good`, `ok`, `bad`, `max_combo`, `total_drumroll`, `gauge_length`, `cleared`, `prev_score`, `submitted` and the hit-offset sum/count. `DanResultData` carries the dan plate fields, the per-song `DanResultSong` list, the `Exam` list and the per-exam `DanResultExam` progress; `skipped` means the player skipped out and nothing is recorded.

## `Exam` and `dan_bar_state`

`Exam` is one dan exam condition: `type` (`gauge`, `combo`, `judgebad`, `judgegood`, `judgeperfect`, `hit`, `score`), `red`, `gold`, `range` (`less` or `more`), `gothrough`, and optional per-song values in `song_red` / `song_gold`. `per_song()` and `for_song(i)` give one song's plain pair; `Exam::GOLD_FULL` is `-1`.

`dan_bar_state(exam, value, live, near_end, just_before_end)` turns a value into the bar texture state names the skins use (`empty`, `up_50`, `up_80`, `up_100`, `down_80`, `down_100`, `max`, `max_soon`, `max_soon2`).

## `CameraConfig`

| Member | Default | Meaning |
|--------|---------|---------|
| `Vec2 offset` | `{0, 0}` | Pan, in virtual pixels |
| `float zoom` | `1.0` | Scale about the centre |
| `float h_scale`, `v_scale` | `1.0` | Stretch each axis about the centre |
| `float rotation` | `0.0` | Radians, applied by the camera |
| `Color border_color` | `BLACK` | Clear colour, also the outer border |

`compute_camera2d()` (`libs/gfx/camera_utils.h`) reads these every frame; see [[Source-Entry-Point|Source-Entry-Point]].

## Functions

```cpp
void reset_session();                       // clears session_data for P1 and P2
std::string get_player_id(PlayerNum p);     // access code for a seat
std::string guest_id(int slot);             // "guest:1" / "guest:2"
bool is_guest_id(const std::string& id);
bool guests_only(bool two_player);
void load_skin();
void unload_skin();
void set_user_appearance(const std::string& skin, const std::string& language);
void clear_user_appearance();
void apply_user_appearance();
void revert_user_appearance();
void queue_window_resize(int width, int height);
bool apply_queued_window_resize();
void drop_other_screens_for_skin_reload();
void reload_skin_screens();
void reload_current_screen_scripts();
```

`load_skin()` extracts the skin if needed, resolves the font for `general.language` (falling back to `Fonts/font.ttf`), initialises `tex`, `global_tex` (loading the `global` folder), `script_manager`, `font_manager` and the audio device, then queues a window resize to the skin's resolution. Any failure rolls back and rethrows, which is what puts the game in skinless onboarding. `unload_skin()` releases assets while the graphics context is still alive.

`set_user_appearance()` stores the skin/language a logged-in account picked on the website (the first seat to log in owns the credit's look; a second seat cannot override it); `apply_user_appearance()` writes them into the config when the credit starts (`entry` ending), or right after login when the card was scanned on the title screen (entry rebuilds itself against the new skin and logs the same card in again) and `revert_user_appearance()` puts the cabinet's own values back when a screen goes to `TITLE`. Both set `skin_reload_pending`, and the main loop rebuilds every screen against the new skin before the next screen starts. A skin the cabinet does not have is ignored, and `save_config()` writes the cabinet's own values for `paths.skin` / `general.language` while an account's choice is active.

`reload_skin_screens()` rebuilds every screen except the current one; `reload_current_screen_scripts()` clears all screens and re-initialises Lua, so a script edit takes effect. Both are used by the debug menu and the skin updater.
