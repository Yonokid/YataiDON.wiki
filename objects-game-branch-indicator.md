The `BranchIndicator` shows which branch the chart just moved to. When a `#BRANCHSTART` section is evaluated,
[[objects-game-player|Player]] calls `level_up()` or `level_down()`; the indicator slides the old difficulty out, the
new one in, and flashes a level-up or level-down icon. It exists only when the course is branching
(`Player::branch_indicator` is an `optional<BranchIndicator>`).

## BranchDifficulty

| Value    | Description          |
| -------- | -------------------- |
| `NORMAL` | Normal branch path   |
| `EXPERT` | Expert branch path   |
| `MASTER` | Master branch path   |

`difficulty` is the branch now shown; `diff_2` is the one sliding out.

## BranchIndicator

### Construction

```cpp
BranchIndicator();
```

Resolves the five animations and the `branch/*` textures. Any missing or wrongly typed animation throws.

### Animations and textures

| Id  | Type                     | Use                                     |
| --- | ------------------------ | --------------------------------------- |
| 41  | `MoveAnimation`          | Old difficulty slides down               |
| 42  | `MoveAnimation`          | New difficulty slides up                 |
| 43  | `FadeAnimation`          | Cross-fade between the two labels        |
| 44  | `FadeAnimation`          | Level icon fade-in                       |
| 45  | `TextureResizeAnimation` | Level icon scale pulse                   |

| Key                  | Use                                  |
| -------------------- | ------------------------------------ |
| `branch/normal`      | Normal label                         |
| `branch/expert`      | Expert label                         |
| `branch/master`      | Master label                         |
| `branch/expert_bg`   | Expert backdrop, drawn at half fade  |
| `branch/master_bg`   | Master backdrop, drawn at half fade  |
| `branch/level_up`    | Up icon                              |
| `branch/level_down`  | Down icon                            |

### Methods

```cpp
void level_up(BranchDifficulty difficulty);
void level_down(BranchDifficulty difficulty);
void update(double current_ms);
void draw(float y);
```

Both setters store the current `difficulty` into `diff_2`, assign the new one immediately, start all five animations
and set `direction` to `+1` (up) or `-1` (down). `update()` only advances the animations; nothing is copied back when
they finish, because the new difficulty is already the current one.

`draw()` paints the Expert/Master backdrop (fade capped at 0.5) when that is the current branch, then the up or down
icon scaled by 45 and faded by 44, then the outgoing label and the incoming label. The two labels are offset by the
41/42 move values times `direction`, and the incoming one also adds the `game_branch_indicator_y_offset` skin config,
so a skin can park the labels where its art expects them. `y` is the lane's vertical offset.

### When it moves

`Player::on_branch_merged()` compares the chosen branch with the current one: it calls `level_up()` when moving to
Master, or from Normal to Expert, and `level_down()` for every other change. A branch that stays the same produces no
animation.
