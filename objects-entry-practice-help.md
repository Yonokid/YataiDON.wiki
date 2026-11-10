The `PracticeHelp` is the tutorial shown the first time a player enters practice mode. It is a multi-page walkthrough of practice mode and then lets the carousel continue to the practice song select. The pages are drawn by the skin's `practice_help.lua`.

## Construction

```cpp
explicit PracticeHelp(bool is_2p);
```

Loads the `PracticeHelp` class with the 2P flag. `unavailable()` is true when the skin has no `practice_help` script or no `input` function.

## Methods

```cpp
bool unavailable() const;
void update(double current_ms);
bool input(Action action);   // false: ignored
void draw();
bool is_done();
```

| `Action` | Value |
|---|---|
| `LEFT` | 1 |
| `RIGHT` | 2 |
| `DECIDE` | 3 |

There is no `NONE` value: the enum starts at `LEFT`. `is_done()` defaults to `true` when Lua cannot answer.

## Flow in the entry screen

`start_practice()` runs after the practice BanaCoin popup is paid, or immediately when the skin has no popup. It shows the tutorial only when the skin has the script and `scores_manager.first_visit(player_id, "practice_help_seen")` is true for the joined seat; otherwise the carousel fade-out starts straight away.

While in `EntryState::PRACTICE_HELP` the screen routes left/right/confirm to `input()` and draws the popup over the carousel. When `is_done()` and the carousel has not already started fading, `box_manager->start_selected()` runs, which sends the player to `PRACTICE_SELECT`.

## Related

- [[scenes-entry|Entry screen]] owns the tutorial and the first-visit check.
- [[objects-entry-bncoin-popup|BanaCoinPopup]] is shown before the tutorial.
- [[objects-game-practice-menu|Practice menu]] is the in-game menu the tutorial describes.
