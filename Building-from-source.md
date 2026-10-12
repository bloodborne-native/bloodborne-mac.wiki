# Building from source

## Requirements

- A Mac with Apple Silicon. macOS 15 or newer is recommended.
- Xcode Command Line Tools and [Homebrew](https://brew.sh):

  ```bash
  brew install bash pkgconf glslang nasm cmake ninja
  ```

- Node 22+ and Rust (the launcher is a [Tauri](https://tauri.app) app).
- A game folder prepared as in [Game files](Game-files).

## Build

```bash
git clone --recursive https://github.com/bloodborne-native/bloodborne-mac.git
cd bloodborne-mac
bash runtime/build.sh                          # the game; the first run also builds runtime/deps/
bash packaging/macos.sh                        # Bloodborne.app and its DMG in dist/
```

`runtime/` is [bloodborne-runtime](https://github.com/bloodborne-native/bloodborne-runtime), with
[bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp) inside it as
`runtime/recomp/`. To run the game without the app:
`BB_GAME_DIR=/path/to/your/game bash runtime/run.sh` (the runtime's
[building guide](https://github.com/bloodborne-native/bloodborne-runtime/blob/main/docs/guide/building.md)
lists the environment variables and developer tools).

The launcher lives in [`launcher/app`](https://github.com/bloodborne-native/bloodborne-mac/tree/main/launcher/app):
`npm run dev` previews it in a browser with sample data, `npm run tauri dev` runs it against
`runtime/`.

Releases are built by GitHub Actions: pushing a `v*` tag builds the DMG and publishes a release.

## Moving a development checkout

macOS dependencies contain absolute installation paths, and CMake caches record the original
source/build directories. A moved checkout can fail before the game starts with a missing
`@rpath/libbbgpu.dylib`, even when the library exists in the new directory.

Preserve or remove the old `runtime/deps/macos-arm64` prefix and generated CMake build directories
under `runtime/deps/build-arm64`, retaining downloaded archives. Preserve or remove
`runtime/out/gpu-arm64` as well. Rebuild dependencies at the new path, then rebuild the runtime:

```sh
BB_ARCH=arm64 bash runtime/scripts/macos/build-deps.sh
bash runtime/build.sh --test
```

Do not move or reset the player's data directory to fix this build error. Packaged applications
use rebased library paths and do not depend on the development checkout's location.
