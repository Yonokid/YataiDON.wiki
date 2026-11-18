# Sounds

Sounds are loaded by name from the skin's `Sounds/` folder. A screen's sounds load when the screen starts (`audio.load_screen_sounds("<screen>")`); the `global` folder and the don/kat files load for every screen.

```
Sounds/
├── don.wav
├── ka.wav
├── global/
│   └── timer_blip.ogg
├── game/
│   ├── clear.ogg
│   ├── combo/
│   │   └── 100.ogg          -> "combo_100"
│   └── tutorial/
│       └── hit.ogg          -> "tutorial_hit"
└── hit_sounds/
    ├── neiro_list.txt
    ├── 0/don.wav, ka.wav
    └── 1/don.ogg, ka.ogg
```

## Naming

| File | Sound name |
|------|------------|
| `Sounds/<screen>/clear.ogg` | `clear` |
| `Sounds/<screen>/combo/100.ogg` | `combo_100` |
| `Sounds/global/timer_blip.ogg` | `timer_blip` |
| `Sounds/don.wav` | `don` |
| `Sounds/ka.wav` | `kat` |

The subfolder name and file name are joined with an underscore, so `game/combo/100.ogg` and `game/combo_100.ogg` would collide.

`Sounds/don.wav` and `Sounds/ka.wav` are the skin-wide hit sounds; they are not the selected neiro. A sound whose name is `bgm` or ends in `_bgm` loops by default.

## Start and loop

A looping sound can have an intro that plays once. Put it beside the loop with `_start` added to the file name:

```
Sounds/song_select/bgm_start.ogg    -> played once
Sounds/song_select/bgm.ogg          -> loops after the start
```

## Parents

A parent skin's `Sounds` folder is scanned too, nearest ancestor first. The first file to claim a name keeps it, so the child's file wins.

## Hit Sounds (Neiro)

`Sounds/hit_sounds/` holds one folder per hit sound set, named by index from `0`:

```
Sounds/hit_sounds/
├── neiro_list.txt
├── 0/
│   ├── don.wav
│   └── ka.wav
├── 1/
│   ├── don.ogg
│   └── ka.ogg
```

`neiro_list.txt` lists the display names, one per line, in folder order. A skin can translate them with `neiro_list_<language>.txt` (`neiro_list_en.txt`, `neiro_list_zh.txt`, …); the engine takes the first of the current language, `ja`, `en`, then the plain `neiro_list.txt`, so both lists must keep the same folder order. The engine appends a final silence entry labelled with the skin's `modifier_text_muon` text; choosing it stores `neiro_index = -1`.

The neiro selector previews folder `0` with `don.wav` and the other folders with `don.ogg`. The game itself loads `don.ogg` and `ka.ogg` from the chosen folder as `hitsound_don_1p`, `hitsound_kat_1p`, `hitsound_don_2p` and `hitsound_kat_2p`.

The selected name is shown with the `neiro_text` text entry and the `option_neiro_row` option.

## Lua

```lua
audio.play_sound("clear")                                  -- one shot
audio.play_sound("bgm", "music")                           -- loops (bgm)
audio.play_sound("voice_timer_5", "voice", false, 1)       -- explicit player
audio.stop_sound("clear")
local playing = audio.is_sound_playing("clear")
local hits    = audio.play_count("clear")                  -- calls, not playbacks
local exists  = audio.has_sound("clear")
```

The preset is one of `sound`, `music`, `voice`, `hitsound`, `attract_mode`, or omitted for the master volume only. `music` is played for both players; other presets follow the current player unless `player` is given.
