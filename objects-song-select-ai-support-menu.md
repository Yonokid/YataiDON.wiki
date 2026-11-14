`AISupportMenu` is the support panel drawn over the AI battle song select: the player's rank, tokens and win progress, plus the course/level cursor. It is entirely a Lua object (`Scripts/ai_support_menu.lua`); the engine feeds it state and calls `draw`.

## Construction

```cpp
AISupportMenu();
```

Loads the `AISupportMenu` object from the `ai_support_menu` script and caches `draw`.

```cpp
bool loaded() const;   // the Lua object exists
```

[[objects-song-select-subdiff-picker|SubdiffPicker]] owns one, so both the AI and the Enso battle song select draw it; if the skin has no script, `loaded()` is false and `hovered_course()` returns `-1`, which disables the level submenu.

## Methods

```cpp
void set_status(const AIBattleStatus& status);
void draw(double ms, int course, int cursor, bool choosing, bool branching, int player, int tension);
```

`set_status()` is called once per screen start. It is a no-op unless the server answered and the script has a `set_status` hook, and it passes a table of:

| Field | Meaning |
|---|---|
| `rank` | Current AI battle rank |
| `tokens` | Tokens earned so far |
| `next_rank_tokens` | Tokens needed for the next rank (`-1` when maxed) |
| `wins` | Section wins |
| `next_reward_wins` | Wins needed for the next reward (`-1` when maxed) |

`draw()` forwards the frame time plus the selection state:

| Argument | Source |
|---|---|
| `ms` | Current time |
| `course` | `selected_difficulty` of the open song, `-1` when no course is hovered |
| `cursor` | Level cursor inside the chosen course |
| `choosing` | The level submenu is open |
| `branching` | The hovered course's chart is branching (`SongBox::course_info(course).is_branching`) |
| `player` | `1` or `2` |
| `tension` | `ai_condition_tier(global_data.ai_condition)` — the rolled AI strength tier; -1 (Enso battle) hides the badge |

## Hovering

`SubdiffPicker::hovered_course()` gates everything: it returns `-1` when the menu is missing, the screen is not in `SONG_SELECTED`, or the `AI_NO_SUPPORT_LEVELS` skin option is set. Otherwise it returns the open song's selected difficulty, which is what enables the four-course level submenu and the branching flag.

The AI match itself (condition, brains, section tallies) lives in [[objects-game-ai-battle-overlay]] and `objects/game/ai_match.h`; the screen flow is in [[scenes-ai-battle]].
