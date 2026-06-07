The `GogoTime` class renders a visual effect at the judgment zone during go-go time sections of a chart. During go-go time all notes score double. The effect consists of an animated fire sprite. It is held as `optional<GogoTime>` by [[player|Player]].

## GogoTime

### Construction

```cpp
GogoTime();
```

Starts both animations immediately on construction.

### Members

| Member        | Type                       | Description                                              |
| ------------- | -------------------------- | -------------------------------------------------------- |
| `fire_resize` | `TextureResizeAnimation*`  | Pulsing scale animation applied to the fire sprite       |
| `fire_change` | `TextureChangeAnimation*`  | Cycles through the fire sprite frames                    |

### Methods

```cpp
void update(double current_ms);
```
Advances both animations.

```cpp
void draw(float judge_x, float judge_y);
```
Draws the animated fire sprite centred on the judgment zone position `(judge_x, judge_y)`.
