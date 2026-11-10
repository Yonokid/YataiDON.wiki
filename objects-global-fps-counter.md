`FPSCounter` measures and displays the frame rate in the top-left corner. It averages the last 60 frame times so the number does not flicker, and colours it by performance.

## FPSCounter

```cpp
FPSCounter();
```
Fills the rolling buffer with 16.67 ms samples so the first reading is 60 FPS.

| Member | Description |
|---|---|
| `SAMPLE_SIZE` | 60 frames in the rolling window |
| `displayed_fps` | Last value written into the readout |
| `next_readout_ms` | When the readout text is next rebuilt |

### Update and Draw

```cpp
void update();
```
Records the current frame delta (clamped to `0..1000 ms`) into the ring buffer. The main loop calls this once per frame.

```cpp
float get_fps() const;
```
Returns `1000 / average frame time` over the window, or `0` when the average is not positive.

```cpp
void draw();
```
Rebuilds the `"<n> FPS"` string at most every 250 ms, then draws it at `20 * global_tex.screen_scale` from the top-left. The colour is red below 30 FPS, yellow below 60, and lime at 60 or above.

## Usage

The counter is owned by the main loop and drawn only when `general.fps_counter` is enabled in [[libs-file-config|config.toml]]. It is drawn after the active screen and the touch drum, before the [[objects-global-debug-menu|debug menu]].
