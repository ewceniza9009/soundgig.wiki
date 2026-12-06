# SoundGig Studio Wiki

Welcome to the official documentation and engineering wiki for **SoundGig Studio** — a portable live keyboard workstation built by solo developer and musician **Erwin Wilson Ceniza**.

> **Current Production Release:** [`v2.5.0`](https://github.com/ewceniza9009/soundgig/releases/tag/v2.5.0) · Build `16` (`2026-12-06`) · Android `versionCode 20500`

---

## Project Vision

SoundGig Studio bridges two crafts: **real-time systems/audio engineering** and **live keyboard performance**.

The goal is simple: sit down with a Windows laptop or an Android tablet, plug in a USB MIDI controller (or play directly on the multi-touch keybed), and have your sounds, 4-timbre combis, splits, FX chains, tonic drone, grooves, chord pads, backing player, and emergency recovery controls ready in one consistent workstation.

---

## High-Level System Overview

```mermaid
flowchart TD
    UI["Studio Workstation UI (Vite ES6 + CSS3)<br/>Stage HUD · 8 Workspaces · Multi-Touch Keybed · Kaoss X/Y"]

    UI -->|"Windows: Allow-Listed Tauri v2 IPC"| WIN["Windows Native Host<br/>soundgig-tauri + soundgig-host<br/>WASAPI (cpal) + USB MIDI (midir)"]
    UI -->|"Android: Origin-Locked @JavascriptInterface -> JNI"| AND["Android Native Host<br/>Kotlin + C++ SoundGigOboe<br/>Oboe/AAudio + Android USB/OTG MIDI"]
    UI -.->|"Browser-Only Fallback"| WEB["Web Audio API Fallback<br/>JS PCM/Synth + FxRackManager + Web MIDI"]

    WIN -->|"Lock-Free rtrb SPSC Rings"| CORE["soundgig-core (Real-Time Rust DSP)<br/>64-Voice Rompler · VA Synth · FX Rack · Drone · Looper · Arp"]
    AND -->|"38-Symbol C-ABI (soundgig-ffi) + rtrb SPSC"| CORE

    CORE --> OUT_W["WASAPI Audio Out (Windows)"]
    CORE --> OUT_A["Oboe / AAudio Out (Android)"]
```

---

## What's Inside `v2.5.0`

| Area | Highlights |
|---|---|
| **Native Audio Engine** | Lock-free Rust DSP core (`soundgig-core`) with 64-voice lossless `i16` `.sgig` rompler across 343 banks (with 24-sample raised-cosine onset de-clicking in `soundgig-packer`), 3-osc + 5-voice SuperSaw VA synth, smooth parameter ramping on live FX mix changes, arpeggiator, continuous tonic drone, 30s stereo looper, WAV recorder tap, and `rtrb 0.4.1`. |
| **Core Platform Audio & MIDI APIs** | **Windows:** WASAPI via `cpal` on a dedicated `soundgig-wasapi-host` thread with seamless device-switch recovery and `midir` USB MIDI. **Android:** Google Oboe (`AAudio` Exclusive, `Usage::Game`) via 38-symbol C-ABI (`libsoundgig_ffi.so`) + Android USB/OTG MIDI. **Browser:** Web Audio API fallback. Includes **MIDI Smart Auto-Learn** (`midi-learn.js`) with controller profile auto-detection and cross-platform telemetry CC/program-change forwarding. |
| **Stage-First HUD** | Direction **A + B-lite** layout: always-visible active sound, active-rig chip, shared `3.4` master volume, sticky `PANIC` (+ mobile fallback), named active tools readout, grouped `LAT`/`MEM` system status readouts (duplicate `PRO` removed, Android fullscreen toggle hidden), Triton LCD overlap protection, top-anchored `visualViewport`-aware Patch Search Sheet, Dark Studio & Sunlight Light contrast tokens, and unified stroke SVG icons. |
| **Saved FX Settings & Isolation** | Rewritten per-patch Saved FX Settings (`fx-patch-memory.js` schema v2 with v1 migration, `SAVE NEW`, in-place `UPDATE SAVED`, `RENAME`, active/modified tracking, **Keep** protection, confirmed deletion, and strict patch-key isolation on switches). |
| **Performance Workspaces** | 4-timbre **STAGE** mixer (8 scenes), **SPLIT** live 88-key dual-zone map, **CHORDS** MPC pads, **GROOVES** (12 synchronized loops + 4×4 MPC finger-drumming Drum Kits + 8-category live SFX soundboard), **DEMO** piano tutor, and **PLAYER** OLED media deck. |
| **Security & Licensing** | Tauri v2 CSP + `withGlobalTauri: false`, allow-listed IPC, per-file canonical media grants, fail-closed Android release signing guard, Ed25519 offline signed licensing with DPAPI/Keystore tamper-resistant vault, plus clear `LICENSE` (source-available) and `NOTICE.md` (audio/trademark separation). |

---

## Wiki Navigation

### For Performers
- **[Live Stage & Workspace Guide](Live-Stage-and-Workspace-Guide)** — Complete guide to the Stage HUD, all 8 workspace tabs, multi-touch keyboard, Kaoss X/Y Pad, MIDI Smart Auto-Learn, and Android tablet ergonomics.
- **[Sound Engine & FX Reference](Sound-Engine-and-FX-Reference)** — Deep dive into the 64-voice rompler, VA synth, Tonic Drone, Arpeggiator, Looper, 12 Groove Loops, 4×4 MPC Drum Kits, FX signal chain, live FX mix smoothing, and Per-Patch Saved FX Settings & History.

### Engineering Deep Dives
- **[Architecture & Audio Engine](Architecture-and-Audio-Engine)** — Full signal flow, Core Audio APIs (**WASAPI**, **Oboe/AAudio**, **Web Audio**, **midir / Android MIDI**), 6-crate Rust workspace, lock-free SPSC rings, 38-symbol C-ABI FFI invariants, and the 6-host `3.4` master-gain contract.
- **[Android & Touch Engineering](Android-and-Touch-Engineering)** — Android JNI/Oboe pipeline, lazy `.sgig` bank extraction, multi-touch keybed geometry caching, Kaoss X/Y touch isolation, soft-keyboard handling, and known device notes (`N-1`).
- **[Security & Licensing Architecture](Security-and-Licensing-Architecture)** — CSP/XSS hardening, allow-listed native bridges, `MediaGrantRegistry`, Ed25519 + DPAPI/Keystore vault design, and automated security suites.

### Build, Quality & Legal
- **[Installation & Releases](Installation-and-Releases)** — Official `v2.5.0` installers, SHA-256 checksums, Android release certificate verification, and building from source.
- **[Development & Testing](Development-and-Testing)** — Repo layout, contributor toolchain, UI module & CSS boundaries, frontend/Rust/Android verification gates, version sources, and LLM/Agent skill architecture.
- **[Contributing guide](https://github.com/ewceniza9009/soundgig/blob/main/CONTRIBUTING.md)** and [pull request template](https://github.com/ewceniza9009/soundgig/blob/main/.github/PULL_REQUEST_TEMPLATE.md) — contribution workflow, project guardrails, and PR checklist.
- **[Licensing & Legal](Licensing-and-Legal)** — Source-available `LICENSE`, `NOTICE.md` code-vs-audio separation, trademark disclaimer, third-party dependencies, and contributions.
