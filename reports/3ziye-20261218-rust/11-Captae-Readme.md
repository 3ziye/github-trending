# Captae

简体中文 |Read english version here: [English](README.en.md)

<a href="https://trendshift.io/repositories/382919?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-382919" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/382919/daily" alt="sol1560%2FCaptae | Trendshift" width="250" height="55"/></a>
<a href="https://trendshift.io/repositories/382919?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-382919" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/382919/daily?language=Rust" alt="sol1560%2FCaptae | Trendshift" width="250" height="55"/></a>

A local media downloader and manager for macOS, Windows, and Linux. Paste a link, or click "Download" next to a video in your browser, and Captae picks the quality, downloads it, saves it as a file that's easy to work with, and adds it to a media library you can search by subtitles.

AI assistants like Claude and Cursor can also use it through MCP to download videos, find footage, and transcribe it. All your files, media, and login sessions stay on your own computer. Open source, licensed under AGPL-3.0.

macOS、Windows、Linux 上的本地媒体下载和管理工具。粘贴一个链接，或者在浏览器里点视频旁边的「下载」，Captae 挑好清晰度、下载、存成好用的文件，放进能搜字幕的素材库；
Claude、Cursor 这些 AI 助手也能通过 MCP 让它下载、找素材、转文字。所有文件、素材和登录状态都只在你自己的电脑上。开源，AGPL-3.0 许可。

![下载页](screenshots/downloads.png)

## 能做什么

- **下载**：YouTube、B 站、X、抖音 / TikTok、Instagram 等网站的视频和音频（网页交给 yt-dlp），M3U8（HLS）流和媒体直链。
  下载前能看每一档清晰度多大；播放列表、多视频帖子、B 站分 P 可以挑着下；可以只下视频里的一段（输入框的「+」›「只下一段…」）；正在直播的可以「从现在开始录」，录够了「停止并保存」。
- **要登录的也能下**：在 Captae 自带的登录窗口里登录一次，或者用浏览器插件带上浏览器里的登录状态（见下面「登录」）。
- **说清楚为什么下不了**：要登录、要验证、地区限制、被网络拦截、视频已删除、受 DRM 保护……每种都有对应的说法和下一步按钮，不是一句笼统的「失败」。
- **素材库**：下好的文件自动入库，按标题、标签和字幕里的话搜；搜到字幕里的某句话时列出是哪一句、第几秒，点一下从那一秒开始播，也能剪出这一句、把几句拼成一段；转换格式（MP4、WebM、MOV、ProRes、MP3、FLAC……）、精确剪辑、拼接、换音轨、生成和烧录字幕（翻译以后可以原文、译文都留着，做成双语字幕）、在访达中显示；重新编码时用显卡加速，显卡编不了自动换回普通编码。
  本机的视频、声音、图片（或者装着它们的文件夹）直接拖进窗口就放进素材库，文件留在原来的位置；「复制文件」以后能粘贴到访达或剪辑软件里。
  可以用你自己的 AI 模型（DeepSeek、OpenAI、本地的 Ollama……，自己填密钥）按内容分好类、加标签，分好的类能改名、合并，新下载的自动放进去；发过去的只有标题、简介和来源，看不出内容时附上封面和字幕的开头一段（最多 300 字）。
- **语音转文字**：没有字幕的视频在本机识别成字幕和文字稿（faster-whisper，声音不上传）。
- **发给 AI**：把一个视频整理成文字稿 + 关键画面，放进剪贴板，贴进 AI 对话就能让它理解视频内容。
- **复制了链接也能下**：复制了视频链接、1 分钟内打开 Captae，它在下载页问一句要不要下（复制的那一刻什么都不弹）；Captae 里也能直接粘贴。抖音、小红书、B 站这些 App「分享」复制出来的一段文字也认，只取里面的链接；一次粘几条链接，回车全部开始下载。在 macOS 和 Linux 上，从浏览器地址栏把链接拖进 Captae 也会开始下载（Windows 上请粘贴）。
- **订阅频道**：订阅 YouTube、B 站的频道和播放列表、播客的 RSS，Captae 开着时每 6 小时查一次，有新视频时侧栏「订阅」旁边写几个；可以只提醒，也可以查到就自动下载。粘频道、播放列表的链接时也能顺手订阅。
- **浏览器插件**：网页里的视频旁边出现下载按钮和清晰度菜单，右下角显示进度；工具栏面板列出这一页能下的视频、声音和图片，最近找到的也会出现在 Captae 的侧栏里。
  YouTube、X、小红书、B 站、TikTok、抖音、Instagram、Facebook 上，「下载」按钮直接放进网站自己的那一排按钮里（点赞、分享旁边），信息流里每条帖子下的就是这条帖子的视频；
  小红书图文和 X 的图片帖能直接下原图；Captae 里粘小红书图文笔记（要先在 Captae 里登录小红书）、抖音图集的链接也能下，实况图存成苹果的实况照片；有字幕的视频，菜单里能单独下字幕（SRT）。
- **存网页**：在网页上点右键「把这个网页存下来」，或者插件面板里「存下 › 存成网页」，整个网页存成一个 .html，图片、字体、样式和视频当时的画面都在文件里，断网也能打开；Captae 开着就放进素材库。
- **复刻整站**：右键「复刻整站…」，把网页（可以连同链接到的同站网页，最多 30 页）打开时的每个请求原样录下来放进素材库；以后打开时 Captae 在你的电脑上回放，原网站的脚本照样运行，能点能翻页，断网也行。
- **用 AI 复刻成可改的工程**：电脑上装着 [magpie](https://github.com/yetone/magpie) 时，可以让 magpie 里的模型照复刻下来的网页写一份干净的 HTML / CSS 工程，写好以后和原网页截图对照、差得多就再改（最多 3 轮）。用的是 magpie 里的模型额度。
- **AI 助手**：MCP 服务器提供下载、转换、字幕、剪辑、拼接、查素材库、搜字幕里的话、给素材分类、预设、发给 AI 等工具；还有几个看视频用的提示词模板（镜头和画面、结构、要点和金句、能剪出来的片段），由你自己的 AI 来跑。你可以整个关掉，或者只开放一部分，每次调用都有记录。
- **多种语言**：界面、提示和命令行支持简体中文、English、繁體中文、日本語、한국어、Deutsch、Español、Français，默认跟随系统，设置里可以换。

| | |
|---|---|
| ![素材库](screenshots/library.jpg) | ![上手引导](screenshots/onboarding.jpg) |
| ![设置：已登录的网站](screenshots/settings.png) | ![AI 助手](screenshots/agent.png) |

## 只下一段

- 下载页输入框左下角的「+」›「只下一段…」，填开始和结束时间（写 `1:23` 或秒数，结束不填就下到最后）。默认按关键帧快速截，开头可能早一点；打开「精确剪切」精确到帧，要重新编码，慢一些。
- 网页视频（YouTube、B 站等）只下这一段，不用整个下完；直链和 M3U8 没法只下一段，先整个下完再截出这一段，只留片段。文件名和素材库里的标题后面带着时间段。
- 只下了一段的不算这个视频「下载过了」：插件上的下载按钮照旧，「发给 AI」也不会拿这一段当整个视频。
- AI 助手：`download` 的 `start`、`end`、`precise`。命令行：`captae download <链接> --section 1:23-4:56 [--precise]`。
- 已经下好的视频，用素材库的「剪辑」截一段。

## 录直播

- 读到正在直播的链接（含电台流）时，Captae 会说「这是正在进行的直播」，点「从现在开始录」才开始录。录制中在下载页、浏览器插件网页上的卡片、插件工具栏面板里都能点「停止并保存」，
  录到的部分整理成能播放的文件放进素材库；「取消录制」会删掉录到的，要先确认一次。直播自己结束了也会自动保存。
- 录过的直播链接不算「下载过了」：直播频道的链接每次录到的是不同的内容，插件按钮、清晰度菜单、工具栏面板都不会说「下载过了」。
- AI 助手让 Captae 录直播时，默认最多录 10 分钟（它可以说要录多久，最多 180 分钟），录满自动停止并保存；你也可以随时在 Captae 里提前「停止并保存」。
- 命令行：`captae download <链接> --record-live [--max-minutes N]`。不写 `--max-minutes` 就一直录；录制中按一次 Ctrl-C 停止并保存，再按一次直接退出——
  没来得及整理的原始数据会留着，命令行会告诉你在哪，7 天后自动删掉。
- Captae 在录制中途退出了，下次打开时会把录到的部分整理好放进素材库，并提示一次放在哪。

## 连接 AI 助手

在 Captae 的「AI 助手」页：

- **Claude Desktop、Cursor**：点「一键写入」，先给你看会改哪个配置文件、加什么，确认了才写；写好以后重启 AI 助手。
- **Claude Code**：在终端里运行页面上那一行，形如 `claude mcp add captae -- /Applications/Captae.app/Contents/MacOS/captae mcp --stdio`。
- **其他支持 MCP 的 AI 助手**：MCP 命令是 `<Captae 的位置>/Contents/MacOS/captae mcp --stdio`（Windows 是安装目录里的 `captae.exe`，Linux 是 `/usr/lib/Captae/captae`；stdio 方式）。支持 Skill 的，点「导出 Skill 文件」，放进