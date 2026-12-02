# Sound Engine & FX Reference

This page documents the synthesis, sampling, performance engines, FX signal chain, and per-patch FX memory inside **SoundGig Studio v2.4.0**.

---

## 1. 64-Voice Polyphonic Rompler (`.sgig` Lossless PCM)

- **Format:** Custom `.sgig` lossless 16-bit (`i16`) multi-velocity, multi-zone sample banks authored offline via `crates/soundgig-packer` and loaded through an LRU `BankCache` (`soundgig-host` on Windows; on-demand extraction in `oboe_engine.cpp` on Android).
- **Resampling & Articulation:**
  - 4-point **Catmull-Rom cubic Hermite** interpolation for clean pitch transposition.
  - **2 ms microfade voice stealing** when polyphony exceeds 64 voices, preventing clicks during dense sustained passages.
  - Full acoustic pedal modeling: **Damper (Sustain)**, **Sostenuto**, and **Soft Pedal** (`Una Corda`), plus per-note velocity curves (`Linear`, `Punch`, `Soft`).
- **Patch Remain:** Switching patches while holding notes or sustain lets ringing voices finish naturally on their prior `Arc<LoadedBank>` / `Box<PatchState>`, retiring displaced owners to the off-thread `DeferredDrop` ring so the audio thread never deallocates.

---

## 2. Virtual Analog (VA) Synthesizer

- **Oscillators:** 3 oscillators + 5-voice detuned **SuperSaw** mode, Hard Sync, and legato portamento/glide.
- **Filter:** Topology-Preserving Transform **State Variable Filter (TPT SVF)** with real-time cutoff scaling from the Kaoss X/Y Pad (`0.05×` to `4.0×`).
- **Modulation:** Pitch bend (`±24` semitones FFI range; `±2` semitones default wheel), Mod Wheel (`0.0..=1.0`), and Expression (`0.0..=1.0`).

---

## 3. Built-In Performance Engines

| Engine | Core Behavior | Real-Time Safety |
|---|---|---|
| **4-Timbre Combi & Split** | Up to 8 engine layers (`MAX_LAYERS = 8`), per-layer key range, velocity range, octave (`-4..=+4`), gain, pan, insert FX, and reverb sends. | Pre-allocated layer descriptors; atomic patch swap + `DeferredDrop`. |
| **Tonic Drone** | Continuous ambient pad engine (`root_note`, `volume`, `brightness_hz`) persisting cleanly across patch switches. | Rendered directly in `soundgig-core::Engine::render`. |
| **Arpeggiator** | Latch mode, up to 4 octaves, BPM (`30–300`), gate (`0.1–1.0`), monotonic native clock (`audioCore.now()`). | Pre-allocated `held_notes` (`Vec::with_capacity(128)`) + in-place `sort_unstable_by_key` (0 allocs). |
| **30s Live Looper** | `Rec -> Play -> Overdub -> Stop -> Clear` stereo clip looper. | Fixed pre-allocated 30-second stereo buffers (0 allocs). |
| **12 Backing Groove Loops & 4×4 MPC Drum Kits** | 12 synchronized 4-bar groove loops + 16 drum kits + multi-category SFX/Vox soundboard. | Native one-shot bank triggers (`TriggerOneShot`) or Web Audio fallback. |
| **WAV Master Recorder** | Lossless 16-bit WAV capture via lock-free `WavRecorderTap` ring (`131,072` `f32` samples). Survives Windows audio device switches via handle reattachment. | Displaced recorder tap sent to `DeferredDrop::RecorderTap`. *(Wired on Windows & Browser; Android `REC` is a tracked optional follow-up.)* |

---

## 4. Studio FX Rack Signal Chain

In `soundgig-core`, active audio flows through a denormal-flushed stereo FX chain:

```text
Layer Voices (Rompler + VA + Drone + Looper + SFX)
   │
   ▼
Insert FX (Drive / EQ / Phaser / Tremolo / Bitcrusher / Rotary / Compressor)
   │
   ▼
Stereo Chorus
   │
   ▼
Ping-Pong Tape Delay (tempo-synced divisions)
   │
   ▼
8-Comb Freeverb Hall/Plate + +1-Octave Shimmer Reverb
   │
   ▼
Master Gain (shared 0.0 ..= 2.2 ceiling across all hosts)
   │
   ▼
Soft-Clipper / Safety Limiter (guarantees finite output)
   │
   ▼
WavRecorderTap::push_stereo ──► WASAPI / Oboe AAudio Output
```

All FX parameters crossing the FFI boundary are sanitized via `sanitize_fx(&mut cfg)` and `finite_clamp(v, lo, hi, fallback)` — never raw `.clamp()` — so `NaN` or `±Inf` can never destabilize IIR filters or delay lines.

---

## 5. Per-Patch FX Version History (`studio/src/storage/fx-patch-memory.js`)

Introduced in PR #22 and included in `v2.4.0`:

- **Stable Per-Patch Identity:** Each program, combi, or custom sound resolves to a deterministic patch key, eliminating FX carryover when switching patches.
- **Schema v2 with Automatic v1 Migration:** Seamlessly upgrades earlier single-snapshot v1 entries into versioned per-patch history without losing saved presets.
- **Explicit Save Only:** Only clicking **SAVE PATCH FX** creates a new history entry; switching presets or deleting history entries never mutates the live active FX state unexpectedly.
- **Retention & Bounds:**
  - Keeps up to **20 unretained entries per patch** and up to **50 patches** overall.
  - Marking an entry **Keep** protects it from automatic pruning.
  - Permanent deletion requires explicit confirmation.
  - Storage quota or write failures are surfaced to the user instead of silently discarding retained data.
