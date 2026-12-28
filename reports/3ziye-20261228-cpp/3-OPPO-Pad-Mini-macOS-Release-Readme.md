# OPPO Pad Mini (OPD2515) · 原生 macOS 27.3 掌上生产力

<div align="center">

**简体中文** | [English](README_EN.md)

### **「Apple 十年不肯造的终极形态，我们亲手把它变成了现实。」**

**把 iPadOS 灵魂级触控交互，原汁原味注入满血桌面级原生 macOS 27.3**  
**塞进一台 8.8 英寸 · 2.5K (1680×2520) · 144Hz OLED · 5.39mm 超薄旗舰小平板！**

<table>
  <tr>
    <td align="center" width="57%">
      <img src="assets/screenshots/hero-handheld-landscape.png" alt="横屏手握生产力形态（2.99mm 极窄边框 · 骁龙 8 Gen 5 · macOS 27.3 实机画面）" width="100%" /><br/>
      <b>横屏生产力形态（90° · 2520×1680 · 144Hz OLED）</b><br/>
      <sub>屏幕内为实机无损 PNG 直出 · <a href="assets/screenshots/01-hero-about-this-mac.png">查看原图</a></sub>
    </td>
    <td align="center" width="43%">
      <img src="assets/screenshots/hero-handheld-portrait.png" alt="竖屏单手掌持形态（Safari + Liquid Glass 虚拟键盘实机画面）" width="100%" /><br/>
      <b>竖屏掌持形态（0° · 1680×2520 · 裸机无外设）</b><br/>
      <sub>屏幕内为实机无损 PNG 直出 · <a href="assets/screenshots/08b-portrait-productivity-keyboard.png">查看原图</a></sub>
    </td>
  </tr>
</table>

<p>
  <img src="assets/screenshots/auto-rotate-demo.gif" alt="类 iPadOS 四向自动旋屏与竖屏虚拟键盘实机动态演示" width="680" /><br/>
  <sub><b>ADSP 6 轴 IMU 四向自动旋屏动态演示</b>（实机帧缓冲直出：横屏 90° ↔ 竖屏 0° 零拷贝硬件直出 + 竖屏 Liquid Glass 虚拟键盘无缝适配）</sub>
</p>

> **不是远程桌面、VNC 或模拟器。**  
> 这是直接裸金属运行在高通 **骁龙 8 Gen 5（SM8845P / 8 核 Oryon）+ Adreno 829 Metal GPU + 306 GiB UFS 4.0** 上的**原生 ARM64e macOS 27.3（Golden Gate `26C5035r`）**——支持 **60/90/120/144Hz OLED 真高刷与原生亮度滑块**、**原生 AirDrop**、**AV1 10-bit 硬解**、**SuperVOOC 67W + 第三方 USB-PD PPS 快充**、**OPPO Pencil 3 主动笔**、**类 iPadOS 触控/软键盘/自动旋屏/锁屏套件**，以及**脱线无损 Android ↔ macOS 双系统**。

[更新日志 (v0.5.2)](CHANGELOG.md) · [AI 一句话引导](#ai-agent-一句话自动引导启动) · [降级解锁与 Root](docs/UNLOCK_AND_ROOT_GUIDE.md) · [新增用户从零装机 (0→1)](docs/FIRST_TIME_INSTALL.md) · [存量用户安全升级 (→v0.5.2)](docs/UPGRADE_GUIDE.md) · [从源码构建](docs/BUILD_FROM_SOURCE.md) · [日常启动](docs/BOOT_GUIDE.md) · [无损双系统](docs/DUALBOOT_GUIDE.md) · [风险说明](#风险说明与免责声明) · [校验清单](releases/SHA256SUMS.txt)

</div>

---

> **最新版本 [`v0.5.2`](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/releases/tag/v0.5.2)**：修复 Go 程序偶发闪退与飞连等软件安装拦截（[#51](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/51) / [`UniXNU#1`](https://github.com/GuangYiDing/UniXNU/pull/1) / [#66](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/66)）、改善 Flutter/网页图形加速与截屏画面并将内置存储正确识别为内置硬盘（[`AdrenoMetal#7`](https://github.com/GuangYiDing/AdrenoMetal/pull/7)/[`#8`](https://github.com/GuangYiDing/AdrenoMetal/pull/8)/[`#9`](https://github.com/GuangYiDing/AdrenoMetal/pull/9)、[`RamBlock#1`](https://github.com/GuangYiDing/RamBlock/pull/1)）；修复锁屏设置（[#46](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/46)）、锁屏后台耗电与解锁清晰度异常（[#69](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/69) / [#48](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/issues/48)）及室内自动亮度飙高（[#49](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/49)）；增强 Wi-Fi 选网与 iPhone 5 GHz 个人热点，原生适配 **ColorOS `16.0.10.500` 及 A/B 双槽位**（[#42](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/42)/[#47](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/pull/47)），并修复自编译用户在线 OTA 升级校验（Closes [#64](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/issues/64)，更新 `OPDTouchControl` v2.0.1 与新版 `OPDUnlock`）。  
> 完整版本历史见 **[CHANGELOG.md](CHANGELOG.md)** · 全新用户请看 **[docs/FIRST_TIME_INSTALL.md](docs/FIRST_TIME_INSTALL.md)** · 存量用户（`v0.1.0`–`v0.5.1`）100% 无损升级请看 **[docs/UPGRADE_GUIDE.md](docs/UPGRADE_GUIDE.md)**。

---

## AI Agent 一句话自动引导启动

本仓库内置面向 AI 助手的安全规范 **[AGENTS.md](AGENTS.md)**（只读体检先行、严禁盲刷关键分区与 `EF00` 误设、自动核验 SHA-256 与机型）。用 **Claude Code / Codex / Cursor / Antigravity / T3 Code** 打开本仓库，直接发送以下任意一句话即可自动执行：

- **① 全新用户从零装机（0→1，构建 16.4 GiB 根盘 + 提取本机固件 + 本地构建镜像 + 首次 `--init-data`）**：
  > 请严格阅读并遵守本仓库的 `AGENTS.md`、`docs/BUILD_FROM_SOURCE.md` 与 `docs/FIRST_TIME_INSTALL.md`，先运行 `scripts/check_prereqs.sh` 只读体检我这台 OPPO Pad Mini (`OPD2515`) 还缺少哪些前置条件，带我完成 `scripts/build_shngroot.py`、`scripts/extract_vendor_fw.sh --for-build`、`scripts/setup_build.sh`、`scripts/prepare_runtime_inputs.py`（生成 Data 种子与 GPU/TrustCache）和 `scripts/build_and_audit.sh`（涉及写盘的步骤必须先备份并征得我明确确认），就绪后完成首次 `--init-data` 引导并部署外置固件与开源随行套件。

- **② 日常零写盘纯内存启动**：
  > 请严格阅读并遵守本仓库的 `AGENTS.md`，先运行 `scripts/check_prereqs.sh` 只读检查环境与 GBL (`canoe`) 状态，全部就绪后用 `scripts/boot_macos.sh`（默认引导本地构建的 `out/opd2515-stage6b.img`，或通过 `--image` 指定）纯内存零写盘启动原生 macOS 27.3。

- **③ 部署脱离电脑线无损双系统**：
  > 请严格阅读并遵守本仓库的 `AGENTS.md` 与 `docs/DUALBOOT_GUIDE.md`，先做只读体检和 GPT/`efisp` 完整备份，展示变更清单与 1 分钟回滚方案并经我明确确认后，再部署 `0700` FAT32 双系统引导。

- **④ 存量用户从旧版无损升级（`v0.1.0`–`v0.4.0` → 最新版，保留全部个人数据，512 GB / 256 GB 通用）**：
  > 请严格阅读并遵守本仓库的 `AGENTS.md`、`docs/BUILD_FROM_SOURCE.md` 与 `docs/UPGRADE_GUIDE.md`，绝不要使用 `--init-data`。先用 `git fetch origin && git reset --hard origin/main` 对齐最新源码；备份我的 `p17 unixnu_esp` 后，用 `scripts/prepare_runtime_inputs.py import-from-esp` 3 秒导入我现有的 `.gpuaddon`/`.trustcache`/`scratch-data.img`（免编 Mesa/Rust），运行 `scripts/build_and_audit.sh` 编译新版 `out/opd2515-stage6b.img`，经我确认后通过 `OPDTouc