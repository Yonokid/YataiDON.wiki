The `PauseMenu` is the pause overlay of the normal game screens (1P, 2P, tutorial). The back key opens it; C++ keeps the state and the skin's `game/pause_menu.lua` draws it.

- Rows: Resume, Restart, Quit (to `select_screen()`). Kat steps, don confirms, the back key resumes.
- While open the gameplay update is skipped, so drums cannot hit notes.
- Opening it sets `GameScreen::pause_used`; that run's score is neither saved nor submitted. Restarting clears the flag.
- Skin: a full-screen black tint, then the `entry/afk/panel` panel expanding horizontally from its centre (scissor) with `settings/box/box` rows and `box_highlight` for the selection. Texts: `pause_menu_*` in `text_config.json`.
- Mouse/touch hit-testing is not implemented; touch drums act as don/kat.
