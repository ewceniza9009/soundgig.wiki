# SoundGig Studio Wiki

Welcome to the official wiki for **SoundGig Studio** — a portable live keyboard workstation built by solo developer and musician **Erwin Wilson Ceniza**.

> **Current Release:** [`v2.4.0`](https://github.com/ewceniza9009/soundgig/releases/tag/v2.4.0) (Build `13` · Android `versionCode 20400` · `2026-12-01`)

---

## What is SoundGig Studio?

SoundGig Studio pairs a dense, stage-ready workstation UI (**Vite ES6 + CSS3**) with a real-time native **Rust DSP audio engine** (`soundgig-core`) on **Windows 10/11 (x64, Tauri v2 + WASAPI)** and **Android 8.0+ (ARM64, Oboe/AAudio)**, with an automatic **Web Audio** fallback for browser-only sessions.

It is designed for performers who want their sounds, layers, splits, effects, grooves, chord pads, tonic drone, backing deck, and live controls in one familiar rig across laptop and tablet.

## Key Highlights (`v2.4.0`)

- **Native Rust Audio Core (`soundgig-core`):** 64-voice polyphonic rompler (lossless 16-bit `.sgig` banks, 4-point Catmull-Rom interpolation), 3-osc + 5-voice SuperSaw VA synth, studio FX rack, arpeggiator, tonic drone, 30s looper, and WAV recorder tap — all communicating over lock-free bounded `rtrb` SPSC rings with deferred-drop reclamation.
- **Stage-First HUD & Search:** Always-visible active-rig chip, sticky `PANIC` button with mobile-tab fallback, named active tools readout, Dark Studio & Sunlight Light contrast tokens, unified stroke SVG icons (zero OS emojis), and a top-anchored `visualViewport`-aware **Patch Search Sheet**.
- **Per-Patch FX Version History:** Bounded per-patch FX snapshots with automatic v1 migration, live preview/restore, **Keep** protection, and confirmed deletion.
- **Tactile Live Workspaces:** 4-timbre **STAGE** mixer with 8 scenes & recessed fader wells, **SPLIT** live 88-key dual-zone map, **CHORDS** MPC pads, **GROOVES** (12 synchronized loops + ergonomic 4×4 MPC finger-drumming Drum Kits), **DEMO** piano tutor, and **PLAYER** backing media deck.
- **Tablet Touch Ergonomics:** Multi-touch keybed with isolated Kaoss X/Y Pad and toggleable magnified Pitch/Mod Performance Wheels.

## Wiki Contents

| Page | What You'll Find |
|---|---|
| **[Architecture & Audio Engine](Architecture-and-Audio-Engine)** | Native vs. browser signal flow, Rust workspace crates, real-time audio invariants, and the shared `2.2` master-gain contract. |
| **[Live Stage & Workspace Guide](Live-Stage-and-Workspace-Guide)** | Walkthrough of the Stage HUD, all 8 workspace tabs, multi-touch keyboard, Kaoss X/Y Pad, and Android ergonomics. |
| **[Installation & Releases](Installation-and-Releases)** | Official `v2.4.0` downloads (Windows Setup `.exe`, Windows Portable `.7z`, Signed Android APK), SHA-256 verification, and local build commands. |
| **[Development & Testing](Development-and-Testing)** | Repository layout, UI module boundaries, CSS partial architecture, verification gates, and agent/LLM documentation map. |
| **[Licensing & Legal](Licensing-and-Legal)** | Source-available `LICENSE` terms, code-vs-audio boundaries (`NOTICE.md`), trademark disclaimer, and contributing guidelines. |
