# Building on Windows (MSVC)

MSVC is **not currently supported**. Use [MSYS2 MinGW64](Building-Windows-MSYS2) instead.

The Windows build assumes a GNU toolchain:

- Release and Debug flags in `cmake/platform.cmake` are GCC/Clang flags (`-O2`, `-march=x86-64`, `-flto=auto`, `-static-libgcc`, `-static-libstdc++`, `-Wl,--allow-multiple-definition`), which MSVC rejects.
- The link step expects MinGW library names (`vorbis`, `FLAC`, `opus`, `ogg`, `mp3lame`, `mpg123`, `msvcrt`).
- The Windows runtime DLL copy step looks in the MinGW `bin` directory.
- CI only builds Windows with MinGW64; no MSVC configuration is tested.

If MSVC support is added later, this page should document the CMake generator, dependency prefixes, and runtime DLL layout for it.
