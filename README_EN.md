<div align="center">

<img src="assets/icon_256.png" width="96" height="96" alt="SlimReel" />

# SlimReel · Pro Video Compressor

**Studio-grade automated video compression crafted for [FygoOS](https://fygonas.com/) & [fnOS](https://www.fnnas.com/)**  
Shrink tens of GBs of Blu-ray discs (direct ISO / BDMV without extraction), 4K HDR movies, broadcast recordings, and camera footage down to **1/4 – 1/15** of original size with **visually lossless quality**.

[**📥 Download Latest Release**](https://github.com/xytieren/SlimReel/releases/latest) · [**🇨🇳 中文说明**](README.md) · [**🌐 Explore FygoOS**](https://fygonas.com/)

</div>

---

## ✨ Key Highlights

- **Per-Scene Splitting & Dynamic Bitrate Allocation**: Splits along keyframes and evaluates scene complexity individually — allocating extra budget to action, rain, foliage, and dark scenes while compressing static shots and credits efficiently.
- **Multi-Point Calibration & Perceptual Quality Loop**: Uses perceptual quality metrics (VMAF / XPSNR + SSIM) to lock the smallest optimal CRF automatically, and re-encodes any complex scene that dips below your quality floor.
- **10-Bit Psychovisual Tuning & Color Protection**: Automatic 35mm film grain detection; preserves HDR10, HLG, and native chapters; remaps streaming Dolby Vision Profile 5 to true 10-bit HDR10 (no purple/green tint) with optional one-click SDR tone-mapping.
- **Direct Blu-ray ISO / BDMV Support**: Reads playlists, audio tracks, PGS subtitles, and chapters directly in milliseconds while filtering decoy menu playlists.
- **Full Track Manager & Read-Only Subtitle Preview**: Supports internal & external SRT / ASS / VTT / PGS / VobSub / MKS; preview real rendered subtitles on matching video frames without altering track selections or burn-in settings.
- **Smart Dual Container & Hardware Acceleration**: Auto-outputs MKV for movies/Blu-rays and universal MP4 (`hvc1`) for camera/phone clips; supports **10-bit CPU fine encoding** plus **NVIDIA NVENC / Intel QSV / AMD VAAPI / Rockchip RKMPP**.
- **Lightweight 3-Layer A/V & Subtitle Sync Shield**: Instant per-chunk duration checks with single-chunk auto-healing, pre-mux ledger checks, and a mandatory 4-point post-mux sync gate (video duration, A/V start/end drift, seam monotonicity, and soft-subtitle timeline) adding only ~1–2s with 0% GPU overhead.
- **AI & CLI Integration (MCP + CLI + Webhook)**: Built-in 18 standard MCP tools (local zero-port Stdio & Docker/LAN Streamable HTTP) plus `slimreel-cli`, featuring disk-space treasure scan, 5-point estimation, async job submission, scoped API keys, Webhook alerts, and one-click UI directory auth handoff.
- **Read-Only Originals & Smart Preference Memory**: Original videos are never modified or deleted; remembers your output directory, last source folder, encoding presets, hardsub style, and player volume/speed; supports visual clip trimming, 1:1 loupe comparison, resumable tasks, and system-tray background encoding on Desktop.

---

## 📦 Downloads

Visit [**GitHub Releases**](https://github.com/xytieren/SlimReel/releases/latest) to download the installer for your platform:

| Platform | Package | Notes |
| --- | --- | --- |
| **fnOS NAS (x86_64)** | `slimreel-0.9.23-x86.fpk` | Officially signed `.fpk` package for fnOS App Center manual install |
| **fnOS NAS (ARM64)** | `slimreel-0.9.23-arm.fpk` | Officially signed `.fpk` package with Rockchip RKMPP hardware acceleration |
| **Windows Desktop Installer (x64)** | `SlimReel-0.9.23-win-x64-setup-unsigned.exe` | All-in-one installer bundling FFmpeg 9.1 & standalone engine (10 UI languages) |
| **Windows Portable ZIP (x64)** | `SlimReel-0.9.23-win-x64-portable-unsigned.zip` | Extract and run `SlimReel.exe` directly; supports minimize-to-tray background encoding |

> [!TIP]
> **Windows SmartScreen Notice**: Because independent unsigned builds do not carry a commercial EV code-signing certificate, Windows SmartScreen may show a prompt on first launch. Click **More info → Run anyway** to proceed, and verify file integrity using the SHA-256 checksums published on the Releases page.

---

## 🏠 Better with FygoOS

SlimReel Desktop is natively crafted for **[FygoOS](https://fygonas.com/)**:
- Turn any spare PC into a 24/7 quiet NAS running **FygoOS**, keeping your daily computer free and cool;
- Default `.FY` naming & MKV/MP4 packaging are tuned for **Fygo TV** poster-wall scraping and direct-play streaming.
