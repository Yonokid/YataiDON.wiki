`src/objects/enums.h` collects the small enums and lookup tables shared by scenes and objects: drum type, side, judgments, branch difficulty, result state, song-select state, genre and collection names. Nothing here owns state; it is included by `libs/judge.h`, the game objects, the song-select boxes and the result player.

## GaugeMode

| Value    | Meaning                                          |
| -------- | ------------------------------------------------ |
| `NORMAL` | A normal course gauge (clear rate / roll)        |
| `DAN`    | A dan course gauge (pass/fail exams)             |

## DrumType

| Value | Meaning                                |
| ----- | -------------------------------------- |
| `DON` | Red note; 1                           |
| `KAT` | Blue note; 2                          |

## Side

| Value   | Meaning                        |
| ------- | ------------------------------ |
| `LEFT`  | Left drum / left rim; 1        |
| `RIGHT` | Right drum / right rim; 2      |

## Judgments

| Value | Meaning                        |
| ----- | ------------------------------ |
| `GOOD`| Perfect timing; 0              |
| `OK`  | Good timing; 1                 |
| `BAD` | Miss or bad timing; 2          |

## BranchDifficulty

| Value    | Meaning                  |
| -------- | ------------------------ |
| `NORMAL` | Normal branch; 0         |
| `EXPERT` | Expert branch; 1         |
| `MASTER` | Master branch; 2         |

```cpp
std::string branch_diff_to_string(BranchDifficulty difficulty);
```

Returns `"normal"`, `"expert"` or `"master"`; an out-of-range value returns `"normal"`.

## ResultState

| Value     | Meaning                                       |
| --------- | --------------------------------------------- |
| `FAIL`    | Gauge ended below the clear threshold         |
| `CLEAR`   | Gauge ended above the threshold, not full     |
| `RAINBOW` | Gauge ended full                              |

## SongSelectState

| Value                   | Meaning                                            |
| ----------------------- | -------------------------------------------------- |
| `BROWSING`              | Previewing songs or folders                        |
| `SONG_SELECTED`         | Choosing a difficulty                              |
| `DIFF_SORTING`          | Difficulty sort window open                        |
| `SEARCHING`             | Search window open                                 |
| `DAN_SELECTED`          | A dan folder is open                               |
| `TUTORIAL_SELECTED`     | A tutorial chart is selected                       |
| `NORMAL_MODE_SELECTED`  | Waiwai screen, normal 2P collection                 |
| `WAIWAI_TUTORIAL_SELECTED` | Waiwai how-to-play movie selected                |
| `WAIWAI_MODE_SELECTED`  | Waiwai mode selected on the 2P screen              |

## TextureIndex

The frame used when a song box is built from a special folder. `NONE = 0`, `VOCALOID = 1`, `DEFAULT = 2`, `RECOMMENDED = 3`, `FAVORITE = 4`, `RECENT = 5`. Gradients are real textures rather than tints, hence the index.

`TEXTURE_MAP` maps folder names (`"VOCALOID"`, `"ボーカロイド"`, `"RECOMMENDED"`, `"FAVORITE"`, `"RECENT"`) to those values.

## GenreIndex

| Value | Genre      | Value | Genre       |
| ----- | ---------- | ----- | ----------- |
| 0     | `TUTORIAL` | 8     | `NAMCO`     |
| 1     | `JPOP`     | 9     | `DEFAULT`   |
| 2     | `ANIME`    | 10    | `RECOMMENDED` |
| 3     | `VOCALOID` | 11    | `FAVORITE`  |
| 4     | `CHILDREN` | 12    | `RECENT`    |
| 5     | `VARIETY`  | 13    | `DAN`       |
| 6     | `CLASSICAL`| 14    | `DIFFICULTY`|
| 7     | `GAME`     |       |             |

- `GENRE_TO_REF_FRAME` / `genre_to_ref_frame()` map a genre to the reference frame drawn behind its boxes.
- `GENRE_MAP` maps each `GenreIndex` to the accepted `box.def` genre strings, English and Japanese (`"アニメ"`, `"どうよう"`, `"ナムコオリジナル"`, `"段位道場"`, ...).
- `get_genre_index(const std::string&)` uppercases its argument, searches `GENRE_MAP` and returns `GenreIndex::DEFAULT` when nothing matches.

`TUTORIAL_CHART` is the chart name (`"Tutorial.tja"`) inside a `GENRE:TUTORIAL` folder; [[scenes-tutorial|TutorialScreen]] falls back to `Songs/00 Tutorial/Tutorial.tja` when no tutorial folder is selected.

## Collections

Synthetic folders the game inserts into the song list:

| Constant                     | Value             | Where                                     |
| ---------------------------- | ----------------- | ----------------------------------------- |
| `WAIWAI_NORMAL_COLLECTION`   | `"WAIWAI_NORMAL"` | Waiwai screen: back to normal 2P select    |
| `AI_ASSIGNED_COLLECTION`     | `"AI_ASSIGNED"`   | Waiwai screen: the AI-assigned songs      |
| `WAIWAI_TUTORIAL_COLLECTION` | `"WAIWAI_TUTORIAL"` | Waiwai screen: how-to-play movie        |
| `WAIWAI_MODE_COLLECTION`     | `"WAIWAI_MODE"`   | 2P select: enter waiwai for logged-in pairs |

`COLLECTIONS` lists the regular ones: `"NEW"`, `"RECENT"`, `"FAVORITE"`, `"DIFFICULTY"`, `"RECOMMENDED"`, `"SEARCH"`.
