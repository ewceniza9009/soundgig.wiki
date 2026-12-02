# Development & Testing

---

## 1. Repository Layout

```text
soundgig/
├── crates/
│   ├── soundgig-core/        # Real-time lock-free Rust DSP engine (64 voices, VA, FX, looper, drone)
│   ├── soundgig-host/        # Windows WASAPI, midir USB MIDI, LRU .sgig bank cache, licensing
│   ├── soundgig-ffi/         # 38-symbol C-ABI (libsoundgig_ffi.so) for Android
│   ├── soundgig-tauri/       # Windows Tauri v2 desktop host & IPC command allow-list
│   ├── soundgig-packer/      # Offline .sgig bank packer CLI
│   └── soundgig-desktop/     # Standalone native harness + shared chord/demo DBs
├── studio/
│   ├── src/
│   │   ├── app.js            # Workstation entrypoint
│   │   ├── audio/            # Bridge gateway (rust-native-bridge.js), master-volume.js, engines
│   │   ├── components/       # Gig HUD (+ hud/), Multi-Layer (+ multilayer/), Triton, Keyboard, X/Y, FX, etc.
│   │   ├── css/              # theme.css, light-app.css, workstation.css (8 ordered partials), triton.css, keyboard.css
│   │   ├── storage/          # fx-patch-memory.js (schema v2 per-patch FX history)
│   │   └── utils/            # icons.js (unified SVG icon library), escape-html.js, keyboard-note-helper.js
│   └── tests/                # 22 Vitest suites (93 tests)
├── android/                  # Kotlin + Jetpack Compose + C++ Oboe/AAudio JNI host
├── docs/                     # Architecture, audio-path matrix, FFI invariants, RT audit, UI module boundaries, runbook, LLM guide
├── .opencode/skills/         # Project implementation & Studio UI/touch skills
├── LICENSE                   # Source-available license (code only)
└── NOTICE.md                 # Audio asset boundaries, trademark disclaimer, third-party notices
```

---

## 2. Frontend Module & CSS Boundaries

Documented in detail in `docs/ui-module-boundaries.md`:

- **Pure catalog & helper separation:** `studio/src/components/hud/hud-preset-catalog.js` and `studio/src/components/multilayer/multilayer-helpers.js` separate static data and stateless helpers from DOM wiring.
- **Workstation CSS partials:** `studio/src/css/workstation.css` is an ordered 8-partial `@import` entry stylesheet (`workstation-hud.css`, `workstation-popovers.css`, `workstation-responsive-chords.css`, `workstation-modals.css`, `workstation-views.css`, `workstation-grooves.css`, `workstation-demo-theory.css`, `workstation-system.css`) preserving exact cascade order.
- **Single native bridge gateway:** UI components must never reference `window.__TAURI__` directly (enforced by `studio/tests/security-csp-xss.test.js`).
- **Zero orphaned modules:** Every JS file under `studio/src/` must be reachable from `studio/src/app.js` or `studio/src/shims/desktop-stubs.js` (enforced by `studio/tests/no-orphaned-modules.test.js`).

---

## 3. Verification Gates

Run from the repository root before opening any PR:

```powershell
# Studio frontend tests, production build, and high-severity dependency audit
cd studio; npm ci; npm test; npm run build; npm audit --audit-level=high; cd ..

# Rust formatting, strict Clippy, workspace tests, and host all-features tests
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace --jobs 2
cargo test --locked -p soundgig-host --all-features --jobs 2

# Whitespace & patch hygiene
git diff --check
```

Additional targeted gates:

```powershell
# Real-time allocation & MIDI hotplug audits
cargo test --locked -p soundgig-core --test rt_alloc_audit
cargo test --locked -p soundgig-host --all-features --test rt_midi_hotplug_audit

# Android FFI linkage + Gradle lint & JVM unit tests
cargo build --release --locked -p soundgig-ffi --target aarch64-linux-android
.\android\gradlew.bat -p android lint test --no-daemon
```

---

## 4. Six Synchronized Version Sources

Verified automatically by `studio/tests/docs-and-version-consistency.test.js`:

1. `Cargo.toml` (`[workspace.package] version`) + `Cargo.lock`
2. `studio/package.json` + `studio/package-lock.json`
3. `studio/src/version.js` (`APP_VERSION`, `BUILD_NUMBER`, `BUILD_DATE`)
4. `crates/soundgig-tauri/tauri.conf.json`
5. `android/app/build.gradle.kts` (`versionName` & monotonic `versionCode`)
6. `README.md` (badges & Official Production Downloads heading)

---

## 5. Agent & LLM Knowledge Base

All AI coding tools orient from the committed canonical docs:
- `docs/LLM_PROJECT_GUIDE.md` — accumulated architecture, invariants, and working protocol
- `AGENTS.md` — always-on rules and active `v2.4.0` baseline
- `.opencode/skills/soundgig-implementation/SKILL.md` — general, audio, and release workflow
- `.opencode/skills/soundgig-studio-ui/SKILL.md` — Studio UI, design tokens, SVG icons, CSS partials, and multi-touch/Kaoss X/Y invariants
