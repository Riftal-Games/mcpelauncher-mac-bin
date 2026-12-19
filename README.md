# mcpelauncher-mac-bin

Prebuilt support libraries that [bmac](https://github.com/Riftal-Games/bmac)'s engine,
[bmac-core](https://github.com/Riftal-Games/bmac-core), loads beside the game on macOS. None of them is a game
file.

The files come from [minecraft-linux/mcpelauncher-mac-bin](https://github.com/minecraft-linux/mcpelauncher-mac-bin)
at commit `24794e34aaf11130022e915d0986e6116877cac4` (branch `v0.16.0`). Everything under `lib/` is unchanged;
this README replaces upstream's, whose text is kept at the end. This repository does not carry upstream's
history, and it leaves out upstream's `lib/native/*/libfmod.dylib`: FMOD is proprietary and is not redistributed
here. Without it the engine uses the game's own audio library.

Upstream has no licence file, and this note does not claim a licence for these files. What upstream says about
where each one comes from:

- `lib/arm64-v8a/libc.so`, `liblog.so`, `libjnivmsupport.so`: see [lib/arm64-v8a/README.md](lib/arm64-v8a/README.md).
- `lib/*/libsqliteX.so`: upstream's README, kept below.

## Upstream's README

sqlite Version 3.50.4 (2025-07-30) libs from https://sqlite.org/index.html
