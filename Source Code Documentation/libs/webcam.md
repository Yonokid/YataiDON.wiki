This document will outline the webcam library used by the simulator. This is particularly used in the [[title|attract screen]].

```cpp
bool open(int device_index = 0);
```
Opens the SDL camera based on the given device index.

```cpp
void close();
```
Close the camera.

```cpp
void update();
```
Advance capture of the camera.

```cpp
bool is_open()
```
Check if the camera is functioning.

```cpp
bool is_ready()
```
Check if the camera can display a texture.

```cpp
const ray::Texture2D& get_texture()
```
Returns a raylib texture of the current camera frame.

```cpp
int width()
int height()
```
Width and Height of the camera.
