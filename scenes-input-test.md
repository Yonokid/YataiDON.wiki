The input test screen shows a single large drum that reacts to every pad hit, so a player can check which sensor fired and how hard without starting a song. It is reached from [[scenes-settings|settings]] with F3 and returns there.

It uses the skin name `"input_test"`, and borrows the `game` animations and the `practice/` and `settings/` texture folders.

## InputTestScreen

Inherits from `Screen`. Constructed with `"input_test"`.

### Members

| Member | Type | Description |
|---|---|---|
| `hit_effects` | `vector<unique_ptr<DrumHitEffect>>` | Live hit flashes; each removes itself when finished |
| `t_background` | `TextureObject*` | `background/background` |
| `t_large_drum` | `TextureObject*` | `practice/large_drum` |
| `drum_x_offset`, `drum_y_offset` | `float` | Top-left position that centres the drawn drum |

### Lifecycle

```cpp
InputTestScreen();
void on_screen_start() override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls `Screen::on_screen_start()` — which loads the screen's sounds, including the `don`/`kat` hit sounds the handlers play — then loads the `game` animations, the `game`/`practice` folder and the `settings`/`background` folder, and resolves the background and drum textures.

The drum is centred by its drawn size (`x2`/`y2`, which a skin may set differently from the PNG size), not by its texture size: `drum_x_offset = (screen_width - drum.x2[0]) / 2 - drum.x[0]` and the same for y. With no drum texture the offsets stay 0 and the screen draws only the background.

There is no `on_screen_end()` override; the base class unloads the sounds and textures.

### Update

```cpp
std::optional<Screens> update() override;
```

1. `Screen::update()`.
2. The back key returns `Screens::SETTINGS`.
3. Every live effect is updated and erased when finished.
4. Each of the four inputs — left don, right don, left kat, right kat, all read with `PlayerNum::ALL` — pushes an `InputTestDrumEffect` and plays `don` or `kat` at the measured hit strength.

### InputTestDrumEffect

A `DrumHitEffect` subclass that draws the drum flash at the drum's position:

- **Kat** draws `practice/large_drum_kat_l` or `_r`.
- **Don** uses the single full-face `practice/large_drum_don` flash but scissor-clips it to the half that was hit (left half for a left don, right half for a right don), so left and right don are distinguishable on screen.

The constructor resolves the textures from the current skin.

### Draw

```cpp
void draw() override;
```

Draws the background, the large drum at the computed offset, then every live hit effect on top.
