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

Only state that more than one file reads lives here. State owned by a single screen is a file-local static in that screen's `.cpp` (battle stage/boss/moves in `battle.cpp`, the AI condition and match tally in `ai_battle.cpp`, the waiwai collab and rare notes in `waiwai.cpp`).

| Member | Meaning |
|--------|---------|
| `Config* config` | The loaded `config.toml` |
| `PlayerNum player_num`, `first_login_player` | Active seat and which seat owns access code 1 |
| `std::array<SessionData, 3> session_data` | Per-seat session state |
| `std::array<int, 3> last_difficulty`, `std::array<fs::path, 3> dan_folder` | Per-seat song-select memory |
| `CameraConfig camera` | Zoom, scales, offset, rotation, border colour |
| `std::string current_screen`, `previous_screen` | Set by the loop from `screens_to_string()` |
| `bool in_transition`, `returned_from_result` | Screen-flow flags |
| `bool force_auto_play`, `skinless`, `needs_onboarding`, `skin_reload_pending` | Startup, debug and skin switches |
| `bool hold_genre_voice` | A song select story/intro is running: folder voices wait for it |
| `int live_skip_count` | Skip counter shared by the game screens and Lua |
| `std::shared_ptr<PracticeTimer> practice_timer` | Countdown spanning practice select and practice game |
| `std::vector<int> battle_skills` | Battle skill picker slots, shared by battle select and the picker |
| `CardSession card` | Optional card reader: `reader_hex`, `reader_valid`, `prev_code[2]`, `overridden[2]` |
| `EntryResume entry` | Entry join/resume: `join_pending`, `joined_seat`, `campaign_resume`, `resume_seats[2]` |
| `CampaignSession campaign` | `name` (empty = none), `next` screen, `kinotake_team[2]`, `kinotake_next` |
| `CreditSession credit` | `songs_played`, per-seat `songs[2]`, `seats[2]` that played the credit that just ended, `guest` (every seat is a guest), `reward_shop_from_entry`, `bncoin` |

## `SessionData`

The result and dan types `SessionData` carries (`Exam`, `DanCourse`, `DanResultData`, `ResultData`, `AIMatchResult`, `BattleTally`) are declared in `libs/session_types.h`, which `global_data.h` includes.

One entry per seat (`static_cast<int>(PlayerNum::P1)` = 1, `P2` = 2); `session_data[0]` is unused. A session is the time between song select and the result screen.

| Member | Meaning |
|--------|---------|
| `fs::path selected_song`, `std::string song_hash` | Chart to play and its hash |
| `std::string selected_collection` | Folder it was picked from, sent with the score |
| `int selected_difficulty`, `subdiff` | Course key and sub-difficulty |
| `fs::path selected_dan_folder`, `selected_tutorial` | Dan / tutorial source |
| `DanCourse dan` | The course picked on dan select: `songs`, `exams`, plate `color` / `rank` / `index` / `index_max`, `gaiden`, `modern` (a version Hiroba ranks the profile for), `gen3` scoring |
| `song_title`, `song_subtitle`, `song_subtitle_full_display`, `genre_index`, `genre_label` | What the transition and song info show |
| `ResultData result_data`, `DanResultData dan_result_data` | Handed from gameplay to result |
| `bool ai_assigned` | The AI battle song is the assigned one |
| `std::shared_ptr<const ReplayData> replay` | A downloaded replay to play back (input log and the replay player's `PlayerData`); null otherwise |

`ResultData` carries `score`, `good`, `ok`, `bad`, `max_combo`, `total_drumroll`, `gauge_length`, `cleared`, `prev_score`, `submitted` and the hit-offset sum/count. `DanResultData` is the self-contained record of one dan attempt, handed to the result screen, `save_dan_score()` and `submit_dan()`: a `DanCourse course` copy of the course played (songs, exams, plate, gaiden/modern), `dan_title`, `score`, `gauge_length`, `max_combo`, the per-song `DanResultSong` list, the per-exam `DanResultExam` progress and `odai_result`; `skipped` means the player skipped out and nothing is recorded.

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
