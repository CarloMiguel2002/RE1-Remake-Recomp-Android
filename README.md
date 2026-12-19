<p align="center"><img src="docs/logo.png" alt="Resident Evil" width="256"></p>

# Resident Evil HD Remaster Recomp — Android (ARM64 Vulkan)

An unofficial **Android (arm64-v8a / Vulkan)** static recompilation port of **Resident Evil HD Remaster** (Capcom, 2015), based on [NightSightProductions/RE1-Remake-Recomp](https://github.com/NightSightProductions/RE1-Remake-Recomp).

Instead of emulating x86 at runtime, this port runs natively on **Android ARM64** with a custom **Vulkan** renderer, on-device setup, and mobile GPU/control optimizations.

> **Disclaimer:** This is an unofficial community project and is not affiliated with or endorsed by Capcom. **You must provide your own legal PC copy of Resident Evil HD Remaster** — no game executables, shaders, or data files are included in this repository or APK.
>
> **AI Disclosure:** AI assistance was used extensively during the development, Android porting, Vulkan optimization, and debugging of this project.

---

## Supported PC Versions (Unified APK — Auto-Detected)

This single APK supports **ONLY** the following two official PC releases (cracked, repacked, or older modified `bhd.exe` builds are **not** supported and will be rejected by the integrity check):

| Platform | Supported Build / Version | `bhd.exe` SHA-256 |
| --- | --- | --- |
| **Steam (Official)** | Latest Steam PC Release — Build `24426527` / Manifest `6699874012183562949` (`v1.1.0`) | `39b840663e4b1a6835c60cbd176e4ee6c21b9197fc2c2dd733f2a7c36a0b429a` *(unwrapped `orig.exe`: `fc098aeb...`)* |
| **GOG.com (Official)** | Official GOG DRM-Free Release — `gameId 1999933307` / `buildId 59009469064206917` | `eaa30a27f4e186da07eac643d29a8ada30d7e1811e7b1a08fc96fac056ed23a2` |

---

## Setup Guide (100% On-Device — No PC Tools Required)

1. Download and install **`RE1Recomp-arm64.apk`** from the [Releases](https://github.com/CarloMiguel2002/RE1-Remake-Recomp-Android/releases) tab *(requires Android 8.0+, `arm64-v8a`, Vulkan 1.1+)*.
2. From your legal **Steam** or **GOG** PC installation of Resident Evil HD Remaster, copy:
   - `bhd.exe`
   - `nativePC/` (the entire folder)
   into a single folder on your phone (for example: `/storage/emulated/0/RE1/`).
3. Launch **RE1 HD Recomp**, grant storage permission, and pick that folder.
4. **First-time setup runs automatically on your phone:**
   - Verifies your official Steam or GOG `bhd.exe` (unwrapping SteamStub on-device for Steam builds).
   - Extracts and converts all 3,152 SM2/SM3 shaders to Vulkan SPIR-V into `shaders_vk/` in parallel across CPU cores (~1–2 minutes once, cached for future launches).
5. Play! *(Tip: set **Display → Aspect Ratio = WIDE** in RE1's in-game options for best widescreen framing.)*

---

## Features

- **Unified Steam + GOG Support:** Auto-detects Steam vs. GOG on launch and shares the same save directory (`userdata/304240/remote/`).
- **Native ARM64 Vulkan Renderer:**
  - Mobile TBDR optimizations (GMEM scratch depth, Early-Z/LRZ no-alpha stripping, deferred clears, zero-copy ping-pong targets, persistent Vulkan pipeline cache, multi-threaded PSO compilation).
  - Adreno lighting, shadow, and reflection fixes.
- **In-Game `MENU → Graphics & Display`:**
  - **Quick Presets:** `Low-End` / `Balanced` / `High`
  - **Internal Resolution:** `360p` / `480p` / `520p` / `540p` / `720p` / `900p` / `1080p` / `Native`
  - **Shadow Resolution:** `Ultra Low` / `Low` / `Med` / `Native`
  - **Display & Performance:** FPS Limiter (`30` / `40` / `60` / `Max`), Screen Aspect Mode (`Fit` / `Smart` / `Zoom` / `Stretch`), Upscaling (`Smooth` / `Sharp`), Anisotropic Filtering (`Off`–`8x`), Half-Rate Dynamic Shadows, Half-Res Textures, and live Post-FX toggles (`Skip FXAA`, `Disable Film Grain`, `Disable Bloom`, `Skip Shadow Blur`).
- **Dedicated `MENU → Controls` (Including 2-Thumb Helpers):**
  - **Aim & Shoot Modes:** `Traditional` (standard hold), `Toggle Aim` (tap `RB`/`RT` to lock aim, shoot with `A`/`X`, tap again or `B`/`Y` to drop aim), and `Slide Aim→Fire` (hold `RB`/`RT` and slide your thumb onto `A`/`X`).
  - **Optional Quick-Fire (`FIRE`) Combo Button** with configurable `RB`/`RT` + `A`/`X` mapping.
  - **Fixed / Dynamic Left Stick**, drag-to-move button layout editor (`Move Controls`), opacity & size sliders, haptics, auto-hide on physical Bluetooth/USB gamepad, and live **FPS Counter**.
- **In-Game `MENU → Cheats (Live)`:**
  - Door Skip, God Mode & No Poison, Infinite Ammo & Defense Items, Skip Startup Intros, Infinite Ink Ribbons, Typewriter Anywhere (Save Anywhere), and Open Item Box Anywhere.
- **Audio & FMV Video:** Native Android AAudio output (XAudio 2.9 on Steam & XAudio 2.7 on GOG) plus full FFmpeg FMV cutscene playback.

---

## Status & Tested Devices

Currently in **Beta Pre-Release (`v0.1-beta`)**:
- **Nothing Phone (3)** *(Adreno 825)*: **65–120 FPS** at 1080p Medium shadows (both Steam & GOG verified).
- **Nothing Phone (3a)** *(Snapdragon 7s Gen 3 / Adreno 810)*: **60–80 FPS** at 720p.

If you encounter a bug or crash, please open an **Issue** with your **device model / GPU**, **Steam or GOG**, and attach the `re1.log` file from your game folder.

---

## Credits & Upstream

- **Upstream Project:** [NightSightProductions/RE1-Remake-Recomp](https://github.com/NightSightProductions/RE1-Remake-Recomp) & [Recomp-Framework](https://github.com/NightSightProductions/Recomp-Framework)
- [dxbc-spirv](https://github.com/doitsujin/dxbc-spirv) & [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross)
- [FFmpeg](https://ffmpeg.org)

## License

See [LICENSE](LICENSE). **Resident Evil HD Remaster**, its executable, and its data remain the property of Capcom.
