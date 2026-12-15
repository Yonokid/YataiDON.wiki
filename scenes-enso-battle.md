Enso battle (演奏バトル) is a single-player mode where every note you hit damages a monster on a battlefield. Good and OK hits fill a special-move gauge; when it is full, the partner Amitie fires a special move.

Three screens make up the mode, all derived from the normal ones.

| Screen | `Screens` | Base |
|---|---|---|
| `BattleSongSelectScreen` | `BATTLE_SELECT` | [[scenes-song-select|SongSelectScreen]] |
| `BattleGameScreen` | `BATTLE_GAME` | [[scenes-game|GameScreen]] |
| `BattleResultScreen` | `BATTLE_RESULT` | [[scenes-result|ResultScreen]] |

The entry tile `entry_enso_battle` appears only when the skin has an `enso_battle` script, and it is greyed out in 2P.

## BattleSongSelectScreen

This is a normal song select with these overrides: `get_game_screen_target()` returns `BATTLE_GAME`, `hides_dan()` returns `true`, and `allows_second_player_join()` returns `false`.

`on_screen_start()` reads the player's progress (`network.fetch_battle_status`) into `GlobalData`: `battle_tracked`, `battle_bond`, `battle_stage`, and `battle_boss_hp` / `battle_boss_hp_max` for that stage's boss. When Hiroba does not answer (offline, guest or no access code), the player fights stage 1 at bond 1 and nothing is recorded.

It then builds a `BattleSelectInfo` (`objects/song_select/battle_select_info`) from the same status and draws it in `draw_overlays()`, under the normal overlays. A skin without the `battle_select` script shows a plain song select.

### Sub-difficulty

The screen has a [[objects-song-select-subdiff-picker|SubdiffPicker]], as AI battle does: after deciding Normal, Hard or Oni, the player picks a support level that thins the chart, or keeps the full chart. `select_song()` stores it in `SessionData::subdiff` and `BattleGameScreen::get_player_modifiers()` passes it to the chart. The panel is the AI support menu without the AI condition badge (the battle pack's `support_menu` has the same art at the same spot). A thinned run still counts for the battle progress on Hiroba, but saves no normal score.

### Skill picker

The wheel's neiro slot holds a "choose a special move" (必殺技をえらぶ) box instead, and the neiro moves into the modifier panel as a row (the same path as the skin option `option_neiro_row`). Don on that slot opens the `SkillPicker` (`objects/song_select/skill_picker`). Opening it plays `voice_battle_partner`, and opening the support menu plays `voice_battle_finediff`.

- It has three slots. Kat cycles the current slot and don confirms it and moves on. Confirming the third closes the panel.
- A slot holds an unlocked move, random (ランダム) or none (なし). `battle_moves` (Hiroba's `moves`, 1 offline) decides how many moves are unlocked, in the order of `BATTLE_MOVE_UNLOCKS`.
- The picks are kept in `GlobalData::battle_skills`. Each finished song sends them to Hiroba (`skills` on `POST /enso_battle`). The first battle select of a session loads them from `GET /enso_battle`, so picks made without finishing a song are lost when the game closes. The default is Spirit Saber in slot 1 and the other two empty.
- In game, the set slots take turns firing (`battle_slot_move`). A random slot draws any unlocked move each time it fires. When every slot is none, no special move fires and the gauge stays full.
- The overlay gets `start_skill(ms, id + 1)`, the move's `npc_skill` pack number, and plays that move's cut-in (see [[objects-game-enso-battle-overlay]]).
- While the panel is open or sliding out, the score history / leaderboard panel is hidden (`popup_open()`, as for the neiro and option popups).

`Scripts/song_select/skill_picker.lua` defines `BattleSkillPicker`:

| Function | Called |
|---|---|
| `new(data)` | On screen start; `data.player` is 1 or 2 |
| `open(ms, slots, number, total)` | Don on the box. `slots` holds the three move ids, `number` is the counter for slot 1 (the move's place among the unlocked ones, 0 for random and none), and `total` is the unlocked count |
| `move(ms, slot, id, number, dir)` | Kat; `slot` is 0-based and `dir` is -1 or 1 |
| `decide(ms, slot, next_number)` | Don. After slot 2 the panel slides out |
| `draw(ms)` | Every frame, over the other overlays |


### Lua interface

`Scripts/song_select/battle_select.lua` defines `BattleSelectInfo`.

| Function | Called |
|---|---|
| `new(data)` | On screen start. `data` holds `player` (1 or 2), `bond`, `exp`, `exp_next` (-1 at the max level), `best_power`, `stones`, `move_cost` (-1 once every move is unlocked), `orbs`, `orb_cost` (-1 while white chests cannot drop), `orbs_done` (both orb rewards paid), `stage`, and `boss_hp` / `boss_hp_max` (both 0 on a stage without a boss) |
| `draw(ms)` | Every frame |

The background comes from the `SongSelect` script: on `BATTLE_SELECT` it sets `draw_background` to `song_select/battle_background`, as `AI_SELECT` does with `ai_background`.

## BattleGameScreen

This is a 1P `GameScreen` that owns an `optional<BattleOverlay>` (see [[objects-game-enso-battle-overlay]]). `select_screen()` returns `BATTLE_SELECT` and `result_screen()` returns `BATTLE_RESULT`.

When the overlay script loads, the screen does the following:

- It drops the song's background and movie.
- It sets these player flags:
  - `hide_gauge`: no soul gauge.
  - `hide_ending_anim` and `skip_ending_anim`: no clear, full combo or fail animation, and none of their sounds or voice (the overlay plays its own finish).
  - `hide_score_counter`: the battle-power panel sits on the score cover instead.
  - `hide_judgment`: no judgment ring, flash or text; the damage number and the battle hit effect take their place.
  - `rainbow_arc`: hit notes fly on AI battle's angled arc, with no gauge hit effect.
  - `fade_arc`: the flying note fades out over its flight
- It swaps the lane cover for the battle's (`battle_1p_lane_cover`, red, or `battle_2p_lane_cover`, teal).
- It moves Don onto the battlefield (`place_chara_on_stage`), drawn full size at (330, 640).

The modifier panel has no auto row in battle select, and `get_player_modifiers` turns autoplay off unless `--auto` forces it.

The overlay also draws the lane cover's chest counter: the chest icon with a green badge counting this song's chests, which pops with a glow about 1.1 s after each drop; during the Maou event a cyan badge below counts white chests. `reset` passes the event flag.

Without the script, the mode plays as a normal 1P game.

### Damage

The rules live in `objects/game/battle_match.h`.

| Rule | Value |
|---|---|
| Base attack `A` | `battle_base_attack(bond)`. This uses the known wiki table points; levels between them are linear, and levels past 29 continue the 23→29 slope. |
| Bond level | From Hiroba (see [Progress](#progress)); `BATTLE_DEFAULT_BOND` (1) without it. |
| Good / OK hit | `floor(A * r)`, with `r` in [1, 1.2]. Small and big notes do the same damage. |
| Critical hit | Good hits only, with a 10% chance; it does double damage. |
| Miss | 0 damage |
| Drumroll / balloon hit | `ceil(D / 8)`, where `D` is a fresh hit roll |
| Special move | Fires at the cumulative note counts from the wiki table (Easy 30/80/…, Oni 100/250/…); after the 8th, the last step repeats. Ura uses the Oni row. Only OK-or-better note hits count, rolls do not, and the count starts again every song. |
| Special-move damage | `BATTLE_SKILL_ATTACKS * A` (20), the same for every move. It lands 1.3 s after the cut-in starts. |
| Which move | The [skill picker](#skill-picker)'s set slots in turn |
| Treasure chest | When a special move fires, there is a `BATTLE_CHEST_CHANCE` (0.5) chance that a brown chest drops. During the [Maou event](#maou-event) a white chest of orbs may drop instead (`BATTLE_ORB_CHEST_CHANCE`, 0.1, checked first), up to 3 per song. A song keeps at most `BATTLE_MAX_CHESTS` (3), one per chest slot on the result screen; the server rolls their stones. |
| Enemies | `BATTLE_FIELD_SIZE` (10) minor enemies stand on the field at once, each a random type of the stage's set (`BATTLE_ENEMIES`: 5, 5, 8, 7 and 6 kinds on stages 1, 3, 5, 7, 9). The oldest one takes the hits; a defeated one is replaced at once. HP is the base attack at the stage's opening bond level (1, 14, 29, 41, 53), doubled for the last one or two big kinds. |

### Stage and boss

Each song is fought on the furthest stage the player has opened. Once the stage 10 boss has fallen and the bond level is 65, the website can pick any opened stage instead (the EX stage only once it is open); picking the furthest one returns to following progress. There is no stage choice in the game itself. Without Hiroba progress it is stage 1. Even stages and the EX stage (`BATTLE_EX_STAGE`, 11) are boss stages (`battle_is_boss_stage`). On a boss stage:

- There are no minor enemies. Every hit, roll and special move damages the boss.
- The boss's HP and maximum come from Hiroba, which keeps them per player and stage (see [Progress](#progress)). Its HP carries across songs and credits. Only a song played to the end counts, so a song that is quit does not.
- The boss's intercept effects occasionally cover the notes; `update_battle` passes gogo time changes to the overlay (`set_gogo`) because each boss has separate normal and gogo patterns (see [[objects-game-enso-battle-overlay#boss-intercepts]]).
- The boss is not defeated mid-song. Once its HP reaches 0, hits still land until the song ends, and then it dies. The next song brings a fresh boss.
- Scylla, the Phoenix, the Dragon King and the Maou speak (boss defs with `voice` in `enso_stages.lua`): a line when the fight starts, one when a special move knocks them back, and a laugh after the song when they survive.


### Minor enemies

A note or roll hit defeats at most one enemy; damage beyond its remaining HP is lost. Only the special move's damage carries into the next enemies, so it can defeat several. Whether higher bond levels lift this cap is unknown.

Battle power, shown on the score cover, is all damage dealt (notes, rolls and special moves) divided by `BATTLE_POWER_DAMAGE` (500)

On a tracked play (Hiroba answered at battle select), the first time battle power passes the player's `best_power` the 自己ベスト更新 (new personal best) banner slides in over the power panel for about 2.5 s, once per song.

### Per-hit hook

```cpp
std::function<void(const Note&, Judgments)> Player::on_note_judged;
```

`Player::on_judgment` calls this hook after its own work for every judged note. `BattleGameScreen` sets it on each chart load (a restart rebuilds the player). Roll hits are counted from `JudgeCore::result().drumroll` each frame.

## BattleResultScreen

`select_screen()` returns `BATTLE_SELECT`, `run_failed()` returns `false` (no retry mini-game) and `allow_retry` is `false`. Normal scores are still saved, as in AI battle.

When `battle.song` holds a finished song and the skin has a `battle_result` script, the screen hands itself to a `BattleResultBoard` (`objects/result/battle_result_board.{h,cpp}`, the Lua class `BattleResultBoard`) in place of the score panel. The board waits for the fade in and then for the `POST /enso_battle` answer, at most 5 s (`BATTLE_ANSWER_TIMEOUT_MS`). Waiting here also means the next song select reads the boss HP that this song left. Without an answer (offline, a guest, autoplay) the board still shows battle power, kills or boss damage, with the boss HP worked out locally, but no exp gauge or reward panel.

After the last count-up the board plays one outcome, a jingle (it stops the result music) and Don's line: the EX boss beaten, the stage 10 boss beaten, another boss beaten, a new stage opened, or a new best battle power, in that order of priority. Nothing plays when none applies or without a Hiroba answer. Amitie's answer to it comes in the next story scene (boss and stage announcements). A boss win on the boss panel also plays a short win jingle.

The board takes the drum: Don skips to the end of the count-ups, and then leaves. Back quits the credit as on the normal result screen. The board also leaves by itself 10 s after the last count-up.
