<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<div align="center">

# 一加平板 2 Pro 运行原生 macOS

**你的下一台 Mac，何必是 Mac**

一加平板 2 Pro 直接运行 macOS，支持触控、压感手写笔和磁吸键盘，骁龙 8 至尊版的 CPU 性能介于 Apple M2 与 M3 之间，待机一晚耗电约 2%。

不是虚拟机、远程桌面或模拟器：macOS 的内核直接运行在平板的硬件上。

[![release](https://img.shields.io/github/v/release/yzddmr6/onepluspad-2pro-macos?include_prereleases&label=release&color=orange)](https://github.com/yzddmr6/onepluspad-2pro-macos/releases) ![macOS](https://img.shields.io/badge/macOS-27.3.1-lightgrey) [![license](https://img.shields.io/badge/license-BSD--2--Clause--Patent-blue)](LICENSES/)

[亮点](#亮点) · [界面](#界面) · [技术规格](#技术规格) · [支持状态](#支持状态) · [安装](#安装) · [文章](#文章) · [常见问题](#常见问题) · [工作原理](#工作原理) · [赞助](#赞助) · [更新记录](CHANGELOG.md) · [English](README.en.md)

<a href="docs/images/front-page/desktop.jpg"><img src="docs/images/front-page/tablet.jpg" alt="一加平板 2 Pro 运行 macOS，屏幕上是“关于本机”" width="100%"></a>

<sub>屏幕画面为真机截图，机身为示意图 · <a href="docs/images/front-page/desktop.jpg">查看原图</a>（3392 × 2400）</sub>

</div>

> 安装会清除平板上的全部数据，请提前备份，并阅读文末的[免责声明](#免责声明)。

支持以下型号：

- **一加平板 2 Pro**（OPD2413）
- **OPPO Pad 4 Pro**（OPD2409）
- **OnePlus Pad 3**（OPD2415）

8 GB、12 GB 与 16 GB 内存，256 GB 与 512 GB 存储均可安装。三个型号使用同一个 `installer.img`，安装器自动识别，详见[安装文档](docs/INSTALL.md#平板)。

## 亮点

- **原生运行**：XNU 内核直接驱动硬件，不经过虚拟化层；八核 CPU 全部启用，性能与同机 Linux 相当。
- **旗舰性能**：骁龙 8 至尊版，CPU 性能介于 Apple M2 与 M3 之间；GPU 由自研的 [TurnipMetal](https://github.com/yzddmr6/TurnipMetal) 驱动，支持 Metal 4、硬件光线追踪与网格着色器。
- **低功耗**：支持深度睡眠，待机一晚耗电约 2%；亮屏空闲时整机约 2 W。画面静止时屏幕自动降到 30 Hz，CPU 与 GPU 按负载调频，空闲的硬件自动断电，兼顾日常使用与续航。
- **触控 macOS**：13.2 英寸 3.4K 触控屏，120 Hz 刷新率。触控 Mac 目前仅见于 Apple 的高端 MacBook Pro。
- **外接显示器**：USB-C 直连或经扩展坞输出，最高 5K 60 Hz、4K 120 Hz、1440p 144 Hz；接上电源、合上键盘盖，即可当桌面主机使用。
- **高性价比**：以一台平板的价格，获得支持触控与手写笔的 macOS 设备。
- **移动生产力**：主动笔支持压感与倾斜；磁吸键盘盖集成触控板，作为原生触控板使用，支持三指、四指手势，可用于开发、写作与日常办公。
- **完整的 macOS**：可登录 Apple 账户，App Store、iCloud 云盘、日历、查找与系统推送均可使用；支持运行 arm64 应用，包括 ad-hoc 签名的应用。
- **三系统共存**：Android、Ubuntu 与 macOS 可安装在同一台设备上，通过开机统一菜单或系统内的 `boot-switch` 切换。
- **完全开源**：内核补丁、驱动与工具链全部开源，外部依赖均锁定版本与校验值，可在本地从源码完整构建。

## 界面

平板上的真机截图，点击可看大图。

| Apple 账户 | Safari |
| :---: | :---: |
| <a href="docs/images/front-page/account.jpg"><img src="docs/images/front-page/account.jpg" alt="系统设置里的 Apple 账户" width="400"></a><br>登录 Apple 账户，使用 iCloud 与查找 | <a href="docs/images/front-page/safari.jpg"><img src="docs/images/front-page/safari.jpg" alt="Safari 浏览 Apple 官网" width="400"></a><br>GPU 加速的网页，120 Hz 滚动 |
| **App Store** | **性能测试** |
| <a href="docs/images/front-page/app-store.jpg"><img src="docs/images/front-page/app-store.jpg" alt="App Store" width="400"></a><br>直接下载和更新 Mac 应用 | <a href="docs/images/front-page/benchmark.jpg"><img src="docs/images/front-page/benchmark.jpg" alt="GPU 性能测试" width="400"></a><br>Safari 运行 MotionMark，由 Adreno 830 加速 |

## 状态栏

[ErhaiStatus](https://github.com/yzddmr6/ErhaiStatus) 为这台平板设计：整机功耗、温度、内存、网络与充电一目了然，展开可看全部硬件参数；自动旋转、保持唤醒等开关和切换系统都在同一个面板里。

<div align="center">
<a href="docs/images/front-page/menu-bar.jpg"><img src="docs/images/front-page/menu-bar.jpg" alt="桌面右上角的状态栏面板" width="640"></a>
</div>

## 技术规格

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;项&#8288;目&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 规格与能力 |
| --- | --- |
| **系统** | macOS 27.3.1，XNU 内核直接运行在硬件上；图形、显示、影音、输入、无线与电源的驱动均由本项目提供 |
| **处理器** | 骁龙 8 至尊版，八核全部启用，最高 4.32 GHz，性能与同机 Linux 相当 |
| **图形与计算** | Adreno 830，最高 1100 MHz；Metal 4、硬件光线追踪与网格着色器；OpenGL、OpenCL、WebGPU 与 PyTorch、MLX、llama.cpp 同样由 GPU 加速 |
| **内存与存储** | 8、12 或 16 GB 内存，16 GB 机型可用 15.26 GB；内置存储顺序读约 4.35 GB/s |
| **内置屏幕** | 13.2 英寸，3392 × 2400，P3 广色域；90、120、144 Hz；自动亮度、原彩与自动旋转 |
| **外接显示器** | 最高 5K 60 Hz、4K 120 Hz、1440p 144 Hz，支持显示流压缩（DSC） |
| **视频** | 硬件解码 H.264、HEVC、VP9、AV1，硬件编码 H.264、HEVC；最高 8K（VP9 为 4K） |
| **声音与相机** | 六扬声器、双麦克风，前后相机各一颗 |
| **输入** | 触控屏、16,384 级压感手写笔、键盘盖与触控板 |
| **连接** | 5 GHz Wi‑Fi（最宽 160 MHz）、蓝牙、AirDrop、USB 3 与扩展坞 |
| **电源** | 深度睡眠，待机一晚耗电约 2%；亮屏空闲时整机约 2 W；SUPERVOOC 最高 80 W |

各项的格式、覆盖范围与实测数据见[能力与指标](docs/CAPABILITIES.md)。

## 支持状态

✅ 支持　🟡 部分支持　❌ 暂不支持

### 系统与性能

| 状&#8288;态 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;功&#8288;能&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 说明 |
| :---: | --- | --- |
| ✅ | 系统 | macOS 27.3.1（26C91），开机直接进入桌面；支持运行 arm64 应用，包括 ad-hoc 签名的应用 |
| ✅ | 性能 | 八核 CPU 全部启用；16 GB 内存机型可用 15.26 GB |
| ✅ | 存储 | 安装于设备内置存储，数据在重启后保留 |
| ✅ | 多系统 | 可与 Ubuntu、Android 共存；通过 UniXNU 中英双语触控图形启动菜单、状态栏或 `boot-switch` 切换 |
| ✅ | Apple 账户与 iCloud | 可登录 Apple 账户、App Store 与基础 iCloud 服务（推送、日历、查找、iCloud 云盘等）；暂不支持依赖 Apple 安全芯片的高级数据保护 |
| ❌ | 系统在线更新、FileVault | 暂不支持 |
| ❌ | x86 应用 | 仅支持 arm64 应用 |

### 电源与功耗

| 状&#8288;态 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;功&#8288;能&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 说明 |
| :---: | --- | --- |
| ✅ | 功耗与调度 | 待机一晚耗电约 2%，亮屏空闲时整机约 2 W；静止画面降到 30 Hz，CPU 与 GPU 按负载调频，空闲的硬件断电 |
| ✅ | 低电量模式 | 在系统设置里打开后，CPU 最高约 2.4 GHz，GPU 最高 342 MHz |
| 🟡 | 睡眠与唤醒 | 深度睡眠，芯片核心电源域断电；电源键、打开键盘盖、插上充电器和预约的时间都能唤醒，唤醒后 Wi‑Fi 自动重连；睡眠时不在后台更新数据 |
| ✅ | 电池与充电 | SUPERVOOC 最高 80 W，支持 PPS 的 USB PD 充电器同样直充，其他 USB PD 与 