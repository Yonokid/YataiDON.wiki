Two small classes handle the song label. `SongInfo` is the Lua-driven title / subtitle / song-number / genre plate
shown when a song starts; `SongNum` is a plain outlined "1/3"-style counter used outside gameplay.

## SongInfo

The skin owns the layout and the fade (`game/song_info.lua`, class `SongInfo`). C++ only resolves the genre colour and
forwards the update and the draw offset.

### Construction

```cpp
SongInfo(const std::string& song_name, const std::string& subtitle, bool show_subtitle, int genre, int song_num,
         const std::string& genre_label = "");
```

Calls `load("SongInfo", "song_info", song_name, show_subtitle ? subtitle : "", song_num, genre_label,
{r, g, b}, genre)`. `genre` is clamped to 0-8; genres 0-7 map to `GenreIndex(genre + 1)` and 8 to
`GenreIndex::DEFAULT`. The colour is the second entry of that genre in `DEFAULT_COLORS`, falling back to
`{101, 0, 82}`. `genre_label` is the localised genre name; `song_num` is normally `songs_played + 1`.

`subtitle` is passed as an empty string when `show_subtitle` is false, so the script simply draws no subtitle line.

### Methods

```cpp
void update(double current_ms);
void draw(float dx = 0.0f, float dy = 0.0f);
```

| Method   | Lua call                     | Notes                                              |
| -------- | ---------------------------- | -------------------------------------------------- |
| `update` | `SongInfo:update(current_ms)`| Advances the fade and any slide                     |
| `draw`   | `SongInfo:draw(dx, dy)`      | `dx`/`dy` move the whole block                      |

`(dx, dy)` exists for [[scenes-ai-battle|AIBattleScreen]], which places the label at the bottom right; the normal game
scenes call `draw()` and let the skin's own positions apply. A skin without `game/song_info.lua` draws nothing.

### Use

[[scenes-game|GameScreen]] builds it once in `on_screen_start()` from the session's localised title/subtitle and calls
`update()` every frame and `draw()` from the overlay pass. [[scenes-game-dan|DanGameScreen]] rebuilds it for each song
of the course instead.

## SongNum

A standalone C++ label, not a Lua object.

```cpp
SongNum() = default;
SongNum(int song_num);
void draw(float x, float y, float fade);
```

The constructor reads the `song_num` text config (`font_size`, `outline`, and the label as the format string, `{0}`
replaced by the number). The outline is red when `song_num` equals `config.limits.song_limit` (the last song of the
allowed set) and black otherwise. The public `width` and `height` let the caller centre it. `draw()` is a plain
`OutlinedText::draw()` with the given fade.

[[scenes-song-select|SongSelectScreen]] owns the only `SongNum` (`songs_played + 1`), so the gameplay scenes use the
Lua `SongInfo` for the same information.
