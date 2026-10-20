# How it works

Bloodborne is a PS4 game: its code is x86-64 machine code written for the PS4's operating system
and GPU. Running it on a Mac takes three things: running x86-64 code on an arm64 CPU, providing
the PS4 system functions the game calls, and translating its graphics to the Mac's GPU.

## CPU: `bbcpu`, an x86-64 → arm64 translator

The game's code has no source, so it is translated block by block into arm64 code while the game
runs ([bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp), `src/cpu/`), with an
interpreter as a fallback.

- Guest registers live in host registers.
- CPU flags are only computed where something reads them.
- x86's strong memory ordering is kept with arm64 acquire/release accesses.
- A fuzzer checks each translation against the interpreter.

This is what lets the game run natively, without Rosetta 2. Details:
[Native arm64](https://github.com/bloodborne-native/bloodborne-recomp/wiki/Native-arm64).

## System: the PS4 runtime

The runtime ([`src/runtime_*.c`](src)) implements the PS4 operating system functions the
game uses: memory, threads, files, audio, controllers and saves.

## Graphics: a shadPS4-derived renderer on Metal

The renderer, derived from [shadPS4](https://github.com/shadps4-emu/shadPS4), translates the PS4
GPU's commands and shaders to Vulkan. [MoltenVK](https://github.com/KhronosGroup/MoltenVK) runs
that Vulkan on Metal. Development main also has an experimental native Metal renderer (the
launcher's Advanced → Renderer): the same renderer, with its commands, shaders and pipelines
encoded in Metal directly instead of through MoltenVK.

On top of the game's own rendering, the port adds:

- **Upscaling:** AMD FSR 3.1 renders the game below the output resolution and reconstructs a
  sharp image at the output resolution.
- **An in-game settings menu** (Dear ImGui), drawn over the game.

## The app

`Bloodborne.app` contains the game program, its libraries, a bundled Python and bash for the
start-up scripts, and the launcher ([bloodborne-launcher](https://github.com/bloodborne-native/bloodborne-launcher),
the `launcher/` submodule, Tauri with React). The
launcher writes the settings and starts `run.sh`. `run.sh` checks the game folder, prepares
patches and mods, and starts the game.

## Where it comes from

Almost everything that makes the game run (the loader, the PS4 runtime, the renderer and its
extensions, the upscalers and the patches) comes from
[bbport](https://github.com/deadinside28/bloodborne_pc), the Linux port this project started from as
a fork, and shadPS4. bloodborne_mac adds the macOS platform layer, the arm64 translator, the macOS
app and the recompiler. Upstream's README is kept in
[upstream/README.md](README).

## Four repositories

- **The app** (this repository): macOS packaging, releases and player guides. It puts the
  launcher and runtime into `Bloodborne.app` with its own bash, Python and libraries.
- **The launcher** ([bloodborne-launcher](https://github.com/bloodborne-native/bloodborne-launcher),
  in `launcher/`): Tauri and React; settings, saves, mods and patches, and starting the game.
  It is an independent submodule. macOS integration works today; Windows and Linux are planned.
- **The runtime** ([bloodborne-runtime](https://github.com/bloodborne-native/bloodborne-runtime), in
  `runtime/`): loads the game's executable, provides the PS4 system libraries it calls, and draws
  its graphics through Vulkan (MoltenVK on macOS; development main also has an experimental
  Metal renderer) with a renderer derived from shadPS4. Built on
  [bbport](https://github.com/deadinside28/bloodborne_pc).
- **The CPU layer** ([bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp), in
  `runtime/recomp/`): runs the game's x86-64 code on Apple Silicon, translated to arm64 as it runs,
  and the recompiler that turns it into native code ahead of time from your own copy.

Their own docs go into each one:
[runtime](https://github.com/bloodborne-native/bloodborne-runtime/blob/main/docs/guide/how-it-works.md),
[translator](https://github.com/bloodborne-native/bloodborne-recomp/blob/main/docs/ARM64_NATIVE.md),
[recompilation](https://github.com/bloodborne-native/bloodborne-recomp/blob/main/docs/RECOMPILATION.md).
