The two-player game screen plays one song on two lanes, each with its own chart and difficulty. It shares the `"game"` skin and the whole [[scenes-game|GameScreen]] machinery — clock, hit sounds, background, transitions — and only differs in how the chart is parsed, how the lanes are built and where it exits.

## Game2PScreen

Inherits from `GameScreen`. Constructed with `"game"`.

### Members

| Member | Type | Description |
|---|---|---|
| `parser_2p` | `optional<SongParser>` | P2's own parse of the chart |
| `players[0]` | `Player` | P1, `is_2p = false` |
| `players[1]` | `Player` | P2, `is_2p = true` |

### Lifecycle

```cpp
Game2PScreen();
bool two_player_audio() const override; // true
PlayerNum scene_player_num() const override; // TWO_PLAYER
void initialize_chart(const fs::path& song) override;
void release_chart_resources() override;
std::optional<Screens> update() override;
```

`two_player_audio()` returns `true`, so the base `Screen::on_screen_start()` switches the audio system to two-player mode before anything is loaded.

### Chart

```cpp
void initialize_chart(const fs::path& song) override;
```

The chart is parsed twice, once per seat (`SongParser(song, delay, PlayerNum::P1)` and `…::P2`), so each player can be on a different difficulty or even a different chart variant. The audio is loaded synchronously (`AudioLoadMode::Sync`) and both seats' localised titles are written into `SessionData`.

Kusudama notes are shared: the screen intersects the kusudama hit times of both difficulties and passes the intersection to both players as `Modifiers::shared_kusudamas`, so a kusudama that only one lane has plays as a balloon. Each player's `kusudama_partner` points at the other, and `set_players_audio_end()` gives both the same audio end time.

`release_chart_resources()` drops `parser_2p` when the song is unloaded.

### Update

```cpp
std::optional<Screens> update() override;
```

The loop mirrors the single-player one but advances both players through the shared `update_gameplay()`:

1. `Screen::update()`, the clock, the opening transition and gameplay.
2. The result transition; it returns `result_screen()` (`Screens::RESULT_2P`) when the slide has finished and the transition voice is over.
3. `end_song()` once the clock passes the later of the two end times, with the background notification disabled so the ending does not fire per-lane effects twice.
4. The restart, back (`select_screen()`, i.e. `Screens::SONG_SELECT_2P`) and pause keys.

The skip row is not driven here — `update_skip()` is only called by the single-player, dan and AI loops.

`restart_player_num()` is `PlayerNum::P1`, so a restart re-reads P1's selected song.

### Draw

`draw()` is inherited: movie or background back layer, both lanes (P1 at 184 × `screen_scale`, P2 at `SC::GAME_P2_Y`), the shared kusudama over both lanes, the background fore layer and the overlay.

### Subclasses

- [[scenes-waiwai|WaiwaiGameScreen]] adds the shared waiwai gauge, stage characters and synchro art.
- [[scenes-ai-battle|AIGameScreen]] turns the second lane into an AI opponent and replaces the drawing with the battle overlay.
