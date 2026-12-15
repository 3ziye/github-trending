<div align="center">

<p>
  <img src="docs/douyin-icon.png" width="56" height="56" alt="MyDouyin 抖音图标">
  &nbsp;
  <img src="docs/hongguo-icon.png" width="56" height="56" alt="MyHongguo 红果短剧图标">
  &nbsp;
  <img src="docs/tiktok-icon.png" width="56" height="56" alt="MyTikTok 图标">
  &nbsp;
  <img src="docs/bilibili-icon.png" width="56" height="56" alt="MyBili 哔哩哔哩图标">
  &nbsp;
  <img src="docs/youtube-icon.png" width="56" height="56" alt="MyYouTube 图标">
  &nbsp;
  <img src="docs/renren-icon.png" width="56" height="56" alt="MyRenren 人人视频图标">
  &nbsp;
  <img src="docs/tvbox-icon.png" width="56" height="56" alt="MyTV 影视图标">
  &nbsp;
  <img src="docs/fanqie-icon.png" width="56" height="56" alt="MyFanqie 番茄小说图标">
  &nbsp;
  <img src="docs/live-icon.png" width="56" height="56" alt="MyLive 聚合直播图标">
  &nbsp;
  <img src="docs/ximalaya-icon.png" width="56" height="56" alt="MyXimalaya 喜马拉雅图标">
</p>

# MyDouyin

**开源原生十合一视频、直播、小说与有声书多端客户端（macOS / Windows / Linux / Android / Android TV / Docker Web 与伴侣）**

**简体中文** · [English](README.en.md)

[![最新版本](https://img.shields.io/github/v/release/margbug01/MyDouyin?style=flat-square&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=fe2c55)](https://github.com/margbug01/MyDouyin/releases/latest) ![macOS 13+ Apple Silicon | Intel](https://img.shields.io/badge/macOS%2013%2B-Apple%20Silicon%20%7C%20Intel-111111?style=flat-square&logo=apple&logoColor=white) ![Windows 10/11 x64 | ARM64](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64%20%7C%20ARM64-0078d4?style=flat-square) ![Android & TV](https://img.shields.io/badge/Android%20%26%20TV-API%2022%2B-3ddc84?style=flat-square&logo=android&logoColor=white) ![Go + MyGo](https://img.shields.io/badge/Go-MyGo%20Native-00add8?style=flat-square&logo=go&logoColor=white) [![Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-2563eb?style=flat-square)](LICENSE)

[![Listed on Awesome MyGo](https://awesomemygo.dev/badge.svg)](https://awesomemygo.dev/apps/mydouyin)

**[下载最新版](https://github.com/margbug01/MyDouyin/releases/latest)** · [端侧兼容矩阵](#端侧与平台兼容矩阵) · [模式目录与详细文档](#内置模式与插件导航目录) · [安装与部署](#快速下载与安装) · [全局特性](#全局能力与快捷键概览) · [性能实测](#性能与资源占用亮点) · [更新日志](CHANGELOG.md) · [路线图](ROADMAP.md)

<br>

<img src="docs/screenshots/hero.webp" width="860" alt="MyDouyin 引力场首页截图，展示极净瓷白浅色与纯黑黑洞深色双主题及左侧悬浮导航栏">

</div>

MyDouyin 基于 Go 与 [MyGo](https://github.com/egoist/mygo) 构建，在一个轻量原生窗口内集成 **抖音、红果短剧、TikTok、哔哩哔哩、YouTube、人人视频、TVBox 影视、番茄小说、四平台聚合直播、喜马拉雅** 十种模式与按需扩展的 **插件市场**。无需 Electron、安卓模拟器、FFmpeg 或 Node / Deno / yt-dlp，视频直走系统硬件解码管线，国内平台直连与海外代理自动隔离。

> [!IMPORTANT]
> MyDouyin 是个人开源项目，与抖音、红果短剧、番茄小说、TikTok、字节跳动、哔哩哔哩、YouTube / Google、人人视频、虎牙直播、斗鱼直播及喜马拉雅没有任何官方关联。所有数据仅存于本地，零遥测收集；请仅使用个人账号并遵守对应平台条款。
>
> MyTV 模式不内置、不提供也不推荐任何片源；MyFanqie 模式仅直读免费章节，不绕过任何付费鉴权。自定义书源、订阅源与第三方插件均由用户自行配置，请自行确认其合法性。

---

## 端侧与平台兼容矩阵

| 端侧 / 平台 | 架构与系统要求 | 界面与解码管线 | 详细说明 |
| --- | --- | --- | --- |
| **Windows 桌面端** | Windows 10 / 11（`x64` / `ARM64`） | Media Foundation + D3D11 硬解（无 FFmpeg），支持 D3D11 软件兼容渲染模式与后台 0% GPU 省电 | [全局与诊断](guides/global-and-shortcuts.md) |
| **macOS 桌面端** | macOS 13 Ventura 及以上（`Apple Silicon` / `Intel`） | AVFoundation 原生零写盘硬解（1080p 约 65 MB），支持应用内签名增量更新 | [全局与 FAQ](guides/global-and-shortcuts.md) |
| **Linux 桌面端** | `x86_64` 发行版包或源码编译（实验性） | MyGo（OpenGL）+ GStreamer（VA-API / NVDEC）+ WebKitGTK 4.1 | [Linux 源码构建](guides/global-and-shortcuts.md#五linux-从源码编译与运行实验性) |
| **Android 手机与平板** | Android 6.0+（`arm64-v8a` / `armeabi-v7a` / `universal`） | 触屏沉浸式透明状态栏全屏播放、手势切台、独立触屏排版与定时关闭 | [Android 端指南](guides/android-tv-and-companion.md) |
| **Android TV** | 标准版 Android 6.0+ 与独立老电视版 **Android 5.1（API 22+）** | 遥控器 D-pad 界面、四栏设置与平台显隐管理、飞鼠进度条、定时关闭与自更新 | [Android TV 指南](guides/android-tv-and-companion.md) |
| **Docker Web 浏览器客户端** | `linux/amd64` / `linux/arm64`（`mydouyin-web`） | 浏览器直接看片、读小说，多台设备共用登录与历史（`8080`） | [Web 部署指南](deploy/web.md) |
| **无头 Linux / Docker 伴侣** | `linux/amd64` / `linux/arm64`（`mydouyin-companion`） | 零 GUI 静态 Go 服务 + 内置 JRE 21（TVBox T3 引擎）+ 独立鉴权暗色 WebUI（`43221`） | [伴侣与 Docker 指南](guides/android-tv-and-companion.md#四桌面客厅伴侣与无头-linux--docker-伴侣服务端) · [NAS 部署](deploy/README.md) |

---

## 内置模式与插件导航目录

桌面端将十种内置模式归并为六大分类组（`⌘1`–`⌘6` 或 `Ctrl+1`–`Ctrl+6`，同组再按切子模式），未进入的模式按需懒加载、零后台请求。点击右侧链接查看各模式完整功能、快捷键与排查指南：

| 分组快捷键 | 模式 | 核心能力摘要 | 详细指南 |
| --- | --- | --- | --- |
| `⌘1` / `Ctrl+1` | **抖音（MyDouyin）** | 引力场首页、1080p 硬解、7 档画面缩放裁切、章节清单与预览、长简介展开、自定义侧栏、双击空格点赞、直播与带图评论 | [抖音 / TikTok 指南](guides/douyin-tiktok.md) |
| `⌘1` / `Ctrl+1` | **TikTok（MyTikTok）** | For You / 关注 / 直播、WebVTT 多语言字幕自动译中、文案翻译、Windows DPAPI 加密会话与海外代理隔离 | [抖音 / TikTok 指南](guides/douyin-tiktok.md#tiktok-模式mytiktok) |
| `⌘2` / `Ctrl+2` | **红果短剧（MyHongguo）** | 免登录看真人短剧与漫剧、双星引力场、流式 CENC 解密、播完自动连下一季、番茄原著与同原著改编清单、上新筛选 | [红果短剧指南](guides/hongguo.md) |
| `⌘3` / `Ctrl+3` | **哔哩哔哩（MyBili）** | 个性化 App / 网页双推荐源、多账号借用大会员 4K 流、海外多 CDN DASH 加速、纯 Go 批量下载、收藏夹批量管理、分段弹幕与三标签登录 | [哔哩哔哩指南](guides/bilibili.md) |
| `⌘3` / `Ctrl+3` | **YouTube（MyYouTube）** | 纯 Go SABR 硬解（无 Node / yt-dlp）、多语言原声音轨切换、中英双语字幕、章节抽屉与 YouTube TV 一键 OAuth2 登录 