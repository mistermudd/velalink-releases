<div align="center">

<img src="assets/velalink.png" alt="Vela Link Logo" width="128" height="128" />

# Vela Link

**Low-latency game streaming for Steam Deck, Linux, macOS, and Windows.**

Stream **Xbox Remote Play**, **PlayStation 5**, and **xCloud** with native controller support, real-time network diagnostics, and a sleek gamepad-first interface.

<p>
  <a href="https://github.com/mistermudd/velalink-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/mistermudd/velalink-releases?style=flat-square&label=Latest&color=2563eb" alt="Latest Release" />
  </a>
  <a href="https://github.com/mistermudd/velalink-releases/releases">
    <img src="https://img.shields.io/github/downloads/mistermudd/velalink-releases/total?style=flat-square&label=Downloads&color=16a34a" alt="Total Downloads" />
  </a>
  <a href="#platforms">
    <img src="https://img.shields.io/badge/Platform-SteamOS%20%7C%20Linux%20%7C%20macOS%20%7C%20Windows-334155?style=flat-square" alt="Platforms" />
  </a>
  <a href="https://ko-fi.com/J6D32CYLOV">
    <img src="https://img.shields.io/badge/Support-Ko--fi-ff5e5b?style=flat-square&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
  </a>
</p>

**[Download Latest Release](https://github.com/mistermudd/velalink-releases/releases/latest)** · **[All Releases & Changelogs](https://github.com/mistermudd/velalink-releases/releases)** · **[Report a Bug](https://github.com/mistermudd/velalink-releases/issues)** · **[Support on Ko-fi](https://ko-fi.com/J6D32CYLOV)**

</div>

---

## Downloads

Grab the latest build from the **[Releases page](https://github.com/mistermudd/velalink-releases/releases/latest)**:

| Platform | Package | Format |
| :--- | :--- | :--- |
| **Steam Deck / Linux** (`x86_64`) | `VelaLink-*-linux-x86_64.AppImage` | Single executable AppImage |
| **macOS** *(Apple Silicon)* | `VelaLink-*-macos-arm64.dmg` | Drag-and-drop installer |
| **Windows** (`x86_64`) | `VelaLink-*-windows-x86_64-Setup.exe` | Standard installer |
| **Windows** *(Portable)* | `VelaLink-*-windows-x86_64-portable.zip` | Extract and run |

> **Looking for beta builds?** Pre-releases are tagged `vX.Y.Z-beta.N` on the [Releases page](https://github.com/mistermudd/velalink-releases/releases).

---

## Highlights

- **Multi-Platform Streaming** — Connect to **Xbox Remote Play**, **PlayStation 5**, and **Xbox Cloud Gaming (xCloud)** from a single app.
- **Local Mode** — Jump straight into PlayStation 5 streaming without signing in to a Microsoft account.
- **Native Controller Support** — Built-in gamepad handling for Steam Deck (`evdev`), Windows (**XInput** + **DualSense / DualShock 4 HID**), and macOS.
- **Vela Clarity Engine** — Real-time image tuning with CAS sharpening, contrast, saturation, brightness presets, and **Apple MetalFX** on macOS.
- **QR Code Login** — Fast console/account sign-in designed for handheld and couch setups.
- **Vela Doctor & Diagnostics** — Live telemetry, connectivity tier guidance (NAT, UPnP/NAT-PMP, MTU), actionable error banners, and one-click `velalink.log` access.
- **Gamepad-First UI** — Designed to feel natural on Steam Deck Gaming Mode as well as desktop displays.

---

## Installation

### Steam Deck / Linux (SteamOS)
1. Download `VelaLink-<version>-linux-x86_64.AppImage`.
2. Right-click the file → **Properties** → **Permissions** → enable **Is executable** (or run `chmod +x VelaLink-*.AppImage`).
3. To launch it from **Gaming Mode**, open Steam in Desktop Mode → **Games** → **Add a Non-Steam Game to My Library…** and select the AppImage.

### macOS (Apple Silicon)
1. Download `VelaLink-<version>-macos-arm64.dmg`.
2. Open the disk image and drag **Vela Link** into **Applications**.
3. If macOS blocks the first launch because it is downloaded outside the App Store, open **System Settings → Privacy & Security** and click **Open Anyway**.

### Windows (`x86_64`)
- **Installer:** run `VelaLink-<version>-windows-x86_64-Setup.exe` and follow the setup wizard.
- **Portable:** extract `VelaLink-<version>-windows-x86_64-portable.zip` and launch `VelaLink.exe`.

---

## Feedback & Troubleshooting

Found a bug or experiencing stream/controller issues?

1. Open **Settings → Open Log** (`velalink.log`) inside Vela Link to inspect or copy diagnostics.
2. Open an issue in **[Issues](https://github.com/mistermudd/velalink-releases/issues)** including:
   - Your OS / device (e.g. Steam Deck OLED, Windows 11, macOS arm64)
   - App version (`vX.Y.Z`)
   - Stream target (Xbox Remote Play / PS5 / xCloud)
   - Relevant excerpt from `velalink.log`

---

## Support Vela Link

Vela Link is **free and identical for everyone** — no paywalls, no locked features.  
If you enjoy using it and want to support ongoing development, bug fixes, and new features, you can leave a voluntary tip:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/J6D32CYLOV)

---

## About This Repository

This repository hosts **official compiled binaries, changelogs, and update manifests** (`api/version.json`) for **Vela Link**.  
Source code is maintained privately. No source code is redistributed here.
