# Live Stage & Workspace Guide

SoundGig Studio is built as a dense, low-friction live instrument following **Direction A + B-lite (Stage HUD with Active-Rig Chip)**: live-critical controls stay pinned and legible under stage lighting or outdoor sun, while deeper sound shaping lives cleanly inside the collapsible Stage Tools drawer and 8 workspace tabs.

---

## 1. Stage HUD Anatomy

### Always-Visible Primary Top Strip
- **Brand & Active Sound Selector:** Shows the loaded program/combi/split with instant dropdown switching and loading feedback (`Loading…` badge while large banks decode).
- **Active Rig Chip (`#hud-active-rig-chip`):** Displays the active registration bank/slot/name (compacts to `RIG A-1` on `<= 1200px` tablets and auto-hides when Stage Tools is expanded so tabs never crowd).
- **Workspace Tabs:** `MAIN`, `STAGE`, `SPLIT`, `FX`, `CHORDS`, `GROOVES`, `DEMO`, `PLAYER`.
- **Master Volume:** Unified perceptual taper across all hosts (`50% ≈ 2.21×`, `80% ≈ 2.85×`, `100% = 3.4×` ceiling before safety soft-clipper/limiter).
- **`KEYS` & `TOOLS` Toggles:** Collapse/expand the bottom keyboard deck and the Stage Tools shelf. `TOOLS` displays a live activity dot plus a dynamic `aria-label`/`title` listing exact active tools (`Layer`, `Arpeggiator`, `Pad Ducker`, `Recorder`).
- **Always-Reachable `PANIC`:** Pinned (`position: sticky; right: 0`) inside the keyboard control bar (even when keys are collapsed), plus a top-HUD `#hud-panic-btn` fallback on compact mobile/tablet non-MAIN tabs.

### Collapsible Stage Tools Drawer (4 Bays)
1. **Registration Rig Memory:** Banks `A–D` × Slots `1–8` with quick recall (`F1`–`F8` / `F9`–`F12`), store (`Shift+F1`–`F8`), and `.mkgig` setlist import/export.
2. **Sound Layer 2 & Pad Ducking:** Pair any primary sound with a second layer or background ambient pad and toggle automatic sidechain pad ducking (`DUCK`).
3. **Transport & Live Tools:** `REC` (16-bit lossless WAV recorder on Windows & Browser), `ARP` toggle, `TAP` tempo, and live BPM readout.
4. **Live Status Cluster:** `GIG` mode pill (disables background UI meters to reduce UI jitter), `MIDI` status & Smart Auto-Learn cockpit popover, grouped `LAT`/`MEM` system status readouts (opening Latency Analysis & Performance Logger), and the **Dark Studio / Sunlight Light** theme switch. *(The duplicate `PRO` badge button was removed from the HUD, and the fullscreen toggle is hidden on Android.)*

---

## 2. The 8 Workspaces in Depth

### `MAIN` — Triton TouchView Workstation & Patch Search Sheet
- **4-Column TouchView Program Grid** across all banks (`COMBI`, `A`, `B`, `C`, `D`, `GM`, `EXT`, etc.) backed by single-source `assets/triton_programs.json`, with live LCD readout (protected against branding text overlap) and instant bank cards.
- **Combi Bank Icons:** Every Combi card displays a clean vector category icon (`piano`, `spark`, `synth`, `drum`, `guitar`, `mic`, `layers`) via `studio/src/utils/icons.js` — zero OS emojis.
- **Top-Anchored Patch Search Sheet (`#triton-search-sheet`):** Triggered via `Search patches…`, anchored to the top of `visualViewport` with 1-tap category chips (`All` through `Combi`) and cross-bank search so Android's soft keyboard never covers search results.

### `STAGE` — 4-Timbre Live Combi Mixer & Tonic Drone
- **4 Independent Layer Strips:** Color-coded top LED bars, recessed hardware fader wells with dB tick grids, `tabular-nums` dB readouts, mute/enable toggles, octave shifts, per-layer FX bypass/selection, pan, EQ/Comp modal, and Reverb Send A/B.
- **8 Scene Snapshots:** Live-edit scene model — fader, enable, octave, pan, FX, send, and macro adjustments sync straight into the active scene for instant verse/chorus/bridge transitions.
- **Global Macros:** `Swell`, `Shimmer`, `Tone`, and `Pad` macro sliders.
- **Native Continuous Tonic Drone:** Select root key (`C`–`B`), drone sound profile, brightness tone, and volume — persists smoothly across patch switches.

### `SPLIT` — Dual-Zone Split Console
- **Unified Hardware Chassis:** Lower Zone (Stage Amber) and Upper Zone (Cyan) selectors, per-zone insert FX, octave shift, and volume faders.
- **Live 88-Key Dual-Zone Visual Split Diagram:** Dynamically redraws Lower vs. Upper key coverage whenever you change the Split Point (`C2`–`C6`).

### `FX` — Studio Insert & Master FX Rack + Per-Patch Saved FX Settings
- **Compact Backlit FX Grid:** Active modules illuminate with Stage Amber backlighting (`:has(.dev-power-btn.active)`) while bypassed modules dim for instant stage scanning, with touch-friendly knob/toggle interactions.
- **Per-Patch Saved FX Settings & History:** Every patch has a stable FX identity with `SAVE NEW`, in-place `UPDATE SAVED`, `RENAME`, active/modified tracking, **Keep** retention protection, confirmed permanent deletion, and strict patch-key isolation on switches (`beginProgramFxUpdate()`/`endProgramFxUpdate()`).

### `CHORDS` — Tactile MPC Chord Pads
- Hardware-beveled MPC/Push-style pads with monospace pad numbers, glowing LED accent bars, genre progression banks, and 1-tap voicing playback.

### `GROOVES` — Backing Loops, Live SFX & 4×4 MPC Drum Kits
- **12 Synchronized Backing Groove Loops:** 4-bar loop sync with BPM control, 16-step sequencer LED bar, and master groove volume.
- **Live SFX & Vox Soundboard:** 8 live one-shot categories (`Genuine Sax`, `Concert Crowd`, `Human Vox`, `Nature Sounds`, `Percussions`, `Drum Kits`, `DJ & Cinematic`, `Weird Sci-Fi`).
- **4×4 MPC Finger-Drumming Drum Kits:** 16 kits (`RX7 1987`, `TR-909`, `JAZZ`, `BRUSH`, `POWER`, etc.) arranged ergonomically for tabletop two-hand playing (Kick/Snare/Rim/Clap & Hats on lower rows, Toms mid, Crash/Ride top).

### `DEMO` — Interactive Piano Tutor & Music Theory Deck
- Built-in practice songs that illuminate keys on the docked keyboard in real time, plus a compact chord/scale/theory crash course.

### `PLAYER` — Backing Media Deck
- Unified hardware chassis with flex-filled OLED waveform scope, playlist management with header reorder controls, loop/seek, and clamped Web Audio output boost (`175%` default / `200%` max with limiter protection).

---

## 3. Keyboard Deck, Multi-Touch & Expression Controls

- **Octave & Framing:** `- OCT`, `+ OCT`, and `C3-C5` quick-frame button.
- **Smart Scale Lock & Smart Chord Voicings:** Lock touch/QWERTY keys to any root/scale (zero wrong notes) and cycle `OFF / 7TH / 9TH / DIM` smart voicings.
- **Kaoss X/Y Pad (`X/Y PAD`):** Docked left-hand touch pad mapping **X → Master Filter Cutoff** (`180 Hz – 18 kHz`) and **Y → Space / Reverb / Shimmer wet blend** (`0% – 100%`), with `HOLD` latch and `RESET`. Hermetically isolated from the piano keybed so sweeping X/Y never triggers keys behind the bay.
- **Magnified Performance Wheels (`WHEELS`):** Toggleable large left-hand Pitch Bend (spring-loaded) and Mod/Air wheel bay designed for tablet ergonomics.
- **MIDI Smart Auto-Learn (`studio/src/midi/midi-learn.js`):** Automatic USB controller profile detection on plug-in, 1-tap Guided Smart Auto-Learn wizard (with duplicate-CC debounce), tap/right-click Learn for individual gig controls, live CC monitor, and hardware CC / program-change forwarding across Windows and Android.
- **Dual-Theme Readability:** Switch between **Dark Studio** and **Sunlight Light** modes at any time via the Stage Tools theme toggle; both themes enforce WCAG AA text contrast and high-contrast `:focus-visible` keyboard navigation outlines.
