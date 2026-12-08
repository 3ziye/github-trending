<div align="center">

<p>
  <img src="docs/douyin-icon.png" width="80" height="80" alt="MyDouyin 抖音原生桌面客户端图标">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/hongguo-icon.png" width="80" height="80" alt="MyHongguo 红果短剧桌面模式图标">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/tiktok-icon.png" width="80" height="80" alt="MyTikTok 桌面模式图标">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/bilibili-icon.png" width="80" height="80" alt="MyBili 哔哩哔哩桌面模式图标">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/youtube-icon.png" width="80" height="80" alt="MyYouTube 桌面模式图标">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/renren-icon.png" width="80" height="80" alt="MyRenren 人人视频桌面模式图标">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/tvbox-icon.png" width="80" height="80" alt="MyTV 影视（TVBox）桌面模式图标">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/fanqie-icon.png" width="80" height="80" alt="MyFanqie 番茄小说桌面模式图标">
</p>

# MyDouyin · MyHongguo · MyTikTok · MyBili · MyYouTube · MyRenren · MyTV · MyFanqie

**开源原生八合一视频与小说桌面客户端（macOS / Windows）**

**MyDouyin** 是基于 Go 与 [MyGo](https://github.com/egoist/mygo) 构建的轻量原生桌面软件，在一个窗口内集成 **抖音（MyDouyin）**、**红果短剧（MyHongguo）**、**TikTok（MyTikTok）**、**哔哩哔哩（MyBili）**、**YouTube（MyYouTube）**、**人人视频（MyRenren）**、**TVBox 影视（MyTV）** 与 **番茄小说（MyFanqie）** 八种模式，原生支持 **macOS 13 Ventura 及以上（Apple Silicon / Intel）** 与 **Windows 10/11（x64）**。无需 Electron、无需安卓模拟器、无需额外安装 FFmpeg、Node/Deno 或 yt-dlp，打开即可通过系统硬件解码观看六大视频平台内容以及你自己添加的 TVBox 订阅、OpenList / WebDAV 网盘与直播源，并免登录直读番茄小说免费章节（支持听书朗读、分栏阅读与自定义声明式书源）。国内平台直连，海外平台走代理，互不干扰。

**简体中文** · [English](README.en.md)

[![最新版本](https://img.shields.io/github/v/release/margbug01/MyDouyin?style=flat-square&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=fe2c55)](https://github.com/margbug01/MyDouyin/releases/latest) ![macOS 13+ Apple Silicon | Intel](https://img.shields.io/badge/macOS%2013%2B-Apple%20Silicon%20%7C%20Intel-111111?style=flat-square&logo=apple&logoColor=white) ![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078d4?style=flat-square) ![Go + MyGo](https://img.shields.io/badge/Go-MyGo%20Native-00add8?style=flat-square&logo=go&logoColor=white) [![Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-2563eb?style=flat-square)](LICENSE)

[![Listed on Awesome MyGo](https://awesomemygo.dev/badge.svg)](https://awesomemygo.dev/apps/mydouyin)

**[下载最新版](https://github.com/margbug01/MyDouyin/releases/latest)** · [产品定义](#mydouyin-八模式桌面客户端是什么) · [对比传统方案](#为什么用-mydouyin-替代网页版electron-客户端或安卓模拟器) · [抖音](#抖音模式mydouyin引力场原生播放直播与评论) · [红果短剧](#红果短剧模式myhongguo电脑端免登录看免费短剧与漫剧) · [TikTok](#tiktok-模式mytiktokfor-you多语言字幕翻译直播与海外代理) · [哔哩哔哩](#哔哩哔哩模式mybili视频番剧分段弹幕直播与扫码登录) · [YouTube](#youtube-模式myyoutube纯-go-sabr-播放中英双语字幕与一键授权) · [人人视频](#人人视频模式myrenren美剧韩剧电影弹幕与原生续播) · [TVBox 影视](#影视模式mytvtvbox-订阅网盘直播与投屏) · [番茄小说](#番茄小说模式myfanqie免登录读免费章节听书分栏与自定义书源) · [性能实测](#实测性能与资源占用数据) · [安装指南](#如何在-macos-与-windows-上安装与更新) · [路线图](ROADMAP.md) · [常见问题](#常见问题faq)

<br>

<img src="docs/screenshots/hero.webp" width="880" alt="MyDouyin 抖音桌面客户端引力场首页截图，展示极净瓷白浅色与纯黑黑洞深色双主题及左侧悬浮导航栏">

</div>

> [!IMPORTANT]
> MyDouyin 是个人开源项目，与抖音（Douyin）、红果短剧（Hongguo）、番茄小说（Fanqie Novel）、TikTok、字节跳动、哔哩哔哩（bilibili）、YouTube / Google 及人人视频没有任何官方关联。应用所有数据仅在本地运行和存储，不收集任何遥测或统计信息。请仅使用个人账号合理浏览，并遵守对应平台的服务条款。
>
> MyTV 模式不内置、不提供、也不推荐任何片源。影片、网盘与直播内容全部来自你自己添加的订阅和服务器，请自行确认其合法性。
>
> MyFanqie 模式仅直读免费章节，付费章节、付费故事与付费出版物保持锁定，不绕过任何付费鉴权。自定义书源与可选外部 HTTP Sidecar 均由用户自行提供，请自行确认其合法性。

## MyDouyin 八模式桌面客户端是什么

**MyDouyin** 是一款运行在 macOS 13 Ventura 及以上（Apple Silicon / Intel）与 Windows 10/11（x64）上的开源原生桌面客户端，把 **抖音**、**红果短剧**、**TikTok**、**哔哩哔哩**、**YouTube**、**人人视频**、**TVBox 影视** 与 **番茄小说** 收拢进同一个轻量化窗口。界面由 Go 与原生图形框架 [MyGo](https://github.com/egoist/mygo) 直接绘制，视频统一走系统原生硬件解码管线，小说提供原生排版阅读与听书朗读，不常驻 Chromium / Electron，也不需要安卓模拟器或外部脚本工具链。

| 属性 | 说明 |
| --- | --- |
| **八模式一体** | `MyDouyin`（`⌘1`）、`MyHongguo`（`⌘2`）、`MyTikTok`（`⌘3`）、`MyBili`（`⌘4`）、`MyYouTube`（`⌘5`）、`MyRenren`（`⌘6`）、`MyTV`（`⌘7`）、`MyFanqie`（`⌘8`），单窗秒切且状态互不干扰 |
| **支持系统** | macOS 13 及以上（Apple Silicon / arm64 与 Intel / x86_64）、Windows 10 / 11（x64）；Android TV 版也能读番茄小说（遥控器翻页） |
| **视频解码与流媒体** | 7 种视频模式：macOS 原生 AVFoundation（零写盘硬解）；Windows 原生 Media Foundation + D3D11 GPU 纹理（无需 FFmpeg）；内置红果流式 CENC 解密、B 站 DASH→HLS 本地桥接、YouTube 纯 Go SABR 自适应流解析（无需 Node/Deno/yt-dlp）、人人视频阿里云 CDN 优先自动容灾，以及 MyTV 的 MKV / TS 纯 Go 转封装与 m3u8 插播广告过滤 |
| **字幕与弹幕** | TikTok WebVTT 多语言字幕自动译中、YouTube 中英双语字幕与章节跳转、B 站长视频分段弹幕与 AI 字幕、抖音/红果实时弹幕，人人视频全部/精选弹幕列表与时间点跳转，以及 MyTV 网盘同名 SRT / ASS 字幕与在线字幕搜索 |
| **小说阅读与听书** | MyFanqie 免登录直读番茄免费章节（付费内容保持锁定），提供 5 种纸张主题、滚动/翻页双模式、分栏伴读、红果短剧联动、WOFF/TTF 回退字体、离线缓存与 TXT 导出、声明式 JSON 自定义书源，以及系统离线语音 / OpenAI 兼容 `/v1/audio/speech` 听书朗读 |
| **网络代理隔离** | 海外网络代理由 TikTok、YouTube 与 MyTV 共用（TikTok 与 YouTube 留空时自动跟随系统代理，也可手动填 `http://` / `socks5://`）；MyTV 的视频流先直连、连不上才走代理，局域网与 Tailscale 地址始终直连；抖音、红果短剧、B 站、人人视频与番茄小说保持直连，不受海外代理设置影响 |
| **账号与隐私** | 红果与 MyTV 无需账号；番茄小说免登录可直读免费章节（可选网页账号登录，凭证存于系统钥匙串）；抖音、B 站、YouTube 与人人视频支持免登录看公开内容，各端登录会话分别存本机且互相独立；支持跨平台全局观看与阅读历史，以及签名增量热更新（Delta Update） |

## 为什么用 MyDouyin 替代网页版、Electron 客户端或安卓模拟器

