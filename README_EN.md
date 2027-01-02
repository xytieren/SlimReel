<div align="center">

<img src="assets/icon_256.png" width="96" height="96" alt="SlimReel" />

# SlimReel · Pro Video Compressor

**Studio-grade automated video compression crafted for [FygoOS](https://fygonas.com/) & [fnOS](https://www.fnnas.com/), plus native Windows & macOS (Apple Silicon) desktop apps**  
Shrink tens of GBs of Blu-ray discs (direct ISO / BDMV without extraction), 4K HDR movies, broadcast recordings, and camera footage down to **1/4 – 1/15** of original size with **visually lossless quality**.

[**📥 Download Latest Release v0.9.28**](https://github.com/xytieren/SlimReel/releases/latest) · [**🇨🇳 中文说明**](README.md) · [**🌐 Explore FygoOS**](https://fygonas.com/)

</div>

---

## ✨ Key Highlights

- **Per-Scene Splitting & Dynamic Bitrate Allocation**: Splits along keyframes and evaluates scene complexity individually — allocating extra budget to action, rain, foliage, and dark scenes while compressing static shots and credits efficiently.
- **Multi-Point Calibration & Adaptive Quality Loop**: Uses perceptual quality metrics (VMAF / XPSNR + SSIM) to lock the smallest optimal CRF automatically, adapts on the fly during encoding, and automatically re-encodes any complex scene that dips below your quality floor.
- **Fast Multi-Core 4K CPU Encoding & Low-RAM Airbag**: Post-crop pixel-aware RAM budgeting safely unlocks parallel 4K encoding even on 16GB hosts, uncaps single-worker threads when RAM-bound, and automatically activates a tight-RAM safety mode (~3GB single-worker 4K peak) when free memory is low.
- **10-Bit Psychovisual Tuning & Color Protection**: Automatic 35mm film grain protection; preserves HDR10, HLG, Dolby Vision, and native chapters; remaps streaming Dolby Vision Profile 5 to true 10-bit HDR10 (no purple/green tint) with optional one-click SDR tone-mapping.
- **Direct Blu-ray ISO / BDMV Support**: Reads playlists, audio tracks, PGS subtitles, and chapters directly in milliseconds without extraction while filtering decoy menu playlists.
- **Fine-Grained Track Manager, Read-Only Subtitle Preview & 5–30s Fast Remux**: Supports internal & external SRT / ASS / VTT / PGS / VobSub / MKS with customizable subtitle preference rules; preview real rendered subtitles overlaid directly on matching video frames without altering track settings; swap audio, subtitles, or container in **5–30 seconds** after encoding with zero video re-encoding.
- **Visual Frame-First Segment Clipper**: Instant filmstrip timeline preview, millisecond-accurate multi-segment trimming with synchronized audio & Blu-ray PGS/text subtitles, exporting as either one merged video or individual clips.
- **Smart Dual Container & Cross-Platform Hardware Acceleration**: Auto-outputs MKV for movies/Blu-rays and universal MP4 (`hvc1`) for camera/phone clips; supports **10-bit CPU fine encoding** plus **Apple Silicon (VideoToolbox 10-bit) / NVIDIA NVENC / Intel QSV / AMD VAAPI / Rockchip RKMPP**.
- **3-Layer A/V & Subtitle Sync Shield**: Instant per-chunk duration checks with single-chunk auto-healing, pre-mux ledger verification, and a mandatory 4-point post-mux sync gate to eliminate audio drift or subtitle desync.
- **One-Switch Local AI Assistant (MCP + CLI)**: Enable local-only MCP access (`127.0.0.1`, read-only on originals, deletion disabled by default) with a single toggle and copy-paste setup so your local AI assistant can scan bulky movies, submit jobs instantly, and report back once estimated output sizes are ready.
- **Read-Only Originals & Pro Visual Inspection**: Original videos are never modified or deleted; quick output-folder selector right on the workbench, **twin 3x synchronized loupes**, **on-demand 1:1 lossless mini-map region navigator**, resumable tasks, cache cleanup, and native desktop experience on Windows & macOS (Apple Silicon).

---

## 🖼️ Feature Showcase

### 1. 3-Step Workbench & Live 6-Stage Progress
Pick media, choose preset/engine (CPU 10-bit / Apple VideoToolbox / NVIDIA / Intel QSV / AMD / RKMPP), and start in one click — with live perceptual quality score, dynamic ETA, and queue overview.

![Workbench & Live Encoding Progress](assets/preview_home_zh.png)

### 2. Per-Scene Bitrate Allocation ("Scene Map")
Visualizes every scene segment across the entire movie so you can see extra bits going into high-detail action scenes while quiet shots stay compact.

![Per-Scene Map](assets/preview_scenemap_zh.png)

### 3. Split-Screen Compare, Twin 3x Loupes & 1:1 Region Navigator
Drag the live divider during encoding or in the library to inspect original vs. compressed frames side by side; switch between **twin 3x synchronized loupes** (Original vs. Output locked to the exact pixel) and an **on-demand 1:1 lossless mini-map** to inspect any corner of the frame.

![Before/After Visual Comparison](assets/preview_compare_zh.png)

### 4. Direct Blu-ray Track Manager & Real-Frame PGS Subtitle Preview
Inspect audio tracks (lossless DTS core extraction) and preview real Blu-ray PGS graphic subtitles overlaid on actual film frames without touching your track selection or burn-in settings.

![Blu-ray Tracks & Real-Frame Subtitle Preview](assets/preview_tracks_sub_zh.png)

### 5. Visual Frame-First Segment Clipper
Scrub a real filmstrip timeline to cut multiple segments with millisecond precision — keeping video, audio, and Blu-ray PGS/SRT subtitles perfectly aligned.

![Visual Segment Clipper](assets/preview_clipper_zh.png)

### 6. Multi-Task Queue Management
Batch-manage MKV, Blu-ray ISO, and 4K UHD Dolby Vision discs with priority promotion, live parameter editing, 5–30s lossless track/container remuxing, and instant preview of encoded portions.

![Task Queue Management](assets/preview_tasks_zh.png)

### 7. Hardware Diagnostics, Cache Manager & One-Switch Local AI Assistant
Inspect multi-GPU 10-bit capabilities, manage temporary cache transparently, and connect a local-only AI assistant via MCP in one click.

![System Check, Cache & Local AI Assistant](assets/preview_settings_zh.png)

---

## 📦 Downloads

Visit [**GitHub Releases (v0.9.28)**](https://github.com/xytieren/SlimReel/releases/latest) to download the installer for your platform:

| Platform | Package | Notes |
| --- | --- | --- |
| **fnOS NAS (x86_64)** | `slimreel-0.9.28-x86.fpk` | Officially signed `.fpk` package for fnOS App Center manual install or upgrade |
| **fnOS NAS (ARM64)** | `slimreel-0.9.28-arm.fpk` | Officially signed `.fpk` package with Rockchip RKMPP hardware acceleration |
| **Windows Desktop Installer (x64)** | `SlimReel-0.9.28-win-x64-setup-unsigned.exe` | All-in-one installer bundling FFmpeg 9.1 & standalone engine (10 UI languages) |
| **Windows Portable ZIP (x64)** | `SlimReel-0.9.28-win-x64-portable-unsigned.zip` | Extract and run `SlimReel.exe` directly; supports tray background encoding & drag-and-drop from local/SMB shares |
| **macOS Desktop (Apple Silicon)** | `SlimReel-0.9.28-mac-arm64-unsigned.dmg` | Built for Apple Silicon M1 / M2 / M3 / M4 (macOS 12+, Intel Macs not supported); bundles FFmpeg 9.1 & standalone engine with Apple VideoToolbox 10-bit hardware acceleration (10 UI languages) |
| **Checksums** | `SHA256SUMS.txt` | SHA-256 checksums for all 5 packages above |

> [!TIP]
> **Windows SmartScreen Notice**: Because independent unsigned builds do not carry a commercial EV code-signing certificate, Windows SmartScreen may show a prompt on first launch. Click **More info → Run anyway** to proceed.
>
> **macOS First-Launch Notice**: Supports Apple Silicon only (M1 / M2 / M3 / M4 on macOS 12+; Intel Macs are not supported). Because this build is not Apple-notarized yet, if macOS reports the app as damaged or from an unverified developer after dragging `SlimReel.app` into **Applications**, run `xattr -cr /Applications/SlimReel.app` once in Terminal to launch it normally. Verify file integrity anytime using `SHA256SUMS.txt` on the Releases page.

---

## 🏠 Better with FygoOS

SlimReel Desktop is natively crafted for **[FygoOS](https://fygonas.com/)**:
- Turn any spare PC into a 24/7 quiet NAS running **FygoOS**, keeping your daily computer free and cool;
- Default `.FY` naming & MKV/MP4 packaging are tuned for **Fygo TV** poster-wall scraping and direct-play streaming.

---

## 💬 Feedback & Issues

Found a media compatibility issue or have a feature suggestion? Feel free to open an issue in [**Issues**](https://github.com/xytieren/SlimReel/issues) (attaching media specs or screenshots helps us diagnose and fix it quickly).
