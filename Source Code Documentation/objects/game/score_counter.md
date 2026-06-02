The `ScoreCounter` displays the player's current score as a large animated number. A squash-and-stretch pulse plays whenever the score increases. Owned by [[player|Player]].

## ScoreCounter

### Construction

```cpp
ScoreCounter(int score, bool is_2p);
```

| Parameter | Description                                    |
| --------- | ---------------------------------------------- |
| `score`   | Initial score value (usually 0)                |
| `is_2p`   | Adjusts position for the two-player layout     |

### Members

| Member    | Type                    | Description                                              |
| --------- | ----------------------- | -------------------------------------------------------- |
| `score`   | `int`                   | Currently displayed score value                          |
| `is_2p`   | `bool`                  | Whether this counter is in the P2 position               |
| `stretch` | `TextStretchAnimation*` | Short scale pulse played on each score increase          |

### Methods

```cpp
void update_count(int score);
```
Updates `score` and restarts the `stretch` animation. Called whenever [[player|Player]] records a judgment.

```cpp
void update(double current_ms);
```
Advances the `stretch` animation.

```cpp
void draw(float y);
```
Renders the score digits at the configured position, offset vertically by `y` in 2P mode, and scaled by the current `stretch` value.
