# Licensing & Legal

SoundGig Studio maintains a clear separation between **source code licensing**, **audio asset / soundbank rights**, **third-party open-source dependencies**, and **trademarks**.

---

## 1. Source Code License (`LICENSE`)

SoundGig Studio is **Source-Available (All Rights Reserved)** — Copyright © 2026 **Erwin Wilson Ceniza**.

- **Permitted Uses:**
  - **Inspection & Portfolio Review:** Anyone may view, clone, and study the source code for learning, technical evaluation, or portfolio review.
  - **Personal / Evaluation Builds:** You may compile and run the software locally for personal, non-commercial evaluation.
- **Restrictions:** Without prior written permission from the copyright holder, you may **not** redistribute, resell, sublicense, or publish compiled binaries or forks, rebrand the software, or bypass/disable licensing and copyright notices.
- **Contributions Welcome:** Bug reports, suggestions, and pull requests are welcome. Submitting a contribution grants the copyright holder a perpetual, worldwide, non-exclusive, royalty-free license to include it in SoundGig Studio under its license.

Read the complete terms in [`LICENSE`](https://github.com/ewceniza9009/soundgig/blob/main/LICENSE).

---

## 2. Audio Assets & Soundbanks (`NOTICE.md`)

- **Code-Only Git Repository:** This repository contains source code, build scripts, documentation, and synthetic CI test fixtures only. Binary `.sgig` soundbanks and commercial audio sample libraries are **not** committed to Git.
- **Separate Rights:** The source-code `LICENSE` applies exclusively to code and documentation; it does **not** grant redistribution rights to third-party audio samples, soundfonts, or soundbanks.
- **Public Distribution Policy:** Only real-time synthesized/VA patches, original self-recordings, or verified CC0 / redistribution-permitted sample libraries may be distributed publicly with verified attribution recorded in `NOTICE.md`.

---

## 3. Trademark Disclaimer

SoundGig Studio is an independent solo developer and musician project by **Erwin Wilson Ceniza**.

All product names, hardware synthesizer models, instrument brands, and musical style references appearing in source code, preset/patch labels, or documentation are used solely for descriptive and tonal reference. All trademarks, registered trademarks, and brand names belong to their respective owners, with no affiliation, sponsorship, or endorsement implied.

---

## 4. Third-Party Open-Source Dependencies

SoundGig Studio builds on open-source packages declared in:
- `Cargo.toml` / `Cargo.lock` (Rust, Tauri v2, `cpal`, `midir`, `rtrb`, `symphonia`, `ed25519-dalek`, etc. — workspace `license-file = "LICENSE"`)
- `studio/package.json` / `studio/package-lock.json` (Vite 8, Vitest, Biome, TypeScript `@ts-check`)
- `android/app/build.gradle.kts` (Google Oboe, AndroidX / Jetpack Compose)

Each dependency remains governed by its own open-source license. See [`NOTICE.md`](https://github.com/ewceniza9009/soundgig/blob/main/NOTICE.md) for the full notice.
