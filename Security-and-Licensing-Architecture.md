# Security & Licensing Architecture

SoundGig Studio treats the WebView frontend as an **untrusted UI surface** separated from native OS privileges by strict allow-lists, CSP policies, canonical file grants, and cryptographic offline licensing.

---

## 1. WebView & Native Bridge Hardening

- **No Global Tauri Exposure:** `crates/soundgig-tauri/tauri.conf.json` sets `"withGlobalTauri": false`, and `studio/tests/security-csp-xss.test.js` statically enforces that `window.__TAURI__` is never referenced anywhere in `studio/src/`.
- **Strict Content Security Policy (CSP):** Restricts scripts and connections to `'self'` and Tauri IPC (`ipc:`, `http://ipc.localhost`), blocking inline script injection and remote code loading.
- **Command Allow-List (`rustBridge._invoke`):** `studio/src/audio/rust-native-bridge.js` is the sole gateway to native commands and blocks any non-allow-listed command before IPC dispatch.
- **Android Origin-Locked Bridge:** `MainActivity.kt` validates origin and allow-listed commands on every `@JavascriptInterface` call, clamping all numeric parameters before passing them to JNI.
- **XSS Hygiene:** Dynamic patch names, categories, and user text pass through `escapeHtml()` / `escapeAttr()` (`studio/src/utils/escape-html.js`) or safe `textContent` DOM updates.

---

## 2. Per-File Media Grants (`MediaGrantRegistry`)

When loading backing tracks into the **PLAYER** Media Deck on Windows (`crates/soundgig-tauri`):

- **Strictly Per-File, Never Directory-Wide:** Selecting a file via the native OS picker grants access only to that exact canonical path — never its parent directory.
- **Traversal & Symlink Escape Rejection:** Path validation rejects `..` traversal, non-media extensions, symlink escapes, and oversized files (`256 MiB` cap).
- **Automatic Revocation:** Grants are revoked on file delete, rename, symlink change, or audio device switch (verified in `soundgig-tauri` unit tests).

---

## 3. Offline Cryptographic Licensing & Tamper-Resistant Vault

Because SoundGig Studio is designed for offline stages and controlled sharing with friends/performers:

- **Ed25519 Signed Licenses (`ed25519-dalek`):** License keys are verified offline against the embedded public key, bound to a stable machine/device code (with stable Android hash), and reject wrong-machine, tampered-signature, or unknown-key payloads.
- **OS-Anchored Vault Storage:**
  - **Windows:** Encrypted via **Windows DPAPI** (`crates/soundgig-tauri`) — never readable from WebView `localStorage`.
  - **Android:** Protected via **Android Keystore** (`LicenseVault.kt`).
- **Anti-Tamper & Honest Clock Rollback:**
  - Deleting a vault when an OS anchor exists is detected as tampered and **never** resets or mints a fresh trial.
  - System clock rollbacks are detected honestly rather than silently extending expired trials.
- **Private Signing Material Hygiene & Fail-Closed Release Signing:** Keystores, passwords, and `.env` files live strictly in gitignored `untracked/` on the maintainer's machine and are never committed, echoed in logs, or uploaded. `android/app/build.gradle.kts` enforces fail-closed release signing — `assembleRelease`, `bundleRelease`, and `packageRelease` abort if the release keystore env vars are missing unless `-PallowDebugReleaseSigning=true` is explicitly passed for a throwaway local/CI verification build.

---

## 4. Automated Security Verification

- `studio/tests/security-csp-xss.test.js` — `window.__TAURI__` ban, `rustBridge._invoke` allow-list enforcement, CSP & XSS guards.
- `studio/tests/licensing-security.test.js` — Frontend licensing state & migration integrity.
- `crates/soundgig-tauri` security tests — DPAPI vault round-trip, missing/tampered vault anti-reset, buffer-frame whitelist, `MediaGrantRegistry` per-file/revocation/traversal checks.
- `crates/soundgig-host` licensing tests — Ed25519 signature verification, machine-code stability, expiry & clock-rollback checks.
- `npm audit --audit-level=high` — Must report `0` high/critical vulnerabilities before every PR and release.
- **CI Security Job (`.github/workflows/ci.yml`):** Enforces `npm audit --audit-level=high`, RustSec audit, tracked `Cargo.lock`, and blocks keystores, `untracked/`, or private-key material from entering the git index.
