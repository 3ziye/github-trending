# Magpie for Android：在手机上运行 magpie AI 网关

> **Android 客户端 / Android APK/手机版软件** 把 magpie 的本地 AI 网关装进手机：无需 Root、无需 Magisk、无需 Termux 或其他终端 App。
> 非官方移植，magpie 核心与内嵌 Web UI 来自 [yetone/magpie](https://github.com/yetone/magpie)，版权归上游作者所有，使用 MIT License；APK 内保留上游 MIT 许可证全文
> 
> 作者： [酷安 @图图没耳朵](https://www.coolapk.com/u/1642567)｜[酷安发布帖](https://www.coolapk.com/feed/74938122?s=ZjIxZmUyYjcxOTEwNDdnNmFmMWM1ZTd6a1665)｜

[![GitHub Release](https://img.shields.io/github/v/release/yqing004-boop/magpie-android?label=Release)](https://github.com/yqing004-boop/magpie-android/releases/latest)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](https://github.com/yqing004-boop/magpie-android/releases/latest)
[![License](https://img.shields.io/badge/upstream-MIT-blue.svg)](https://github.com/yetone/magpie/blob/main/LICENSE)

## 赞赏

如果这个移植对你有用，可以请我喝杯咖啡。

[**💙 用支付宝赞赏（点开直接跳，不用扫码）**](https://qr.alipay.com/fkx14569btoofplf4ketx74)

微信赞赏请扫码（微信限制了外部跳转，只能扫码）：

<img src="assets/donate/wechat.jpg" width="220" alt="微信赞赏码">

**赞赏纯属自愿，不构成任何服务承诺或售后义务**；magpie 本体由 [yetone](https://github.com/yetone/magpie) 开发，本项目只是非官方 Android 移植。

## 交流群

QQ 群：**magpie手机移植版**（1053848850）

👉 [点击加入群聊](http://qm.qq.com/cgi-bin/qm/qr?_wv=1027&k=2anVAHj2T9a4GPPPNtL2iIHqctjgYGbQ&authKey=0lMP2nrT%2BvB9ZKIiyDx%2BUPzWA6MhRhSNRtGPIbmmjff0nnVLxHKEObduHhLWFDph&noverify=0&group_code=1053848850)

问题反馈、版本更新通知、使用交流都在群里。

## 下载 [下载最新版 APK（GitHub Releases）](https://github.com/yqing004-boop/magpie-android/releases/latest)**

当前只提供 **Android arm64 / arm64-v8a** 包，最低 Android 7.0（API 24）。下载后直接安装；升级请覆盖安装，不要先卸载，否则 Magpie 的本地配置、账号和数据可能被清除。

> 本项目不是 yetone/magpie 官方发布，也不代表上游作者提供技术支持。只建议从本仓库的 Releases 下载 APK，并核对 Release 页面给出的 SHA-256。
>

### 三种安装包怎么选

每个版本会发多个包，按你的情况选一个就行：

| 包名 | 大小 | 内核 | 插件运行时（bun） | 适合谁 |
|---|---|---|---|---|
| `magpie-android-X.Y.Z.apk`（**完整版**） | 约 99 MB | 内置 | **运行时自动下载**（约 108 MB） | 网络正常、能访问 GitHub 的绝大多数人 |
| `magpie-android-X.Y.Z-bun.apk`（**内置版**） | 约 207 MB | 内置 | **已打包进 APK，装完即可用** | **装插件一直失败 / 卡在下载 / 提示 bun 错误的人** |
| `magpie-android-X.Y.Z-shell.apk`（**轻量包**） | 约 0.9 MB | **不含**，复用手机里已有的内核 | 运行时下载 | 已经装过完整版、只想升级 App 的老用户 |

几点说明：

- **三个包签名相同、包名相同**，互相覆盖安装即可，不要先卸载（卸载会清掉本地配置、账号和数据）。
- **轻量包**只适合「手机上已经有 magpie 内核」的情况。全新安装请用完整版或内置版，否则没有内核跑不起来。
- **内置版和完整版的更新是分开的**：内置版只会更新到内置版，不会把你换回完整版（否则 bun 又没了）。在 App 里「检查 App 更新」会自动按你装的版本找对应的包。
- 为什么会有内置版：magpie 的插件依赖一个 108 MB 的 JS 运行时 `bun`，完整版是运行时再去 GitHub 下载。国内访问 `api.github.com` 常被拒（403），就会卡住。内置版把它直接打进包里，代价是包大 108 MB。
- 蓝奏云只提供完整版和轻量包（内置版 207 MB 超过单文件 100 MB 限制），内置版请从 GitHub Releases 下载。

### 配套：后台保活模块

国产系统（小米 / 澎湃OS 等）会冻结后台进程，网关在后台容易掉线。如果遇到这种情况，可以配合安装 LSPosed 保活模块：

**magpie手机版保活模块** → [蓝奏云下载](https://wwbcx.lanzout.com/ix8bu4j3d1qh)　提取码：`awqv`

模块提供：

- **系统级防杀**：拦截系统框架对 magpie 的强制停止与后台清理
- **进程内防自杀**：拦截 `Process.killProcess`（`System.exit` 拦截默认关闭，避免影响正常退出）
- **WakeLock 保持唤醒**：长连接不断
- **Service 自动前台化**：提升进程优先级
- **可选增强心跳**：广播 + TCP 探测

**使用前提与步骤**

1. 设备已安装 [LSPosed](https://github.com/LSPosed/LSPosed)（或 EdXposed）
2. 安装模块 APK
3. 打开 LSPosed 管理器 → 模块 → 启用「magpie手机版保活模块」
4. 作用域勾选 **`com.magpie.android`** 和 **系统框架（android）** —— 只勾前者，系统级防杀不生效
5. 强制停止 magpie 后重新打开（或重启手机）生效

模块设置里可配置目标包名（支持多个）、各项保活开关、WakeLock 间隔与持有时间、心跳 Action 等。

## 上游官方仓库 [yetone/magpie](https://github.com/yetone/magpie)

## 它是什么

Magpie 是一个本地 AI 网关：你可以在一个地址上管理供应商、账号、模型和路由，再让本机或局域网里的客户端按 OpenAI / Anthropic / Gemini 等 API 格式调用。

这个仓库做的是 **Android 版 App**：前台服务直接在手机应用私有目录运行 `magpie serve`。
App 界面是**原生绘制**的，不套 WebView——打开 App 就能直接看用量、账号、路由，不用等网页加载。
默认 API 地址是：

```text
http://127.0.0.1:3425/v1
```
```默认密钥
magpie
```
## 适合什么场景

- 想在手机上直接管理 magpie 的供应商、账号、模型、路由、请求和用量；
- 想给手机上的 AI 客户端提供本地 OpenAI 兼容网关；
- 想在同一 Wi‑Fi 下给其他手机或电脑提供网关服务；
- 不想每次上游更新内核都重新下载整个 Android APK。

## 核心特性

- **无需 Root**：不依赖 Magisk、Termux 或额外终端 App。
- **前台服务托管网关**：启动后在手机里运行 magpie 网关，异常退出时会退避重启，连续失败会发通知提醒。
- **原生主界面**：主界面不套 WebView，四个标签页直接读 magpie 的 HTTP 接口绘制。
  - **概览**：时间范围切换、Token / 请求 / 费用 / 缓存命中率 / 输出速度与流量汇总卡、趋势图、按供应商分组的额度卡。
  - **用量**：周期切换、汇总、模型排行、使用者、最近请求。
  - **账号**：供应商与账号两级折叠（带厂商图标与合计）、额度进度、单账号启停、添加供应商。
  - **路由**：实时面板（网关正在做的决定、候选账号高亮、绿色虚线联动）与请求记录（实时 / 今天 / 昨天 / 更早）；点任一条可看该次请求的上下文窗口明细（Token 构成、缓存命中、分项清单，点分项看工具定义与消息原文）。
- **完整网页界面仍然保留**：右上角 ⋮ →「打开控制后台」。插件安装、隐私脱敏、同步备份等深度功能用它。
- **App 内更新内核**：从官方更新源下载 Android arm64 内核，提供断点续传、SHA-256 校验、运行前验证与回滚；内核更新不需要重装 APK。
- **局域网接入**：顶栏「局域网」胶囊可查看并复制局域网 Base URL 与网关密钥；远端客户端仍必须携带已启用的网关密钥。
- **Material 3 界面**：TonalSpot / SPEC 2025 配色、八种种子色、Android 12+ 动态取色。
- **数字单位可切换**：K / M / B ↔ 万 / 亿。
- **后台零唤醒**：切到后台后停止所有长轮询与定时器，返回时自动恢复。
- **Android DNS 适配**：为静态 Go 内核提供本地 HTTP CONNECT 代理，避免 Android 环境中 `/etc/resolv.conf` 缺失造成的域名解析问题。

## 界面预览

> 原生主界面（概览 / 用量 / 账号 / 路由）截图。
> 截图中的账号、密钥、局域网 IP 和用量均已打码或使用示例信息。不要把自己的网关密钥或带 `?k=` 的管理页地址公开发布。

| 概览 | 用量 | 账号 | 路由 |
| --- | --- | --- | --- |
| ![Magpie 概览页](screenshots/overview.jpg) | ![Magpie 用量页](screenshots/usage.jpg) | ![Magpie 账号页](screenshots/accounts.jpg) | ![Magpie 路由页](screenshots/routes.jpg) |

## 快速开始

1. 从 [Releases](https://github.com/yqing004-boop/magpie-android/releas