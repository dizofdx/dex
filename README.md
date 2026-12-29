<p align="center">
  <strong>English</strong> · <a href="README.ru.md">Русский</a>
</p>

# Samsung DeX Pro — Galaxy A55 (One UI 8.5 / Android 16)

Desktop environment workaround for **Samsung Galaxy A55 5G** built on a `scrcpy` virtual secondary display, native Android Freeform windows, and **HEVC (H.265)** hardware encoding.

[![Device](https://img.shields.io/badge/Device-Galaxy%20A55%205G-1428A0?style=flat-square)](https://www.samsung.com)
[![SoC](https://img.shields.io/badge/SoC-Exynos%201480%20(Xclipse%20530)-2ea44f?style=flat-square)](https://semiconductor.samsung.com)
[![Engine](https://img.shields.io/badge/Engine-scrcpy%20v3.3%2B-e67e22?style=flat-square)](https://github.com/Genymobile/scrcpy)
[![License](https://img.shields.io/github/license/dizofdx/dex?style=flat-square)](LICENSE)

<!-- Screenshots: add a clean desktop session capture showing multi-window Freeform mode -->

## Background & Hardware Limits

On Galaxy A-series phones (including the A55 5G), Samsung omits the flagship DeX desktop launcher (`com.sec.android.app.desktoplauncher`), and the USB-C port is wired for USB 2.0 without **DisplayPort Alternate Mode**.

### How DeX Pro solves it
1. **Wired mode (USB):** streams 1080p 60 FPS video over ADB tunnel with low latency (**~15 ms**).
2. **Wireless mode (Wi-Fi TCP/IP):** streams over your LAN on port `5555`; the script detects the phone IP automatically.
3. **Role of Bluetooth:** Bluetooth lacks bandwidth for video (~1.5–2 Mbps), so it is used for peripherals:
   - mouse and keyboard paired directly to the phone;
   - wireless earbuds (e.g., Galaxy Buds) with low-latency audio (`--no-audio` in `scrcpy`).

## Key Features

| Feature | Benefit |
| :--- | :--- |
| **Exynos 1480 hardware encoder** | Uses `c2.exynos.hevc.encoder` (H.265) at 16 Mbps / 60 FPS for crisp text |
| **Auto-launch Smart Launcher** | Automatically opens Smart Launcher (`ginlemon.flowerfree`) on the virtual display |
| **160 DPI (MDPI) scaling** | Clean 1:1 desktop layout (`1920x1080/160`) with no blurry UI |
| **Battery & OLED protection** | Turns off the phone screen (`--turn-screen-off`) to reduce heat and power draw |
| **Keep-awake session** | Prevents the phone from sleeping while docked (`--stay-awake`) |
| **One-click desktop shortcut** | `Samsung DeX (USB Fast)` starts a session immediately |

## Requirements

1. **Samsung Galaxy A55 5G** (or similar Galaxy A / M / S phone).
2. **USB Debugging** enabled in Developer Options.
3. [scrcpy v3.3+](https://github.com/Genymobile/scrcpy) installed on Windows.
4. A desktop-friendly launcher on Android: **Smart Launcher 6** or **Taskbar** (Farmerbb).

## Quick Start

### USB Mode
1. Connect the phone via USB cable.
2. Launch the **`Samsung DeX (USB Fast)`** shortcut (or pick option `1` in `Samsung DeX Pro.bat`).
3. The phone display turns off and the desktop window opens on Windows.

### Wi-Fi Mode
1. Connect both phone and PC to the same Wi-Fi network.
2. Run **`Samsung DeX`** and choose option `4` once (enables TCP/IP port `5555` over USB).
3. Unplug USB and choose option `2` (Launch over Wi-Fi).

## Hotkeys

- `Alt + F` — toggle fullscreen / windowed mode
- `Alt + H` — Home
- `Alt + B` — Back
- `Alt + S` — Recents / multitasking
- `Ctrl + Space` or `Shift + Space` — switch physical keyboard layout

## Repository Structure

```text
dex/
├── Samsung DeX Pro.bat   # Main launcher & menu script
├── create_shortcuts.ps1  # Windows shortcut generator
├── samsungdex.ico        # Custom shortcut icon
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

## License

MIT — see [LICENSE](LICENSE). Streaming is powered by [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy).
