`src/libs/video/video.{h,cpp}` plays background movies and the attract-mode videos. Decoding uses FFmpeg through the thin wrapper in `av.h`; frames are uploaded as gfx textures, and the audio track is handed to the audio engine.

## VideoPlayer

```cpp
class VideoPlayer {
public:
    VideoPlayer(const fs::path& path);
    ~VideoPlayer();

    void start(double current_ms);
    bool is_finished() const;
    bool is_started() const;
    void set_volume(float volume);
    void update(double current_ms);
    void draw();
    void stop();
};
```

`VideoPlayer` owns the file and the decode thread; construct one per video and keep it for the screen's lifetime. `stop()` is also called by the destructor.

`start(current_ms)` seeks to the beginning, resets the frame and audio state, records the game time as the zero point, and launches the decode thread. `is_started()` is true only between `start()` and `stop()`. `update()` advances playback to the game clock and `is_finished()` becomes true when both the video queue and the audio stream have ended.

`draw()` clears to black, then draws the current frame letterboxed or pillarboxed to preserve its aspect ratio. It does not stretch to fill the screen.

`set_volume()` applies to the video's music stream; attract mode uses it for `[volume] attract_mode`.

## Static images

If the path ends in `.png` or `.jpg`, the constructor loads it as a single texture and sets `is_static`. `start`, `update` and `set_volume` do nothing for a static image; `draw()` shows it with the same aspect-preserving fit, and `stop()` unloads it.

## Decode thread

The constructor opens the container and takes the first video stream and the first audio stream. It records FPS (`avg_frame_rate`), duration and an estimated frame count. If there is no audio stream, the audio side is marked finished immediately.

A worker thread decodes ahead into a queue capped at four frames, so FFmpeg decode and swscale never stall the game loop:

- `container->seek(0)` and a sequential `AVFrameDecoder` restart the stream on each `start()`.
- Frames are converted to packed RGBA with a cached `SwsContext`.
- If `platform_open_video_decoder()` returns a hardware decoder, it is used first; a failure at any frame logs a warning, switches to the software decoder, and fast-forwards the software decoder to the same frame so audio does not restart or repeat frames.
- `update()` drains every frame that is due but uploads only the newest; intermediate catch-up frames never reach the GPU. Buffers are recycled through a spare list.
- Two spare textures rotate with the active one so the previous display's sampled storage is not overwritten while a new frame is being uploaded.

If the container has no video stream, or opening throws, the player logs and marks itself finished rather than failing the screen. An unknown FPS or duration drains the queue and relies on end-of-file instead of a frame estimate.

## Audio handoff

The audio stream is not decoded by the video player. `av::AVAudioStream` exposes `encoded_bytes()`:

- for a real stream, it re-opens the file in a private `AVFormatContext`, decodes the audio to 44.1 kHz stereo signed 16-bit, and returns a WAV in memory;
- for a container with no audio stream, `AVStreamCollection::audio()` returns `AVAudioStream::make_silent(duration)`, which synthesises a silent WAV of the same length so the video player needs no special case.

`VideoPlayer` passes those bytes to `audio.load_music_stream_memory(stream, "video_player")`, plays it with `play_music_stream()`, and checks completion with `get_music_time_played()` / `get_music_time_length()`. `stop()` stops and unloads that stream.

## `av.h`

The wrapper is intentionally small:

| Type | Purpose |
| --- | --- |
| `AVContainer` | `open(path)`, `duration()`, `time_base()`, `streams()`, `seek(seconds)`, `decode_video(index)`, `close()` |
| `AVStreamCollection` | `video(n)`, `audio(n)` (synthesises silence when absent) |
| `AVVideoStream` | `average_rate()`, `width()`, `height()`, `index()`, `find_codec()` |
| `AVFrameDecoder` | Sequential `next(frame)` decoder for one stream |
| `AVDecodedFrame` | `to_rgba(sws_ctx, out)`, `width()`, `height()` |
| `AVAudioStream` | `encoded_bytes()`, `is_silent()`, `index()`, `raw()`, `make_silent(duration)` |

Opening uses an absolute `file:` URL so a path with a device-like prefix is not parsed as a protocol. All errors throw `std::runtime_error` from `av::check()`.

On Emscripten the whole namespace is replaced by empty stubs (`AVContainer`, `AVFrameDecoder`, `AVAudioStream`, …) so the headers compile without FFmpeg. `VideoPlayer` never opens a container there: a non-image path stays unstarted and never reports finished, while `.png` / `.jpg` static images still load and draw.
