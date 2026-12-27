<div align="center">

<img src="assets/velalink.png" alt="Vela Link Logo" width="136" height="136" />

# Vela Link

### Smooth, ultra-low-latency game streaming across all your screens.

Play your **Xbox**, **PlayStation 5**, **xCloud**, and **Gaming PC (`Vela Link Host`)** on **Steam Deck**, **Linux**, **macOS**, and **Windows** — powered by a fast Rust core, end-to-end encryption, a gamepad-first **Console OS** interface, and built-in **Home & Away** networking tools.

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

**[⬇️ Download](#-downloads)** · **[🖥️ Vela Link Host](#-vela-link-host--beacon-pc-streaming)** · **[✨ Features](#-features)** · **[🚀 Install Guide](#-installation)** · **[❓ FAQ](#-faq)** · **[🐞 Report a Bug](#-troubleshooting--bug-reports)** · **[☕ Support](#-support-vela-link)**

</div>

---

## 🎮 Supported Platforms & Sources

Stream every library from one lightweight app:

| Source | Supported | Notes |
| :--- | :---: | :--- |
| **Xbox Remote Play** | ✅ | Console discovery, wake, low-latency WebRTC streaming |
| **PlayStation 5 / PS4 Remote Play** | ✅ | Built-in PS5/PS4 pairing with DualSense / controller input |
| **Xbox Cloud Gaming (xCloud)** | ✅ | Multi-region cloud play with Microsoft account sign-in |
| **PC Gaming (`Vela Link Host`)** | ✅ | Proprietary E2E encrypted host (**ChaCha20-Poly1305**), zero Sunshine required |
| **Local Mode *(PS5 / PC without MS login)*** | ✅ | Jump straight into PS5 or your PC without signing into Microsoft |

---

## ⬇️ Downloads

Download the package for your system from the **[Latest Release](https://github.com/mistermudd/velalink-releases/releases/latest)**:

### Client — **Vela Link**
| Operating System | File | Best For |
| :--- | :--- | :--- |
| **Steam Deck / Linux (`x86_64`)** | `VelaLink-<version>-linux-x86_64.AppImage` | Single portable executable — ideal for SteamOS Desktop & Gaming Mode |
| **macOS *(Apple Silicon)*** | `VelaLink-<version>-macos-arm64.dmg` | Standard drag-and-drop app installer |
| **Windows (`x86_64`)** | `VelaLink-<version>-windows-x86_64-Setup.exe` | Full Windows installer |
| **Windows *(Portable)*** | `VelaLink-<version>-windows-x86_64-portable.zip` | Extract and run with no installer |

### Host — **Vela Link Host & Beacon** *(PC Streaming)*
| Operating System | File | Best For |
| :--- | :--- | :--- |
| **Windows (`x86_64`)** | `VelaLinkHost-<version>-windows-x86_64-Setup.exe` | Installer with optional Firewall rules, PIN shortcut & Beacon autostart |
| **Windows *(Portable)*** | `VelaLinkHost-<version>-windows-x86_64-portable.zip` | Extract and run with no installer |

> [!TIP]
> **Want to test early builds?** Pre-releases are tagged `vX.Y.Z-beta.N` on the [Releases page](https://github.com/mistermudd/velalink-releases/releases). Stable releases use clean version tags (`vX.Y.Z`).

---

## 🖥️ Vela Link Host & Beacon (PC Streaming)

Stream your gaming PC without third-party host apps:
- **Zero-Copy Hardware Ready:** Optimus-safe GPU adapter selection (`DXGI` + `Media Foundation` H.264/HEVC) and `10 ms` `WASAPI` loopback.
- **End-to-End Encrypted:** Mutual `Ed25519` pairing + `ChaCha20-Poly1305` transport with anti-replay protection and `4 MiB` DSCP `CS4` UDP buffers.
- **Wake-From-Anywhere (`--beacon`):** Ultra-lightweight mode (`< 5 MB RAM`) to wake your **PC (WoL)**, **PS5 (DDP)**, or **Xbox (SmartGlass)** from outside your home network.
- **Self-Hosted Relay (`UDP 443`):** Works behind hotel Wi-Fi and 4G/5G CGNAT with zero-knowledge E2E forwarding *(for `Vela Link Host` only — Xbox/PS5 traffic always stays direct)*.

---

## ✨ Features

### ⚡ Streaming & Visual Quality
- **Low-Latency Engine** — Tuned for responsive remote play on handhelds and desktops, with dynamic jitter buffering and 5-tier network profiles.
- **Hardware-First Pipeline** — **D3D11VA** (Windows), **VA-API DMA-BUF** (SteamOS/Linux), and **VideoToolbox** (macOS Apple Silicon).
- **Vela Clarity Engine** — Real-time GPU sharpening (**CAS**), contrast, saturation, HDR10/EDR options, and **Apple MetalFX** enhancement on macOS.
- **Unified `+ Aggiungi Dispositivo` Wizard** — One clean button in Home to set up **PC (`Vela Link Host`)**, **PlayStation 5/4**, or **Xbox**.

### 🎮 Controllers & Input
- **Gamepad-First Navigation** — Designed for **Steam Deck Gaming Mode** and living-room setups.
- **Native Controller Support** — Linux/SteamOS `evdev`, Windows **XInput** + DualSense/DS4 HID, macOS native mapping.
- **Pre-Stream Controller Check** — Friendly prompt if no controller is detected before launching a session.

### 🌐 Away-From-Home Networking & Router Guide
- **Interactive Multi-Router Guide** — Built-in step-by-step setup for **TIM Hub, Fastweb NEXXt, Vodafone Station, Iliadbox, WindTre Hub, FRITZ!Box, TP-Link, ASUS, Netgear, and Ubiquiti UniFi** with automatic gateway IP detection.
- **CGNAT Detection** — Warns immediately when manual port forwarding cannot work and recommends **Mesh VPN / Relay UDP 443**.
- **Vela Doctor & Logging (`velalink.log`)** — Real-time telemetry (FPS, decode/present latency, bitrate, RTT, packet loss) and built-in log viewer.

---

## 🚀 Installation

<details open>
<summary><b>Steam Deck / Linux (SteamOS)</b></summary>

1. Download `VelaLink-<version>-linux-x86_64.AppImage` from the [Latest Release](https://github.com/mistermudd/velalink-releases/releases/latest).
2. Make it executable: `chmod +x VelaLink-*-linux-x86_64.AppImage`
3. *(Recommended)* In Desktop Mode, open **Steam → Add a Non-Steam Game**, select the `.AppImage`, and launch it from **Gaming Mode**.

</details>

<details>
<summary><b>macOS (Apple Silicon)</b></summary>

1. Download `VelaLink-<version>-macos-arm64.dmg` and drag **Vela Link** into **Applications**.
2. If Gatekeeper prompts on first launch, open **System Settings → Privacy & Security → Open Anyway**.

</details>

<details>
<summary><b>Windows (Client & Host)</b></summary>

1. **Client:** Run `VelaLink-<version>-windows-x86_64-Setup.exe` (or extract the portable `.zip`).
2. **Host (optional, for PC streaming):** Run `VelaLinkHost-<version>-windows-x86_64-Setup.exe` on your gaming PC — optionally enable the scoped Firewall rules (`UDP 48900/48901/443`) and **Vela Link Beacon** autostart.
3. Open **Vela Link**, click **`+ Aggiungi Dispositivo` → PC Gaming**, and enter your PC IP + 6-digit Pairing PIN.

</details>

---

## ❓ FAQ

- **Does Vela Link Relay touch Xbox or PlayStation traffic?**
  No. Xbox, xCloud, and PlayStation traffic always connects directly between your device and the console/official servers. The optional `UDP 443` relay is strictly zero-knowledge E2E for `Vela Link Host`.
- **My ISP uses CGNAT — can I still play my PC away from home?**
  Yes! Use a personal Mesh VPN (Tailscale/WireGuard) or self-host `Vela Link Relay` on UDP `443`.
- **Where do I find logs?**
  Inside **Vela Link → Settings → Open Log** (`velalink.log`).

---

## 🐞 Troubleshooting & Bug Reports

Please open an issue on **[GitHub Issues](https://github.com/mistermudd/velalink-releases/issues)** with your OS, app version, source (Xbox / xCloud / PS5 / Host), and a sanitized snippet from `velalink.log`.

---

## ☕ Support Vela Link

If Vela Link makes your couch or travel gaming better, consider supporting development on **[Ko-fi](https://ko-fi.com/J6D32CYLOV)**!

<div align="center">
  <sub>Vela Link is proprietary software. All rights reserved. Third-party trademarks belong to their respective owners.</sub>
</div>
