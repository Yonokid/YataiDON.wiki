# Building on Android

The Android build produces an arm64-v8a APK for Android 12 (API 31) and newer. It uses SDL3, OpenGL ES, AAudio, and a cross-compiled FFmpeg. The release CI builds with the bgfx renderer; raylib is the default in Gradle.

## Prerequisites

### JDK 17

```bash
sudo apt-get install -y openjdk-17-jdk
```

On macOS: `brew install openjdk@17`.

### Android SDK, NDK, and CMake

Install [Android Studio](https://developer.android.com/studio) or the command-line tools, then:

```bash
sdkmanager "platforms;android-35" "build-tools;35.0.0" \
  "ndk;30.0.16248370" "cmake;3.31.6"
```

Set the SDK location for the build scripts:

```bash
export ANDROID_SDK_ROOT=$HOME/Android/Sdk   # adjust to your install
```

### Python 3 and ninja

```bash
sudo apt-get install -y python3 ninja-build
```

## Clone

```bash
git clone https://github.com/Yonokid/YataiDON
cd YataiDON
```

## Build the native dependencies (one-time)

FFmpeg and OpenSSL must be cross-compiled before Gradle can link the native library:

```bash
export ANDROID_NDK_HOME=$ANDROID_SDK_ROOT/ndk/30.0.16248370
bash tools/build_ffmpeg_android.sh     # writes .android-ffmpeg/
bash tools/build_openssl_android.sh    # writes .android-openssl/
```

Repeat these only when the corresponding script changes. The release CI caches both directories.

## Configure `local.properties`

Create `platform/android/local.properties`:

```properties
sdk.dir=/home/yourname/Android/Sdk
ndk.dir=/home/yourname/Android/Sdk/ndk/30.0.16248370
cmake.dir=/home/yourname/Android/Sdk/cmake/3.31.6
```

`cmake.dir` points to the CMake **root** (the directory containing `bin/`), not to `bin/` itself. A system CMake 3.31.6 or newer can also be used by pointing `cmake.dir` at its prefix and passing `-PcmakeVersion=<version>`.

## Build

### Release APK

Signing is optional. Without `platform/android/keystore.properties` the release APK is built unsigned.

```bash
cd platform/android
./gradlew assembleRelease
```

Output: `platform/android/app/build/outputs/apk/release/app-release.apk`.

To sign, create `platform/android/keystore.properties`:

```properties
storeFile=yataidon-release.jks
storePassword=<store-password>
keyAlias=<key-alias>
keyPassword=<key-password>
```

and place the keystore beside it. Generate one if needed:

```bash
keytool -genkeypair \
  -keystore platform/android/yataidon-release.jks \
  -alias yataidon \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass <store-password> -keypass <key-password> \
  -dname "CN=YataiDON, O=YataiDON, C=US"
```

### Debug APK

```bash
cd platform/android
./gradlew assembleDebug
```

Output: `platform/android/app/build/outputs/apk/debug/app-debug.apk`.

### Gradle options

| Property | Effect |
| --- | --- |
| `-PgfxBackend=bgfx` | Use the bgfx renderer instead of raylib |
| `-PbundleGameData=false` | Do not bundle `Songs/` in the APK (smaller update APK) |
| `-PcmakeVersion=<version>` | Override the CMake version requested from the SDK |

The release CI uses `-PgfxBackend=bgfx` and builds a second APK with `-PbundleGameData=false`.

## Install and run

`build_android.sh` builds the release APK, installs it on the connected device, and launches it:

```bash
export ANDROID_SDK_ROOT=$HOME/Android/Sdk
./build_android.sh
```

Or use `adb` directly:

```bash
adb install -r platform/android/app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.yataidon.app/com.yataidon.app.YataiDONActivity
```

Uninstall first when switching between differently signed builds:

```bash
adb uninstall com.yataidon.app
```

## Game data on the device

The app works in `/sdcard/YataiDON/`:

```
/sdcard/YataiDON/
  Songs/           ← bundled songs extracted from the APK on first launch
  Skins/           ← downloaded by the onboarding screen
  config.toml
  scores.db
  latest.log
```

On first launch the splash activity extracts the bundled `Songs/` without overwriting files that already exist. Skins are downloaded in-game during onboarding. The app requests `MANAGE_EXTERNAL_STORAGE`; grant it so the game can read and write `/sdcard/YataiDON/`.

## Notes

- **ABI:** only `arm64-v8a` is built.
- **API level:** `minSdk 31`, `targetSdk 35`, compiled against the NDK 30 toolchain.
- **Audio:** AAudio is used directly; PortAudio is bypassed on Android.
- **16 KB pages:** the native library is linked with `-Wl,-z,max-page-size=16384`.
- **CMake cache:** FetchContent downloads are cached in `.cmake-deps/`. Delete it to force a clean dependency fetch.
- **Host shaderc:** cross-compiled bgfx builds need a host `shaderc` in `.cmake-deps/bgfx-build/cmake/bgfx/`. Build a desktop bgfx tree first, or set `-DYATAIDON_HOST_SHADERC=<path>`.
