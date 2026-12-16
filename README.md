<div align="center">

<img src="banner.png" alt="Spectra Wallpaper" width="100%" />

# Spectra Wallpaper

**Your desktop, alive.**

Animated wallpapers for Windows 11: video, effects, 3D depth and interactive fluids, all drawn on the GPU.

[![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows11&logoColor=white)](#-requirements)
[![Rust](https://img.shields.io/badge/Made%20with-Rust-CE422B?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/version-1.1.1-8E8AEA)](#)
[![Offline](https://img.shields.io/badge/works-offline-2FBF9B)](#-privacy)
[![License](https://img.shields.io/badge/license-freeware-F2B84B)](LICENSE.txt)

**English** · [Português (BR)](README.pt-BR.md)

</div>

---

## ✨ Highlights

- 🎞️ **Video and image wallpapers**, with a different one on each monitor.
- 🧩 **Creator** with up to **12 stackable effect layers** and optional audio.
- 🎶 **Effects that react to music**: rain, aurora, stars, neon, lightning on the beat, beat pulse and more, using bass, mids, treble and beat detection.
- 🧊 **3D Creation**: turns any image into a depth wallpaper that follows your mouse (local AI). Many effects use that depth too: fog, layered rain and snow, cinematic focus and more.
- 🌊 **2D Fluids**: real-time Navier-Stokes fluid simulation on the GPU that reacts to your mouse.
- 📚 **Library** with live previews, favorites, search and shareable `.swpack` files.
- 🎲 **Random** and 🌗 **Adaptive** modes: the wallpaper changes by itself, by draw or by day/night.
- 🔔 **New version notice**: the app checks GitHub at most once a day and only notifies you (can be turned off).
- 🔋 **Smart economy**: pauses for games, fullscreen windows, locked screen and (optionally) battery.
- 🪟 **Windows 11 integration**: light/dark mode and accent color from inside the app.
- 🔒 **Private**: works offline and sends no data.

## 💡 What makes it different

- **Free, no account, no store**: a single installer, works offline.
- **3D in a few clicks**: drop an image and the depth map is generated for you, no editor to learn.
- **Fluid wallpapers ready to use**: its own tab with presets, palettes and physics controls.
- **Day and night, Windows included**: switches wallpapers by time or sunrise/sunset and can switch the Windows light/dark theme too.
- **Blur when you work**: the wallpaper blurs behind open windows and sharpens on the desktop.
- **Built-in OLED care**: periodic pixel shifting of the wallpaper.

## 📚 Features

### Library
Thumbnails, **animated hover preview** (with the real effects), favorites, search by name or author, filters (favorites, type, effect and **author**) and sorting. One-click **Apply to** each monitor, plus Edit, Duplicate, Rename, Export and Delete. Batch selection, import of `.swpack` files, `.zip` packs and folders (with validation), and example packs to start with.

### Creator
Drop a video or image, set the **fit** (Fill, Fit, Stretch, Center, Tile) and FPS, add **audio** (a file or the video's own sound) and stack effect layers. Use **Test on monitor** to see everything live on the real desktop without saving, then **Save pack**. Your work is kept as an automatic draft.

### Effects (28)

| Group | Effects |
|---|---|
| **Color & light** | Color correction · Vignette · Glow (bloom) · Light rays · Pulsing neon |
| **Weather, rain & particles** | Rain · Snow · Fog · Dust · Fireflies · Embers · Raindrops on glass · Falling petals · Falling leaves · Autumn leaves |
| **Sky & storm** | Starry sky and shooting stars · Northern lights · Lightning and flashes |
| **Distortion, focus & motion** | Water ripple · Heat haze · Mouse parallax · Cinematic focus (3D) · Drive forward (retro road) |
| **Music** | Audio visualizer (EQ, 11 styles) · Beat pulse |
| **Clock & date** | Clock (4 styles) · Date |
| **Interactive** | 2D Fluid |

Every effect has live sliders, can be reordered, toggled on/off and combined.

#### Music reaction
The app splits the sound playing on your PC into **bass, mids, treble and overall level** and detects the **beat**. The Color, Starry sky, Northern lights, Rain, Snow, Fog, Petals, Leaves and Raindrops effects get a **Music reaction (%)** control, which starts at 0 and leaves the effect exactly as before. **Pulsing neon** can also pulse to the music (it starts at 70% reaction). Two effects go further:
- **Beat pulse**: on every beat the image zooms, shakes and splits its colors (chromatic aberration). It works on images and videos and, on 3D packs, the camera "moves forward" and what is near moves more than the background.
- **Lightning on the beat**: the bolt strikes when the kick drum hits. With no music playing, the random lightning comes back.

Audio capture only turns on when an effect needs it, and with no sound everything goes back to normal.

#### Effects that use depth (3D packs)
On packs made in 3D Creation, **fog** is dense in the distance and light up close, **rain, snow, leaves, petals, stars, aurora and lightning** pass in layers (the far layer behind objects and the near one in front), and **Cinematic focus** blurs the image by distance, like a movie lens.

### 3D Creation
A depth map is estimated locally with **Depth Anything V2 Small** (ONNX Runtime), then used for a parallax effect. Three controls: **3D strength**, **edge margin** (less ghosting) and **focus** (the plane that stays still). Test it live on your wallpaper before saving. The depth map is kept in the pack and also serves the depth-aware effects (see above).

### 2D Fluids
Ready-made styles (Classic Neon, Cyberpunk, Liquid Fire, Ocean, Aurora, Subtle Smoke), 7 color palettes, liquid 3D shading, bloom, full control over the physics (dissipation, vorticity, pressure, grid quality) and mouse interaction with automatic splats when idle.

### Random & Adaptive
- **Random**: random wallpaper (all packs or favorites, one per monitor) and random effect (drawn from 17 effects); changes at Windows startup or every N minutes/hours.
- **Adaptive**: light wallpapers by day and dark ones by night, using **fixed times**, **sunrise/sunset** (computed offline from your coordinates) or by **following the Windows theme**. It can also switch the Windows light/dark theme, and it restores everything when turned off.

### Performance & comfort
- Per-monitor pause when a fullscreen or maximized window covers it.
- **Game mode**: pauses all monitors while a game runs.
- **Automatic blur** when a window is open (KDE Plasma style, `Win+D` brings it back sharp).
- **OLED protection** (pixel shifting).
- Tray icon with a per-monitor pack menu, plus Pause.
- Portuguese (Brazil) and English interface, customizable themes (solid and gradient) and saved color presets.
- Library backup and restore (`.swlib`).
- **New version notice** in **About > Updates**, with an option to check when the app opens (at most once a day).

## 🖥️ Requirements

- Windows 11 (64-bit)
- A DirectX 11 capable GPU
- Videos: **MP4 H.264** is the safest format (m4v, mov, wmv and webm also work)
- Internet **only the first time** you use 3D Creation (about 165 MB) and, if you leave it on, for the optional new-version check (a quick GitHub query, at most once a day)

## 📥 Installation

1. Download `SpectraWallpaper_Setup_1.1.1.exe` from the [**Releases**](../../releases) page.
2. Run it. It installs for your user only and does not need administrator rights.
3. Open the **Library**, click **Add examples** and apply a pack to your monitor.

The app lives in the **system tray**. Closing the settings window does not close the app.

## 🚀 Quick start

1. **Creator** → drag a video or image into the window.
2. **Add effect** → pick rain, fog, vignette…
3. **Test on monitor 1** → tweak the sliders and watch the wallpaper change live.
4. **Save pack** → it goes to your Library, ready to apply.

Want depth instead? Open **3D Creation**, drop an image and move the mouse over the preview.

A full step-by-step guide is available in the [**User Manual**](Manual_Spectra_Wallpaper_EN.pdf).

<!--
## 🖼️ Screenshots
Add your images to docs/screenshots/ and uncomment this block.

| Library | Creator |
|---|---|
| ![Library](docs/screenshots/library.png) | ![Creator](docs/screenshots/creator.png) |
| **3D Creation** | **2D Fluids** |
| ![3D](docs/screenshots/3d.png) | ![Fluids](docs/screenshots/fluids.png) |
-->

## 🛠️ Building from source

You need Windows 11, the [Rust](https://www.rust-lang.org/tools/install) toolchain (MSVC target) and the Visual Studio Build Tools.

```powershell
cargo build --release
.\target\release\spectra-wallpaper.exe
```

Command-line options:

| Option | What it does |
|---|---|
| *(none)* | Starts in the tray and opens the settings window |
| `--autostart` | Starts in the tray only |
| `--config` | Opens only the settings window |

### Building the installer
Requires [NSIS 3](https://nsis.sourceforge.io/). From the project root:

```powershell
powershell -ExecutionPolicy Bypass -File .\build-installer.ps1
```

The output is `dist\SpectraWallpaper_Setup_<version>.exe`.

### Project layout

| Path | Role |
|---|---|
| `src/ui.rs`, `src/tema.rs` | Settings window (egui) and theming |
| `src/gfx.rs`, `src/efeitos.rs` | Direct3D 11 renderer, shaders and the effect-layer engine |
| `src/pack.rs`, `src/thumb.rs` | Packs, import/export (`.swpack`), thumbnails |
| `src/criar3d.rs`, `src/baixar.rs`, `src/sha256.rs` | 3D Creation, safe downloads and SHA-256 verification |
| `src/atualizar.rs` | New-version notice (public GitHub query) |
| `src/video.rs`, `src/audio.rs`, `src/espectro.rs` | Video decoding, audio, the EQ visualizer and the beat detector |
| `src/economia.rs`, `src/aleatorio.rs`, `src/adaptativo.rs` | Pausing, random mode and adaptive mode |

Your data lives in `%APPDATA%\SpectraWallpaper\` (`config.ini`, `log.txt`, `packs\`).

## 🔒 Privacy

Spectra Wallpaper works offline and does not send your data anywhere. There are only two kinds of network access:

- The **one-time download** the first time you use 3D Creation: ONNX Runtime (Microsoft, MIT) and the Depth Anything V2 Small model (Apache 2.0), from pinned links and verified by **SHA-256** before use. ONNX Runtime telemetry is turned off.
- A **public GitHub query** to tell you when a new version exists, at most once a day. It sends none of your data, the app only notifies you (it never downloads or installs anything by itself) and it can be turned off in **About > Updates**.

## 🧰 Troubleshooting

| Problem | What to do |
|---|---|
| Video won't open or is black | Convert it to **MP4 H.264**. 10-bit/HDR videos may not open. |
| I can't see the window | Open the tray icon (the `^` arrow near the clock) and choose **Settings**. |
| Wallpaper stopped | Check Game mode, Economy options or Pause in the tray menu. |
| 3D Creation fails to start | Install the *Visual C++ Redistributable (x64)*; the tab shows a download button. |
| Anything else | Read `%APPDATA%\SpectraWallpaper\log.txt`. |

## 📄 License

Copyright © 2026 Sergio Crivelin (Sergio Tech). All rights reserved.

Spectra Wallpaper is **free for personal or internal use**. Selling, renting, redistributing or modifying the program, its name, icon or bundled themes requires written permission. It is provided "as is", without warranty. See [LICENSE.txt](LICENSE.txt) (Portuguese text prevails; it includes an English summary).

### Third-party components
- [ONNX Runtime](https://github.com/microsoft/onnxruntime), Microsoft, MIT License
- [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) (Small), Lihe Yang et al., Apache 2.0 (ONNX conversion by [onnx-community](https://huggingface.co/onnx-community/depth-anything-v2-small))
- Other open-source libraries are listed in `THIRD-PARTY-NOTICES.txt`

Windows is a trademark of Microsoft Corporation. This program is independent and not affiliated with or endorsed by Microsoft.

## 💜 Support

If you enjoy Spectra Wallpaper, any amount helps the project keep improving: [LivePix](https://livepix.gg/sergiotech) or PayPal (from the app's **About** tab).

Contact: spectra.sergiotech@gmail.com

<div align="center">

Made with 💜 by **Sergio Tech**

</div>
