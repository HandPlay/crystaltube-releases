<p align="center">
  <img src="assets/AppIcon.png" alt="CrystalTube" width="112" height="112" />
</p>

<h1 align="center">CrystalTube</h1>

<p align="center">
  <strong>YouTube Music as a fast native desktop app.</strong><br />
  Built in Rust and Metal with Liquid Glass translucency, a 12-band equalizer, synced lyrics, and wireless TV casting.
</p>

<p align="center">
  <a href="https://github.com/HandPlay/crystaltube-releases/releases/download/macos-v0.1.0/CrystalTube-macOS-arm64-v0.1.0.dmg">
    <img src="https://img.shields.io/badge/Download-macOS%20(.dmg)-E6EEF9?style=for-the-badge&logo=apple&logoColor=0E1119&labelColor=1E2433" alt="Download for macOS (.dmg)" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/HandPlay/crystaltube-releases?filter=macos-v*&label=macOS&color=7AA2F7&style=flat-square" alt="macOS release" />
  <img src="https://img.shields.io/badge/Apple%20Silicon-arm64-2B3140?style=flat-square" alt="Apple Silicon" />
  <img src="https://img.shields.io/badge/Built%20with-Rust%20%2B%20Metal-3B4256?style=flat-square" alt="Rust and Metal" />
  <img src="https://img.shields.io/badge/Updates-Ed25519%20Signed-2F855A?style=flat-square" alt="Ed25519 Signed" />
</p>

<p align="center">
  <img src="media/crystaltube-preview.gif" alt="CrystalTube Preview" width="840" />
</p>

<p align="center">
  <a href="https://github.com/HandPlay/crystaltube-releases/releases/download/macos-v0.1.0/crystaltube-preview.mp4">Watch full HD preview (1280×720, 30 fps MP4)</a>
</p>

---

## Why CrystalTube

Most desktop music players wrap a browser tab in gigabytes of RAM. CrystalTube renders its interface directly on the GPU with Rust and Metal (`rust-glass`), keeping startup instant, animations fluid, and your listening focused on the music.

- **Native Liquid Glass interface** — Choose from four translucent materials (`Crystal`, `Balanced`, `Frosted`, `Smoked`) layered over either solid tones or live blurred album artwork.
- **12-band Pro Equalizer** — Shape sound with a draggable parametric curve, live spectrum bars, automatic preamp headroom protection, soft limiter, and saved custom presets.
- **Time-synced lyrics & music video** — Follow lyrics line by line over blurred cover art, or switch directly between song and video mode inside the player.
- **Your local lossless library too** — Play local `FLAC`, `ALAC`, `WAV`, `MP3`, `AAC`, and `OGG` folders alongside your YouTube Music library, Liked Songs, and playlists.
- **Wireless playback anywhere** — Route audio to **AirPlay 2** devices, discover **Android TV / Google Cast** receivers on Wi-Fi, or pair any TV using its link code.
- **Built for macOS** — Hardware media keys, menu bar tray controls, Now Playing integration, sleep timer with smooth fade-out, and an encrypted local session vault stored with the macOS Keychain.
- **Effortless signed updates** — Check and install new macOS `.dmg` releases in two clicks inside `Settings → Updates`, with silent Ed25519-signed transport hotfixes when YouTube Music changes on the web.

---

## Screenshots

<p align="center">
  <img src="media/hero-home.png" alt="CrystalTube Home View" width="860" />
</p>

<table>
  <tr>
    <td width="50%">
      <img src="media/showcase-eq.png" alt="12-Band Pro Equalizer and Live Spectrum" />
    </td>
    <td width="50%">
      <img src="media/showcase-lyrics.png" alt="Time-Synced Lyrics" />
    </td>
  </tr>
  <tr>
    <td align="center"><strong>12-Band Pro EQ &amp; Live Spectrum</strong><br />Parametric curve, auto-preamp, limiter, and glass presets.</td>
    <td align="center"><strong>Time-Synced Lyrics</strong><br />Line-by-line focus floating over live blurred album art.</td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="media/showcase-cast.png" alt="AirPlay 2, Android TV and Google Cast Output Menu" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center"><strong>Play Everywhere</strong><br />Instant output switching with AirPlay 2, Wi-Fi TV discovery, and TV code pairing.</td>
  </tr>
</table>

---

## Installation (macOS)

1. Download **`CrystalTube-macOS-arm64-v0.1.0.dmg`** from the [latest macOS release](https://github.com/HandPlay/crystaltube-releases/releases/tag/macos-v0.1.0).
2. Open the `.dmg` file and drag **CrystalTube.app** into **Applications**.
3. Launch **CrystalTube** from Applications or Spotlight.

> [!NOTE]
> **First launch on macOS:** Current builds are signed ad-hoc rather than notarized with an Apple Developer ID certificate. If Gatekeeper shows an unidentified developer warning the first time you open it, right-click **CrystalTube.app** → **Open** → **Open** (or go to **System Settings → Privacy & Security → Open Anyway**). Subsequent updates installed via `Settings → Updates` keep your session and automatically clear quarantine.

**Requirements:** macOS 13.0 or later · Apple Silicon (`arm64`).

---

## Platforms

| Platform | Status | Release Tag | Package Format |
| :--- | :--- | :--- | :--- |
| **macOS (Apple Silicon)** | Available | `macos-vX.Y.Z` | `.dmg` + `.sig.json` |
| **Windows** | Planned | `windows-vX.Y.Z` | `.msi` / `.exe` / `.zip` + `.sig.json` |
| **Android TV / Google TV** | Planned | `googletv-vX.Y.Z` | `.apk` + `.sig.json` |
| **Transport JS Hotfixes** | Active | `transport-latest` | `manifest.json` + `ytm_transport.js` |

---

## Security & Release Integrity

> [!IMPORTANT]
> Every binary release and transport hotfix in this repository is verified client-side before installation using **SHA-256** and an **Ed25519** cryptographic signature (`.sig.json` / `manifest.json`). Tampered or downgraded packages are automatically rejected, and macOS updates swap bundles atomically with automatic rollback if anything fails.

This repository hosts official compiled releases and showcase media only.
