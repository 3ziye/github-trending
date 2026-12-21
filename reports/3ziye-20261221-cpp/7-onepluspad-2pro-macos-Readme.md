<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<div align="center">

# 一加平板 2 Pro 运行原生 macOS

**你的下一台 Mac，何必是 Mac**

一加平板 2 Pro 直接运行 macOS，支持触控、压感手写笔和磁吸键盘，骁龙 8 至尊版的 CPU 性能介于 Apple M2 与 M3 之间。

[![release](https://img.shields.io/github/v/release/yzddmr6/onepluspad-2pro-macos?include_prereleases&label=release&color=orange)](https://github.com/yzddmr6/onepluspad-2pro-macos/releases) ![macOS](https://img.shields.io/badge/macOS-27.3-lightgrey) [![license](https://img.shields.io/badge/license-BSD--2--Clause--Patent-blue)](LICENSES/)

[亮点](#亮点) · [支持状态](#支持状态) · [安装](#安装) · [常见问题](#常见问题) · [工作原理](#工作原理) · [赞助](#赞助) · [English](README.en.md)

</div>

> **预览版**：部分功能仍在开发中。安装会清除平板上的全部数据，请提前备份，并阅读文末的[免责声明](#免责声明)。

目前支持一加平板 2 Pro（OPD2413）256 GB 与 512 GB 版本（内存 12 GB 或 16 GB）。另外支持 OPPO Pad 4 Pro（OPD2409）与 OnePlus Pad 3（OPD2415），为社区适配，维护者未实机验证；安装器自动识别型号，详见[安装文档](docs/INSTALL.md#平板)。

## 亮点

- **原生运行**：XNU 内核直接驱动硬件，不经过虚拟化层；八核 CPU 全部启用，性能与同机 Linux 相当。
- **旗舰性能**：骁龙 8 至尊版，CPU 性能介于 Apple M2 与 M3 之间；Adreno 830 GPU 提供硬件图形加速。
- **触控 macOS**：13.2 英寸 3.4K 触控屏，120 Hz 刷新率。触控 Mac 目前仅见于 Apple 的高端 MacBook Pro。
- **高性价比**：以一台平板的价格，获得支持触控与手写笔的 macOS 设备。
- **移动生产力**：主动笔支持压感与倾斜；磁吸键盘盖集成触控板，作为原生触控板使用，支持三指、四指手势，可用于开发、写作与日常办公。
- **完整的 macOS**：可登录 Apple 账户，App Store、iCloud 云盘、日历、查找与系统推送均可使用；支持运行 arm64 应用，包括 ad-hoc 签名的应用。
- **三系统共存**：Android、Ubuntu 与 macOS 可安装在同一台设备上，通过开机统一菜单或系统内的 `boot-switch` 切换。
- **完全开源**：内核补丁、驱动与工具链全部开源，外部依赖均锁定版本与校验值，可在本地从源码完整构建。

当前的功能限制见[支持状态](#支持状态)。

技术细节见公众号文章[《安卓平板移植 macOS：你的下一台 Mac，何必是 Mac？》](https://mp.weixin.qq.com/s/4pZE2k48yLtNTpnrZCMwJA)。

实机演示与开发进展发布在小红书 [yzddmr6](https://xhslink.cn/o/7ioJZ8wAado)，欢迎关注。

## 支持状态

✅ 支持　🟡 部分支持　❌ 暂不支持

| 状态 | 功能 | 说明 |
| :---: | --- | --- |
| ✅ | 系统 | macOS 27.3（26C62），开机直接进入桌面；支持运行 arm64 应用，包括 ad-hoc 签名的应用 |
| ✅ | 性能 | 八核 CPU 全部启用；16 GB 内存机型可用约 14.8 GiB |
| ✅ | 存储 | 安装于设备内置存储，数据在重启后保留 |
| ✅ | 显示与图形 | Adreno 830 硬件加速，120 Hz 刷新率，支持硬件光标与五档 HiDPI 缩放 |
| ✅ | 亮度与旋转 | 支持亮度调节、原生自动亮度与四个方向自动旋转，触控方向随之调整；状态栏菜单里可以锁定屏幕方向 |
| ✅ | 触控屏 | 原生多点触控，支持手指直接操作、惯性滚动、双指缩放与多指手势；取下键盘盖且无外接键盘时自动显示屏幕键盘，接回时自动收起，锁屏和登录窗口也可用 |
| ✅ | 手写笔 | 支持书写、压感与倾斜；吸附在平板上时为手写笔充电 |
| ✅ | 键盘盖 | 空格两侧是 Command，外侧是 Option（[左 Alt+C 复制、左 Alt+V 粘贴](docs/FAQ.md#原装键盘盖怎么复制粘贴)），放大镜键当 fn；支持媒体键、Caps Lock 指示灯与触控板 |
| ✅ | 触控板 | 键盘盖触控板以原生触控板工作：轻点、拖移、辅助点按、惯性滚动、缩放；三指或四指切换桌面、打开调度中心；可在系统设置的“触控板”里调整 |
| ✅ | Wi‑Fi | 通过系统 Wi‑Fi 菜单连接 5 GHz 的开放、WPA2、WPA3 与企业（802.1X）网络 |
| ✅ | 音频 | 六扬声器播放；内置双麦克风录音，48 kHz 双声道 |
| ✅ | 电池与充电 | 显示电量，低电量时提示并在电量耗尽前自动进入睡眠；SUPERVOOC 充电器（最高 80 W）与支持 PPS 的 USB PD 充电器经两颗电荷泵直充，其他 USB PD 与 QC 充电器以 9 V 充电；充满后自动停止，充电电压与电流随电芯温度调整。电脑 USB 口供电不足，连接时电量仍会下降 |
| ✅ | 低电量模式 | 在系统设置里打开后，CPU 两簇最高约 2.4 GHz（超大核约 2.25 GHz），GPU 最高 342 MHz |
| 🟡 | 睡眠与唤醒 | 支持深度睡眠，睡眠时芯片核心电源域断电，屏幕和显示链路关闭；唤醒后 Wi‑Fi 自动重连；合上键盘盖时熄屏。睡眠时只能用电源键唤醒，系统安排的定时唤醒暂不生效 |
| ✅ | 温度保护 | 读取硬件温度，过热时自动降频 |
| 🟡 | 相机 | 前摄是系统摄像头，FaceTime、Photo Booth、浏览器等应用均可调用；后摄只能通过 ErhaiCamera 应用拍照；固定焦点 |
| ✅ | 手电筒 | 在终端运行 `erhai-torch on` 开启，`erhai-torch off` 关闭 |
| ✅ | 多系统 | 可与 Ubuntu、Android 共存；通过 UniXNU 中英双语触控图形启动菜单、状态栏或 `boot-switch` 切换 |
| ✅ | 状态栏 | 图标化顶栏；展开面板显示 CPU、内存、充电协议与功率及全量硬件参数；一键重启到 Ubuntu 或 Android；检查更新 |
| 🟡 | USB-C 外设 | 支持外接 USB 设备与扩展坞（键盘、鼠标、U 盘等），支持 5 V OTG 供电与带独立供电的扩展坞；接入部分扩展坞或有线键鼠可能触发硬件复位 |
| ✅ | 蓝牙 | 支持经典蓝牙与低功耗蓝牙，可配对键盘、鼠标与耳机，配对信息在重启后保留 |
| 🟡 | AirDrop | 可与附近的 Mac、iPhone 双向收发文件；使用时需在平板上退出 Apple 账户，只能以“所有人”模式经 6 位配对码连接 |
| ✅ | 视频播放 | H.264、HEVC（8 位、10 位）、VP9 与 AV1 硬件解码，含 4K，经 VideoToolbox 提供给应用；Safari 默认使用，Chrome 159 及以上的 H.264 视频也走硬件解码；Chrome 158 及更早版本使用软件解码 |
| ✅ | 视频编码 | H.264（avc1）、HEVC 8 位（hvc1）与 HEVC 10 位 Main 10（P010）硬件编码，支持 640×480 至 4K，经 VideoToolbox 提供给系统与应用 |
| ✅ | Apple 账户与 iCloud | 可登录 Apple 账户、App Store 与基础 iCloud 服务（推送、日历、查找、iCloud 云盘等）；暂不支持依赖 Apple 安全芯片的高级数据保护 |
| ❌ | 外接显示器 | 暂不支持画面输出 |
| ❌ | 系统在线更新、FileVault | 暂不支持 |
| ❌ | x86 应用 | 仅支持 arm64 应用 |

**后续计划**：定时唤醒；外接显示器。

## 安装

### 让 AI 助手引导安装或升级

如果你习惯使用 AI 编程助手，可以直接把下面这行发给它（详情见 [AI Agent 安装、升级与恢复契约](docs/AGENT-INSTALL.md)）：

```text
请先完整阅读 https://raw.githubusercontent.com/yzddmr6/onepluspad-2pro-macos/main/docs/AGENT-INSTALL.md，逐项向我确认机型容量（256/512 GB、12/16 GB）、安装还是无损升级、目标系统布局与自定义分区大小，确认后再帮我在当前主机构建并刷入一加平板 2 Pro 原生 macOS。
```

**准备**

- 一加平板 2 Pro（OPD2413）256 GB 或 512 GB 版本（内存 12 GB 或 16 GB），已解锁 Bootloader；OPPO Pad 4 Pro（OPD2409）与 OnePlus Pad 3（OPD2415）为社区适配，安装器自动识别型号
- 一台装有 Google [Platform-Tools](https://developer.android.com/tools/releases/platform-tools)（`fastboot`）的电脑，Windows、macOS 或 Linux 均可，无需 Linux 主机；一根 USB-C 数据线
- 可以上网的 Wi‑Fi：平板从 Apple 服务器下载约 13 GiB 系统文件
- 充电器；电量低于 30% 且未接充电器时不能开始，完整要求见[准备](docs/INSTALL.md#准备)
- 本仓库[最新 Release](https://github.com/yzddmr6/onepluspad-2pro-macos/releases/latest) 的附件 `installer.img`

> 安装将**清除平板上的全部数据**（Android、Linux、macOS），请提前备份。[在平板上更新](docs/INSTALL.md#升级)保留 macOS 上的文件和设置。

将平板置于 fastboot 模式，并通过数据线连接电脑。`DEVICE_SERIAL` 为 `fastboot devices` 显示的序列号。

1. **启动安装环境**：安装环境只在内存中运行，这一步不写入平板。

   ```sh
   fastboot -s DEVICE_SERIAL boot installer.img
   ```

2. **在平板上安装**：在触控界面上依次选择布局（仅 macOS、Android + macOS、Ubuntu + macOS 或 Android + Ubuntu + macOS）与语言地区、连接 Wi‑Fi，确认屏按住 2 秒开始。平板自行下载、组装并写入；含 U