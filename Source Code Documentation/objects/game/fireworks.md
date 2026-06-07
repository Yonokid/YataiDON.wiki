The `Fireworks` class plays a single-use explosion animation that fires when the player clears a song. It is held as `optional<Fireworks>` by [[player|Player]] and is created inside `spawn_ending_anim()`.

## Fireworks

### Construction

```cpp
Fireworks();
```

Starts the `explosion_anim` immediately.

### Members

| Member           | Type                       | Description                                      |
| ---------------- | -------------------------- | ------------------------------------------------ |
| `explosion_anim` | `TextureChangeAnimation*`  | Cycles through the fireworks explosion frames    |

### Methods

```cpp
void update(double current_ms);
```
Advances `explosion_anim`.

```cpp
void draw();
```
Draws the current explosion frame at its configured screen position.

```cpp
bool is_finished();
```
Returns `true` when `explosion_anim` has played through all its frames, signalling that the object can be discarded.
