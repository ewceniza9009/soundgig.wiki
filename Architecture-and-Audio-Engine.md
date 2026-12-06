# Architecture & Audio Engine

SoundGig Studio uses a **JavaScript control plane + native Rust DSP core** architecture in packaged Windows and Android builds, with an automatic **Web Audio API** fallback in browser-only sessions.

---

## 1. Core Audio & MIDI APIs by Platform

SoundGig Studio talks directly to each operating system's native low-level audio and MIDI stack rather than routing packaged instrument audio through a browser's `AudioContext`:

| Layer | Windows Desktop (Packaged Tauri v2) | Android Tablet / Phone (Packaged APK) | Browser-Only Mode (Dev / Fallback) |
|---|---|---|---|
| **Audio Output API** | **Windows WASAPI** via `cpal` (`crates/soundgig-host`) | **Google Oboe / AAudio** (`android/app/src/main/cpp/oboe_engine.cpp`) | **Web Audio API** (`AudioContext.destination`) |
| **Audio Thread Ownership** | Dedicated `soundgig-wasapi-host` thread owns the `!Send` `cpal::Stream` | `SoundGigOboe` C++ `onAudioReady` uses non-blocking `std::shared_lock(..., std::try_to_lock)` on `mEngineLock` (zero-filling on contention) and invokes `soundgig_engine_render` | Browser audio rendering thread (`FxRackManager` + Web Audio nodes) |
| **Stream Tuning & Recovery** | Supports `44.1 kHz` / `48 kHz`, selectable buffer frame sizes (whitelisted), and seamless output-device switching via `EngineSnapshot` + `WavRecorderTap` reattachment | `AAudio` Exclusive sharing mode, `Usage::Game`, `3x` burst sizing on `<= 128`-frame devices; uses Android system-default output route | `latencyHint: "interactive"`, Web Audio graph fallback |
| **Hardware MIDI API** | **WinMM / Windows MIDI** via `midir` (`MidiManager` with Running Status state machine, hotplug, & telemetry CC/program-change forwarding) | **Android MIDI API** (`android.media.midi` via `MidiInputManager.kt`) dispatching to `NativeAudio` JNI + telemetry CC/program-change forwarding | **Web MIDI API** (when supported and granted) + QWERTY keyboard |
| **UI ↔ Engine Bridge** | Allow-listed **Tauri v2 IPC** (`rustBridge._invoke`; `withGlobalTauri: false`) | Origin-locked **`@JavascriptInterface`** (`__SOUNDGIG_ANDROID__` -> JNI -> 38-symbol C-ABI) | In-process JS engines (`audio-core.js`, `multi-layer-engine.js`) |
| **DSP & Sample Rendering** | `soundgig-core::Engine` (Web Audio DSP bypassed on native note path) | `soundgig-core::Engine` via `libsoundgig_ffi.so` (Web Audio DSP bypassed on native note path) | JS PCM/synth engines + Web Audio `FxRackManager` |

> **Important qualification:** In packaged Windows and Android builds, instrument synthesis, `.sgig` sample playback, and supported DSP run in native Rust (`soundgig-core`), while the UI and scheduling/control logic still run in JavaScript. Real-world round-trip latency depends on the specific hardware, driver, and output route.

---

## 2. End-to-End Native Signal Flow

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
|  Windows (`crates/soundgig-tauri` + `crates/soundgig-host`):                         |
|    - `AppBackend` + `EngineState(RwLock<EngineHandle>)` + `EngineSnapshot`           |
|    - `soundgig-wasapi-host` thread (owns `!Send` `cpal::Stream`)                     |
|    - `MidiManager` (`midir` USB MIDI + Running Status state machine + hotplug)       |
|    - `BankCache` (LRU lossless `i16` `.sgig` cache) + strict `TritonDatabase`        |
|    - `MediaGrantRegistry` (per-file canonical path grants, 256 MiB cap)              |
|                                                                                      |
|  Android (`crates/soundgig-ffi` + `android/app/src/main/cpp/oboe_engine.cpp`):       |
|    - 38-symbol C-ABI (`libsoundgig_ffi.so`), `MAX_SUPPORTED_FRAMES = 16_384`         |
|    - `SoundGigOboe` (`AAudio` Exclusive, `Usage::Game`, `3x` burst on <=128 frames)  |
|    - `MidiInputManager` -> direct JNI note dispatch + telemetry CC/PC forwarding |
|    - Lazy on-demand `.sgig` extraction + latest-wins patch coalescing                |
+------------------------------------------+-------------------------------------------+
                                           |
                       Lock-Free `rtrb` (`0.4.1`) SPSC Ring Buffers:
                       - Control Command Ring (`EngineCommand`)
                       - Dedicated Hardware MIDI Ring (`MidiEvent`)
                       - WAV Recorder PCM Tap Ring (`131,072` `f32` samples)
                       - Deferred-Drop GC Ring (`2,048` + `256` spill buffer)
                                           v
+--------------------------------------------------------------------------------------+
|                  REAL-TIME AUDIO CORE (`crates/soundgig-core`)                       |
|  - 64-Voice Polyphonic Rompler (4-pt Catmull-Rom cubic Hermite, lossless `i16` PCM,  |
|    2 ms microfade voice stealing, natural damper/sostenuto/soft-pedal decay)         |
|  - 3-Osc + 5-Voice SuperSaw Virtual Analog (VA) Synth (TPT SVF, Hard Sync, Glide)    |
|  - Tonic Drone + Arpeggiator + 30 s Live Looper + Backing Media Deck + One-Shot SFX  |
|  - Studio FX Rack (Insert -> Stereo Chorus -> Ping-Pong Delay -> 8-Comb Freeverb +   |
|    +1-Octave Shimmer -> Soft-Clipper Safety Limiter; denormal-flushed)               |
|  - Master Bus -> `WavRecorderTap::push_stereo` (atomic stereo pair write)            |
+------------------------------------------+-------------------------------------------+
                                           v
                       WASAPI Output (Windows) / Oboe AAudio (Android)
```

---

## 3. Rust Workspace (6 Crates)

| Crate | Responsibility |
|---|---|
| `crates/soundgig-core` | Platform-independent real-time DSP engine (`Engine`, `EngineHandle`), voices/VA synth, FX rack (with live mix smoothing), `.sgig` reader, arpeggiator, looper, tonic drone, recorder tap, performance state. Defines `MAX_SUPPORTED_FRAMES = 16_384`, `MAX_LAYERS = 8`, `MAX_MASTER_GAIN = 3.4`. |
| `crates/soundgig-host` | Desktop host services: WASAPI audio I/O (`cpal`), `midir` USB MIDI (Running Status + hotplug), LRU `i16` `.sgig` bank cache, strict Triton DB resolution, media decode (`symphonia`), per-file media grants, settings/licensing. |
| `crates/soundgig-ffi` | 38-symbol `extern "C"` ABI (`libsoundgig_ffi.so`) consumed by Android: strict pointer/length/UTF-8/JSON bounds (`MAX_FFI_JSON_BYTES = 512 KiB`), `finite_clamp` / `sanitize_fx`, and SeqCst Dekker quiesce between `soundgig_engine_render` and `soundgig_engine_destroy`. |
| `crates/soundgig-tauri` | Windows Tauri v2 desktop shell: IPC allow-list, `EngineState`, `EngineSnapshot` device-switch recovery, `MediaGrantRegistry`, DPAPI license vault, bundled `studio/dist`. |
| `crates/soundgig-packer` | Offline `.sgig` bank authoring/packing CLI (`--single` supported) with 24-sample raised-cosine onset de-clicking (`apply_onset_declick`) and the same strict header/payload invariants as `soundgig-core`. |
| `crates/soundgig-desktop` | Standalone native desktop harness plus shared chord/demo databases. |

---

## 4. Lock-Free Real-Time Audio & MIDI Guarantees

The real-time audio callback (`Engine::render`, WASAPI callback, and Oboe `onAudioReady`'s non-blocking `std::try_to_lock` wrapper) and MIDI callback adhere to strict real-time rules:

1. **Zero Heap Allocations / Zero Locks / Zero Logging on RT Paths:** Verified across 8 audited workloads (multi-layer PCM+VA+FX render, Patch Remain + >64 voice stealing + Panic, 48-note Arpeggiator, Live Looper, Media Deck swaps, One-Shot triggers, WAV Recorder Tap reattachment, and MIDI Running Status + hotplug cycles) using a custom `#[global_allocator]` (`RtAuditAllocator`) in `rt_alloc_audit.rs` and `rt_midi_hotplug_audit.rs`.
2. **Deferred-Drop Garbage Collection:** Displaced heap owners (`Box<PatchState>`, `Arc<LoadedBank>`, `Arc<Vec<i16>>`, `Arc<Vec<f32>>`, `RecorderTap`) are never dropped on the audio thread. They are pushed to a lock-free `garbage_tx` SPSC ring (`2,048` slots + `256`-slot pre-allocated `overflow_gc` spill buffer = `2,304` deferred items) and reclaimed off-thread via `EngineHandle::drain_garbage()`.
3. **FFI Safety (`libsoundgig_ffi.so`):**
   - `MAX_SUPPORTED_FRAMES = 16_384`, `MAX_LAYERS = 8`, `MAX_FFI_JSON_BYTES = 524_288` (512 KiB), `sample_rate` clamped `4_000..=384_000` Hz.
   - Every untrusted float passes through `finite_clamp(v, lo, hi, fallback)` or `sanitize_fx` (never raw `.clamp()`, which propagates `NaN`).
   - `soundgig_engine_destroy` performs a **SeqCst Dekker quiesce** against `soundgig_engine_render` before freeing `Box<SgEngine>`.
   - **Panic & Unwind Policy (`docs/ffi-invariants.md`):** Production FFI paths return sentinel values (`false`, `0`, no-op) on bad input rather than panicking; under Rust 1.81+, any panic attempting to unwind out of `extern "C"` aborts the process rather than causing UB.

---

## 5. Cross-Host `3.4` Master-Gain Parity Contract

Every host enforces the identical `3.4` master-gain ceiling before downstream soft-clipper/limiter stages so patches feel consistent across Windows, Android, and Browser:

| Layer / Host | File | Constant / Clamp |
|---|---|---|
| Rust DSP Core (canonical) | `crates/soundgig-core/src/dsp.rs` | `pub const MAX_MASTER_GAIN: f32 = 3.4;` |
| Rust C-ABI / FFI | `crates/soundgig-ffi/src/lib.rs` | `finite_clamp(gain, 0.0, MAX_MASTER_GAIN, 2.85056)` |
| Windows Tauri Host | `crates/soundgig-tauri/src/main.rs` | `gain.clamp(0.0, MAX_MASTER_GAIN)` |
| Desktop Native Host | `crates/soundgig-desktop/src/main.rs` | `gain.clamp(0.0, MAX_MASTER_GAIN)` |
| Android JNI Bridge | `android/app/src/main/java/com/soundgig/app/MainActivity.kt` | `clampFinite(args.optDouble("gain", 2.85056).toFloat(), 0f, NativeAudio.MAX_MASTER_GAIN, 2.85056f)` (`MAX_MASTER_GAIN = 3.4f`) |
| Studio JS Frontend | `studio/src/audio/master-volume.js` | `export const MASTER_GAIN_MAX = 3.4;` (`masterGainFromNorm`, `masterGainFromPercent`, verified by `studio/tests/master-volume.test.js`) |
