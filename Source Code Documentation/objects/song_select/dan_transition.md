`DanTransition` plays a slide animation when the player confirms a Dan challenge selection on the [[song_select]] screen, transitioning visually into the Dan gameplay screen.

## DanTransition

```cpp
DanTransition();
```
Retrieves the `slide_in` animation from the skin.

### Methods

```cpp
void start();
```
Triggers the slide-in animation and sets `started = true`. Called by the [[song_select]] scene once the player confirms the Dan selection.

```cpp
void update(double current_ms);
```
Advances the `slide_in` animation.

```cpp
void draw();
```
Draws the transition overlay at the current animation position.

```cpp
bool is_started();
```
Returns `true` after `start()` has been called.

```cpp
bool is_finished();
```
Returns `true` when the `slide_in` animation has completed. The [[song_select]] scene uses this to know when to return `Screens::GAME`.
