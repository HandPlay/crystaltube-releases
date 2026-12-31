<p align="center">
  <img src="assets/AppIcon.png" alt="CrystalTube" width="128" height="128" />
</p>

<h1 align="center">CrystalTube</h1>
<p align="center">
  <strong>Crystal Tube Music</strong> — native cross-platform YouTube Music player with Liquid Glass design.
</p>

---

## Downloads & Platforms

This repository hosts official signed binary releases only (no source code).

### macOS (Apple Silicon)
- **Status:** Available
- **Latest releases:** [macos-v* releases](https://github.com/HandPlay/crystaltube-releases/releases?q=macos-v)
- **Asset format:** `CrystalTube-macOS-arm64-vX.Y.Z.zip` (+ `.sig.json`)
- **Auto-updates:** Built-in 2-click updater (`Settings → Updates → Check now → Install`) with Ed25519 signature verification and automatic rollback on failure.

### Windows
- **Status:** Planned
- **Release tags:** `windows-vX.Y.Z`
- **Asset format:** `CrystalTube-Windows-<arch>-vX.Y.Z.zip` / `.msi` / `.exe` (+ `.sig.json`)

### Android TV / Google TV
- **Status:** Planned
- **Release tags:** `googletv-vX.Y.Z` (or `androidtv-vX.Y.Z`)
- **Asset format:** `CrystalTube-GoogleTV-vX.Y.Z.apk` (+ `.sig.json`)

### Transport JS Hotfixes
- **Tag:** `transport-latest`
- **Assets:** `manifest.json` + `ytm_transport.js` (Ed25519-signed for silent playback-layer updates without full app reinstalls).

---

## Security & Verification

Every release archive and transport hotfix is verified client-side using **SHA-256** and an **Ed25519** signature (`.sig.json` / `manifest.json`) before installation.
