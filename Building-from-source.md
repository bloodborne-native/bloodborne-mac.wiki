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
