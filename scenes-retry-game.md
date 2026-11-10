The retry screen is the revive mini-game offered after a failed run: the player drums a fixed number of don hits in time and either restarts the song or ends the credit. It is entered from [[scenes-result|ResultScreen]] when `retry_pending()` is true and the skin has a `retry_game` script.

It uses the skin name `"retry_game"`; the scene is `RetryGameScene` (`objects/result/retry_game.h`).

## RetryGameScreen

Inherits from `Screen`. Constructed with `"retry_game"`.

### Members

| Member | Type | Description |
|---|---|---|
| `scene` | `optional<RetryGameScene>` | The skin-side mini-game, created with the seat and the hit target |
| `chara` | `unique_ptr<Chara3D>` | The seat's model, animated by the scene's phase |
| `chara_phase` | `string` | Last phase seen: `wait`, `count`, `success`, `failure` |
| `chara_target`, `chara_progress` | `float` | Animation progress target and current value |
| `last_ms` | `double` | Previous frame, for the progress interpolation |
| `allnet_indicator`, `coin_overlay` | objects | HUD |

`needed_hits` is 30.

### Lifecycle

```cpp
RetryGameScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
Screens select_screen() const; // protected, virtual: SONG_SELECT
```

`on_screen_start()` calls the base and creates `RetryGameScene(seat, needed_hits)`. It builds the seat's model with its colours and face, applies the skin's 3D rotation (`tex.chara_3d_config`), sets the frozen `DON_FUKKATU_LOOP` animation and resets the phase and progress.

`on_screen_end()` drops the scene and the model, then calls the base.

`select_screen()` is the exit used on success and on a failed revive; [[scenes-waiwai|WaiwaiRetryGameScreen]] overrides it with `Screens::WAIWAI_SONG_SELECT`.

### Update

```cpp
std::optional<Screens> update() override;
```

1. `Screen::update()`, then the all-net icon.
2. Every don press (left and right counted separately) calls `scene->hit()` and plays `don`; while the scene is in its `count` phase each hit also raises `chara_target` by 0.5.
3. `scene->update(now)`.
4. A phase change sets the model animation: `success` → `DON_FULL_GAGE`, `failure` → `DON_MISS_NORMAL`, and unfreezes it. During `count` the animation progress eases towards the target.
5. When the scene finishes it submits the result with `network.submit_revive_result()` for the seat's access code. Success returns `select_screen()`; failure resets the session and either ends the credit through `end_or_game_over(begin_total_result())` when the song limit is reached, or returns `select_screen()` with `global_data.returned_from_result` set.

### Draw

```cpp
void draw() override;
```

`scene->draw_back()`, the model at `scene->chara_pos()` when the scene provides one, `scene->draw_front()`, then the coin overlay and all-net icon. The mini-game art and its timing are the skin's Lua.
