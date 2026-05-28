
This is the main file that launches the application.

```cpp
void update_camera_for_window_size(ray::Camera3D& camera, int virtual_width, int virtual_height)
```

Parameters: reference to the camera, the virtual width & height of the screen (ie. the width and height of the game within the window)

This function automatically updates the viewport of the camera to stay within the window and adjusts the aspect ratio. The camera uses *Orthographic Projection*, so any 3D object will be drawn in 2D space. See [[global_data]] for more camera customizations.

```cpp
void draw_outer_border(int screen_width, int screen_height, ray::Color last_color)
```

Parameters: screen width & height, and the color of the border

This overlays after drawing textures to the screen to prevent drawing outside of the viewport. The color of the border can be changed as part of the TJA command `#BORDERCOLOR`.

```cpp
Screens check_args(int argc, char* argv[])
```

This function is the command line argument parser. If no command line arguments are passed, it will load the default `LOADING` screen. Otherwise, this can be used to load a song instantly.

The only required argument is the `song_path`. There are other optional flags:
Include the difficulty number (`0-4`) to load the corresponding difficulty.
`--auto`: enable auto play.
`--practice`: load the song in [[game_practice |practice]] mode.

These arguments do not require a `song_path`:
`--skin-viewer`: opens the [[skin_viewer|skin viewer]].
`--sandbox`: opens the [[sandbox]].

```cpp
void run_frame()
```

This function contains the processes that run in a single frame of the game. This also handles changing the scene when necessary.

```cpp
int main(int argc, char* argv[])
```

This is the main function. It handles all setup and runs the game loop.