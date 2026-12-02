# Installation & Releases

Official packaged releases are published on [GitHub Releases](https://github.com/ewceniza9009/soundgig/releases).

---

## 1. Current Release: `v2.4.0`

**Release tag:** [`v2.4.0`](https://github.com/ewceniza9009/soundgig/releases/tag/v2.4.0) · **Commit:** `fad42a6` · **Build:** `13` (`2026-12-01`) · **Android `versionCode`:** `20400`

| Asset | Platform | Size | SHA-256 |
|---|---|---|---|
| `SoundGig-Studio-v2.4.0-win64-setup.exe` | Windows 10/11 (x64) NSIS Setup | 11.22 MB | `dd611f2de41dbfbacdafdeb1829e901b4319223ee64bd45ba193aed15e79a223` |
| `SoundGig-Studio-v2.4.0-win64-portable.7z` | Windows 10/11 (x64) Full Portable Studio + `.sgig` banks | 1450.6 MB | `34793883aed3147314884d82cab510171a35853d2fdcf3790698a1202cc95273` |
| `SoundGig-Studio-v2.4.0-android-arm64.apk` | Android 8.0+ (`arm64-v8a`) Signed Release APK | 1916.77 MB | `ff2e7e4217ebafb87725f98538178216b642971e4dbb28c34f9b21f83816f12d` |

> **Windows NSIS vs. Portable:** The `.exe` installer installs `SoundGig Studio` into Windows Start Menu / Desktop. For all bundled lossless `.sgig` sample banks in one download, grab the **Windows Portable (`.7z`)** archive (extract and double-click `SoundGig.exe`) or place `assets/banks/` alongside the installed `SoundGig Studio.exe`.

> **Android Signing Verification:** `SoundGig-Studio-v2.4.0-android-arm64.apk` is signed with the official `SoundGig Studio` release certificate (SHA-256: `ffe74061e9c9f35a638c04d5506575c87d0495440bb03a5502609e0284b1d05e`). Always verify downloaded files against `SHA256SUMS-v2.4.0.txt` before installing.

---

## 2. Verifying Checksums Locally

**Windows (PowerShell):**

```powershell
Get-FileHash -Algorithm SHA256 .\SoundGig-Studio-v2.4.0-win64-portable.7z
```

Compare the output against `SHA256SUMS-v2.4.0.txt` from the release page.

---

## 3. Building From Source (Maintainer / Local Evaluation)

### Prerequisites
- **Rust toolchain** (stable + `aarch64-linux-android` target for Android)
- **Node.js 20+ / npm**
- **7-Zip** (for Windows portable `.7z` packaging)
- **Android SDK + NDK `27.0.12077973`** (for Android APK builds)

### Windows Build (NSIS Setup + Portable Staging)

```powershell
powershell -ExecutionPolicy Bypass -File .\build-windows.ps1
```

### Android Release APK Build

Supply your own local keystore via environment variables (`SOUNDGIG_KEYSTORE_FILE`, `SOUNDGIG_KEYSTORE_PASSWORD`, `SOUNDGIG_KEY_ALIAS`, `SOUNDGIG_KEY_PASSWORD`) — never commit keystores or `.env` files — then run:

```powershell
powershell -ExecutionPolicy Bypass -File .\build-android.ps1
```

### Browser-Only Dev Preview

```powershell
cd studio
npm ci
npm run dev
```

*(Note: browser-only dev mode uses the Web Audio fallback; `.sgig` sample banks are native Rust assets bundled only in packaged Windows and Android builds.)*
