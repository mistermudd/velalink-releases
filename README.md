<div align="center">

<img src="assets/velalink.png" alt="Vela Link Logo" width="136" height="136" />

# Vela Link

### Smooth, low-latency game streaming across your screens.

Play your **Xbox**, **PlayStation 5**, and **xCloud** games on **Steam Deck**, **Linux**, **macOS**, and **Windows** — built with a fast Rust core, a gamepad-first **Console OS** interface, and real-time network diagnostics.

<p>
  <a href="https://github.com/mistermudd/velalink-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/mistermudd/velalink-releases?style=for-the-badge&label=Latest&color=2563eb" alt="Latest Release" />
  </a>
  <a href="https://github.com/mistermudd/velalink-releases/releases">
    <img src="https://img.shields.io/github/downloads/mistermudd/velalink-releases/total?style=for-the-badge&label=Downloads&color=16a34a" alt="Total Downloads" />
  </a>
  <a href="https://ko-fi.com/J6D32CYLOV">
    <img src="https://img.shields.io/badge/Support-Ko--fi-ff5e5b?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Steam%20Deck%20%2F%20SteamOS-Supported-1b2838?style=flat-square&logo=steam&logoColor=white" alt="Steam Deck" />
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/Windows-x86__64-0078d4?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Linux-AppImage-fcc624?style=flat-square&logo=linux&logoColor=black" alt="Linux AppImage" />
</p>

**[⬇️ Download](#-downloads)** · **[✨ Features](#-features)** · **[🚀 Install Guide](#-installation)** · **[❓ FAQ](#-faq)** · **[🐞 Report a Bug](#-troubleshooting--bug-reports)** · **[☕ Support](#-support-vela-link)**

</div>

---

## 🎮 Supported Platforms & Sources

Stream your favorite libraries from one lightweight app:

| Source | Supported | Notes |
| :--- | :---: | :--- |
| **Xbox Remote Play** | ✅ | Console discovery, wake, low-latency streaming |
| **PlayStation 5 Remote Play** | ✅ | Built-in PS5 support with DualSense / controller input |
| **Xbox Cloud Gaming (xCloud)** | ✅ | Cloud play with Microsoft account sign-in |
| **Local Mode *(PS5 without MS login)*** | ✅ | Jump straight into PS5 without signing into Microsoft |

---

## ⬇️ Downloads

Download the package for your system from the **[Latest Release](https://github.com/mistermudd/velalink-releases/releases/latest)**:

| Operating System | File | Best For |
| :--- | :--- | :--- |
| **Steam Deck / Linux (`x86_64`)** | `VelaLink-<version>-linux-x86_64.AppImage` | Single portable executable — ideal for SteamOS Desktop & Gaming Mode |
| **macOS *(Apple Silicon)*** | `VelaLink-<version>-macos-arm64.dmg` | Standard drag-and-drop app installer |
| **Windows (`x86_64`)** | `VelaLink-<version>-windows-x86_64-Setup.exe` | Full Windows installer |
| **Windows *(Portable)*** | `VelaLink-<version>-windows-x86_64-portable.zip` | Extract and run with no installer |

> [!TIP]
> **Want to test early builds?** Pre-releases are tagged `vX.Y.Z-beta.N` on the [Releases page](https://github.com/mistermudd/velalink-releases/releases). Stable releases use clean version tags (`vX.Y.Z`).

---

## ✨ Features

### ⚡ Streaming & Visual Quality
- **Low-Latency Engine** — Tuned for responsive remote play on handhelds and desktops, with dynamic jitter buffering and automatic catch-up.
- **Hardware-First Pipeline** — Uses native platform video acceleration where available (**VideoToolbox** on macOS, plus optimized fallbacks across Linux/Windows).
- **Vela Clarity Engine** — Real-time image tuning with **CAS sharpening**, contrast, saturation, brightness presets, and **Apple MetalFX** enhancement on macOS.
- **Smooth Console OS Interface** — Clean 60 / 90 / 120 Hz animations designed for both handheld screens and large monitors.

### 🎮 Controllers & Input
- **Gamepad-First Navigation** — Built to feel natural on **Steam Deck Gaming Mode** and living-room setups without reaching for a mouse.
- **Native Controller Support** —
  - **Linux / SteamOS:** `evdev` gamepad support
  - **Windows:** **XInput** + native **DualSense / DualShock 4** HID support
  - **macOS:** native controller mapping
- **Pre-Stream Controller Check** — Friendly prompt if no controller is detected before launching a session.

### 🌐 Networking & Diagnostics
- **Vela Doctor** — Real-time telemetry monitoring FPS, decode/present latency, bitrate, RTT, and packet loss.
- **Connectivity Tiers Guide** — Clear explanations for **LAN / Wi-Fi**, **NAT / UPnP / NAT-PMP**, and **MTU** tuning right inside the Network screen.
- **Actionable Error Banners** — Human-readable titles, error codes, practical tips, expandable technical details, and one-click copy.
- **Built-In Logging (`velalink.log`)** — View or copy live diagnostic logs directly from **Settings → Open Log**.

### 🧭 Everyday Convenience
- **QR Code Login** — Quick sign-in designed for Steam Deck and couch gaming.
- **Instant Local Mode** — Use PlayStation 5 Remote Play without linking a Microsoft account.
- **Update Notifications** — Checks the lightweight `api/version.json` manifest hosted right in this repository.

---

## 🚀 Installation

<details open>
<summary><b>Steam Deck / Linux (SteamOS)</b></summary>

1. Download `VelaLink-<version>-linux-x86_64.AppImage` from the [Latest Release](https://github.com/mistermudd/velalink-releases/releases/latest).
2. Make it executable:
   - **GUI:** Right-click the file → **Properties** → **Permissions** → check **Is executable**.
   - **Terminal:**
     ```bash
     chmod +x VelaLink-*-linux-x86_64.AppImage
     ```
3. *(Optional, recommended for Steam Deck)* Add it to **Gaming Mode**:
   - In Desktop Mode, open **Steam** → **Games** → **Add a Non-Steam Game to My Library…**
   - Browse and select the `.AppImage` file.
   - Return to **Gaming Mode** and launch **Vela Link** from your Library.

</details>

<details>
<summary><b>macOS (Apple Silicon)</b></summary>

1. Download `VelaLink-<version>-macos-arm64.dmg`.
2. Open the `.dmg` and drag **Vela Link** into **Applications**.
3. If macOS displays a Gatekeeper warning on first launch (because the app is distributed outside the Mac App Store):
   - Go to **System Settings → Privacy & Security**
   - Scroll down and click **Open Anyway** next to Vela Link.

</details>

<details>
<summary><b>Windows (x86_64)</b></summary>

- **Installer (recommended):** Run `VelaLink-<version>-windows-x86_64-Setup.exe` and follow the wizard.
- **Portable:** Extract `VelaLink-<version>-windows-x86_64-portable.zip` to a folder of your choice and run `VelaLink.exe`.

</details>

---

## 📶 Quick Tips for the Best Stream

- **Prefer 5 GHz / 6 GHz Wi-Fi or Ethernet** for your console and client whenever possible.
- **Keep UPnP / NAT-PMP enabled** on your router (or configure port forwarding) for smoother connections outside your home network.
- **Check the Network screen** inside Vela Link to view your active connectivity tier and run diagnostics.
- **On Steam Deck,** if Wi-Fi latency spikes appear during long sessions, check **Settings → Network** and review the tips in **Vela Doctor**.

---

## 🐞 Troubleshooting & Bug Reports

If something crashes, freezes, or fails to connect:

1. Open **Settings → Open Log** inside Vela Link to view **`velalink.log`** (or click **Copy Log** from an error banner).
2. Open a new issue on **[GitHub Issues](https://github.com/mistermudd/velalink-releases/issues)** and include:
   - **Device & OS:** e.g. *Steam Deck OLED (SteamOS)*, *Windows 11*, *macOS arm64*
   - **Vela Link version:** e.g. `v0.7.8`
   - **Stream source:** *Xbox Remote Play*, *PlayStation 5*, or *xCloud*
   - **Steps to reproduce** and the relevant excerpt from `velalink.log`

---

## ❓ FAQ

<details>
<summary><b>Is Vela Link free?</b></summary>

Yes. Vela Link is free and identical for everyone — there are no paywalls or locked features. Optional donations on [Ko-fi](https://ko-fi.com/J6D32CYLOV) help support ongoing development.
</details>

<details>
<summary><b>Do I need a Microsoft account to stream PlayStation 5?</b></summary>

No. Choose **Local Mode** on the login screen to skip Microsoft sign-in and use PlayStation 5 Remote Play directly.
</details>

<details>
<summary><b>Why is there no source code in this repository?</b></summary>

Vela Link's source code is maintained privately. This public repository is dedicated to **official compiled releases, changelogs, update manifests (`api/version.json`), and community issue tracking**.
</details>

<details>
<summary><b>How do updates work?</b></summary>

Vela Link checks the lightweight `api/version.json` manifest published in this repository on each release, so you can see when a new version is available and grab the latest package right from the Releases page.
</details>

---

## ☕ Support Vela Link

Vela Link is **free and identical for everyone** — no subscriptions, no locked features.  
If it improves your gaming sessions and you'd like to support ongoing development, bug fixes, and new features, you can leave a voluntary tip:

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
