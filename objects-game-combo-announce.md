The `ComboAnnounce` is the milestone graphic plus voice clip that plays when the combo reaches a multiple of 100. [[objects-game-player|Player]] owns it as an `optional<ComboAnnounce>` and replaces it at every new milestone.

## Construction

```cpp
ComboAnnounce(int combo, double current_ms, PlayerNum player_num);
```

| Parameter    | Description                                     |
| ------------ | ----------------------------------------------- |
| `combo`      | The milestone being announced (100, 200, ...)   |
| `current_ms` | Song time at creation, stored as the wait start |
| `player_num` | Selects the `1p` / `2p` voice clip              |

Takes animation `65` (`FadeAnimation`, started immediately; a wrong type throws) and loads the skin script `combo_announce` (class `ComboAnnounce`) with `combo` and the `PlayerNum` as an integer. Everything is created inside a `PlayerSoundScope` so the voice plays on the right player's audio bus.

## Members

| Member         | Type                      | Description                              |
| -------------- | ------------------------- | ---------------------------------------- |
| `player_num`   | `PlayerNum`               | Audio bus / voice clip selection         |
| `combo`        | `int`                     | Milestone value                          |
| `wait`         | `double`                  | `current_ms` at creation                 |
| `fade`         | `FadeAnimation*`          | Fade in, then out                        |
| `audio_played` | `bool`                    | Voice already triggered                  |
| `is_finished`  | `bool` (public)           | Fade-out started; the graphic is leaving |
| `fn_draw`      | `sol::protected_function` | Script `draw`                            |

## Methods

```cpp
void update(double current_ms);
void draw(float y);
```

`update()` holds the graphic for 1666.67 ms (100 frames at 60 fps) from `wait`, then starts the fade and sets `is_finished`. It advances the fade and, once, plays `combo_<combo>_<n>p` through `audio.play_player_sound(..., VolumePreset::VOICE)` when the skin has that sound and `combo >= 100`.

`draw(y)` returns early for `combo == 0` or after the fade-out has finished, computes `fade_value` (`1 - fade` while showing, `fade` while leaving) and calls:

```lua
function ComboAnnounce:draw(y, fade_value)
```

Without a script it draws nothing — the C++ side has no textures for this object.

## Use by Player

```cpp
if (combo % 100 == 0) {
    combo_announce = ComboAnnounce(combo, current_ms, player_num);
}
```

in `Player::on_note_correct()`, only for note types below `BALLOON_HEAD`. `Player::update()` advances it every frame and `Player::draw_overlays()` draws it at `y + game_combo_announce_p2_y_offset * is_2p`, after the combo digits and before the lane badges.

## Lua contract

| Item      | Value                                            |
| --------- | ------------------------------------------------ |
| Script    | `Scripts/game/combo_announce.lua`                |
| Class     | `ComboAnnounce`                                  |
| Functions | `new(combo, player_num)`, `draw(y, fade_value)`  |
| Sounds    | `combo_<combo>_1p`, `combo_<combo>_2p`           |
