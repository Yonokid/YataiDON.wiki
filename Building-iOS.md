# Building on iOS

The iOS target shares the C++ game, SDL3, OpenGL ES 3, FFmpeg, and the touch drum controls with Android. It builds a landscape iPhone/iPad app for iOS 16.3 or later. This is a source port: physical-device latency and distribution signing still need validation.

The authoritative, detailed notes live in [`platform/ios/README.md`](https://github.com/Yonokid/YataiDON/blob/master/platform/ios/README.md).

## Prerequisites

- macOS with Xcode and the iOS SDK installed
- CMake 3.24 or newer
- Python 3, Git, and `curl`
- Select the full Xcode installation if the command-line tools are active:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

## Build

```bash
git clone https://github.com/Yonokid/YataiDON
cd YataiDON
```

### Simulator

```bash
./build_ios.sh simulator
open build-ios-simulator/YataiDON.xcodeproj
```

Select the YataiDON scheme and an installed iPhone/iPad Simulator, then Run. The script uses the Mac's architecture; set `IOS_ARCH=x86_64` on Intel. No Apple development team is required.

### Device

```bash
IOS_DEVELOPMENT_TEAM=YOUR_TEAM_ID \
IOS_BUNDLE_IDENTIFIER=com.yourname.yataidon \
./build_ios.sh device
open build-ios-device/YataiDON.xcodeproj
```

Select the connected device and the YataiDON scheme, choose your team under Signing & Capabilities, and Run. Enable Developer Mode on the device when Xcode asks. Without a team, the command-line build is unsigned and cannot be installed on hardware.

The first build downloads and compiles FFmpeg automatically. Device and Simulator FFmpeg builds are separate even on ARM64:

```bash
IOS_SDK=iphoneos tools/build_ffmpeg_ios.sh
IOS_SDK=iphonesimulator tools/build_ffmpeg_ios.sh
```

Relevant script variables: `IOS_DEPLOYMENT_TARGET` (default `16.3`), `IOS_FFMPEG_PREFIX`, `JOBS`, `CMAKE`, `CONFIGURATION` (default `Release`). Use a separate build directory when changing SDK or architecture. After an Xcode upgrade the script clears stale SDK paths from the CMake cache automatically.

## Running and data

Skins are not bundled. On first launch the app opens onboarding and downloads the selected skins in-game. Bundled resources are copied into the app's Documents directory:

**Files → On My iPhone/iPad → YataiDON**, or Finder's device File Sharing.

Add songs under `Songs/` (TJA and its audio files must stay together) and skins under `Skins/`. Restart the app to rescan. `config.toml`, score databases, caches, and `latest.log` also live there. Existing files survive app upgrades; uninstalling deletes the data container.

Touch input is enabled in the bundled config: tap inside the drum for Don and outside for Kat, with the left/right halves matching Android. A **Back** button in the top right corner stands in for the system back button (it pauses during a song). Entry, song select and result hide the drum and take direct taps instead. SDL handles supported controllers.

`-DIOS_SONGS_DIR=/absolute/path/to/Songs` changes the bundled song library.

## Online services

Configure the backend in an untracked repository-root `.env`:

```dotenv
NETWORK_URL=https://your-test-backend.example
NETWORK_AUTH_KEY=your-backend-key
```

Reconfigure after changing them; CMake caches the values. Without both, the offline implementation is built. In the installed app's `config.toml`, set `[network] online_play = true`, and `sync_scores = true` if you want startup score downloads. iOS uses CPR/curl with Apple Secure Transport and the system trust store.

## CI and distribution

The `build-ios` job in the mobile workflow builds an unsigned ARM64 Release app on a `macos-15` runner and packages `YataiDON-iOS-unsigned.ipa`. No Apple certificate or provisioning profile is required; sign the IPA yourself before installing. TestFlight distribution is separate: join the [beta](https://testflight.apple.com/join/ZzrXBUsb).

## Notes

- **Minimum version:** iOS 16.3 (required for C++20 floating-point formatting).
- **Rendering:** SDL3 + OpenGL ES 3; bgfx is not supported.
- **Audio:** CoreAudio/AudioQueue with reduced buffering.
- **Fumen:** optional support still requires the same seeds as other platforms.
