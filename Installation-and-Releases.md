# Installation & Releases

Official packaged builds are published on [GitHub Releases](https://github.com/ewceniza9009/soundgig/releases). Supported release targets are **Windows 10/11 (x64)** and **Android 8.0+ (ARM64 `arm64-v8a`)**.

---

## 1. Current Production Release: `v2.4.2`

**Tag:** [`v2.4.2`](https://github.com/ewceniza9009/soundgig/releases/tag/v2.4.2) · **Build:** `15` (`2026-12-05`) · **Android `versionCode`:** `20402`

| Deliverable | Platform | Size | SHA-256 |
|---|---|---|---|
| `SoundGig-Studio-v2.4.2-win64-setup.exe` | Windows 10/11 (x64) NSIS Setup | 11.22 MiB | `85bb94ce6674cca16a54a75531f2746f2d923623bb1b97aef151d4e4ccbf6583` |
| `SoundGig-Studio-v2.4.2-win64-portable.7z` | Windows 10/11 (x64) Full Portable Studio + `.sgig` banks | 1450.6 MiB | `f0f42fc759198ac6af7cfc062579a6a41ab7b15e440f011760d6da57821c2bc9` |
| `SoundGig-Studio-v2.4.2-android-arm64.apk` | Android 8.0+ (`arm64-v8a`) Signed Release APK | 1916.7 MiB | `ba825d31cafc2c6bc34b040c755720bb17fdbe452f57e3fc78b8ee47199297cf` |
| `SHA256SUMS-v2.4.2.txt` | Checksum manifest | 322 B | `ca92b6e4bc035b2433afd51b7953f414974e7308c321c91225876899b3040fb2` |
| `RELEASE_NOTES-v2.4.2.md` | Release notes | 2.03 KiB | `2776b85272891d1c2501056db0dd97de18ce9eb0d52c630c9b4ad9722af9f8b0` |

### Choosing a Windows Package
- **Portable (`.7z`) — Recommended for plug-and-play:** Contains `SoundGig.exe` plus all bundled lossless `.sgig` sample banks. Extract anywhere and double-click `SoundGig.exe`.
- **NSIS Setup (`.exe`):** Lightweight Windows Start Menu / Desktop installer (`11.22 MB`). Place the `assets/banks/` folder alongside the installed `SoundGig Studio.exe` to load full `.sgig` banks.

### Android APK Installation & Certificate Verification
- `SoundGig-Studio-v2.4.2-android-arm64.apk` is signed with the official `SoundGig Studio` release certificate:
  - **Signer DN:** `CN=SoundGig Studio, OU=SoundGig, O=SoundGig, L=Manila, ST=Metro Manila, C=PH`
  - **Cert SHA-256:** `ffe74061e9c9f35a638c04d5506575c87d0495440bb03a5502609e0284b1d05e`
- Upgrades cleanly over previous release-signed SoundGig APKs without uninstalling. (If you previously installed an older debug-signed test APK, uninstall it first because Android rejects mismatched signatures.)

---

## 2. Verifying Downloaded Checksums

**Windows (PowerShell):**

```powershell
Get-FileHash -Algorithm SHA256 .\SoundGig-Studio-v2.4.2-win64-portable.7z
```

**Verify Android APK Signature (`apksigner`):**

```powershell
apksigner verify --print-certs .\SoundGig-Studio-v2.4.2-android-arm64.apk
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
7z a -t7z -mx=5 dist-release\SoundGig-Studio-v2.4.2-win64-portable.7z .\dist-windows\SoundGig\*
```

### Android Signed Release APK

Provide your local keystore via environment variables (`SOUNDGIG_KEYSTORE_FILE`, `SOUNDGIG_KEYSTORE_PASSWORD`, `SOUNDGIG_KEY_ALIAS`, `SOUNDGIG_KEY_PASSWORD` — never committed or echoed), then run:

```powershell
powershell -ExecutionPolicy Bypass -File .\build-android.ps1
```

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
