Discord Rich Presence for desktop builds (Windows, Linux, macOS), in `src/libs/optional/discord_rpc.cpp`. Builds with it define `YATAIDON_HAS_DISCORD`; elsewhere the setting is hidden.

It speaks Discord's local IPC protocol directly: the named pipe `\\?\pipe\discord-ipc-N` on Windows, or the unix socket `discord-ipc-N` under `XDG_RUNTIME_DIR`, `TMPDIR` or `/tmp` (including the Flatpak and Snap subfolders). Each frame is a little-endian opcode and length followed by JSON.

## API

| Function | What it does |
|----------|--------------|
| `discord_update(activity)` | Queues `details`, `state`, `timed` and `url` for a worker thread, which connects if needed and sends `SET_ACTIVITY` when the activity changed |
| `discord_shutdown()` | Stops the worker and closes the connection, which clears the presence |

The main loop calls `discord_update()` every 2 seconds, so starting or restarting Discord while the game runs is picked up. With `general.discord_rpc` off it calls `discord_shutdown()` instead.

## Song button

While a song is being played, the activity has a "View song" button opening `https://yataidon.tjadataba.se/songs/<hash>`. Dan courses and the tutorial have none. Discord shows activity buttons to other people only, never on your own profile. The website asks visitors to log in, and a chart the server does not know has no page content.

## Discord application

`CLIENT_ID` holds the application ID; when it is empty nothing is sent. The application's name is what Discord shows after "Playing", and its art asset named `logo` is the image.
