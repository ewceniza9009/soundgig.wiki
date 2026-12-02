# Live Stage & Workspace Guide

SoundGig Studio is designed around **Direction A + B-lite (Stage HUD with Active-Rig Chip)** — keeping live-critical controls always visible while tucking deep editing into clean workspace tabs and the collapsible Stage Tools drawer.

---

## 1. Stage HUD & Tools Drawer

- **Always-Visible Top Strip:** Active sound selector, active rig chip (`#hud-active-rig-chip`, compacting to `RIG A-1` on tablets and auto-hiding when Stage Tools opens), workspace tab bar, master volume slider, `KEYS` toggle, and `TOOLS` toggle with live named active-tool tooltips (`Layer`, `Arpeggiator`, `Pad Ducker`, `Recorder`).
- **Stage Tools Drawer:** Collapsible secondary strip holding Rig Bank/Slot snapshots (`A–D` × `1–8`), Pad Layer quick-assign & Pad Ducker, `REC` (lossless WAV recorder on Windows/Browser), `ARP`, `TAP` tempo, Latency & MIDI status popovers, `MEM --` logger, `PRO` license modal, and Dark Studio / Sunlight Light theme toggle.
- **Always-Reachable Panic:** `PANIC` stays pinned (`position: sticky; right: 0`) in the keyboard control bar, with a top-HUD `#hud-panic-btn` fallback on compact mobile/tablet non-MAIN views.
- **Dual-Theme Contrast & SVG Icons:** Both **Dark Studio** and **Sunlight Light** modes use semantic WCAG-aware tokens (`theme.css` / `light-app.css`), crisp `:focus-visible` outlines, and a unified stroke SVG icon library (`studio/src/utils/icons.js`) with zero OS emojis.

---

## 2. The 8 Workspaces

| Tab | Purpose & `v2.4.0` Highlights |
|---|---|
| **MAIN** | Triton-inspired TouchView bank & program grid, LCD readout, Combi Bank cards with category SVG icons, and a top-anchored `visualViewport`-aware **Patch Search Sheet** (`#triton-search-sheet`) with 1-tap category chips so Android's soft keyboard never crushes search results. |
| **STAGE** | 4-timbre live combi mixer with color-coded channel LED bars, recessed hardware fader wells, dB scale readouts, 8 Scene Snapshots, macro sliders, and the native continuous **Tonic Drone** engine. |
| **SPLIT** | Unified dual-zone hardware chassis with a live **88-key Dual-Zone Visual Split Diagram** (Stage Amber Lower / Cyan Upper) updating dynamically as you adjust the split point, octave, and per-zone FX. |
| **FX** | Compact backlit insert/master FX rack (`Chorus`, `Delay`, `Reverb`, `Shimmer`, `EQ`, `Drive`, `Phaser`, `Tremolo`, `Bitcrusher`, `Stereo Widener`) plus **Per-Patch FX Version History** (auto-migrated from v1 snapshots, preview/restore, **Keep** protection, confirmed deletion). |
| **CHORDS** | Tactile MPC/Push-style chord pads with top bevel, monospace pad numbers, glowing LED accent bars, and genre chord progressions. |
| **GROOVES** | **12 synchronized backing Groove Loops**, live SFX & Vox soundboard, and an ergonomic **4×4 MPC finger-drumming Drum Kits pad grid** (Kick/Snare/Hats on bottom row, Toms mid, Cymbals top). |
| **DEMO** | Interactive Piano Tutor with visual key illumination, practice songs, and a compact Music Theory crash course. |
| **PLAYER** | Backing media deck with full-height OLED waveform scope, playlist reorder controls, and clamped Web Audio output boost with limiter protection. |

---

## 3. Multi-Touch Keyboard, Kaoss X/Y & Android Ergonomics

- **Multi-Touch Keybed (`virtual-keyboard.js`):** Supports multi-finger chords, glissando sweeps with spatial hysteresis, vertical expressive velocity, Smart Scale Lock, Smart Chord Voicings, and Sustain latch.
- **Isolated Kaoss X/Y Pad (`xy-pad-ui.js`):** Real-time X (Master Filter Cutoff) & Y (Space/Reverb/Shimmer wet blend) pad with `HOLD` and `RESET`. Touch isolation clips key hit-testing against `#piano-roll-container`'s visible rect and active control bays, and ignores non-piano touch IDs during `touchmove` so playing chords with your right hand while sweeping X/Y with your left never triggers keys behind the pad.
- **Magnified Performance Wheels (`WHEELS`):** Toggleable left-hand Pitch Bend & Mod/Air wheels bay sized for tablets, replacing the old tiny inline mini-wheels bar.
- **Android Touch Refinements:** Desktop-only keyboard shortcut help (`?`) and the Velocity Curve (`LIN / PUNCH / SOFT`) strip are hidden on Android (`html.sg-android-native`), while keeping coarse-pointer expanded touch targets across compact HUD controls.
