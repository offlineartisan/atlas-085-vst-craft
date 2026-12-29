# atlas-085-vst-craft

**Step studio** · Sync tape processing and slice repeats to tempo.

![Atlas 085 Step studio CLAP editor with Throw, Gate, Repeat and Bits controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [CraftedAudio/VST_Craft](https://github.com/CraftedAudio/VST_Craft) (MIT OR Apache-2.0) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Multi-brand Rust plugin collection (6 suites, vendored `nice-plug`)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-085-vst-craft/releases) page:

- **Linux (`x86_64`)**: `atlas-085-vst-craft-linux-x86_64.clap.tar.gz` — extract `atlas-085-vst-craft.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-085-vst-craft-macos-arm64.clap.tar.gz` — extract `atlas-085-vst-craft.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=85 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_085_vst_craft.so` to `atlas-085-vst-craft.clap`.
On macOS, package `target/release/libatlas_085_vst_craft.dylib` into `atlas-085-vst-craft.clap/Contents/MacOS/atlas-085-vst-craft`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
