The settings screen edits the config with the drum: general options, nameplate, keybinds, controller, audio, video and the account access codes. It is reached from the [[scenes-entry|entry]] screen's mode carousel and returns there.

It uses the skin name `"settings"`. The boxes and options come from `settings_template.json`, read from the skin's `Graphics` folder (or the first ancestor skin that has one); see [[objects-settings-settings-box-manager|SettingsBoxManager]].

## SettingsScreen

Inherits from `Screen`. Constructed with `"settings"`.

### Members

| Member | Type | Description |
|---|---|---|
| `box_manager` | `unique_ptr<SettingsBoxManager>` | All boxes and options |
| `indicator` | `optional<Indicator>` | Input prompt |
| `coin_overlay`, `allnet_indicator` | optional objects | HUD |
| `accounts_on_entry` | `array<AccountOnEntry, 2>` | Access code and username per seat when the screen opened |
| `assets_on_entry` | `optional<SettingsAssetState>` | Skin, language, audio and volume settings when the screen opened |
| `t_background`, `t_footer` | `TextureObject*` | `background/background` and `background/footer` |

`SettingsAssetState` compares the current config against the values captured on entry (`needs_reload()`): a changed skin path, language, `AudioConfig` or `VolumeConfig` means the skin has to be reloaded on exit.

### Lifecycle

```cpp
SettingsScreen();
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base and fails loudly when there is no config (`screen_init = false` and a thrown exception, so the base class falls back). It locates `settings_template.json`, builds `SettingsBoxManager` from it (logging and rethrowing on a parse failure), creates the indicator and HUD objects, snapshots the accounts and the reload-relevant settings, shows the cursor (the access-code fields reveal on hover), resolves the two background textures, starts `bgm` and marks the screen initialised.

`on_screen_end()` saves the config and both seats' `PlayerData`, hides the cursor, and pushes a changed username with `network.update_username()` only when the seat's access code did not change — a switched account is not an edit and must not overwrite the server's newer name. It then clears every object and, if `assets_on_entry->needs_reload()` is true, drops the other screens, resets the global navigator, unloads and reloads the skin and rebuilds the screens. Finally it calls the base.

### Input

```cpp
std::optional<Screens> handle_input();
```

| Input | Action |
|---|---|
| back key, while not editing a text field | leave to `Screens::ENTRY` |
| F1 | leave to `Screens::INPUT_CALI` |
| F3 | leave to `Screens::INPUT_TEST` |
| left kat, or menu-left while not typing | `box_manager->move_left()` |
| right kat, or menu-right while not typing | `box_manager->move_right()` |
| don, or confirm while not typing | `box_manager->select_box()`; a `true` result leaves to `Screens::ENTRY` |
| touch (touch mode `SCREEN`), while not typing | `take_touch_pointer()` converted to world space and passed to `box_manager->touch()`; a `true` result leaves to `Screens::ENTRY` |

### Update

```cpp
std::optional<Screens> update() override;
```

`Screen::update()`, the all-net icon, the indicator, then `box_manager->update()`. A queued screen change (`pending_screen_change()`, e.g. the calibration entry) leaves through `on_screen_end()`. Any frame in which a text field was or is being edited clears the input buffers and returns early, so the Return or Escape that ended the edit cannot also reopen it or leave the screen. Otherwise input is handled.

### Draw

```cpp
void draw() override;
```

Draws `background/background`, the box manager, `background/footer`, the indicator (`draw_on("song_select")`), the coin overlay and the all-net icon.
