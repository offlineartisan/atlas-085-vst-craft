# atlas-085-vst-craft

**Step studio** · Sync tape processing and slice repeats to tempo.

![Atlas 085 Step studio Scandinavian Portable CLAP editor with Throw, Gate, Repeat and Bits controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [CraftedAudio/VST_Craft](https://github.com/CraftedAudio/VST_Craft) (MIT OR Apache-2.0) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Scandinavian Portable UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Multi-brand Rust plugin collection (6 suites, vendored `nice-plug`)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-085-vst-craft/releases) page:

- **Linux (`x86_64`)**: `atlas-085-vst-craft-linux-x86_64.clap.tar.gz` — extract `atlas-085-vst-craft.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-085-vst-craft-macos-arm64.clap.tar.gz` — extract `atlas-085-vst-craft.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Scandinavian Portable** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
