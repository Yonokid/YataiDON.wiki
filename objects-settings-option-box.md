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
| `keys/` | `exit_key`, `fullscreen_key`, `borderless_key`, `back_key`, `restart_key` |
| `keys_1p/`, `keys_2p/`, `gamepad_1p/`, `gamepad_2p/` | `left_kat`, `left_don`, `right_don`, `right_kat` |
| `audio/` | `device_type`, `device`, `sample_rate`, `buffer_size` |
| `volume/` | `sound`, `music`, `voice`, `hitsound`, `attract_mode` |
| `video/` | `fullscreen`, `borderless`, `target_fps`, `vsync`, `song_videos` |

`nameplate_*` paths point at the `scores_manager` player-data cache, not at `Config`, so name and title edits are stored in `scores.db`.

## BaseOptionBox

```cpp
BaseOptionBox(const std::string& name, const std::string& description, const std::string& path);
```

Stores the localised name and description, resolves `config_ref`, and loads `background/overlay`, `background/title`, `background/title_highlight`, `option/button_on` and `option/button_off`. The description is word-wrapped at `790 * tex.screen_scale`; `draw_base()` draws the overlay at 0.70 scale, the title (highlighted when `is_highlighted`), the name centred on the title, and the description in black at `(450, 270) * scale`.

Subclasses override `confirm()`, `update()`, `move_left()`, `move_right()`, `tap()` and `draw()`.

```cpp
virtual OptionTap tap(Vec2 world);   // None, Handled, Select
float value_center_x() const;        // centre of button_on slot 2
```

```cpp
virtual bool scroll(float dy);       // touch drag while editing; true when used
```

`tap()` is the touch hit test. The base returns `Select` (toggle editing, like a confirm press) on `button_on` slot 2, the value button. `texture_hit()` in the header tests a point against one texture slot. `needs_text_input()` / `text_input_value()` are only meaningful for free-form strings.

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
| `AudioOffsetOptionBox` | `int` ms | picks a button; ±1 while editing the offset | edits / applies the offset or opens calibration |

**ValueDropdown** is the touch picker for options with a fixed list. `show()` builds one label per value and opens under the value button: rows are 50 px, as wide as the widest label plus padding (at least the button, clamped to the screen), and as many rows as fit above y = 585 (scaled), with the rest reached by `scroll_by()`. It opens scrolled so the current value is centred, and `reveal()` keeps the current value in view when the drum moves it. It is drawn in the overlay pass: a cream panel, the current row in orange, labels squeezed to fit, clipped with a scissor rectangle and outlined in brown.

Touch: tapping the value button of an **Int** or **Str** with a `values` list, or of an **Account**, opens its dropdown and highlights the option. Tapping a row picks and writes that value; any other tap closes it without a change. Account rows are usernames (the code when empty), leaving out the other seat's account. Confirming from the drum also closes it, since an option that stops being highlighted closes its dropdown. **Bool** writes the tapped side directly (slot 0 = false, slot 1 = true). **AudioOffset** goes straight to editing the value from the offset button (a second tap saves) and opens calibration straight from the `Calibrate` button. **Account** toggles the access code reveal when the code box is tapped. Every other type uses the base value button.

**Bool** shows the false label on the left button and the true label on the right; the active side uses `button_on`. **Int** and free-form **Str** re-read the config while they are not highlighted, so engine-side corrections (for example a rejected refresh rate) are reflected. **Float** has no clamp; it is used for the volume fields.

**StrOptionBox** with no `values` list is a free-form field: while highlighted it polls `poll_text_edit()`, confirms on Enter (Don also confirms on Android/iOS), cancels back to the stored value on Escape, and registers its rectangle with `ime_ui_set_field()`.

**KeybindOptionBox** stores a single key; **KeyBindControllerOptionBox** stores the raw button number and arms capture one frame late, so the press that opened the box is not bound. Both clear `is_highlighted` after capture and play `don`.

**AccountOptionBox** builds its account list from `scores_manager.get_player_ids()`, inserts the current code when missing and skips the other slot's code, so the two seats cannot share one account. Confirming saves the old slot data, writes the new code, reloads `player_1_data` / `player_2_data` and clears `global_data.card.overridden`. Its preview character and nameplate are loaded on first draw and released when the option is off screen; the access code is drawn as `********` unless the mouse hovers over the box or a tap revealed it; the reveal resets when the account changes or the option leaves the screen.

**AudioOffsetOptionBox** has two buttons: the offset value and `Calibrate`. Entering the option picks a button with left/right (`offset_highlighted`, flickering). Confirming the offset starts `editing_value`: the button stays lit, left/right change the value by 1 ms, and the next confirm writes `general/audio_offset` and leaves the option. Confirming `Calibrate` sets `wants_screen_change` and `pending_screen = Screens::INPUT_CALI`, which the box manager picks up. `value_center_x()` is the offset button's centre, so taps while editing step around it.

## Related

- [[objects-settings-settings-box|SettingsBox]] creates and owns these controls.
- [[libs-file-config|Config]] holds the fields they write.
- [[scenes-input-cali|Input calibration]] is the screen the audio offset option opens.
