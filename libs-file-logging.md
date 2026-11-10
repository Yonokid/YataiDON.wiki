`src/libs/file/logging.{h,cpp}` configures spdlog, the crash handlers, and the log file.

```cpp
void setup_logging(const std::string& log_level_str = "info");
```

Call it once during startup, before anything else logs. Accepted levels:

| String | spdlog level |
| --- | --- |
| `off` | `off` (null sink, no file) |
| `debug` | `debug` |
| `info` | `info` (default for unknown strings) |
| `warning` | `warn` |
| `error` | `err` |
| `critical` | `critical` |

The string usually comes from `[general] log_level` in `config.toml`.

## Sinks

- `latest.log` in the working directory, truncated on each launch. Pattern `[%H:%M:%S.%e] [%l] %n: %v`.
- A colour console sink on desktop (`[%^%l%$] %n: %v`), or the Android logcat sink (`YataiDON` tag) on Android.
- Duplicate messages are filtered for 5 seconds by `dup_filter_sink`, so a per-frame warning does not flood the file.

The file and duplicate filter are installed as one sink, so filtering applies to the file; console output on desktop is separate and unfiltered. If logger construction throws, setup falls back to console-only logging.

Flushing happens on `critical` and every second, so a log that stops mid-line does not look like a freeze.

## Crash handling

`setup_logging()` also installs `std::set_terminate` and `platform_install_crash_handlers()`. An uncaught exception is logged as `Uncaught exception: …`, a stack trace is printed when the build has cpptrace (`YATAIDON_HAS_CPPTRACE`), and the process exits with status 1.

## Using it

Log through spdlog's default logger:

```cpp
spdlog::debug("...");
spdlog::info("...");
spdlog::warn("...");
spdlog::error("...");
spdlog::critical("...");
```

Lua code reaches the same logger through `tex.log(message)`, which logs at info level with a `[lua]` prefix.
