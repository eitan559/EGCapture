<p align="center">
  <img src="assets/banner.png" alt="EGCapture Banner" width="100%" />
</p>

<p align="center">
  <img src="assets/favicon-64.png" alt="EGCapture Icon" width="56" height="56" />
</p>

<h1 align="center">EGCapture</h1>

<p align="center">
  A clean, lightweight desktop video capture, exact screen region recorder, scene compositor, and live streaming studio for Windows.
</p>

<p align="center">
  <a href="https://github.com/YOUR_GITHUB_USERNAME/EGCapture/releases/latest">
    <img src="https://img.shields.io/badge/Download-Windows%20Setup%20(.exe)-E5484D?style=flat-square" alt="Download Setup EXE" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-1A1A1E?style=flat-square" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Version-1.0.0-1A1A1E?style=flat-square" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/License-MIT-30A46C?style=flat-square" alt="MIT License" />
</p>

---

## Download

Grab the latest Windows build from **[Releases](https://github.com/YOUR_GITHUB_USERNAME/EGCapture/releases/latest)**:

| Build | File | Size | Notes |
| --- | --- | --- | --- |
| **Setup Installer** | `EGCapture-Setup-1.0.0.exe` | 87.4 MB | Recommended — custom install path, Desktop & Start Menu shortcuts, uninstaller |
| **Portable EXE** | `EGCapture-1.0.0.exe` | 80.2 MB | Standalone — no installer required |

> **Tip:** Make sure **FFmpeg** is installed and on your Windows `PATH` to enable auto-conversion to H.264 MP4, video trimming, GIF export, and live RTMP streaming.

---

## Features

- **Exact Screen Region Capture** — Drag directly on your screen with a transparent fullscreen overlay, 8 resize handles, rule-of-thirds guides, live pixel dimensions, and aspect ratio locks (`Free`, `16:9`, `9:16`, `4:3`, `1:1`).
- **Multi-Source Scene Compositor** — Layer displays, app windows, cropped regions, webcam overlays (circle/rounded/pill masks & mirror flip), logos/images, and lower-third text directly on the canvas.
- **Studio Mode & Transitions** — Split Preview vs Program canvases with smooth **Fade**, **Cut**, and **Slide** transitions.
- **Live Annotation Tools** — Draw right over your capture with **Pen**, **Highlighter**, **Arrow**, **Rectangle**, **Circle**, and a fading **Laser Pointer**.
- **Pro Audio Mixer** — Independent Microphone and Desktop Audio channels with live VU meters, gain sliders, mute toggles, noise suppression, echo cancellation, and auto-gain.
- **Instant Replay Buffer** — Keep the last 15s, 30s, 60s, or 120s buffered in memory and save clips on demand.
- **Built-in Library & FFmpeg Tools** — Preview captures with thumbnails, convert to H.264 **MP4**, **Trim** clips, and export high-quality **GIFs**.
- **Live RTMP Streaming** — Stream directly to YouTube Live, Twitch, Kick, or any custom RTMP server.
- **Floating Mini Control Bar** — Compact always-on-top recording bar for pause, stop, mic mute, region select, snapshot, and replay clip saving.

---

## Global Hotkeys

| Action | Shortcut |
| --- | --- |
| Start / Stop Recording | `Ctrl + Shift + R` |
| Pause / Resume Recording | `Ctrl + Shift + P` |
| Select Screen Region | `Ctrl + Shift + S` |
| Take Instant Snapshot (PNG) | `Ctrl + Shift + C` |
| Save Replay Buffer Clip | `Ctrl + Shift + B` |
| Mute / Unmute Microphone | `Ctrl + Shift + M` |

---

## Build From Source

```bash
# Install dependencies
npm install

# Run in development
npm start

# Build Portable EXE (dist/EGCapture-1.0.0.exe)
npm run build:exe

# Build Windows Setup Installer (dist/EGCapture-Setup-1.0.0.exe)
npm run build:setup
```

---

## Project Structure

```text
EGCapture/
├── main/        # Electron main process, IPC, global hotkeys, FFmpeg integration
├── renderer/    # Clean studio UI, canvas compositor, audio mixer, annotations, library
├── overlays/    # Transparent fullscreen region selector & floating mini bar
├── assets/      # Favicons, app icons (.ico/.png/.svg), logos, and banners
└── website/     # Static landing & download page (Cloudflare Pages ready)
```

---

## License

MIT License
