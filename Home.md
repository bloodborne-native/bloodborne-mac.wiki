# Bloodborne for macOS

> [!IMPORTANT]
> **This is an experimental project. Expect bugs and regressions.**
>
> We are developing our own CPU recompiler and native renderer, with many approaches and changes
> that diverge from the original bbport. These experiments can make this project less stable than
> other Bloodborne projects. Crashes, loading hangs and graphical corruption—including vertex
> explosions after playing for a while—are known risks during development.
>
> **Our goal is to make Bloodborne run natively**, with native CPU execution and a shared renderer
> for Vulkan and Metal. This is an independent development effort beyond porting bbport to macOS.
>
> For the dedicated macOS port of bbport, see **[bmy/bbport-mac](https://github.com/bmy/bbport-mac)**.
> It is a separate project and also describes itself as experimental. Please report problems with
> bloodborne-native [here](https://github.com/bloodborne-native/bloodborne-mac/issues).

A native Apple Silicon port of Bloodborne, with a launcher and in-game settings menu. The project is experimental and playable. It is built on [bbport](https://github.com/deadinside28/bloodborne_pc) by deadinside28, the Linux port it started from, and on [shadPS4](https://github.com/shadps4-emu/shadPS4); see [Credits and licenses](Credits-and-licenses).

**In progress:** a recompiler that turns the game's code, from your own copy, into native code. Every function is generated and the game runs on them; the work now is speed. See [bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp) and its [status page](https://github.com/bloodborne-native/bloodborne-recomp/wiki/Recompilation-status).

**You need your own decrypted Bloodborne dump with update 1.09. No game files are included.**

## Player guides

- [Installation](Installation)
- [Game files](Game-files)
- [Settings](Settings)
- [Saves](Saves)
- [Mods and patches](Mods-and-patches)
- [Performance](Performance)
- [Troubleshooting](Troubleshooting)

## Developer guides

- [Building from source](Building-from-source)
- [How it works](How-it-works)
- [Save manager roadmap](Save-manager)
- [macOS performance notes](https://github.com/bloodborne-native/bloodborne-runtime/wiki/macOS-performance)
- [Credits and licenses](Credits-and-licenses)
- Launcher source: [bloodborne-launcher](https://github.com/bloodborne-native/bloodborne-launcher), included in the macOS app as `launcher/app/`.
- The game itself: [bloodborne-runtime](https://github.com/bloodborne-native/bloodborne-runtime); the
  translator and the recompiler: [bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp)
  ([native arm64](https://github.com/bloodborne-native/bloodborne-recomp/wiki/Native-arm64),
  [recompilation](https://github.com/bloodborne-native/bloodborne-recomp/wiki/Recompilation))

Project: [bloodborne-native/bloodborne-mac](https://github.com/bloodborne-native/bloodborne-mac) · [Latest release](https://github.com/bloodborne-native/bloodborne-mac/releases/latest) · [Report an issue](https://github.com/bloodborne-native/bloodborne-mac/issues)

The launcher includes [new-version notifications](Updates) based on this app’s stable
GitHub releases (since 0.6.0).

## Pre-release stability check (2026-10-13)

Five further isolated openings and two self-contained downloaded-package openings passed, all
observed as successful. An empty project-cache opening passed too. Packaged copied-save
gameplay passed a 90-second hold at 47.3 FPS and 22.9 ms p90, without faults/assertions.
[Runtime stability](https://github.com/bloodborne-native/bloodborne-runtime/wiki/Stability)
records the excluded mixed-driver trial and remaining test limits. No new release was tagged.

App versions follow our own release scope and compatibility, independently of bbport. Upstream
versions remain compatibility/merge-history notes; our major versions can reflect our own
compatibility changes or product milestones. See [Building from source](Building-from-source).

[App 0.7.0](https://github.com/bloodborne-native/bloodborne-mac/releases/tag/v0.7.0) fixes the stretched
geometry (vertex explosions), missing walls, black sky and objects popping in after playing
for a while, and adds local trophy
tracking to the launcher. [App 0.6.0](https://github.com/bloodborne-native/bloodborne-mac/releases/tag/v0.6.0)
introduced the launcher, profiles/saves and changelog notices.
