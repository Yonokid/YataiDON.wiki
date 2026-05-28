This document will outline the video player library. The video library uses ffmpeg to convert video frames into raylib textures.

```cpp
VideoPlayer(fs::path path);
```
Create a video player object. Any format supported by ffmpeg will work. 

```cpp
void start(double current_ms);
```
Start video playback at the given time.

```cpp
bool is_finished() const;
bool is_started()  const;
```
A video is finished when both the audio and video playback have completed.

```cpp
void set_volume(float volume);
```
Control the volume of the video. Most useful for muting.

```cpp
void update(double current_ms);
```
Advance video playback.

```cpp
void draw();
```
Draw the current frame of the video. This will always fill to the width and height of the screen.

```cpp
void stop();
```
Stop playing the video.