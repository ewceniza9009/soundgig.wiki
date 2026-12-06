# Installation & Releases

Official packaged builds are published on [GitHub Releases](https://github.com/ewceniza9009/soundgig/releases). Supported release targets are **Windows 10/11 (x64)** and **Android 8.0+ (ARM64 `arm64-v8a`)**.

---

## 1. Current Production Release: `v2.5.0`

**Tag:** [`v2.5.0`](https://github.com/ewceniza9009/soundgig/releases/tag/v2.5.0) · **Build:** `16` (`2026-12-06`) · **Android `versionCode`:** `20500`

| Deliverable | Platform | Size | SHA-256 |
|---|---|---|---|
| `SoundGig-Studio-v2.5.0-win64-setup.exe` | Windows 10/11 (x64) NSIS Setup | 11.27 MiB | `4f84ca39c186238056f5b4cbb632190a2fdad243ec3e207847fa3b7efa945ffa` |
| `SoundGig-Studio-v2.5.0-win64-portable.7z` | Windows 10/11 (x64) Full Portable Studio + `.sgig` banks | 1444.72 MiB | `fb814f85a25b8ad27aec98314a3eecffcd286134e57a91b7b762fca6af259284` |
| `SoundGig-Studio-v2.5.0-android-arm64.apk` | Android 8.0+ (`arm64-v8a`) Signed Release APK | 1894.13 MiB | `0e5e1fa580dbf813c268b426eab4f458a449350c5ac70640b6a67cc2f30b1b1a` |
| `SHA256SUMS-v2.5.0.txt` | Checksum manifest | 322 B | `be4c4233877155362b2c0ebe945a071e74625801a23c5a6112e63b0dd6d30dc9` |
| `RELEASE_NOTES-v2.5.0.md` | Release notes | 3.42 KiB | `43e08854c42e05c118bca89302440b210cd5c87398f3a39cf1008f25c37f6735` |

### Choosing a Windows Package
- **Portable (`.7z`) — Recommended for plug-and-play:** Contains `SoundGig.exe` plus all 343 bundled lossless `.sgig` sample banks. Extract anywhere and double-click `SoundGig.exe`.
- **NSIS Setup (`.exe`):** Lightweight Windows Start Menu / Desktop installer (`11.27 MiB`). Place the `assets/banks/` folder alongside the installed `SoundGig Studio.exe` to load all 343 lossless `.sgig` banks.

### Android APK Installation & Certificate Verification
- `SoundGig-Studio-v2.5.0-android-arm64.apk` is signed with the official `SoundGig Studio` release certificate:
  - **Signer DN:** `CN=SoundGig Studio, OU=SoundGig, O=SoundGig, L=Manila, ST=Metro Manila, C=PH`
  - **Cert SHA-256:** `ffe74061e9c9f35a638c04d5506575c87d0495440bb03a5502609e0284b1d05e`
- Upgrades cleanly over previous release-signed SoundGig APKs without uninstalling. (If you previously installed an older debug-signed test APK, uninstall it first because Android rejects mismatched signatures.)

---

## 2. Verifying Downloaded Checksums

**Windows (PowerShell):**

```powershell
Get-FileHash -Algorithm SHA256 .\SoundGig-Studio-v2.5.0-win64-portable.7z
```

**Verify Android APK Signature (`apksigner`):**

```powershell
apksigner verify --print-certs .\SoundGig-Studio-v2.5.0-android-arm64.apk
```

---

## 3. Building From Source

### Prerequisites
- **Rust** (stable toolchain + `aarch64-linux-android` target for Android)
- **Node.js 22 / npm** (CI toolchain)
- **7-Zip** (for Windows portable `.7z` archives)
- **Android SDK + NDK `27.0.12077973`** (for Android builds)

### Windows NSIS Setup + Portable Staging

```powershell
powershell -ExecutionPolicy Bypass -File .\build-windows.ps1
7z a -t7z -mx=5 dist-release\SoundGig-Studio-v2.5.0-win64-portable.7z .\dist-windows\SoundGig\*
```

### Android Signed Release APK

Provide your local keystore via environment variables (`SOUNDGIG_KEYSTORE_FILE`, `SOUNDGIG_KEYSTORE_PASSWORD`, `SOUNDGIG_KEY_ALIAS`, `SOUNDGIG_KEY_PASSWORD` — never committed or echoed), then run:

```powershell
powershell -ExecutionPolicy Bypass -File .\build-android.ps1
```

*(Note: `android/app/build.gradle.kts` enforces a fail-closed release signing guard — `assembleRelease`, `bundleRelease`, and `packageRelease` refuse debug-key signing unless the release keystore environment variables are supplied, or `-PallowDebugReleaseSigning=true` is explicitly passed for a throwaway local/CI verification build.)*

### Browser-Only Dev Preview

```powershell
cd studio
npm ci
npm run dev
```

*(Note: browser-only mode runs on the Web Audio fallback; `.sgig` sample banks are native Rust assets bundled only in packaged Windows/Android builds.)*

---

## 4. Release & Rollback Discipline

- All packaged release artifacts must be `< 2 GiB`, verified by `SHA256SUMS-vX.Y.Z.txt`, and built from the exact tagged commit on `main`.
- Tags are never rewritten or force-pushed; if a bad release is discovered, quarantine it, revert on `main`, re-run all verification gates, and cut a forward patch tag (`docs/runbook.md` §5).
