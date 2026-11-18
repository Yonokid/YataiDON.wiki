`BattleOverlay` is the [[scenes-enso-battle|battle mode]] HUD. It covers the battlefield, the enemies, the damage numbers, the kill and battle-power panels, the special-move gauge and the cut-in. It is a [[libs-file-script|LuaScript]] wrapper, and the skin's `game/enso_battle.lua` (class `EnsoBattleOverlay`) draws everything. When `loaded()` is false, `BattleGameScreen` plays a normal 1P game.

## Methods

| Method | Lua | Fed with |
|---|---|---|
| `reset(judge_x, judge_y, stage, orbs, best_power)` | `reset(judge_x, judge_y, stage, orbs, best_power)` | on screen start and every chart load; screen-pixel centre of the judge circle (`JudgePos`), the stage (1–11), whether the Maou event runs (the chest counter's orb badge) and the player's best battle power from Hiroba (-1 for untracked plays) |
| `pop_enemy(ms, kind)` | `pop_enemy(ms, kind)` | a new enemy joins the end of the field; `kind` indexes the stage's enemy list (see [Stages](#stages)); a boss stage whose boss is gone uses the stage before it. The field's first enemy is the target |
| `boss(ms, hp, hp_max)` | `boss(ms, hp, hp_max)` | a boss stage, on every chart load; `hp` is what the boss has left at the song's start. The script then draws the boss and its HP gauge instead of the enemy field and the kill counter |
| `hit(ms, damage, good, critical, kat, big)` | `hit(...)` | every OK-or-better note |
| `roll_hit(ms, damage)` | `roll_hit(ms, damage)` | every drumroll or balloon hit; each adds a small number to the roll swarm |
| `kill(ms, skill)` | `kill(ms, skill)` | the field's first enemy is defeated (`pop_enemy` follows); `skill` when the special move felled it. The script counts kills from these calls |
| `start_skill(ms, skill)` | `start_skill(ms, skill)` | the special move fires; `skill` is 1 (Spirit Saber) for now |
| `drop_chest(ms, orbs)` | `drop_chest(ms, orbs)` | a chest drops with this special move; `orbs` = a white chest of the Maou event |
| `set_gogo(ms, on)` | `set_gogo(ms, on)` | the player enters or leaves gogo time (drives the boss intercepts) |
| `song_end(ms, full_combo)` | `song_end(ms, full_combo)` | the chart has ended; the remaining enemies run away, and a boss with no HP left dies. Otherwise "バトル終了!" plays. `full_combo` (no BAD) swaps the banner for "フルコンボ!!" |
| `set_status(battle_power, skill_fill, boss_hp)` | `set_status(...)` | every frame; `skill_fill` is 0–1 and stays at 1 until the move lands |
| `draw_back(ms)` | `draw_back(ms)` | before Don and the lane |
| `draw_cutin(ms)` | `draw_cutin(ms)` | after Don, before the lane: the special-move cut-in covers the battlefield (and Don) but stays under the lane and HUD |
| `draw_front(ms)` | `draw_front(ms)` | after the lane |
