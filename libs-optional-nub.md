`src/libs/optional/nub.{h,cpp}` decodes gen 3 `.nub` song audio into the same `DecodedAudio` struct used by gen 4. It is built only with `SUPPORT_FUMEN`, and its decoder is FFmpeg through an in-memory AVIO context.

```cpp
namespace gen3 {
    bool decode_nub(const fs::path& path, gen4::DecodedAudio& out);
}
```

## What a `.nub` is

A `.nub` is a small container with a RIFF/WAVE stream somewhere inside it, usually near the start. `decode_nub()`:

1. Reads the whole file.
2. Searches the first 0x2000 bytes, in 4-byte steps, for `RIFF`; no RIFF means the file is rejected.
3. Reads the song-select preview point at offset `0xE0` as big-endian milliseconds, ignoring values over 30 minutes.
4. Walks the RIFF chunks up to `data`, reading `fact` for the true sample count and the encoder's priming delay.
5. Opens the RIFF slice through a custom AVIO read/seek pair, finds the first audio stream, and decodes every packet with FFmpeg.
6. Converts each frame to interleaved float samples, then drops the `fact` priming delay and trims to the declared sample count.

Without the priming trim the whole song starts about 50 ms late against the chart, because FFmpeg returns the encoder delay as audio.

## Output

`gen4::DecodedAudio` (declared in `nus3bank.h`, shared by both formats) is:

```cpp
struct DecodedAudio {
    int channels = 0;
    int sample_rate = 0;
    int preview_ms = 0;
    std::vector<float> samples; // interleaved, -1..1
    int frame_count() const;    // samples.size() / channels
};
```

`decode_nub()` fills `channels`, `sample_rate`, `preview_ms` and `samples`. It returns `false` for an unreadable file, a missing RIFF stream, no decoder, a format FFmpeg cannot convert, or an empty result; the caller then plays the chart silently. `frame_count()` is safe on a zero-channel result.

The gen 4 counterpart is `gen4::decode_nus3bank()`, documented on [[libs-optional-gen4|gen 4 library]].
