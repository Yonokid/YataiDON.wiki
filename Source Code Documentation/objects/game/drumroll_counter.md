The `DrumrollCounter` shows the running hit count during a drumroll note. It appears when the drumroll begins, increments with each hit, and fades out when the drumroll ends. Owned by [[player|Player]] as `optional<DrumrollCounter>`.

## DrumrollCounter

### Construction

```cpp
DrumrollCounter();
```

Initialises `drumroll_count` to zero and allocates `fade` and `stretch`.

### Members

| Member          | Type                    | Description                                              |
| --------------- | ----------------------- | -------------------------------------------------------- |
| `drumroll_count`| `int`                   | Number of hits registered so far on the current drumroll |
| `fade`          | `FadeAnimation*`        | Fade-out played when the drumroll ends                   |
| `stretch`       | `TextStretchAnimation*` | Scale pulse on each new hit                              |

### Methods

```cpp
void update_count(int count);
```
Sets `drumroll_count = count` and restarts `stretch`.

```cpp
void update(double current_ms, int count);
```
Advances `fade` and `stretch`. When the drumroll has ended (signalled by [[player|Player]]), starts `fade`.

```cpp
void draw(float y);
```
Renders the current hit count at the configured position, offset by `y` for 2P.

```cpp
bool is_finished() const;
```
Returns `true` when `fade` has completed.
