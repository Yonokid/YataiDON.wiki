Plays the entry animation when the result screen opens. The background tiles fade up from transparent to fully opaque. Used by [[result|ResultScreen]] and its subclasses. This is a clever way to use a fade out as a replacement for a fade in without applying the fade attribute to each individual object.

## FadeIn

### Construction

```cpp
FadeIn(PlayerNum player_num);
```

Grabs animation slot 15 as a `FadeAnimation` and starts it immediately.

### Members

| Member       | Type             | Description                              |
| ------------ | ---------------- | ---------------------------------------- |
| `player_num` | `PlayerNum`      | Selects which background textures to draw|
| `fade_in`    | `FadeAnimation*` | Controls the opacity during the fade     |

### Methods

```cpp
void update(double current_ms);
```
Advances the fade animation.

```cpp
void draw();
```
Tiles the same background and footer textures as [[background|ResultBackground]], but applies `fade_in->attribute` as the opacity. Handles both two-player and single-player layouts identically to `ResultBackground::draw`, except the footer height is always read from `FOOTER_1P` in two-player mode.

```cpp
bool is_finished();
```
Returns `fade_in->is_finished`. Used by [[result|ResultScreen]] to gate input and to trigger gauge/character startup in [[player|ResultPlayer]].
