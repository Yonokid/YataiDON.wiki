Draws the tiled background and footer strip for the result screen. Used by [[result|ResultScreen]], [[result|Result2PScreen]], and [[result|DanResultScreen]].

## ResultBackground

### Construction

```cpp
ResultBackground(PlayerNum player_num, float width);
```

| Parameter    | Description                                              |
| ------------ | -------------------------------------------------------- |
| `player_num` | Selects which set of background/footer textures to use   |
| `width`      | Screen width; the background tiles horizontally to fill it |

### draw

```cpp
void draw();
```

Tiles background and footer textures from `x = 0` to `width` in steps of `screen_width / 5`.

**Two-player mode** (`PlayerNum::TWO_PLAYER`): uses the hardcoded `BACKGROUND_1P`/`BACKGROUND_2P` and `FOOTER_1P`/`FOOTER_2P` texture IDs. The 1P background and footer are placed in the upper half; 2P in the lower half.

**Single-player / dan mode**: uses dynamically resolved texture keys:
- Background: `"background/background_<N>p"` drawn at both `y = -screen_height/2` and `y = +screen_height/2`.
- Footer: `"background/footer_<N>p"` centred vertically at both edges.

After tiling, draws the result title text: `"background/result_text_<language>"`.
