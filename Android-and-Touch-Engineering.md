# Android & Touch Engineering

Running a dense live keyboard workstation smoothly on Android tablets (such as the Xiaomi Pad 6) and phones requires careful native audio, JNI bridge, and multi-touch WebView engineering.

---

## 1. Android Native Audio Stack (Oboe / AAudio + JNI + Rust FFI)

```text
Studio WebView (HTML/JS/CSS)
   │  Origin-locked @JavascriptInterface (__SOUNDGIG_ANDROID__)
   │  Direct primitive JNI fast paths: noteOn(note, vel), noteOff(note), pitchBend, modWheel
   ▼
MainActivity.kt ──► NativeAudio.kt (JNI) ──► oboe_engine.cpp (C++ SoundGigOboe)
   │                                              │
   │  Android USB/OTG MIDI                        │  Calls 38-symbol C-ABI
   │  (MidiInputManager.kt) ──────────────────────┤  libsoundgig_ffi.so (arm64-v8a)
   ▼                                              ▼
Oboe AAudio Stream (Exclusive, Usage::Game) ◄── soundgig-core::Engine::render()
```

### Key Android Native Engineering Details
- **Zero-JSON Direct JNI Hot Paths:** Touch-keyboard note events (`noteOn`, `noteOff`, `pitchBend`, `modWheel`) use direct primitive `@JavascriptInterface` methods in `MainActivity.kt`, eliminating JSON serialization overhead during rapid multi-finger glissandos.
- **Oboe / AAudio Configuration (`oboe_engine.cpp`):** Uses Google Oboe targeting `AAudio` Exclusive mode with `Usage::Game` and `3x` burst sizing on `<= 128`-frame bursts; `onAudioReady` uses non-blocking `std::shared_lock(..., std::try_to_lock)` on `mEngineLock` (zeroing on contention) and calls `soundgig_engine_render` with zero allocations. `oboe_engine.cpp` also caches and reapplies both master gain (`3.4` ceiling) and FX JSON across stream restarts.
- **Lazy On-Demand `.sgig` Extraction:** Bundles all 343 lossless `.sgig` banks inside the APK (`arm64-v8a`, `< 2 GiB`) and extracts banks lazily on demand with latest-wins patch coalescing so fast patch browsing never stalls the audio thread.
- **Android Hardware USB/OTG MIDI:** `MidiInputManager.kt` listens to `android.media.midi`, routes hardware controller events directly to `NativeAudio` JNI, and forwards telemetry CC and program changes into Studio's MIDI Smart Auto-Learn control plane.
- **Single-Source Catalog & Fail-Closed Signing (`build.gradle.kts`):** Syncs `assets/triton_programs.json` into Android assets during Gradle `preBuild` (`syncTritonProgramsAsset`) and enforces fail-closed release signing.
- **120Hz/144Hz WebView GPU Acceleration:** `html.sg-android-native` disables expensive full-screen `backdrop-filter` GPU readbacks on Android WebView so touch feedback and scrolling stay crisp.

---

## 2. Multi-Touch Keybed & Kaoss X/Y Pad Isolation

Hard-won invariants enforced in `studio/src/components/virtual-keyboard.js` and `studio/src/components/xy-pad-ui.js`:

1. **Cached Key Geometry with Lazy Refresh:** Key bounding rects (`whiteGeom`, `blackGeom`) are cached once per gesture (`markGeomDirty` on scroll, resize, `toggleXyPad()`, and `toggleSideWheels()`) — never recalculated per `touchmove` frame.
2. **Spatial Hysteresis:** Prevents accidental rapid re-triggering near black/white key borders during expressive vertical finger slides.
3. **Kaoss X/Y Pad & Side Wheels Touch Isolation (Fixed in `v2.4.0`):**
   - `getKeyFromPoint(x, y)` rejects points inside active control bays (`#xy-pad-mount`, `#side-wheels-bay`) **and** outside `#piano-roll-container`'s visible bounding rect — ensuring horizontally scrolled keys sitting behind the left-hand X/Y bay can never fire.
   - `triggerPointerMove(id, clientX, clientY)` immediately returns if `!this.activeTouches.get(id)`, so a finger starting on the Kaoss X/Y Pad or Performance Wheels can never trigger a piano key while dragging even if your other hand is holding a chord.
   - `xy-pad-ui.js` stops propagation of touch, pointer, and mouse events on `#xy-pad-mount` and cleans up all listeners in `destroy()`.
4. **Android HUD & Soft-Keyboard Ergonomics:**
   - **Top-Anchored Patch Search Sheet (`#triton-search-sheet`):** Tracks `visualViewport` with 1-tap category chips so Android's virtual keyboard never crushes patch results.
   - **Cleaned-Up Keyboard Strip:** Redundant mini `PITCH / MOD / AIR` bar removed in favor of the toggleable magnified `WHEELS` panel (`#hud-wheels-btn`); desktop-only `?` shortcuts button, fullscreen toggle, and `CURVE (LIN / PUNCH / SOFT)` strip (`.velocity-curve-unit`) are hidden on Android (`html.sg-android-native`).
   - **Coarse-Pointer Touch Targets:** Compact HUD chips expand their tap area via `::after` pseudo-elements on touchscreens.

---

## 3. Known Android Notes & Open Follow-Ups

- **`N-1` (Xiaomi Pad 6 Speaker Interaction — Evidence-Gated):** On Xiaomi Pad 6 built-in speakers, low-register 3-note chords on select combis / EP patches can exhibit speaker-excursion grain, whereas 1–2 notes are clean and the exact same low/multi-key content plays cleanly on a midrange Samsung speaker. Because Oboe currently uses Android's system-default route without exposing route identity, no global Android DSP change is applied (preserving clean external-speaker sound); an opt-in **Android Speaker Relief** setting remains a future proposal only.
- **Android `REC` (Optional Follow-Up):** Lossless WAV recording (`sg_recorder_toggle`) is wired on Windows (Tauri) and Browser (Web Audio), while Android `MainActivity.kt` wiring remains an optional future enhancement.
