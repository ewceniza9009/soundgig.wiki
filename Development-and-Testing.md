# Development & Testing

---

## 1. Repository Map

```text
soundgig/
├── crates/
│   ├── soundgig-core/        # Real-time lock-free Rust DSP (64 voices, VA, FX, drone, arp, looper, recorder)
│   ├── soundgig-host/        # Windows WASAPI (cpal), midir USB MIDI, LRU .sgig bank cache, media decode, licensing
│   ├── soundgig-ffi/         # 38-symbol C-ABI (libsoundgig_ffi.so) for Android
│   ├── soundgig-tauri/       # Windows Tauri v2 host, IPC allow-list, EngineSnapshot, MediaGrantRegistry, DPAPI vault (gen/schemas is auto-generated & gitignored)
│   ├── soundgig-packer/      # Offline .sgig bank packer CLI
│   └── soundgig-desktop/     # Standalone native desktop harness + shared chord/demo DBs
├── assets/
│   └── triton_programs.json  # Single-source Triton program catalog synced to Studio and Android
├── studio/
│   ├── src/
│   │   ├── app.js            # Workstation entrypoint
│   │   ├── version.js        # APP_VERSION, BUILD_NUMBER, BUILD_DATE
│   │   ├── audio/            # rust-native-bridge.js, master-volume.js, audio-core.js, multi-layer-engine.js, fx-rack-manager.js
│   │   ├── components/       # gig-hud.js (+ hud/), multi-layer-ui.js (+ multilayer/), triton-workstation-ui.js, virtual-keyboard.js, xy-pad-ui.js
│   │   ├── css/              # theme.css, light-app.css, workstation.css (8 ordered partials), triton.css, keyboard.css
│   │   ├── midi/             # midi-learn.js, midi-controller-profiles.js, midi-manager.js, native-midi-bridge.js
│   │   ├── storage/          # fx-patch-memory.js (schema v2 per-patch Saved FX Settings & history)
│   │   └── utils/            # icons.js (unified SVG icon library), escape-html.js, keyboard-note-helper.js
│   └── tests/                # 24 Vitest suites (incl. midi-smart-learn, fx-patch-memory-ui, patch-and-combi-quality, security, HUD/perf, invariants)
├── android/                  # Kotlin + Jetpack Compose + C++ SoundGigOboe (Oboe/AAudio) + JNI
├── docs/                     # Architecture, audio-path matrix, FFI invariants, RT audit, UI module boundaries, runbook, LLM guide
├── .opencode/skills/         # soundgig-implementation & soundgig-studio-ui project skills
├── LICENSE                   # Source-available license (code only)
└── NOTICE.md                 # Audio asset boundaries, trademark disclaimer, third-party notices
```

For contribution workflow, development areas, tool prerequisites, and project
guardrails, start with [`CONTRIBUTING.md`](https://github.com/ewceniza9009/soundgig/blob/main/CONTRIBUTING.md).

---

## 2. Frontend UI Module Boundaries & CSS Architecture

Documented in full in `docs/ui-module-boundaries.md`:

- **Separated Static Catalogs & Pure Helpers:**
  - `studio/src/components/hud/hud-preset-catalog.js` — Performance preset dropdown groups & sorted/grouped layer soundbanks (delegated from `gig-hud.js`).
  - `studio/src/components/multilayer/multilayer-helpers.js` — Pure formatting (`gainToDb`, `gainToPct`, `macroToPct`, `midiName`), FX/pad option HTML builders, `isPadTimbre`, and `captureLayerScene`.
  - `studio/src/utils/icons.js` — Unified stroke SVG icon library (`sgIcon`, `setSvgIconIfChanged`); zero OS emojis in UI chrome.
- **8-Partial Workstation CSS (`studio/src/css/workstation.css`):** Ordered `@import` entry stylesheet preserving exact cascade order:
  1. `workstation-hud.css` — Stage shell, Pro Gig HUD, Stage Tools shelf
  2. `workstation-popovers.css` — Latency & MIDI popovers, performance settings
  3. `workstation-responsive-chords.css` — Breakpoints, Quick Patch strip, VU, Chord Station, Looper
  4. `workstation-modals.css` — License modal & tier cards
  5. `workstation-views.css` — Workspace view toggles, mobile keyboard hide, coarse-pointer touch targets
  6. `workstation-grooves.css` — Groove Station, SFX soundboard, registration/recorder chrome
  7. `workstation-demo-theory.css` — Piano Tutor, Demo Station, Music Theory deck
  8. `workstation-system.css` — Custom modals, Android GPU overrides, `prefers-reduced-motion`, Logger Console
- **Static Graph & Security Invariants:**
  - `studio/tests/no-orphaned-modules.test.js` ensures every JS file under `studio/src/` is reachable from `app.js` or `shims/desktop-stubs.js`.
  - `studio/tests/security-csp-xss.test.js` ensures `window.__TAURI__` is never referenced directly in `studio/src/`.

---

## 3. Verification Gates

Run from the repository root before opening any PR:

```powershell
# 1. Studio frontend lint, typecheck, tests, production build, and dependency audit
cd studio
npm ci
npm run lint
npm run typecheck
npm test
npm run build
npm audit --audit-level=high
cd ..

# 2. Rust formatting, strict Clippy (-D warnings), workspace tests, and host all-features tests
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace --jobs 2
cargo test --locked -p soundgig-host --all-features --jobs 2

# 3. Diff & whitespace hygiene
git diff --check
```

### Targeted Audits & Platform Gates

```powershell
# Real-time zero-allocation audio & MIDI hotplug audits
cargo test --locked -p soundgig-core --test rt_alloc_audit
cargo test --locked -p soundgig-host --all-features --test rt_midi_hotplug_audit

# Android FFI linkage + Gradle lint & JVM unit tests
cargo build --release --locked -p soundgig-ffi --target aarch64-linux-android
.\android\gradlew.bat -p android lint test --no-daemon

# Key Studio invariant & workflow suites (24 suites total across studio/tests/)
cd studio
npx vitest run tests/b3-hud-workflow.test.js tests/b4-visual-design.test.js tests/b5-maintainability-char.test.js tests/pf1-hud-perf.test.js tests/security-csp-xss.test.js tests/docs-and-version-consistency.test.js tests/midi-smart-learn.test.js tests/fx-patch-memory-ui.test.js tests/patch-and-combi-quality.test.js
cd ..
```

---

## 4. Six Synchronized Version Sources

Enforced automatically by `studio/tests/docs-and-version-consistency.test.js` (all six must move together on every release):

1. `Cargo.toml` (`[workspace.package] version`)
2. `studio/package.json`
3. `studio/src/version.js` (`APP_VERSION`, `BUILD_NUMBER`, `BUILD_DATE`)
4. `crates/soundgig-tauri/tauri.conf.json`
5. `android/app/build.gradle.kts` (`versionName` & monotonic `versionCode`)
6. `README.md` (badges & Official Production Downloads heading)

---

## 5. AI / LLM Knowledge Base & Project Skills

This repository maintains committed, cross-tool engineering guidance so any developer or AI coding agent inherits the same project invariants:

- **`docs/LLM_PROJECT_GUIDE.md`** — Canonical accumulated knowledge base (read first).
- **`AGENTS.md`** — Auto-loaded non-negotiable guardrails and active baseline.
- **`.opencode/skills/soundgig-implementation/SKILL.md`** — Implementation workflow, RT/DSP/FFI rules, audio-symptom evidence protocol, and release packaging workflow.
- **`.opencode/skills/soundgig-studio-ui/SKILL.md`** — Studio UI tokens, SVG icon library, CSS partial architecture, and multi-touch/Kaoss X/Y invariants.

---

## 6. Contributor Workflow

1. Read [`CONTRIBUTING.md`](https://github.com/ewceniza9009/soundgig/blob/main/CONTRIBUTING.md), [`AGENTS.md`](https://github.com/ewceniza9009/soundgig/blob/main/AGENTS.md), and [`docs/LLM_PROJECT_GUIDE.md`](https://github.com/ewceniza9009/soundgig/blob/main/docs/LLM_PROJECT_GUIDE.md) before changing code.
2. Keep changes focused. For a larger proposal, discuss the approach in an issue before implementation.
3. Use Node.js 22 for Studio work and stable Rust with `rustfmt` and `clippy` for Rust work. Android or packaging toolchains are needed only for changes targeting those platforms.
4. Run the relevant checks above and the applicable platform-specific gates in [`docs/runbook.md`](https://github.com/ewceniza9009/soundgig/blob/main/docs/runbook.md).
5. Open a pull request using the repository [PR template](https://github.com/ewceniza9009/soundgig/blob/main/.github/PULL_REQUEST_TEMPLATE.md). Include the problem/evidence, exact verification commands and results, and remaining risks.

Never include secrets, signing material, private `untracked/` files, or unverified audio assets. Changes to gain mapping, limiter/soft-clip behavior, real-time callback guarantees, versions, or published releases require explicit owner approval.
