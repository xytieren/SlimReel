<div align="center">

<img src="assets/icon_256.png" width="96" height="96" alt="飞影-专业压制 SlimReel" />

# 飞影-专业压制 · SlimReel

**专为 [飞牛 fnOS](https://www.fnnas.com/) / [FygoOS](https://fygonas.com/) 深度适配设计的自动化专业级视频压制工具**  
把数十 GB 的蓝光原盘（ISO / BDMV）、4K HDR 电影、广电录像与相机实拍，压缩至原体积的 **1/4 ~ 1/15**，依然保持**肉眼无损的电影级画质**。

[**📥 立即下载最新版 (Releases)**](https://github.com/xytieren/SlimReel/releases/latest) · [**🌐 English README**](README_EN.md) · [**🚀 了解飞牛 fnOS**](https://www.fnnas.com/)

</div>

---

## ✨ 为什么选择飞影？

- **按镜头切分 + 动态码率分配**：复刻 PT 顶级压制组核心工艺，沿关键帧精准切分整片并逐段评估复杂度——打斗、雨夜、树叶与暗场自动倾斜预算保细节防色带，静止空镜与片尾字幕高效省空间。
- **全片试压 + 感知画质闭环质检**：压前自动多点二分试压，通过人眼感知画质算法（VMAF / XPSNR + SSIM）自动锁定「刚好达标又最省空间」的最优档位；正式压制中实时抽检复杂镜头，低于底线自动加码重压。
- **真 10 位色心理视觉精调与全色彩防护**：内置自动胶片颗粒识别（老胶片自动开启防涂抹保护）；完整保留 HDR10、HLG 与原生章节；流媒体杜比视界 Profile 5 自动重映射为标准 HDR10（彻底告别紫绿花屏），支持一键「统一转为通用 SDR」。
- **蓝光原盘（ISO / BDMV）免解压直压**：无需解压 50GB 镜像，毫秒级解析全部播放列表、多音轨、蓝光 PGS 字幕与原生章节，自动屏蔽循环伪列表与陷阱轨。
- **全格式音轨与字幕管理 + 只读「字幕效果」实时预览**：支持内嵌与外挂 SRT / ASS / VTT / 蓝光 PGS / VobSub / MKS；点「字幕效果」即可直接查看字幕叠加在原片真实画面上的实际显示效果，不改动勾选与硬字幕设置；也支持自定义字体配色烧录硬字幕。
- **智能双格式封装与多平台硬件加速**：电影/蓝光自动输出 MKV，相机/iPhone/GoPro 实拍自动输出带 `hvc1` 标识的通用 MP4；支持 **CPU 10 位精压** 以及 **NVIDIA (NVENC) / Intel 核显 (QSV) / AMD 核显 (VAAPI) / 瑞芯微 ARM VPU (RKMPP)** 硬压加速。
- **原片只读零风险**：全程绝不修改或删除原片，支持可视化选段压制、同帧 1:1 放大镜对比、断点续传与自定义临时缓存。

---

## 📦 下载与安装

前往 [**Releases 发布页**](https://github.com/xytieren/SlimReel/releases/latest) 根据你的设备下载对应安装包：

| 平台与版本 | 文件名示例 | 说明 |
| --- | --- | --- |
| **飞牛 fnOS（x86 / 64 位）** | `slimreel-0.9.14-x86.fpk` | 官方开发者证书正式签名包，可在飞牛应用中心「手动安装」直接安装/升级 |
| **飞牛 fnOS（ARM64）** | `slimreel-0.9.14-arm.fpk` | 官方开发者证书正式签名包，支持瑞芯微 RK3588 等 ARM 硬件加速 |
| **Windows 桌面安装版（64 位）** | `SlimReel-0.9.14-win-x64-setup-unsigned.exe` | 开箱即用，已内置完整版 FFmpeg 9.1 与独立运行引擎，零环境依赖 |
| **Windows 绿色免安装便携版** | `SlimReel-0.9.14-win-x64-portable-unsigned.zip` | 解压后双击 `SlimReel.exe` 直接运行，支持最小化到右下角系统托盘后台压制 |

> [!TIP]
> **Windows 首次运行提示说明**：由于个人开源/独立发布包暂未购买昂贵的商业 EV 代码签名证书，Windows Defender SmartScreen 首次打开时可能会弹出「Windows 已保护你的电脑」提示。点击 **「更多信息」 → 「仍要运行」** 即可正常安装或启动；每次发布均附带完整 SHA-256 校验值可供核对。

---

## 🏠 推荐搭配：飞牛 fnOS 私有云

飞影-专业压制原生为 **[飞牛 fnOS](https://www.fnnas.com/)** 深度适配设计：
- **闲置旧电脑免费装飞牛 fnOS**，24 小时低功耗后台静默压片，不占用主力电脑性能；
- 默认 `.FY` 命名与 MKV / MP4 智能封装专为 **飞牛影视** 海报墙刮削优化，压完全家电视、手机 App 原画直连畅看。

---

## 🖼️ 界面预览

![飞影 PC 桌面版主界面](assets/preview_home_zh.png)

---

## 💬 问题反馈与建议

使用中遇到任何片源兼容问题或功能建议，欢迎直接在 [**Issues**](https://github.com/xytieren/SlimReel/issues) 中留言反馈（建议附上视频编码规格或现象截图，方便快速定位修复）。
