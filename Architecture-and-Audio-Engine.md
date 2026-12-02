# Architecture & Audio Engine

SoundGig Studio uses a **JS control plane + native Rust DSP core** architecture in packaged Windows and Android builds, with an automatic **Web Audio** fallback in browser-only sessions.

---

## 1. Audio-Path Matrix

| Mode | Synthesis & Samples | Effects | MIDI Input | Audio Output |
|---|---|---|---|---|
| **Windows Desktop (Tauri v2)** | `soundgig-core::Engine` renders notes and lossless `.sgig` PCM samples; UI commands cross the allow-listed Tauri IPC bridge. | Native Rust receives patch & FX state; Web Audio DSP is bypassed on the native note path. | USB MIDI via `midir` in `soundgig-host`; UI keyboard via Tauri IPC. | Native host owns WASAPI (`cpal`). |
| **Android Tablet / Phone** | `soundgig-core::Engine` via 38-symbol C-ABI (`soundgig-ffi`) and JNI; `.sgig` banks extracted on demand. | Native Rust receives patch & FX state; Web Audio DSP bypassed on the native note path. | USB/OTG MIDI via `MidiInputManager` -> `NativeAudio` JNI; UI keyboard via origin-locked `@JavascriptInterface`. | `SoundGigOboe` owns Oboe/AAudio stream. |
| **Browser-Only (Dev / Fallback)** | JavaScript PCM/synth engines using Web Audio. | `FxRackManager` Web Audio graph. | Web MIDI API (where supported) + QWERTY keyboard. | `AudioContext.destination`. |

---

## 2. Native Signal Flow

```text
+--------------------------------------------------------------------------------------+
|             STUDIO WORKSTATION UI (Vite ES6 + CSS3; JavaScript controls)              |
|  Gig HUD | MAIN (Triton) | STAGE (4-Timbre) | SPLIT | FX | CHORDS | GROOVES | DEMO   |
|         88-Key Multi-Touch Keyboard + Kaoss X/Y + Pitch/Mod Wheels + Media Deck      |
+------------------------------------------+-------------------------------------------+
                                           |
             Windows: Tauri v2 IPC         |         Android: Origin-Locked
             (`rustBridge._invoke`         |         `@JavascriptInterface`
              allow-list, no global Tauri) |         (`__SOUNDGIG_ANDROID__` -> JNI)
                                           v
+--------------------------------------------------------------------------------------+
|                       NATIVE HOST & BRIDGE LAYER                                     |
|  Windows (`crates/soundgig-tauri` + `crates/soundgig-host`)                          |
|  Android (`crates/soundgig-ffi` + `android/app/src/main/cpp/oboe_engine.cpp`)        |
+------------------------------------------+-------------------------------------------+
                                           |
                       Lock-Free `rtrb` SPSC Ring Buffers:
                       - Control Command Ring (`EngineCommand`)
                       - Dedicated Hardware MIDI Ring (`MidiEvent`)
                       - WAV Recorder PCM Tap Ring (`131,072` `f32` samples)
                       - Deferred-Drop GC Ring (`2,048` + `256` spill buffer)
                                           v
+--------------------------------------------------------------------------------------+
|                  REAL-TIME AUDIO CORE (`crates/soundgig-core`)                       |
|  - 64-Voice Polyphonic Rompler (4-pt Catmull-Rom, lossless `i16` PCM, 2 ms microfade)|
|  - 3-Osc + 5-Voice SuperSaw Virtual Analog (VA) Synth (TPT SVF, Hard Sync, Glide)    |
|  - Tonic Drone + Arpeggiator + 30 s Live Looper + Backing Media Deck + One-Shot SFX  |
|  - Studio FX Rack (Insert -> Chorus -> Ping-Pong Delay -> Freeverb + Shimmer ->      |
|    Soft-Clipper Safety Limiter; denormal-flushed)                                    |
+------------------------------------------+-------------------------------------------+
                                           v
                       WASAPI Output (Windows) / Oboe AAudio (Android)
```

---

## 3. Rust Workspace Crates

| Crate | Responsibility |
|---|---|
| `crates/soundgig-core` | Platform-independent real-time DSP engine (`Engine`, `EngineHandle`), voices/VA synth, FX rack, `.sgig` decoder, arpeggiator, looper, tonic drone, recorder tap. Defines `MAX_SUPPORTED_FRAMES = 16_384`, `MAX_LAYERS = 8`, `MAX_MASTER_GAIN = 2.2`. |
| `crates/soundgig-host` | Desktop host services: WASAPI audio I/O, `midir` USB MIDI (Running Status + hotplug), LRU `i16` `.sgig` bank cache, Triton DB resolution, media decode, per-file media grants, settings/licensing. |
| `crates/soundgig-ffi` | 38-symbol C-ABI (`libsoundgig_ffi.so`) consumed by Android: strict bounds, UTF-8/JSON caps, `finite_clamp` / `sanitize_fx`, SeqCst Dekker quiesce between render and destroy. |
| `crates/soundgig-tauri` | Windows Tauri v2 desktop shell: IPC command allow-list, `EngineState`, `EngineSnapshot` device-switch recovery, media grant registry, bundled `studio/dist`. |
| `crates/soundgig-packer` | Offline `.sgig` bank authoring/packing CLI using the same strict header/payload invariants as `soundgig-core`. |
| `crates/soundgig-desktop` | Standalone native desktop harness plus shared chord/demo databases. |

---

## 4. Real-Time & Output Invariants

- **Lock-free, zero-allocation audio & MIDI callbacks:** `soundgig-core::Engine::render`, WASAPI callback, and Oboe `onAudioReady` perform zero heap allocations, zero locks, and zero logging, with deferred-drop garbage collection off the audio thread (verified by `rt_alloc_audit` and `rt_midi_hotplug_audit`).
- **Shared `2.2` Master-Gain Contract:** Every host enforces the exact same `2.2` master-gain ceiling before downstream limiter/soft-clip protection:
  - `crates/soundgig-core/src/dsp.rs` (`MAX_MASTER_GAIN = 2.2`)
  - `crates/soundgig-ffi/src/lib.rs` (`finite_clamp(..., 0.0, MAX_MASTER_GAIN, 0.92)`)
  - `crates/soundgig-tauri/src/main.rs` & `crates/soundgig-desktop/src/main.rs` (`gain.clamp(0.0, MAX_MASTER_GAIN)`)
  - `android/app/src/main/java/com/soundgig/app/MainActivity.kt` (`clampFinite(..., 0f, 2.2f, 0.92f)`)
  - `studio/src/audio/master-volume.js` (`MASTER_GAIN_MAX = 2.2`, verified by `studio/tests/master-volume.test.js`)

See `docs/architecture.md`, `docs/audio-path-matrix.md`, `docs/ffi-invariants.md`, `docs/rt-audit.md`, and `docs/ui-module-boundaries.md` in the repository for full source references.
