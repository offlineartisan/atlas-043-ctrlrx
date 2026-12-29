# atlas-043-ctrlrx

**Control surface** · Sequence linked MIDI controller movements.

![Atlas 043 Control surface CLAP editor with Range, Register, Gate and Dynamics controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [damiensellier/CtrlrX](https://github.com/damiensellier/CtrlrX) (BSD-3-Clause) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Enhanced CTRLR hardware synth editor & MIDI controller

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-043-ctrlrx/releases) page:

- **Linux (`x86_64`)**: `atlas-043-ctrlrx-linux-x86_64.clap.tar.gz` — extract `atlas-043-ctrlrx.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-043-ctrlrx-macos-arm64.clap.tar.gz` — extract `atlas-043-ctrlrx.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=43 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_043_ctrlrx.so` to `atlas-043-ctrlrx.clap`.
On macOS, package `target/release/libatlas_043_ctrlrx.dylib` into `atlas-043-ctrlrx.clap/Contents/MacOS/atlas-043-ctrlrx`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
