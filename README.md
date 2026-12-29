# atlas-113-hpr-vst3

**Three residues** · Separate harmonic, percussive and residual energy.

![Atlas 113 Three residues CLAP editor with Harmonic, Percussive, Residue and Contrast controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [turuluu/HPR_VST3](https://github.com/turuluu/HPR_VST3) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Harmonic-Percussive-Residual (HPR) real-time source separation wrapped as a VST3

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-113-hpr-vst3/releases) page:

- **Linux (`x86_64`)**: `atlas-113-hpr-vst3-linux-x86_64.clap.tar.gz` — extract `atlas-113-hpr-vst3.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-113-hpr-vst3-macos-arm64.clap.tar.gz` — extract `atlas-113-hpr-vst3.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=113 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_113_hpr_vst3.so` to `atlas-113-hpr-vst3.clap`.
On macOS, package `target/release/libatlas_113_hpr_vst3.dylib` into `atlas-113-hpr-vst3.clap/Contents/MacOS/atlas-113-hpr-vst3`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
