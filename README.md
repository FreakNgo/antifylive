# AntifyLive

Lightweight live wallpapers for Windows — **208 KB** native C `AntifyLive.exe` with GPU hardware decoding, automatic pause on fullscreen/maximized windows or power-saving states, and adaptive video conversion.

- **Website:** [https://antifylive.vercel.app](https://antifylive.vercel.app)
- **Repository:** [https://github.com/FreakNgo/antifylive](https://github.com/FreakNgo/antifylive)
- **Platform:** Windows 10 & Windows 11 (64-bit) with hardware video decoding
- **License:** MIT

---

## Repository Structure

```text
FreakNgo/antifylive/
├── AntifyLive.exe   # 208 KB Windows binary
├── Wallpapers/      # Gallery / demonstration wallpaper assets
├── index.html       # Project landing page (antifylive.vercel.app)
├── LICENSE          # MIT license
└── README.md
```

---

## Highlights

- **Native C Binary (~208 KB):** No embedded Chromium/Electron runtime or background telemetry services.
- **GPU Decoding & Auto-Pause:** Decodes looping video wallpapers via DirectX Video Acceleration and pauses automatically during fullscreen games, maximized windows, lock screens, monitor sleep, or Battery Saver.
- **Format & Resolution Scaling:** Supports **MP4 (H.264)** natively and converts **MOV, M4V, WMV, and AVI** clips to **720p, 1080p, or 1440p** at **20, 30, or 60 FPS**, with **Fill**, **Fit**, or **Stretch** scaling.
- **Single-Folder Setup & Tray Controls:** Prompts for a single workspace folder on first run, stays in the system tray, and restores your static wallpaper with **Stop live wallpaper**.
- **Included Gallery Scenes:** *Sunset Vigil*, *Autumn Voxel*, *Crimson Gaze*, *004 Capsule*, *Ronin Shiba*, *Lantern Courtyard*, and *Skull & Branches* (demonstration artwork credited to respective creators).

---

## Download & Setup

1. Download [`AntifyLive.exe`](https://raw.githubusercontent.com/FreakNgo/antifylive) or visit [antifylive.vercel.app](https://antifylive.vercel.app).
2. Run `AntifyLive.exe` and choose a folder for your workspace, preferences, and converted clips.
3. Select a scene from the gallery or import your own video file.
4. To uninstall, use the **Settings** tab inside the app or **Windows Settings → Apps**.

> **Windows SmartScreen:** Because `AntifyLive.exe` is an indie open-source executable without EV code signing, Windows may show a **Protected your PC** prompt—select **More info → Run anyway** (or verify the SHA-256 hash shown on [antifylive.vercel.app](https://antifylive.vercel.app) first).

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.
