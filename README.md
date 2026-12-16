<p align="center"><img src="docs/logo.png" alt="Resident Evil" width="256"></p>

# Resident Evil HD Remaster Recomp — Android (ARM64 Vulkan)

An unofficial **Android (arm64-v8a / Vulkan)** static recompilation port of **Resident Evil HD Remaster** (Capcom, 2015), based on [NightSightProductions/RE1-Remake-Recomp](https://github.com/NightSightProductions/RE1-Remake-Recomp).

Instead of emulating x86 at runtime, this port runs natively on **Android ARM64** with a custom **Vulkan** renderer and mobile GPU optimizations.

> **Disclaimer:** This is an unofficial community project and is not affiliated with or endorsed by Capcom. **You need your own legal copy of Resident Evil HD Remaster**: no game executables or data files are included in this repository.

---

## Features

- **Native ARM64 Performance:** Runs natively on arm64-v8a Android devices (60+ FPS capable on mid-range Snapdragon devices such as Snapdragon 7s Gen 3 / Adreno 810).
- **Mobile Vulkan 1.3 Renderer:**
  - Tile-based GPU (TBDR) optimizations, deferred clears, Early-Z depth passes, zero-copy ping-pong render-target swapping, and deferred VRAM cleanup.
  - Multi-threaded shader pipeline compilation with persistent on-device Vulkan pipeline caching.
  - Adreno-specific fixes for accurate lighting, shadows, and reflections.
- **In-Game `MENU` Graphics Settings:**
  - **Internal Resolution:** `360p` / `480p` / `520p` / `540p` / `720p` / `900p` / `1080p` / `Native`
  - **Shadow Resolution:** `Ultra Low` / `Low` / `Med` / `Native`
  - **Live Performance & Display Controls:** FPS Limiter (`30` / `40` / `60` / `Max`), Anisotropic Filtering (`Off`–`8x`), Aspect Ratio (`Fit` / `Stretch`), Upscaling (`Smooth` / `Sharp`), and live Post-FX toggles (`Skip FXAA`, `Disable Film Grain`, `Disable Bloom`).
- **Controls & HUD:**
  - Customizable on-screen virtual gamepad (drag to move, resize, adjust opacity, hide/show).
  - Live **FPS Counter** HUD toggle.
  - Physical Bluetooth / USB controller support.
- **Audio & Video:** Native Android AAudio output with cutscene audio sync and full FMV movie playback.

---

## Status

Currently in **active testing / pre-release** (tested on Nothing Phone 3a — Snapdragon 7s Gen 3 / Adreno 810). Check the **Releases** tab for updates and test builds, and feel free to open an **Issue** with your device model and `re1.log` if you encounter bugs.

---

## Credits & Upstream

- **Upstream Project:** [NightSightProductions/RE1-Remake-Recomp](https://github.com/NightSightProductions/RE1-Remake-Recomp) & [Recomp-Framework](https://github.com/NightSightProductions/Recomp-Framework)
- [dxbc-spirv](https://github.com/doitsujin/dxbc-spirv) & [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross)
- [FFmpeg](https://ffmpeg.org)

## License

See [LICENSE](LICENSE). **Resident Evil HD Remaster**, its executable, and its data remain the property of Capcom.
