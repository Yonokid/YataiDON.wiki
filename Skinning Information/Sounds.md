# Sounds

## Hit Sounds (Neiro)

Custom hit sounds are placed in `Sounds/hit_sounds/`. Each hit sound is a folder containing the audio files for that sound set, and the display names for each set are listed in `neiro_list.txt`.

```
Sounds/
└── hit_sounds/
    ├── neiro_list.txt
    ├── 太鼓/
    │   ├── don.ogg
    │   └── ka.ogg
    ├── ドラム/
    │   ├── don.ogg
    │   └── ka.ogg
    └── ...
```

### neiro_list.txt

Each line of `neiro_list.txt` is the display name for one hit sound set. The order of names must match the order of folders.

```
太鼓
お祭り
いぬねこ
豪華な太鼓
ドラム
...
```

The selected hit sound is shown in the neiro selector using the position and font defined by `neiro_text` in `skin_config.json`.
