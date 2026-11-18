`libs/audio/` is the audio engine. `libsndfile` decodes files, `libsamplerate` resamples to the device rate, and the output is one of four: the platform's own device (`platform_open_audio`), RtAudio on desktop, PortAudio on Windows, or SDL3 audio as the fallback. Everything is mixed in software into interleaved stereo floats.

Supported files are whatever libsndfile reads — primarily `.ogg`, `.wav`, `.flac` and `.mp3`; video audio goes through the `av::AVAudioStream` path.

```cpp
extern AudioEngine audio;
```

## Volume presets

```cpp
enum class VolumePreset {
    NONE, SOUND, MUSIC, VOICE, HITSOUND, ATTRACT_MODE,
};
```

The presets map to the volumes in [[Configuration|config]]. Pass one whenever you play something, so the player's mix applies instead of a hard-coded level. `set_sound_volume()` / `set_music_volume()` override it for one stream.

## Sounds and music

A `sound` is decoded into memory up front. A `music` stream reads from disk as it plays.

| | `sound` | `music` |
|---|---------|---------|
| Storage | interleaved PCM in RAM | libsndfile stream with a ring buffer |
| Use for | hitsounds, UI sounds, the chart's own song | song-select previews |
| Two players | `std::array<SoundPlayback, 2> player_playback` — independent cursors over one PCM buffer | one stream |

Both carry `normalization_gain` from the loudness scanner (EBU R128, cached under `cache/loudness`), so a quiet song and a loud one sit at the same perceived level. `is_bgm_sound(name)` reports the sounds that loop by default: `"bgm"` and anything ending in `_bgm`. A sound with a loop intro (below) also loops by default.

### Loop intros

`load_sound()` looks for `<stem>_start.<ext>` beside the file it loads. When one exists, the start and the loop are joined into one buffer and `sound::loop_start_frame` is set to the length of the start, so the mixer plays the start once and then wraps to the loop with no gap. The start is not a sound of its own: it is unloaded after the join, and `load_screen_sounds()` skips `*_start` files that have a base file beside them. `has_loop_intro(name)` reports whether a sound was joined this way, and the Lua `audio.play_sound` uses it to default `loop` to true. The start and the loop must have the same channel count, otherwise only the loop plays.

`PlayerSoundScope` tags the current thread with a `PlayerNum`; player-owned callbacks (including skin Lua) inherit it, which is how `play_player_sound()` and the per-player playback cursors know whose hit it is.

## Engine

```cpp
bool init_audio_device(const fs::path& sounds_path, const AudioConfig& audio_config,
                       const VolumeConfig& volume_presets);
void close_audio_device();
bool is_audio_device_ready() const;
void set_master_volume(float volume);
float get_master_volume();
std::vector<std::string> enumerate_audio_devices(int device_type);
void set_suspended(bool suspended);   // pauses output while a mobile app is backgrounded
```

`init_audio_device()` stores `Sounds/` as the root, creates the loudness scanner and opens an output in the order above; it returns `false` on failure. `close_audio_device()` unloads every sound and stream and closes the device. `enumerate_audio_devices()` lists device names for a backend id and returns an empty list where the platform cannot enumerate.

## Sound API

```cpp
void load_screen_sounds(const std::string& screen_name);
std::string load_sound(const fs::path& file_path, const std::string& name);
void store_sound(const std::string& name, const sound& snd);
void unload_sound(const std::string& name);
void unload_all_sounds();
bool has_sound(const std::string& name);

void play_sound(const std::string& name, VolumePreset volume_preset = VolumePreset::NONE, float gain = 1.0f);
void play_player_sound(const std::string& name, PlayerNum player,
                       VolumePreset preset = VolumePreset::NONE, float gain = 1.0f);
void stop_sound(const std::string& name);
void set_sound_loop(const std::string& name, bool loop);
bool is_sound_playing(const std::string& name);
uint64_t sound_play_count(const std::string& name);
void set_sound_volume(const std::string& name, float volume);
void set_sound_pan(const std::string& name, float pan);      // 0 = left, 0.5 = centre, 1 = right
void set_sound_pitch(const std::string& name, float pitch);  // 1.0 = normal
float get_sound_time_played(const std::string& name) const;
float get_sound_time_length(const std::string& name) const;
void seek_sound(const std::string& name, float position);
void set_two_player_mode(bool enabled);
```

`load_screen_sounds(screen_name)` scans `Sounds/<screen>/` in the skin and its ancestors (nearest first wins), and always loads `Sounds/global/` plus the don/kat hitsounds. A file inside a subfolder is named `<folder>_<file>`; a file at the top level is named after itself. The resulting manifest is cached.

`sound_play_count()` counts calls to `play_sound()`, not playbacks, so a skin can count hits even while the previous hit is still ringing. `load_sound()` returns the name it was given, and resamples on load when the file rate differs from the device rate.

## Music API

```cpp
std::string load_music_stream(const fs::path& file_path, const std::string& name);
std::string load_music_stream_memory(const av::AVAudioStream& audio_stream, const std::string& name);
std::string load_music_stream_prepared(PreparedPCM&& pcm, const std::string& name);
void play_music_stream(const std::string& name, VolumePreset volume_preset = VolumePreset::NONE);
float get_music_time_length(const std::string& name) const;
float get_music_time_played(const std::string& name) const;
void set_music_volume(const std::string& name, float volume);
bool is_music_stream_valid(const std::string& name) const;
bool is_music_stream_playing(const std::string& name) const;
void stop_music_stream(const std::string& name);
void unload_music_stream(const std::string& name);
void unload_all_music();
void seek_music_stream(const std::string& name, float position);
```

`load_music_stream_memory()` exists for video playback (see [[libs-video|libs-video]]). On platforms where streaming from disk stalls the UI (`platform_preload_song_previews()`), song select decodes the whole preview off-thread:

```cpp
struct PreparedPCM { std::unique_ptr<float[]> data; unsigned int frames, rate; int channels, preview_ms;
                     std::string source_path; };
bool prepare_music_pcm(const fs::path& file_path, PreparedPCM& out, const std::atomic<bool>& cancelled);
bool prepare_nus3bank_pcm(const fs::path& file_path, PreparedPCM& out, bool quick_resample = false);
```

`prepare_nus3bank_pcm()` decodes a Namco NUS3 bank's preview, which libsndfile cannot read. `queue_song_loudness()` feeds a file to the scanner in the background.

## Mixing

`AudioEngine::mix(out, frames, engine)` is the static callback every backend ends up in; SDL3 additionally goes through `sdl_audio_callback()`, RtAudio through `rt_audio_callback()`, PortAudio through `pa_stream_callback()`. Per callback it applies master volume and presets, mixes the playing sounds and streams with pan/pitch, advances their cursors, loops when asked, and resamples the streams.
