<p align="center">
  <img src="assets/atrium-256.png" alt="Atrium Desktop" width="112">
</p>

<h1 align="center">Atrium Desktop</h1>

<p align="center">
  <b>不仅仅是桌面美化。</b><br>
  保留 Windows 的用法，换上一块实时折射的液态玻璃，<br>
  再用同一套设计语言，把任务栏、开始菜单、启动台、控制中心、通知和小组件连成一个整体。
</p>

<p align="center">
  <a href="https://github.com/wynter-yaxley/atrium-desktop/releases/latest"><b>下载</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#功能"><b>功能</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#开始使用"><b>开始使用</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="README_EN.md"><b>English</b></a>
</p>

<p align="center">
  <a href="https://github.com/wynter-yaxley/atrium-desktop/releases/latest"><img src="https://img.shields.io/github/v/release/wynter-yaxley/atrium-desktop?style=flat-square&label=version&labelColor=1d1d1f&color=3a3a3c" alt="version"></a>
  <a href="https://github.com/wynter-yaxley/atrium-desktop/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/wynter-yaxley/atrium-desktop/build.yml?branch=main&style=flat-square&label=build&labelColor=1d1d1f" alt="build"></a>
  <img src="https://img.shields.io/badge/Windows-11-3a3a3c?style=flat-square&labelColor=1d1d1f" alt="Windows 11">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/wynter-yaxley/atrium-desktop?style=flat-square&labelColor=1d1d1f&color=3a3a3c" alt="license"></a>
</p>

<p align="center">
  <img src="docs/images/readme/hero.jpg" alt="Atrium Desktop" width="100%">
</p>

## 不仅仅是桌面美化

Windows 的桌面是几代设计叠起来的：任务栏、托盘、开始菜单、通知、快捷设置，各有各的圆角、字号和动画。Atrium 把每天看到的这一层重新做了一遍，但没有改变你用 Windows 的方式。

- **用法不变**：固定应用、切换窗口、右键菜单、把文件拖到应用图标上打开，都和原来一样。
- **同一块玻璃**：栏、面板、菜单、通知和小组件用的是同一种材质，实时映出背后的桌面。
- **同一套设计语言**：圆角、间距、字体和动画遵循同一套规则，同一种控件在哪里都是同样的手感。
- **三个独立模块**：任务栏、桌面小组件和台前调度可以分别打开，只用其中一个也行。
- **多语言界面**：设置中心的“系统 → 语言”可选择简体中文、English、Русский、Türkçe，或跟随 Windows；栏、面板、菜单、通知、小组件和设置中心一起切换。语言文案在 `locales/` 下，每门语言一个 JSON 文件；没有翻译的词条回退英文。
- **干净**：不向系统进程注入代码，不改系统文件，不装服务，不需要管理员权限。退出后，Windows 自己的任务栏照常回来。

## 功能

### 液态与磨砂

<p align="center">
  <img src="docs/images/readme/material.jpg" alt="左边液态，右边磨砂" width="100%">
</p>

玻璃会折射背后的画面，边缘带一点高光和色散。喜欢通透，用液态（左）；喜欢安静，用磨砂（右）。透明度、模糊和折射强度也可以在设置中心里自己调。玻璃上的文字会跟着背后的明暗自动换成深色或浅色。

### 任务栏

<p align="center">
  <img src="docs/images/readme/bar.jpg" alt="指针下的图标放大，并显示应用名称" width="100%">
</p>

- 悬浮在屏幕底部的胶囊形玻璃栏。指针划过时，图标像波浪一样放大，停一下会浮出应用名称。
- 指针停在打开的应用上，会显示它每个窗口的实时预览，可以直接切换或关闭。
- 右键图标和 Windows 任务栏一样，列出程序自己的跳转列表：已固定和最近的文件、文件夹、工作区，以及程序提供的任务（如浏览器的新窗口、无痕窗口）；还可以以管理员身份运行、查看属性。设置中心里可以关掉，恢复简单的菜单。
- 固定的应用可以拖动排序；前台应用全屏或最大化时，栏会让开（也可以设成常驻或一直隐藏）。游戏、视频等铺满整个屏幕的应用在前台时，指针碰到底边也不会唤出任务栏，和 Windows 任务栏一样，不会把全屏游戏挤回桌面。打开后，Win + 1…9 可以直接打开栏上的应用。
- 多显示器：在另一块屏幕底边停留即可唤出 Dock；也可固定到主屏、指定屏幕，或在所有屏幕显示任务栏。在设置中心的“显示器”页可选择任务栏应用显示在所有屏幕、主屏和窗口所在屏、或仅窗口所在屏，并调整跨屏停留时间。
- 小组件与台前调度可单独选择桌面显示器。目标屏幕断开时临时回到主屏，重新连接后自动恢复。
- 打开“神奇效果”后，最小化的窗口会像 macOS 一样弯曲着流进它在栏上的图标，从栏上恢复时再从图标里流出来。

### 开始菜单

<p align="center">
  <img src="docs/images/readme/start.jpg" alt="开始菜单：上面是搜索和应用格子，下面一条胶囊放着账户、网络、音量、电量和电源" width="100%">
</p>

点栏左侧的 Windows 徽标打开，也可以设成按 Win 键打开，或者在屏幕中间打开。菜单由几块分开的玻璃组成：上面一块是搜索框和应用格子；下面一条和任务栏同样形状的胶囊，放着账户、网络、音量、电量、托盘和电源；点电源，关机、重启、睡眠等选项在旁边另一块玻璃里弹出。

- **格子**：一开始是 Windows 开始菜单里固定的应用（Windows 10 连同磁贴分组一起带过来）。图标可以拖动换位置、拖到另一页；拖到另一个图标上就建成文件夹。文件夹在一张小卡片里打开，可以命名、移出应用，也可以连同里面的应用一起从开始菜单移除。搜索框旁的同步按钮可以随时把 Windows 的固定应用、以及“所有应用”里的文件夹重新同步过来，也可以一键恢复为 Windows 开始菜单的固定项。
- **大小**：拖动面板右上角的握把，在小、中、大、超大四档之间切换（对应设置 `small`/`medium`/`large`/`xlarge`），几块玻璃会弹性地跟到新的大小；图标大小也可以单独设置。
- **名字和图标**：名字太长时，指针停上去会显示全名；应用可以右键重命名；拿不到图标的应用会显示名字的首字母。
- **搜索**：打开后不用点搜索框，直接打字就能搜索应用和文件夹，输入法的拼写直接显示在搜索框里；也能按拼音首字母搜（wx 找到微信）。“全部应用”按 A–Z 排列，左侧字母条可以快速跳转。
- **右键**：可以以管理员身份运行、打开文件所在的位置，不想看到的应用也可以隐藏。设置中心里可以去掉胶囊里的托盘或状态按钮。

### 启动台

<p align="center">
  <img src="docs/images/readme/launchpad.jpg" alt="启动台：在一块大玻璃里按页列出所有应用" width="100%">
</p>

开始按钮右边多了一个启动台入口，和 macOS 一样，在一块大玻璃里按页列出所有应用：自己装的应用在前，Windows 自带的应用收在最后一个“系统应用”文件夹里（设置除外）。

- 滚轮、触控板横扫、拖动或方向键都能翻页，页面带着弹簧滑过去。
- 打开后直接打字就能搜索，逐字筛选。
- 按住图标拖动可以重新排列；右键应用弹出和任务栏一样的菜单。
- 可以选窗口模式或铺满全屏，玻璃可以跟随任务栏，也可以压暗。

### 文件堆栈

<p align="center">
  <img src="docs/images/readme/stacks.jpg" alt="文件堆栈：文件夹沿弧线展开，名字写在倾斜的玻璃名牌上" width="100%">
</p>

把常用的文件夹和文件放进任务栏：托盘左侧多一个堆栈入口，单击后它们从入口依次飞出，沿着一道弧线展开，名字的玻璃名牌随着弧度轻轻倾斜；再单击其中一个就打开它（已经打开的资源管理器窗口会直接来到前面），中键单击在新窗口打开。不喜欢扇形，也可以换成整齐的一列。文件夹在设置中心里添加，也可以从下载、文档等常用文件夹里挑。

### 正在播放

<p align="center">
  <img src="docs/images/readme/now-playing.jpg" alt="正在播放：任务栏上的律动线和播放卡片" width="100%">
</p>

音乐或视频应用播放时，状态圆环右边会出现五条律动线，跟着声音跳动。点开是一张播放卡片：封面、歌名和歌手、可以拖动的进度条，上一首、播放／暂停、下一首，还有收藏和歌词。在律动线上滚动滚轮可以直接调播放器的音量。网易云音乐、QQ 音乐、Spotify、Apple Music 都已适配；受各播放器接口的限制，能做的事略有差别，设置中心里都写明了。也可以只让指定的应用显示，或把某些应用排除在外。

### 状态圆环与控制中心

<p align="center">
  <img src="docs/images/readme/ring.jpg" alt="状态圆环：充电中、调节音量、调节亮度" width="100%">
</p>

栏的右侧只有一个圆环，代替一排电池、网络和音量图标。外圈是电量，充电时开口处有一道闪电；中间是 Wi‑Fi。调音量或亮度时，圆环变成对应的刻度，1.5 秒后自己回到电量和 Wi‑Fi。在圆环上滚动滚轮可以直接调音量。习惯 Windows 的样子，也可以换成并排的网络、音量、电池三个图标。

<table>
  <tr>
    <td width="50%"><img src="docs/images/readme/control-center.jpg" alt="控制中心"></td>
    <td width="50%"><img src="docs/images/readme/notificati