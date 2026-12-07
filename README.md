# OBS Studio — Open-Source Video Recording, Live Streaming & Real-Time Compositing Suite


**OBS Studio (`Open Broadcaster Software`)** is a high-performance, open-source **real-time video recording, live streaming, and GPU-accelerated scene compositing engine**. Built for broadcast engineers, technical presenters, streamers, and video production pipelines, it captures multi-source audio/video feeds at low latency, composites scenes via Direct3D 11/12 GPU shaders, and outputs hardware-encoded **AV1 / HEVC / H.264** streams over **RTMP, SRT, RIST, and WebRTC (WHIP)**.

[Architecture](#media-capture--encoding-architecture) • [Hardware Encoders](#hardware-video-encoders--containers) • [CLI & Portable Mode](#command-line-flags--portable-mode) • [WebSocket Automation](#obs-websocket-v5--scripting-api) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Media Capture & Encoding Architecture

OBS Studio runs a zero-copy GPU texture compositing loop (`libobs`) with multi-track PCM audio mixing, feeding hardware ASIC video encoders directly from VRAM:

```text
[ Capture Sources & Audio Inputs ]                   [ Output & Streaming Pipelines ]
  Direct3D Game/Window/Display + WASAPI Audio          Zero-Copy GPU VRAM Compositor
       │                                                         │
       ├── 1. Multi-Track Audio Mixer & VST2 Filters ───────────►│ 6-Track AAC / FLAC / PCM
       ├── 2. GPU Scene Compositor & Color Space (SDR/HDR) ─────►│ 10-bit PQ / HLG / Rec.709
       ├── 3. Hardware ASIC Encoders (NVENC / AMF / QuickSync) ─►│ AV1 / HEVC / H.264 Bitstream
       ├── 4. Multi-Track Container Muxer (Hybrid MP4 / MKV) ───►│ Crash-Safe Disk Recording
       └── 5. Low-Latency Network Outputs & Virtual Camera ─────►│ RTMP / SRT / WHIP / Zoom/Teams
```

---

### Hardware Video Encoders & Containers

| Encoder / Format | Hardware / Standard | Primary Broadcast & Recording Use Case |
| :--- | :--- | :--- |
| **NVIDIA NVENC (`AV1` / `HEVC` / `H.264`)** | GeForce RTX 20/30/40/50 & Quadro | Dedicated silicon encoding with B-frames, Look-Ahead, and Psycho Visual Tuning (`P1–P7` presets). |
| **AMD AMF (`AV1` / `HEVC` / `H.264`)** | Radeon RX 6000 / 7000+ GPUs | Low-overhead hardware video encoding on AMD discrete and integrated GPUs. |
| **Intel QuickSync (`QSV`)** | Intel Arc GPUs & Core iGPU | High-efficiency hardware AV1/HEVC encoding offloading main discrete GPU load. |
| **Hybrid `MP4` / `MKV` Containers** | Crash-Resilient Remuxing | Fault-tolerant fragmented MP4 (`Hybrid MP4`) and Matroska (`MKV`) preventing file corruption on power loss. |

---

### Command-Line Flags & Portable Mode

Launch `obs64.exe` from scripts, stream deck controllers, or automated broadcast kiosks using CLI switches (run from `bin\64bit\`):

```cmd
:: 1. Launch OBS Studio and immediately start recording
obs64.exe --startrecording --minimize-to-tray

:: 2. Launch with a specific Scene Collection and Profile, then start streaming
obs64.exe --collection "Studio-Broadcast" --profile "YouTube-AV1-4K" --startstreaming

:: 3. Enable Virtual Camera automatically on startup
obs64.exe --startvirtualcam --disable-updater

:: 4. Start in Safe Mode (disables third-party plugins and scripts for diagnostics)
obs64.exe --safe-mode
```

#### 100% Portable Mode Setup
Create an empty file named **`portable_mode.txt`** in the root OBS Studio installation folder (alongside `bin/`, `data/`, `obs-plugins/`). OBS will store all profiles, scene collections, logs, and plugin configs inside `.\config\` instead of `%AppData%\obs-studio\`.

---

### `obs-websocket` v5 & Scripting API

OBS Studio includes built-in **`obs-websocket` v5** (`TCP 4455`) alongside embedded **Lua** and **Python 3** scripting engines for remote production control (Stream Deck, Companion, Touch Portal, and custom automation):

* **WebSocket Control (`Tools -> WebSocket Server Settings`):** Switch scenes, toggle source visibility, trigger Replay Buffer saves, and monitor dropped-frame telemetry programmatically over authenticated JSON-RPC.
* **Custom Browser Docks & CSS:** Embed live chat, telemetry dashboards, or web overlays directly into the modular OBS dockable UI.

---

### Troubleshooting & FAQ

**How do I eliminate `"Encoding overloaded!"` warnings during high-FPS gaming or 4K recording?**
1. Switch the encoder from `x264` (CPU) to a hardware GPU encoder (**NVIDIA NVENC**, **AMD HW**, or **Intel QSV**).
2. Run `obs64.exe` **as Administrator** so Windows grants OBS GPU scheduling priority (`HAGS` / `MMCSS`), preventing games from starving the compositor of VRAM/GPU time.

**Why does Display Capture show a black screen on dual-GPU laptops (NVIDIA Optimus / AMD Hybrid)?**
Open **Windows Settings -> System -> Display -> Graphics**, browse to `obs64.exe`, and force it to **High Performance** (for Game Capture) or **Power Saving / iGPU** (for full-desktop Display Capture) to match the display adapter driving the monitor.

**How do I deploy OBS Studio silently across studio or classroom PCs?**
```cmd
OBS-Studio-Windows-x64-Installer.exe /S
```

---

> **Search Keywords & Related Topics:** `OBS Studio` • `OBS Studio Portable Windows 11` • `NVENC AV1 HEVC Recording` • `obs-websocket v5` • `SRT WHIP Streaming OBS` • `Hybrid MP4 Crash Safe Recording` • `OBS Command Line Flags` • `OBS Black Screen Fix` • `Open Source Screen Recorder` • `Virtual Camera OBS` • `Multi-Track Audio Recording`
