Online battle pairs two players over Hiroba and plays one chart as a section battle with the same rules as [[scenes-ai-battle|AI battle]]. The opponent's lane is a replay of their hits, arriving live over a WebSocket. Whoever wins more sections wins the match.

The mode appears on the entry screen as **Online Battle** when all of these hold:

- the client is online;
- libcurl was built with `wss` support;
- the skin has the `ai_section_result` script;
- the board's text (`entry_online_battle`) is not blank.

Guests and two-player credits can't use it.

| Screen | `Screens` | Base |
|---|---|---|
| `OnlineSongSelectScreen` | `ONLINE_SELECT` | [[scenes-song-select|SongSelectScreen]] |
| `OnlineGameScreen` | `ONLINE_GAME` | [[scenes-section-battle|SectionBattleGame]] |
| `OnlineResultScreen` | `ONLINE_RESULT` | [[scenes-result|ResultScreen]] |

Source: `src/scenes/online_battle.{h,cpp}`. One match's state (the socket, the opponent's profile, the shared songs, incoming inputs) lives in that file and carries over from select through game to result.

## Flow

1. **Search.** Select connects to `/online/ws` and sends every chart hash in the local library. The screen is dimmed with `online_searching` until a match is made.
2. **Match.** Hiroba pairs the player with whoever has waited longest and owns at least one chart they have. That player hosts.
3. **Song.** The host browses as usual, and may hand the pick to the opponent with the **Opponent Picks** box (`online_pass_folder`, collection `ONLINE_PASS`): the two swap roles, and the new picker can hand it back the same way. Below, "host" means whoever is picking. A **Shared Songs** folder (`online_shared_folder`, collection `ONLINE_SHARED`) holds the songs both players own. Picking a chart the opponent lacks plays `kat` and returns to browsing. The guest can't browse; it watches the host instead (see [Guest view](#guest-view)), with `online_choosing` shown above it. When the host's song arrives, the guest downloads it if it is an online-songs stub, then goes to the game. Autoplay is always off in this mode.
4. **Start.** Each game screen reports it has loaded and holds its clock until Hiroba's start time (2 s after both have loaded). Both songs then begin together. With the `ai_wait_loading_card` screen option, the report waits until the loading card is gone (`loading_card_up()`). Otherwise the card's own hold would pause the chart again after the start.

Skins draw the arena and the result board on `ONLINE_GAME` and `ONLINE_RESULT` the same way as on `AI_GAME` and `AI_RESULT`. YataiDONNijiiro does this with `AIB.screen()` in `global/ai_battle.lua`, which reports the online screens under the AI names.
5. **Play.** Each side sends new hits on the frame they happen, together with how far its chart has played. When there are no hits, it sends that progress every 50 ms. Hits are in chart time and both charts run in step, so audio offsets cancel out. An opponent's hit arrives about half the ping late, so the opponent's sounds are muted (`AudioEngine::mute_player_sounds`, which drops everything played in their `PlayerSoundScope`) and only their lane shows their hits. The screen also turns off 2P audio (`two_player_audio()` is false), so your own hitsounds play centred instead of panned to your side. The opponent's lane replays them, see [Live replay](#live-replay).
6. **Finish.** When the last section closes, the client sends its section count with its full input log and judge params. The result screen shows the section board. Its Kat button cycles three pages: the section summary, the per-section detail, and both players' score panels laid out like a 2P result.

There is no select timer, pause menu, restart or mode switch. Instead, a host who chooses for 60 s without any input (keys, drum, touch or gamepad, from `get_last_input_ms()`) leaves the match and returns to entry; the guest then searches again. The back key in the game leaves the match, which is a forfeit. If the opponent leaves before the start, the game returns to select. During the song their lane stops and `online_opponent_left` is shown. In select the search starts over.

## Guest view

The host sends its song select to the guest as `view` messages, and only metadata, never files, so the guest sees boxes for songs it doesn't own. Each frame sends only what changed:

- `list`: every box the host's navigator holds, in order, once its list settles (a folder opened or closed, loading finished). Each box carries its kind (`song`, `folder`, `back`), name, genre, texture, collection, explanation and resolved colours. Songs add titles and subtitles in every language, genre, BPM, course levels and branching, and the five chart hashes. Folders add `tja_count`. When a folder is open inline, the list also carries that `folder` box and the range of its songs (`first`, `count`).
- `cursor`: the box under the host's cursor.
- `close`: the host's open folder started closing.
- `diff`: the host's difficulty cursor while choosing one (a `Difficulty` value), or `diff_closed` when it backs out.

The guest builds stand-in boxes from the list (`Navigator::show_remote`), with paths that point nowhere, so folder images and song previews stay off. Scores come from the hashes, so the guest's own crowns show on charts it has played. Cursor moves scroll the guest's wheel the short way round, and `diff` opens difficulty select on the current song and walks its cursor there, switching to Ura when needed. The host sends an opened folder's list as soon as its frame starts opening its sides. The guest rebuilds the folder around that range and plays the opening itself: the frame pops in, the songs fade in, and the sides open. When the host starts closing a folder it sends `close`, and the guest runs the normal inline close (songs fade, sides shut, the folder box returns, the frame pops out). The host's next list then replaces the guest's without cutting the pop-out short. Side menus (modifiers, subdifficulty, neiro, search) are not mirrored. `Navigator::end_remote` drops the stand-ins when the guest leaves select or searches again.

## Live replay

The opponent's `Player` runs `start_live_replay()` and receives hits through `append_replay(log, through_ms)`. Hits are sent in chart time minus the sender's `start_delay`, and the receiver adds its own, so different delay settings still line up. Both charts also resume from the same chart position (`shared_start_ms()`, built from the chart's offset and first note only), so a player's audio offset moves only their own audio and both lanes run in step. Audio offsets above 1 s start that player's song slightly late.

A replayed hit is judged at its own timestamp, so a hit that arrives late is judged the same as on the sender's screen. Its notes are only auto-missed up to `through_ms`: past that point they stay unjudged until the hits that cover them arrive. Notes still spawn and scroll on the local clock, so the lane moves smoothly while judging waits. When the opponent leaves, `end_live_replay()` lifts the limit.

The opponent's lane runs behind the local clock by `Player::view_lag_ms`, so their hits land on the judge circle. The screen sets it from the largest gap seen between its own chart position and `through_ms`, plus 30 ms, up to 1 s, and moves toward it by at most 2 ms per frame. Sections close only once the lagged lane is past them.

`opponent_through_ms()` holds back each section's close until the opponent's progress has passed it too. Both clients then score every section from the same hits. If the song ends while the opponent's stream is still behind, the match settles on what has arrived, so the finish is always sent.

## Server

Hiroba keeps the lobby in memory (`lib/online_battle_logic.py`, single worker) and records each decided match in `online_battles`. Each match stores both input logs and judge params. A tied section counts for neither player. When both sides finish, whoever won more sections wins. Equal section counts go to the higher total score, and equal scores are a draw with no winner. Claims that don't add up are recorded without a winner. A side that leaves before finishing forfeits to the side that finishes. After each recorded match both players are checked for the online battle titles (unlock types `online_wins` and `online_win_streak`, the 挑戦状 titles). A loss or a draw ends a win streak.

Messages are JSON text frames:

| Direction | Message |
|---|---|
| client → server | `hello {hashes}` |
| server → client | `waiting`; `matched {host, opponent}`, the host also gets `shared` |
| host → server → guest | `view {list?, cursor?, diff? \| diff_closed?, close?}`, until the song is picked |
| host → server | `pass`, until the song is picked |
| server → guest | `pick {shared}`: the guest is now the host |
| host → server → guest | `song {hash, difficulty}` |
| client → server | `loaded`; then server → both `start {in_ms}` |
| client → server → opponent | `inputs {log: [[ms, type]…], through_ms}` |
| client → server | `finish {sections_won, sections_total, score, input_log, judge_params}` |
| server → client | `opponent_left`, `result {winner}` |

The router logs every event except the `inputs` relay to the admin log, prefixed `online:`. That covers connects, disconnects with their close code, rejected handshakes, queueing with the chart count, each message in both directions, bad messages and recorded results. Players are named by username, never by access code.

## Don medals

A song played to the end in an online battle pays double [[scenes-reward-shop|Don medals]], bonuses included, up to the medal cap. `OnlineGameScreen::is_online_battle()` makes the `/medals` claim carry `online_battle=true`. A match left early pays nothing for the side that left.

## Skin text

| Key | Shown |
|---|---|
| `entry_online_battle`, `entry_online_battle_desc` | Entry board and its description |
| `online_shared_folder` | The host's shared songs folder |
| `online_pass_folder` | The box that hands the pick to the opponent |
| `online_searching` | Select, while searching |
| `online_choosing` | Select, guest waiting for the host's song |
| `online_opponent_left` | Game, after the opponent left |

The game and result art are the AI battle's (`Scripts/game/ai_battle.lua`, `ai_section_result`).
