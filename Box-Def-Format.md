# box.def format

A `box.def` file turns the folder it sits in into a **box** on the song select screen: a genre folder, a collection folder, or a coloured folder with no genre art. It is plain text, one directive per line.

```
Songs/
└── Namco Original/
    ├── box.def
    ├── Saitama 2000/
    │   ├── Saitama 2000.tja
    │   └── ...
    └── ...
```

The file must be named exactly `box.def`.

## Where it applies

| Placement | Result |
| --- | --- |
| A folder with songs in it | The folder becomes a genre box; the songs inside inherit its colours, genre and explanation. |
| A folder with subfolders | The folder becomes a folder box that opens to show its children. |
| A folder with a `#COLLECTION:` line | The box lists songs gathered dynamically instead of its own contents (see [Collections](#collections)). |

Songs use the nearest `box.def` at or above their own folder, so one file covers a whole genre tree. The parser walks up from the song folder until it finds one.

## Encoding and line syntax

- UTF-8 with or without a BOM, or Shift-JIS (older simulators). The BOM is stripped and Shift-JIS is converted on read.
- Leading and trailing spaces, tabs and carriage returns are trimmed from each line.
- Directives are matched case-sensitively, after leading and trailing whitespace is trimmed.
- Anything that is not a recognised directive is ignored. There is no comment syntax.
- The value starts immediately after the colon. `#TITLE:My Song` gives `My Song`; `#TITLE: My Song` keeps the leading space.
- An invalid colour value throws while the folder is parsed, so keep colour strings well formed.

## Directives

| Directive | Meaning |
| --- | --- |
| `#TITLE:text` | Box name. Defaults to the folder name when absent. |
| `#TITLE<LANG>:text` | Localised name, e.g. `#TITLEEN:`, `#TITLEJA:`, `#TITLEZH:`, `#TITLEKO:`. Overrides `#TITLE` for that language. |
| `#GENRE:name` | Genre. Sets the genre label, genre colours and (for a few names) the box texture. |
| `#COLLECTION:name` | Turns the box into a dynamic collection (see below). |
| `#BOXCOLOR:#RRGGBB` | Tints the box body. Takes precedence over `#BACKCOLOR`. Also disables the genre texture, giving a flat coloured box. |
| `#BACKCOLOR:#RRGGBB` | Box background colour when `#BOXCOLOR` is absent. Also disables the genre texture. |
| `#FORECOLOR:#RRGGBB` | Outline colour. When `#BOXCOLOR` is set it is also used for the title text. |
| `#BOXEXPLANATION1:text` | First explanation line (up to three: `1`, `2`, `3`). |
| `#BOXEXPLANATION<LANG>1:text` | Localised explanation line, e.g. `#BOXEXPLANATIONEN1:`. Overrides the plain line for that language. |

`<LANG>` is the uppercase form of `general.language` in `config.toml`: `EN`, `JA`, `ZH` or `KO`. A localised value wins over the plain directive regardless of line order.

Directives are applied in file order where they overlap. A later `#GENRE` or `#COLLECTION` sets the box texture again, so put those before `#BOXCOLOR` / `#BACKCOLOR` if you want a flat coloured box.

### Genres

`#GENRE:` is matched case-insensitively against these names (Japanese aliases included):

| Genre | Accepted values |
| --- | --- |
| Tutorial | `TUTORIAL` |
| J-POP | `J-POP` |
| Anime | `ANIME`, `アニメ` |
| Children | `CHILDREN`, `どうよう` |
| Vocaloid | `VOCALOID`, `ボーカロイド` |
| Variety | `VARIETY`, `バラエティー`, `バラエティ` |
| Classical | `CLASSICAL`, `クラシック` |
| Game | `GAME`, `ゲームミュージック` |
| Namco Original | `NAMCO`, `ナムコオリジナル` |
| Recommended | `RECOMMENDED` |
| Favorite | `FAVORITE` |
| Recent | `RECENT` |
| Dan | `DAN`, `段位道場` |
| Difficulty | `DIFFICULTY` |

An unknown genre falls back to the default genre (magenta box). `VOCALOID`/`ボーカロイド`, `RECOMMENDED`, `FAVORITE` and `RECENT` also select a dedicated box texture.

### Collections

`#COLLECTION:` makes the box load songs at runtime. Values are case-sensitive and must be uppercase.

| Value | Contents |
| --- | --- |
| `NEW` | Songs whose folder changed within the last two weeks. |
| `RECENT` | Up to 10 recent songs, read from the collection's `song_list.txt`. |
| `FAVORITE` | Songs marked favourite in its `song_list.txt`. |
| `DIFFICULTY` | Songs matching the current difficulty filter (course, level, order), applied when the box is opened. |
| `RECOMMENDED` | Songs recommended by the backend; requires online play. |
| `SEARCH` | Songs matching the current search text. |
| `PLAY_COUNT` | Songs ordered by how often the current player has played them. |

A collection gathers songs from the folder beside it — or from every configured song root when the collection sits directly in a root. Put a collection `box.def` next to the genre folders it should search, not inside one of them.

An unrecognised collection value does not enable a dynamic collection; the box still opens and lists its own contents.

`#COLLECTION:` also sets the genre and box texture from the value, so a `#COLLECTION:FAVORITE` box looks like the favourite genre unless a colour directive overrides it.

## Colours

Colours accept `#RRGGBB`, `#RGB` (each digit doubled), or the same strings without `#`. Alpha is always opaque.

Resolution when no colour is given:

- `#GENRE:` supplies a default pair from the genre palette.
- Otherwise the box uses the default magenta outline.
- `#BOXCOLOR` wins over `#BACKCOLOR` for the body.
- `#FORECOLOR` sets the outline, and the title text when `#BOXCOLOR` is present; text is white otherwise.

Setting `#BOXCOLOR` or `#BACKCOLOR` also clears the genre texture, which is how you make a plain coloured folder.

## Examples

A genre folder with localised text and colours:

```
#TITLE:Namco Original
#TITLEJA:ナムコオリジナル
#GENRE:NAMCO
#BOXCOLOR:#ff5a13
#FORECOLOR:#941800
#BOXEXPLANATION1:Namco's own songs.
#BOXEXPLANATIONJA1:ナムコのオリジナル曲。
```

A plain coloured folder with no genre art:

```
#TITLE:My Charts
#BACKCOLOR:#204060
#FORECOLOR:#ffffff
```

A favourite collection beside the genre folders:

```
#TITLE:Favorites
#TITLEJA:お気に入り
#COLLECTION:FAVORITE
```

## Related pages

- [[objects-song-select-box-base|BoxBase]] — how the parsed definition is applied to a box
- [[objects-song-select-box-folder|FolderBox]] and [[objects-song-select-box-song|SongBox]] — the two consumers
- [[objects-song-select-navigator|Navigator]] — folder scanning, collections, and the synthetic back box
- [[libs-file-filesystem|filesystem]] — song folder scanning and `box.def` discovery
