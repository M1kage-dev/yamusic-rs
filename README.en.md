<div align="center">

<img src="docs/logo.png" width="112" height="112" alt="">

# Yandex Music RS for macOS

An unofficial Yandex Music client in Rust, Slint and Skia — this fork adds the macOS build.

[Русский](README.md) · **English**

</div>

The upstream project ([SpolzerMod/yamusic-rs](https://github.com/SpolzerMod/yamusic-rs)) ships
Windows, Linux and Android. It does not build for macOS, so this fork adds the macOS layer and
publishes the desktop package for Apple Silicon and Intel. Everything else is synced from upstream:
`1.0.15+upstream.1.2.1` is this fork's numbering, where `+upstream.1.2.1` is the upstream base.

The full feature list, memory numbers and FAQ are in the
[upstream README](https://github.com/SpolzerMod/yamusic-rs#readme); the committed copy of the
older version lives in [docs/upstream-readme-en.md](docs/upstream-readme-en.md).
For Windows, Linux and Android use the
[upstream releases](https://github.com/SpolzerMod/yamusic-rs/releases/latest).
Users of older Windows or Linux builds from this fork have to switch to upstream manually:
the in-app updater looks for releases in this repository.

## Install on macOS

Download the universal `.dmg` from [releases](https://github.com/M1kage-dev/yamusic-rs/releases/latest)
(Apple Silicon and Intel, SHA-256 in the release notes), open it and drag the app to Applications.
The build is signed ad-hoc and not notarized, so the first launch needs
«Системные настройки → Конфиденциальность и безопасность → Всё равно открыть»
(or `xattr -dr com.apple.quarantine "/Applications/Яндекс Музыка RS.app"`).

The app updates itself: it downloads the `.dmg`, verifies SHA-256, checks the bundle signature and
replaces the app after quitting.

## Build from source

Needs Xcode Command Line Tools and Rust 1.95+.

```bash
git clone https://github.com/M1kage-dev/yamusic-rs
cd yamusic-rs
cargo build --locked --release
tools/macos-app.sh --skip-build
open "target/macos/Яндекс Музыка RS.app"
```

`tools/macos-app.sh --universal --dmg` builds both architectures with `lipo` and packs the `.dmg`.

## What the fork adds

| | |
| --- | --- |
| Window | Native frame, transparent title bar, content under it, the real traffic lights; the app draws only its own mini-player button |
| Token | `secrets.json` next to the settings, mode `0600`. No Keychain: its ACL is bound to the build and asked for access after every update |
| Media | Media keys, AirPods and the Control Center «Now Playing» entry via `MPRemoteCommandCenter` / `MPNowPlayingInfoCenter`, with cover art |
| Theme | «System» follows light/dark live through winit's `ThemeChanged` |
| Autostart | LaunchAgent `~/Library/LaunchAgents/ru.devcv.yamusic-rs.plist` |
| Menu bar | `NSStatusItem` with show/hide, play-pause, previous/next and quit |
| Updates | In-app `.dmg` update with SHA-256 and signature checks |

Verified on macOS 27.2.1 (Apple Silicon): the app builds, launches, loads pages, downloads fonts,
shows the device-code login screen; `cargo test` and `clippy -D warnings` pass. Not verified live:
media keys on a playing track and autostart after reboot. The Intel slice builds in CI but was not
run on an Intel Mac.

## Repository layout

Since upstream 1.2 the project is a workspace: the app lives in the root, shared code (API, audio,
player, config) in `crates/core`, the platform layer in `src/platform`, the UI in `src/gui` and
`ui/*.slint`. The macOS files are `src/platform/sys/macos.rs`, `sys/unix.rs`, `nowplaying.rs`,
`tray_macos.rs`, `update_macos.rs`; packaging is `tools/macos-app.sh`.

Releases are tagged `vX.Y.Z+upstream.A.B.C`; the tag section in [CHANGELOG.md](CHANGELOG.md)
becomes the release description. CI runs tests and Clippy on Windows and Linux x86-64 and builds the
universal macOS `.dmg`; only the `.dmg` is published.

## License

GPL-3.0-only, same as upstream. The original project is by
[Spolzer](https://github.com/SpolzerMod). The Rust gear in the logo belongs to the Rust Foundation
(CC-BY 4.0).
