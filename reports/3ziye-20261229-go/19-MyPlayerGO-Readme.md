<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.png" />
    <img src="assets/brand/logo-light.png" width="72" height="72" alt="MyPlayerGO Logo" />
  </picture>
  <h1>MyPlayerGO</h1>
  <p><strong>开箱即用的桌面播放器与海报墙媒体库，基于 MyGO 和 mpv 搭建。</strong></p>
  <p>本地 / SMB / WebDAV / NFS / SFTP / FTP / Jellyfin / Emby / Plex / 飞牛影视<br />双层杜比、蓝光菜单、HDR 映射、实时亮度分析、多源刮削、离线下载、IPTV 直播、云同步、AI 接口</p>

  <p>
    <a href="https://github.com/WhiteBr1ck/MyPlayerGO/releases"><img src="https://img.shields.io/github/v/release/WhiteBr1ck/MyPlayerGO?label=Release&color=2563eb" height="20" alt="Release" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/WhiteBr1ck/MyPlayerGO?label=License&color=16a34a" height="20" alt="GPL-3.0 License" /></a>
    <img src="https://img.shields.io/badge/Core-mpv%20%2B%20libplacebo-0f172a" height="20" alt="mpv + libplacebo" />
    <a href="https://github.com/WhiteBr1ck/MyPlayerGO/issues/28"><img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20iOS-475569" height="20" alt="Windows | macOS | Linux | iOS" /></a>
    <a href="https://t.me/myplayergo"><img src="https://img.shields.io/badge/Telegram-%40myplayergo-26A5E4?logo=telegram&logoColor=white" height="20" alt="Telegram 交流群" /></a>
    <a href="https://awesomemygo.dev/apps/myplayergo"><img src="https://awesomemygo.dev/badge.svg" height="20" alt="Listed on Awesome MyGo" /></a>
    <a href="https://afdian.com/a/whitebr1ck"><img src="https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E8%B5%9E%E5%8A%A9%E6%94%AF%E6%8C%81-946ce6" height="20" alt="爱发电赞助支持" /></a>
  </p>

  <p><strong><a href="https://myplayergo.whitebr1ck.com">官网</a></strong> | <strong><a href="https://myplayergo.whitebr1ck.com/docs/install">使用文档</a></strong> | <strong><a href="https://myplayergo.whitebr1ck.com/#download">下载</a></strong></p>
  <p><strong>简体中文</strong> | <a href="README.en.md">English</a></p>
  <p>
    <a href="#主要功能">主要功能</a> |
    <a href="#界面预览">界面预览</a> |
    <a href="#视觉与交互">视觉与交互</a> |
    <a href="#扩展插件持续更新中">扩展插件</a> |
    <a href="#ai-接入默认关闭">AI 接入</a> |
    <a href="#安装与更新">安装与更新</a> |
    <a href="#使用文档">使用文档</a> |
    <a href="#更新日志">更新日志</a>
  </p>
</div>

<p align="center">
  <img src="docs/images/hero-main.png" alt="MyPlayerGO 主界面" width="100%" />
</p>

---

## 主要功能

- **播放能力**
  - **视频格式**：支持 MKV、MP4、M4V、MOV、TS、M2TS、AVI、WebM、FLV、WMV 等主流封装格式。
  - **蓝光原盘**：本地、所有网络共享（SMB、WebDAV、NFS、SFTP、FTP）及媒体服务器（Jellyfin、Emby、Plex）上的 BDMV 目录与 ISO 镜像均支持直接播放正片或打开完整交互菜单（HDMV 与 BD-J，需安装蓝光菜单扩展），完整处理多段无缝分支「肉酱盘」，选片后自动切回直放保留增强层。
  - **HDR 与杜比视界**：支持 HDR10、HDR10+、HLG 与 Dolby Vision（Profile 4 / 5 / 7 / 8，双层 Profile 7 的 FEL / MEL）；Windows 与 macOS 屏幕均可原生输出 HDR，Linux 需要 KDE Plasma 6 或 GNOME 48 以上的 Wayland 桌面并开启 HDR。
  - **音频格式**：支持 FLAC、ALAC、WAV、AIFF、APE、WavPack、DSD（DSF / DFF）等无损与 Hi-Res 音频，以及 MP3、AAC、Opus、Ogg、WMA。
- **网络协议**：支持本地文件夹、SMB、WebDAV、NFS（内置 NFSv3 客户端，Windows 家庭版免配置）、SFTP（支持密钥登录）、FTP / FTPS，以及 Jellyfin、Emby、Plex 与飞牛影视媒体服务器（支持多版本切换与记录进度）。
- **网盘**：安装网盘扩展后，可直接登录夸克、115、百度、阿里云盘、天翼、123 与 UC 网盘，像网络共享一样浏览、刮削和播放；「更多网盘」还支持 OneDrive、移动云盘、迅雷等。登录信息只保存在本机，不参与云同步。
- **海报墙媒体库与刮削**：支持 TMDB、Bangumi、TVmaze、iTunes 与本地 NFO 自动刮削海报与简介（罗马音番剧也可直匹 TMDB），可手动修正、锁定或取消匹配，TMDB 与 Bangumi 支持镜像地址，也可添加[自己的刮削源](docs/scrape-source.md)（MetaTube 或开放接口）；全局搜索支持拼音、繁简、错字容错、年份、`SxxExx` 与 TMDB 在线检索。
- **增强功能**：专业的 HDR 色调映射；支持实时查看 HDR 画面亮度统计（最亮 / 最暗点直接标注尼特值）、CIE 1976 色域分布、亮度示波器、亮度伪色图与色域伪色图；按需开启 Anime4K、SDR 转 HDR、NVIDIA RTX 超分 / RTX HDR、NVIDIA AI 插帧、XeSS 插帧。
- **字幕支持**：支持 ASS、SSA、SRT、VTT、PGS（SUP）、SUB+IDX 内封与外挂字幕，SMB / WebDAV / NFS / SFTP / FTP 共享上的同名字幕也会自动加载；支持双字幕、样式调节、水平垂直缩放、图形字幕位置保护及 HDR 字幕压暗；可加载本地字体文件夹 `.ttf / .otf / .ttc / .otc` 匹配 ASS 字体，无需安装到系统；可在详情页或播放器里在线查找字幕（迅雷字幕、射手网(伪)、OpenSubtitles）；字幕时间不准时可一键自动对轴，没有字幕时可以听对白实时生成（需安装扩展）。
- **图片**：文件夹里的图片直接在播放器里打开，支持 JPEG、PNG、WebP、HEIC、AVIF 等格式与 HDR 图片，可缩放、旋转、前后翻看。
- **音乐与歌词**：唱片和封面两种界面，歌词逐行滚动，读取同名 .lrc 和歌曲标签，没有时可从 LRCLIB 查找；喜欢的歌曲可点红心，在收藏页连续播放。
- **弹幕**：填写自己的弹幕服务器（兼容 danmu_api）后自动匹配，影片旁边的同名弹幕文件（XML / ASS）会自动加载，也可手动选择，支持样式、显示区域、屏蔽词与延迟调节。
- **播放列表**：打开一个文件，就能看到同文件夹里的其他视频、这一季的剧集或同一张专辑的歌曲，点一下即可切换；支持上一个 / 下一个快捷键、自动播放下一个（默认关闭）、插队播放，音乐还支持随机与循环。
- **音量均衡**：对白更清楚，音效不突然变大，有标准和强两档，音乐不受影响。
- **A-B 循环与定时关闭**：循环播放选定片段；到点或播完后自动关闭播放器。
- **自定义快捷键**：播放器的每个操作都能改按键，支持滚轮、鼠标中键和侧键。
- **断点续播与已看标记**：自动记住每部影片看到的位置，下次接着播放；看完的影片和剧集在海报与列表上显示已看标记，也可手动标记，并与 Jellyfin、Emby、Plex、飞牛影视的播放进度同步。
- **Trakt 与 Bangumi 同步**：登录后，看完的影片和剧集自动记到 Trakt，番剧记到 Bangumi，在别处看过的也会标为已看；可选择不包含媒体服务器上的影片。
- **日历**：按星期查看本周番剧的播出时间、集数与 Bangumi 评分，点开即是详情页；同一部番有多个片源时可切换，看过的集数通用，没有片源可跳转 Bangumi 或 TMDB。
- **片头片尾跳过**：依据媒体服务器标记与章节信息自动识别剧集片头、前情提要、片尾与下集预告，支持一键跳过、自动跳过或播完自动下一集。
- **离线下载**：支持从 SMB、WebDAV、NFS、SFTP、FTP 与 Jellyfin、Emby、Plex 下载原文件、同名外挂字幕及整个文件夹（含蓝光原盘），支持断点续传、限速与并发控制；播已下载影片时自动使用本地文件并保留原条目进度，可选播时暂停下载及看完自动删除。
- **电视直播（IPTV）**：支持远程或本地 M3U / M3U8 直播源与 XMLTV 电子节目单（EPG），提供分组浏览、收藏、最近观看、正在播出与下个节目预告、自定义 User-Agent 与定时刷新。
- **账号与云同步**：支持本机多账户切换与跨设备云同步，可将同步文件存在任意 SMB、WebDAV、SFTP、NFS 或 FTP 服务器文件夹中，在 Windows、macOS、Linux 与 iOS 多台设备间自动