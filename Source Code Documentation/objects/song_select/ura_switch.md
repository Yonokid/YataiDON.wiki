`UraSwitchAnimation` plays a brief sprite animation when the player toggles between normal and Ura difficulty mode on the [[song_select]] screen.

## UraSwitchAnimation

```cpp
UraSwitchAnimation();
```
Retrieves the `TextureChangeAnimation` and `FadeAnimation` from the skin.

### Methods

```cpp
void start(bool is_backwards);
```
Starts the animation. `is_backwards` reverses the sprite sequence, producing a distinct visual when switching from Ura back to Oni.

```cpp
void update(double current_ms);
```
Advances both the texture change and fade animations.

```cpp
void draw();
```
Draws the current animation frame at the configured screen position, at the opacity given by the fade animation.
