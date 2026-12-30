<!--
  维护约定：README / README.en.md 仅作对外展示，功能状态有重大变化或需要替换实机截图时更新。
  日常发版、改默认值不要动这里；版本号以 Releases 与应用内「关于」为准。
-->

# QPlay

[English](README.en.md) · [下载](https://github.com/deku772/QPlay/releases) · [更新日志](CHANGELOG.md) · [参与贡献](CONTRIBUTING.md) · [问题反馈](https://github.com/deku772/QPlay/issues)

**把手机投到车机大屏，车机上只装一个应用。**

QPlay 是一个运行在 **Android 车机端**的开源投屏接收器：把 CarLink（ICCOA）、CarLife、HiCar、CarPlay 等手机原生车联能力接到车机大屏上。它不改造手机、不替换手机生态、不依赖浏览器，也不要求车机 root。CarLife 有 USB 有线与无线两档，见下文。

![QPlay 启动页](marketing/images/qplay-home.png)

![Android 6.0+](https://img.shields.io/badge/Android-6.0%2B-3DDC84?style=flat-square) ![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square) ![CarLink](https://img.shields.io/badge/CarLink-ICCOA-orange?style=flat-square) ![CarLife](https://img.shields.io/badge/CarLife-Baidu-red?style=flat-square) ![HiCar](https://img.shields.io/badge/HiCar-HarmonyOS-blue?style=flat-square) ![CarPlay](https://img.shields.io/badge/CarPlay-Apple-lightgrey?style=flat-square)

- 许可证：AGPL-3.0
- 车机要求：Android 6.0+ 完整可用；Android 5.x 可安装、BLE 发现可用（经 `__register_atfork` shim），但 ICCOA 握手受 SDK native 层限制（实测 Midrive M04 init 静默失败）；双 ABI（arm64-v8a / armeabi-v7a）

[下载](#下载与安装) · [快速开始](#快速开始) · [常见问题](#常见问题) · [文档与更新](#文档与更新) · [反馈](#获取更新与反馈)

---

## 快速开始

先按「我想做什么」找到对应档位，再去看详细步骤：

| 我想…… | 车机上选 | 成功标志 | 详细步骤 |
|---------|----------|----------|----------|
| 小米 CarWith / OPPO Car+ / vivo Jovi InCar 无线投屏 | **CarLink → 无线（Wi-Fi Direct）→ 打开投屏** | 手机车联列表出现 `QPlay-Car`，确认配对码后出画 | [CarLink](#carlink) |
| 同上，但手边有 USB 数据线 | **CarLink → USB 有线**，插线 | 插上即连、拔线回待机，延迟最低 | [CarLink](#carlink) |
| 百度 CarLife+ / OPPO Car+ 有线 | **CarLife → USB 有线**，插线 | 投屏页出画，触控与方向盘按键可用 | [连接指南](#连接指南) |
| 百度 CarLife+ / OPPO Car+ 无线 | **CarLife → 无线**（蓝牙配对 + 同一局域网） | 首次在手机 Car+ 里手动连一次，之后自动连上并自动进入投屏 | [CarLife](#carlife) |
| 华为 / 荣耀手机无线投屏 | **HiCar → 车机自带热点**（先停用原厂 HiCar） | 扫码或 6 位连接码通过，进入全屏 | [HiCar](#hicar) |
| iPhone 无线投屏 | **CarPlay → 无线**（先与车机蓝牙配对） | 手机启动 CarPlay 后车机出画 | [CarPlay](#carplay) |
| 车机建不起 Wi-Fi Direct 组 | **CarLink 车载热点模式**（先填热点名/密码）或 **CarPlay 复用车机热点** | 手机加入热点后出画 | [CarLink](#carlink) |

---

## 四条链路，一个入口

首页按 **CarLink / CarLife / HiCar / CarPlay** 排列，按当前链路显示无线或 USB 有线选项。

| 链路 | 面向手机 | 连接方式 | 状态 |
|------|----------|----------|------|
| **CarLink**（ICCOA） | 小米 CarWith、OPPO Car+、vivo Jovi InCar 等 | 无线（Wi-Fi Direct / 车载热点）、USB 有线 | 稳定可用 |
| **CarLife** | 百度 CarLife+、OPPO Car+ 等 | USB 有线（AOA）；无线（蓝牙配对 + 同一局域网） | 稳定可用：有线 2026-12-18、无线 2026-12-29 均实车跑通（视频、音频、触控、方向盘按键、自动连接与旋转重连） |
| **HiCar** | 华为 / 荣耀手机 | 无线（车机热点 / 本机热点）、USB 有线 | 稳定可用（无线已在 Mate 60 Pro 鸿蒙 4.2 真机跑通） |
| **CarPlay** | iPhone | 无线（Wi-Fi Direct + AirPlay + MFi / 复用车机热点）、USB | 稳定可用 |

四条链路互斥：同一时刻只允许一条会话占用 USB / 射频，切换到另一条前会先断开旧链路（首页会给出提示）。

---

## 下载与安装

- **GitHub Releases**：https://github.com/deku772/QPlay/releases
- **Gitee 镜像**：https://gitee.com/deku772/QPlay/releases
- **项目首页**：https://deku772.github.io/QPlay（英文版：/en.html）
- 只有一个 APK，直接装到车机即可；已装旧版可直接覆盖升级（包名不变）。
- 若系统提示「签名不一致」，请先卸载旧版（早期版本换过签名密钥）。
- 应用内「检查更新」只负责下载并校验安装包，随后拉起系统安装界面，由你手动确认，不会静默安装。

## 合规说明

- 本软件仅用于**研究、学习与开发**目的，不面向商业车载场景分发，不提供任何形式的质量担保。
- 在真车上使用本软件导致的一切**安全与法律问题，由使用者自负**；驾驶中使用手机投屏违反道路交通安全法规，请仅在停车或副驾演示等安全场景使用。
- CarPlay 功能由开源实现提供，**未使用 Apple MFi 认证硬件**；相关 SDK 与协议的版权归各自厂商所有。

## 开源协议与衍生作品

QPlay 以 **AGPL-3.0** 发布。基于本仓库的二次开发必须：保持协议、保留署名（QPlay 与上游 Headunit Revived）、向使用者提供完整源码。改名换皮、闭源分发属于违规，我们将先友善指出限期整改，逾期向 GitHub 提交 DMCA 并向应用商店投诉。完整政策见 [LICENSE-COMPLIANCE.md](LICENSE-COMPLIANCE.md)。

## 获取更新与反馈

- **GitHub 主仓库**：代码、[Releases](https://github.com/deku772/QPlay/releases) 与[问题反馈](https://github.com/deku772/QPlay/issues)（应用内「问题反馈」也指向这里）。
- **Gitee 国内镜像**：[gitee.com/deku772/QPlay](https://gitee.com/deku772/QPlay)，应用内「检查更新」走这个仓库的 Release。
- **微信公众号**：关注「轻消息」，版本更新与适配进展会在那里推送。
- **QQ群**：1135896563 —— 获取版本更新、适配进展与交流反馈。

---

## 连接指南

### CarLink

1. 车机打开 QPlay，选 **CarLink**，选无线或 USB 有线，点「打开投屏」。
2. 手机打开系统自带的车联：小米「CarWith」/ OPPO「Car+ 车连」/ vivo「Jovi InCar」。
3. 在手机列表里选择这台车机即可。

- 无线推荐 **Wi-Fi Direct**：连接前请关闭车机热点（热点与直连共用射频）。默认 2.4G 优先，如需 5 GHz 可在设置里打开「优先 5 GHz」。
- OPPO 的 Car+ 只支持 Wi-Fi Direct。
- 车载热点模式适合支持「配对后自动加入热点」的手机（如 CarWith）。热点由你在车机系统设置里手动打开，QPlay 只负责把热点名称/密码转告手机；这两项请在「连接设置」里手填（填写即保存）。名称或密码与车机不一致时手机端会提示密码不正确；不填则手机无法自动连上。
- USB 有线最稳、延迟最低，插线即连、拔线回待机。

### CarLife（有线 + 无线均已实车跑通）

- 首页入口位于 **CarLink 之后**，Tab 下可选 **无线 / USB 有线**（与 CarLink 的通道偏好互不影响，默认有线；无线连接成功后自动打开投屏页）。
- **USB 有线**：插线即自动连接并进入投屏，拔线自动断开回首页。视频、音频（音乐 / 导航播报 / 语音助手三路）、反向触控均已实车验证；投屏页内方向盘切歌、播放/暂停可用。
- **无线**：前提是手机与车机**蓝牙已配对**、两者在**同一局域网**（同一 Wi-Fi，或任一方开热点均可）、手机已安装百度 CarLife+ 组件。
- 无线首次：在手机「Car+ 车联 → 连接车辆 → 无线连接 → 百度 CarLife+」里手动点一次连接（手机热点 / 车机热点方式均可）。连成一次后手机会记住这台车机，之后只要车机在 CarLife 无线档、蓝牙与局域网就绪，车机会用蓝牙 HFP 自动唤醒手机 CarLife+ 并建链，无需再操作手机。
- 首页按钮：第一行「连接」「断开连接」（会话在跑时「连接」置灰防误点），第二行整行「打开投屏」；点「旋转显示」会按新方向自动断开重连，投屏画布跟随。
- 方控走 0x68008 协议码映射 + 手机端 0x10026 播放状态真值跟踪，方向永远与手机实际状态一致；偶发丢键由置位键幂等重发兑底。
- 公共 USB 链路已补充权限等待、授权后恢复扫描、拔线状态复位和协议互斥；关闭「USB 插线自动拉起」后，后台插线不再主动弹权限框（Redmi 测试机已验证）。

操作与验收清单见 [docs/CarLife连接说明.md](docs/CarLife连接说明.md)。

### CarPlay

- 车机选 **CarPlay**，iP