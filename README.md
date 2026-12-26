<div align="center">

<img src="assets/velalink.png" alt="Vela Link Logo" width="136" height="136" />

# Vela Link

### Smooth, low-latency game streaming across your screens.

Play your **PC (Vela Link Host)**, **Xbox**, **PlayStation 5**, and **xCloud** games on **Windows**, **Steam Deck / Linux**, and **macOS** — built with a fast Rust core, a gamepad-first **Console OS** interface, and zero ads.

<p>
  <a href="https://vela-link.pages.dev/">
    <img src="https://img.shields.io/badge/Website-vela--link.pages.dev-2ceaa3?style=for-the-badge&logoColor=041a13" alt="Official Website" />
  </a>
  <a href="https://github.com/mistermudd/velalink-releases/releases">
    <img src="https://img.shields.io/github/v/release/mistermudd/velalink-releases?include_prereleases&style=for-the-badge&label=Beta&color=38bdf8" alt="Latest Beta" />
  </a>
  <a href="https://github.com/mistermudd/velalink-releases/releases">
    <img src="https://img.shields.io/github/downloads/mistermudd/velalink-releases/total?style=for-the-badge&label=Downloads&color=16a34a" alt="Total Downloads" />
  </a>
  <a href="https://ko-fi.com/J6D32CYLOV">
    <img src="https://img.shields.io/badge/Support-Ko--fi-f4b860?style=for-the-badge&logo=ko-fi&logoColor=231403" alt="Support on Ko-fi" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Windows-x86__64-0078d4?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Steam%20Deck%20%2F%20SteamOS-Coming%20Soon-1b2838?style=flat-square&logo=steam&logoColor=white" alt="Steam Deck" />
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/License-Proprietary%20%2F%20Zero%20GPL-2ceaa3?style=flat-square" alt="Zero GPL" />
</p>

**[🌐 Website](https://vela-link.pages.dev/)** · **[⬇️ Download](#-downloads)** · **[✨ Features](#-features)** · **[🚀 Install Guide](#-installation)** · **[❓ FAQ](#-faq)** · **[🐛 Report a Bug](#-troubleshooting--bug-reports)** · **[☕ Support](#-support-vela-link)**

</div>

---

## 🎮 Supported Platforms & Sources

Stream your favorite libraries from one lightweight app:

| Source | Supported | Notes |
| :--- | :---: | :--- |
| **Vela Link Host (Windows PC)** | ✅ | End-to-end encrypted PC streaming (`Ed25519` + `ChaCha20-Poly1305`), DPAPI & UDP 443 Relay |
| **Xbox Remote Play** | ✅ | Console discovery, wake, power-off tracking, low-latency streaming |
| **PlayStation 5 Remote Play** | ✅ | Built-in PS5 support with DualSense / trackpad & power-off tracking |
| **Xbox Cloud Gaming (xCloud)** | ✅ | Cloud play with Microsoft account sign-in & Free-to-Play fallback |
| **Local Mode *(PS5 / Host without MS login)*** | ✅ | Jump straight in without signing into Microsoft |

---

## ⬇️ Downloads

Grab the latest packages from the **[official website](https://vela-link.pages.dev/)** or directly from **[GitHub Releases](https://github.com/mistermudd/velalink-releases/releases)**:

| Component / OS | File | Status |
| :--- | :--- | :--- |
| **Vela Link App — Windows (`x86_64`)** | `VelaLink-<version>-windows-x86_64-Setup.exe` / `portable.zip` | ✅ Beta live (`v0.9.0-beta.3`) |
| **Vela Link Host — Windows (`x86_64`)** | `VelaLinkHost-<version>-windows-x86_64-Setup.exe` / `portable.zip` | ✅ Beta live (`host-v0.1.0-beta.2`) |
| **Steam Deck / Linux (`x86_64`)** | `VelaLink-<version>-linux-x86_64.AppImage` | ⏳ Coming with next CI build |
| **macOS *(Apple Silicon)*** | `VelaLink-<version>-macos-arm64.dmg` | ⏳ Coming with next CI build |

> [!TIP]
> **Independent versioning:** The client App (`vX.Y.Z-beta.N`) and Windows PC Host (`host-vX.Y.Z-beta.N`) update independently via `api/version.json` with SHA-256 verification.

---

## ✨ Features

- **Low-Latency Zero-Copy Pipeline** — `D3D11VA` on Windows, `VA-API DMA-BUF` on SteamOS/Linux, `VideoToolbox` on macOS, HEVC 10-bit HDR10, and CAS sharpening.
- **Vela Link Host (E2E Encrypted)** — Stream your Windows PC locally or away from home over our zero-knowledge UDP `443` Relay, with keys protected by Windows DPAPI and optional launch-on-startup.
- **Gamepad-First Console OS UX** — Smooth 60 / 90 / 120 Hz interface, live stick/gyro calibration, DualSense & Steam Deck trackpad mapping, and in-stream Quick Drawer.
- **Verified Auto-Updater** — Automatic update popup, Stable / Beta channels, SHA-256 verification, silent Windows upgrade, and atomic Linux `.AppImage` self-replacement.
- **Zero Ads & Transparent Diagnostics** — Completely free with no ads or trackers. Sanitized Beta error/stall reports (no passwords or tokens) help us ship fixes faster.

---

## 🚀 Installation

<details open>
<summary><b>Windows (x86_64) — App & Host</b></summary>

1. Download `VelaLink-<version>-windows-x86_64-Setup.exe` (and optionally `VelaLinkHost-<version>-windows-x86_64-Setup.exe` on the PC you want to stream from).
2. Run the installer and launch **Vela Link**.
3. Future updates can be downloaded and installed silently right from the in-app popup.

</details>

<details>
<summary><b>Steam Deck / Linux (SteamOS)</b></summary>

1. Download `VelaLink-<version>-linux-x86_64.AppImage`.
2. Make it executable (`chmod +x VelaLink-*-linux-x86_64.AppImage`).
3. Add it to Steam as a Non-Steam Game to launch directly from Gaming Mode.

</details>

<details>
<summary><b>macOS (Apple Silicon)</b></summary>

1. Download `VelaLink-<version>-macos-arm64.dmg` and drag **Vela Link** into **Applications**.
2. On first launch, allow it under **System Settings → Privacy & Security → Open Anyway**.

</details>

---

## 📶 Router & Network Tips

For full router guidance (LAN / Wi-Fi 5–6 GHz, ISP routers & Fritz!Box UPnP, Mesh networks, 4G/5G CGNAT & hotels) and quick troubleshooting, visit **[vela-link.pages.dev](https://vela-link.pages.dev/#router)**.

---

## 🐛 Troubleshooting & Bug Reports

1. Check the quick fixes at **[vela-link.pages.dev/#troubleshooting](https://vela-link.pages.dev/#troubleshooting)**.
2. Open **Settings → Log** inside Vela Link (or use the **Invia segnalazione** button to open a prefilled issue).
3. Report issues on **[GitHub Issues](https://github.com/mistermudd/velalink-releases/issues)** with your OS, App/Host version, and stream source.

---

## ❓ FAQ

<details>
<summary><b>Is Vela Link free? Are there ads?</b></summary>

Yes — 100% free, zero ads, no trackers, and no time limits. Optional support on [Ko-fi](https://ko-fi.com/J6D32CYLOV) helps fund ongoing development and testing.
</details>

<details>
<summary><b>Do I need a Microsoft account to use PS5 or Vela Link Host?</b></summary>

No. Choose **Local Mode** on the login screen to skip Microsoft sign-in.
</details>

<details>
<summary><b>Why is there no source code in this repository?</b></summary>

Vela Link's source code is maintained privately. This public repository hosts **official compiled releases, `SHA256SUMS.txt`, changelogs, `api/version.json`, and community issue tracking**.
</details>

---

## ☕ Support Vela Link

If Vela Link makes your gaming sessions better, you can leave a completely optional tip:

<div align="center">

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/J6D32CYLOV)

</div>

---

<div align="center">
<sub>
Vela Link is an independent project and is not affiliated with, endorsed by, or sponsored by Microsoft, Sony Interactive Entertainment, or Valve.<br/>
Xbox, Xbox Cloud Gaming, PlayStation, PS5, DualSense, Steam, and Steam Deck are trademarks of their respective owners.
</sub>
</div>
