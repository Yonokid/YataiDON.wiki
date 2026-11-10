Option boxes are the individual controls inside a [[objects-settings-settings-box|SettingsBox]]. Each one binds to a config field through a `ConfigRef`, draws a shared title/description frame and adds its own value widget. `settings_box.cpp` builds them from the template's `type` string.

## ConfigRef

```cpp
struct ConfigRef {
    std::variant<bool*, int*, float*, std::string*, std::vector<int>*, fs::path*> ptr;
    bool get_bool() const;  int get_int() const;  float get_float() const;
    std::vector<int> get_vec() const;  std::string get_str() const;
    void set_bool(bool);  void set_int(int);  void set_float(float);
    void set_vec(const std::vector<int>&);  void set_str(const std::string&);
    bool is_bool() const;  bool is_int() const;  bool is_float() const;
    bool is_vec() const;   bool is_str() const;
};
```

`get_config_ref(path)` maps a template path to the live field. Unknown paths throw. Supported paths:

| Group | Paths |
|---|---|
| `general/` | `fps_counter`, `audio_offset`, `visual_offset`, `language`, `song_timer`, `judge_counter`, `show_timing_offset`, `practice_mode_bar_delay`, `log_level`, `score_method`, `display_bpm`, `touch_input`, `touch_drum_size` |
| `limits/` | `timer_frozen`, `song_limit`, `practice_time_limit` |
| `paths/` | `skin` |
| `network/` | `online_play`, `access_code_1`, `access_code_2`, `sync_scores`, `guest_mode` |
| `nameplate_1p/`, `nameplate_2p/` | `name`, `title`, `title_bg`, `dan`, `gold`, `rainbow` |
| `keys/` | `exit_key`, `fullscreen_key`, `borderless_key`, `pause_key`, `back_key`, `restart_key` |
| `keys_1p/`, `keys_2p/`, `gamepad_1p/`, `gamepad_2p/` | `left_kat`, `left_don`, `right_don`, `right_kat` |
| `audio/` | `device_type`, `device`, `sample_rate`, `buffer_size` |
| `volume/` | `sound`, `music`, `voice`, `hitsound`, `attract_mode` |
| `video/` | `fullscreen`, `borderless`, `target_fps`, `vsync` |

`nameplate_*` paths point at the `scores_manager` player-data cache, not at `Config`, so name and title edits are stored in `scores.db`.

## BaseOptionBox

```cpp
BaseOptionBox(const std::string& name, const std::string& description, const std::string& path);
```

Stores the localised name and description, resolves `config_ref`, and loads `background/overlay`, `background/title`, `background/title_highlight`, `option/button_on` and `option/button_off`. The description is word-wrapped at `790 * tex.screen_scale`; `draw_base()` draws the overlay at 0.70 scale, the title (highlighted when `is_highlighted`), the name centred on the title, and the description in black at `(450, 270) * scale`.

Subclasses override `confirm()`, `update()`, `move_left()`, `move_right()` and `draw()`. `needs_text_input()` / `text_input_value()` are only meaningful for free-form strings.

## Controls

| Class | Value | Left / right | Confirm |
|---|---|---|---|
| `BoolOptionBox` | `bool` | left = false, right = true | writes the value |
| `IntOptionBox` | `int` | steps through `values` (keys parsed as int, sorted) or ±1 | writes the value |
| `FloatOptionBox` | `float` | ±0.01 with rounding, shown as a percentage | writes the value |
| `StrOptionBox` | `string` | steps through `values` when a list exists | writes the value |
| `KeybindOptionBox` | `int` or `vector<int>` | — | captures the next key |
| `KeyBindControllerOptionBox` | `int` or `vector<int>` | — | captures the next gamepad button |
| `AccountOptionBox` | access code | steps through saved accounts | switches the slot's account |
| `AudioOffsetOptionBox` | `int` ms | left decrements, right moves focus | applies or opens calibration |

**Bool** shows the false label on the left button and the true label on the right; the active side uses `button_on`. **Int** and free-form **Str** re-read the config while they are not highlighted, so engine-side corrections (for example a rejected refresh rate) are reflected. **Float** has no clamp; it is used for the volume fields.

**StrOptionBox** with no `values` list is a free-form field: while highlighted it polls `poll_text_edit()`, confirms on Enter (Don also confirms on Android/iOS), cancels back to the stored value on Escape, and registers its rectangle with `ime_ui_set_field()`.

**KeybindOptionBox** stores a single key; **KeyBindControllerOptionBox** stores the raw button number and arms capture one frame late, so the press that opened the box is not bound. Both clear `is_highlighted` after capture and play `don`.

**AccountOptionBox** builds its account list from `scores_manager.get_player_ids()`, inserts the current code when missing and skips the other slot's code, so the two seats cannot share one account. Confirming saves the old slot data, writes the new code, reloads `player_1_data` / `player_2_data` and clears `global_data.card_override`. Its preview character and nameplate are loaded on first draw and released when the option is off screen; the access code is drawn as `********` until the mouse hovers over the box.

**AudioOffsetOptionBox** has two buttons: the offset value and `Calibrate`. `offset_highlighted` starts on the offset. Confirm while entering does nothing; confirm on the offset writes `general/audio_offset`, confirm on calibrate sets `wants_screen_change` and `pending_screen = Screens::INPUT_CALI`, which the box manager picks up.

## Related

- [[objects-settings-settings-box|SettingsBox]] creates and owns these controls.
- [[libs-file-config|Config]] holds the fields they write.
- [[scenes-input-cali|Input calibration]] is the screen the audio offset option opens.
