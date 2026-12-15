**[Home](Home)**

---

**Getting started**
- [Configuration](Configuration)
- [box.def format](Box-Def-Format)
- [Linux](Building-Linux)
- [macOS](Building-macOS)
- [Windows (MSYS2 MinGW64)](Building-Windows-MSYS2)
- [Windows (MSVC)](Building-Windows-MSVC)
- [Android](Building-Android)
- [iOS](Building-iOS)
- [Web (Emscripten)](Building-Web)

---

**Skinning**
- [File Structure](Skinning-File-Structure)
- [Graphics](Skinning-Graphics)
- [Animations](Skinning-Animations)
- [Skin Config](Skinning-Skin-Config)
- [Skin Options](Skinning-Skin-Options)
- [Sounds](Skinning-Sounds)
- [Lua Scripting](Skinning-Lua-Scripting)
- [Debug Menu](Skinning-Debug-Menu)

---

**[Source Code](Source-Architecture)**
- [Architecture](Source-Architecture)
- [Entry Point](Source-Entry-Point)
- [Platform layer](libs-platform)

**libs**
- [audio](libs-audio)
- [encoding](libs-encoding)
- [gfx](libs-gfx)
- [gfx/font](libs-gfx-font)
- [gfx/image](libs-gfx-image)
- [gfx/text](libs-gfx-text)
- [gfx/texture](libs-gfx-texture)
- [global_data](libs-global-data)
- [judge](libs-judge)
- [input](libs-input)
- [input/ime_ui](libs-input-ime)
- [math/animation](libs-math-animation)
- [math/hashing](libs-math-hashing)
- [network](libs-network)
- [online_songs](libs-online-songs)
- [updater](libs-updater)
- [screen](libs-screen)
- [skin_config](libs-skin-config)
- [song_library](libs-song-library)
- [video](libs-video)
- [video/webcam](libs-video-webcam)

**libs/file**
- [config](libs-file-config)
- [filesystem](libs-file-filesystem)
- [logging](libs-file-logging)
- [scores](libs-file-scores)
- [script](libs-file-script)

**libs/parsers**
- [song_parser](libs-parsers-song-parser)
- [tja](libs-parsers-tja)
- [osu](libs-parsers-osu)

**libs/optional**
- [fumen](libs-optional-fumen)
- [card_reader](libs-optional-card-reader)
- [discord_rpc](libs-optional-discord-rpc)
- [gen3](libs-optional-gen3)
- [gen4](libs-optional-gen4)
- [nub](libs-optional-nub)

**objects**
- [enums](objects-enums)

**objects/game**
- [player](objects-game-player)
- [background](objects-game-background)
- [gauge](objects-game-gauge)
- [judgment](objects-game-judgment)
- [combo](objects-game-combo)
- [branch_indicator](objects-game-branch-indicator)
- [ending_animations](objects-game-ending-animations)
- [gogo_time](objects-game-gogo-time)
- [fireworks](objects-game-fireworks)
- [song_info](objects-game-song-info)
- [transition](objects-game-transition)
- [result_transition](objects-game-result-transition)
- [judge_counter](objects-game-judge-counter)
- [score_counter](objects-game-score-counter)
- [score_counter_animation](objects-game-score-counter-animation)
- [balloon_counter](objects-game-balloon-counter)
- [drumroll_counter](objects-game-drumroll-counter)
- [kusudama_counter](objects-game-kusudama-counter)
- [drum_hit_effect](objects-game-drum-hit-effect)
- [lane_hit_effect](objects-game-lane-hit-effect)
- [gauge_hit_effect](objects-game-gauge-hit-effect)
- [combo_announce](objects-game-combo-announce)
- [note_arc](objects-game-note-arc)
- [ai_battle_overlay](objects-game-ai-battle-overlay)
- [enso_battle_overlay](objects-game-enso-battle-overlay)
- [practice_menu](objects-game-practice-menu)
- [pause_menu](objects-game-pause-menu)
- [tutorial_overlay](objects-game-tutorial-overlay)
- [papamama](objects-game-papamama)
- [dan_game_lua](objects-game-dan-game-lua)
- [dan_between](objects-game-dan-between)
- [exam_caption](objects-game-exam-caption)

**objects/global**
- [allnet_indicator](objects-global-allnet-indicator)
- [chara_3d](objects-global-chara-3d)
- [coin_overlay](objects-global-coin-overlay)
- [debug_menu](objects-global-debug-menu)
- [entry_overlay](objects-global-entry-overlay)
- [fps_counter](objects-global-fps-counter)
- [indicator](objects-global-indicator)
- [kinotake_indicator](objects-global-kinotake-indicator)
- [nameplate](objects-global-nameplate)
- [network_msg](objects-global-network-msg)
- [toast](objects-global-toast)
- [practice_timer](objects-global-practice-timer)
- [timer](objects-global-timer)

**objects/title**
- [attract_scene](objects-title-attract-scene)
- [attract_announce](objects-title-attract-announce)
- [tournament_attract](objects-title-tournament-attract)
- [warning_screen](objects-title-warning-screen)

**objects/entry**
- [box](objects-entry-box)
- [box_manager](objects-entry-box-manager)
- [bncoin_popup](objects-entry-bncoin-popup)
- [campaign_menu](objects-entry-campaign-menu)
- [costume_menu](objects-entry-costume-menu)
- [entry_info](objects-entry-info)
- [entry_overlay](objects-entry-overlay)
- [entry_player](objects-entry-player)
- [entry_script](objects-entry-script)
- [name_entry](objects-entry-name-entry)
- [practice_help](objects-entry-practice-help)

**objects/settings**
- [settings_box_manager](objects-settings-settings-box-manager)
- [settings_box](objects-settings-settings-box)
- [option_box](objects-settings-option-box)

**objects/result**
- [player](objects-result-player)
- [background](objects-result-background)
- [gauge](objects-result-gauge)
- [fade_in](objects-result-fade-in)
- [bottom_characters](objects-result-bottom-characters)
- [result_crown](objects-result-result-crown)
- [result_crown_message](objects-result-result-crown-message)
- [high_score_indicator](objects-result-high-score-indicator)
- [score_animator](objects-result-score-animator)
- [dan_result_draw](objects-result-dan-result-draw)
- [retry_message](objects-result-retry-message)
- [ai_reward_flow](objects-result-ai-reward-flow)
- [ai_section_result](objects-result-ai-section-result)

**objects/song_select**
- [player](objects-song-select-player)
- [navigator](objects-song-select-navigator)
- [box_base](objects-song-select-box-base)
- [box_song](objects-song-select-box-song)
- [box_song_osu](objects-song-select-box-song-osu)
- [box_folder](objects-song-select-box-folder)
- [box_back](objects-song-select-box-back)
- [box_dan](objects-song-select-box-dan)
- [neiro](objects-song-select-neiro)
- [modifier](objects-song-select-modifier)
- [ura_switch](objects-song-select-ura-switch)
- [diff_sort](objects-song-select-diff-sort)
- [search_box](objects-song-select-search-box)
- [dan_transition](objects-song-select-dan-transition)
- [genre_bg](objects-song-select-genre-bg)
- [score_history](objects-song-select-score-history)
- [song_select_script](objects-song-select-script)
- [story_script](objects-song-select-story-script)
- [ai_support_menu](objects-song-select-ai-support-menu)
- [ai_vs_chara](objects-song-select-ai-vs-chara)
- [subdiff_picker](objects-song-select-subdiff-picker)
- [battle_select_info](scenes-enso-battle#battlesongselectscreen)
- [skill_picker](scenes-enso-battle#skill-picker)

**objects/dan_select**
- [dan_select_scene](objects-dan-select-scene)
- [dan_navigator](objects-dan-select-navigator)

**objects/campaign**
- [campaign_event](objects-campaign-event)

**objects/game_over**
- [game_over](objects-game-over-overlay)

**objects/kinotake_result**
- [kinotake_result](objects-kinotake-result)

**objects/reward_shop**
- [reward_shop](objects-reward-shop)

**objects/total_result**
- [total_result](objects-total-result)

**objects/waiwai**
- [waiwai_overlay](objects-waiwai-overlay)

**scenes**
- [loading](scenes-loading)
- [title](scenes-title)
- [onboarding](scenes-onboarding)
- [entry](scenes-entry)
- [song_select](scenes-song-select)
- [song_select_2p](scenes-song-select-2p)
- [dan_select](scenes-dan-select)
- [game](scenes-game)
- [game_2p](scenes-game-2p)
- [game_dan](scenes-game-dan)
- [game_practice](scenes-game-practice)
- [result](scenes-result)
- [result_2p](scenes-result-2p)
- [dan_result](scenes-dan-result)
- [kinotake_result](scenes-kinotake-result)
- [total_result](scenes-total-result)
- [reward_shop](scenes-reward-shop)
- [campaign](scenes-campaign)
- [waiwai](scenes-waiwai)
- [ai_battle](scenes-ai-battle)
- [online_battle](scenes-online-battle)
- [section_battle](scenes-section-battle)
- [enso_battle](scenes-enso-battle)
- [tutorial](scenes-tutorial)
- [game_over](scenes-game-over)
- [retry_game](scenes-retry-game)
- [settings](scenes-settings)
- [input_cali](scenes-input-cali)
- [input_test](scenes-input-test)
