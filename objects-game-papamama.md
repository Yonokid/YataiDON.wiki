The `PapamamaPopup` is the small notice shown for a `#PAPAMAMA` course, where a solo chart is played with both drums (the "papa-mama" mode). It is a [[libs-file-script|LuaScript]] wrapper with two calls and no C++ graphics; [[objects-game-player|Player]] owns it as an `optional<PapamamaPopup>`.

## Construction

```cpp
PapamamaPopup();
void update(double current_ms);
void draw();
```

The constructor loads the skin script `papamama` (class `Papamama`) and caches its `update` and `draw`. Both methods are no-ops when the skin has no such script.

## Use by Player

```cpp
void Player::allow_papamama() {
    const auto& courses = parser->metadata.course_data;
    auto it = courses.find(difficulty);
    if (it != courses.end() && it->second.papamama) {
        input_player = PlayerNum::ALL;
        papamama_popup.emplace();
    }
}
```

`papamama` is set by the TJA parser when the course contains `#PAPAMAMA`. When the flag is present the lane listens to every drum (`input_player = PlayerNum::ALL`) and the popup is created. `GameScreen::create_players()` and `PracticeGameScreen::create_players()` both call `allow_papamama()` on the player they just built.

`Player::update()` forwards the song clock to `update()`; `Player::draw_overlays()` calls `draw()` near the end of the lane pass, after the counters. The song select already flags these charts through the `papamama` Lua field on a song box, so the popup is only the in-game reminder.

## Lua contract

| Item      | Value                                 |
| --------- | ------------------------------------- |
| Script    | `Scripts/game/papamama.lua`           |
| Class     | `Papamama`                            |
| Functions | `update(current_ms)`, `draw()`        |
