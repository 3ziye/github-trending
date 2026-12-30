# Batared

让浏览回归纯粹 —— 第三方小红书 Android 客户端（非官方，与小红书无任何关联）。1.x – 2.x 是用 Android WebView 封装网页的轻量外壳；**3.0 起界面改为原生重写**（原生首页、阅读器、搜索、设置、工具箱、底栏与动画），网页内容层继续由 WebView 承载。

> 根目录源码即最新发行版 **3.0.58（versionCode 308）**，可直接编译。历史版本（1.6.4 – 3.0.58 共 27 个版本）以「源码快照 + 安装包」归档在 [`versions/`](versions/)。

在线主页（GitHub Pages）：**https://xiaoshengtongxue.github.io/Batared/** —— 特色功能、实机图册、版本更新与直接下载，站点源文件在 `gh-pages` 分支。

纯 Java 实现，界面与交互全部原生绘制；内容层由 WebView 承载，视频播放使用 AndroidX Media3（ExoPlayer）。

> Batared 是第三方客户端，与小红书官方无关。应用本身不提供内容、账号或交易服务，也不绕过官方的登录、付费、权限与地区限制。

## 特性（3.0.58）

- **原生界面**：首页、发现、消息、我的、笔记阅读器、搜索、专注模式、设置与工具箱均为原生页面；底栏为常驻覆盖层，配合液态玻璃材质实时采样当前画面。
- **笔记工具**：保存当前图片 / 全部图片、保存视频、导出 PNG 长图与分页 PDF、复制正文、搜索评论、诊断信息。
- **视频播放**：Media3 ExoPlayer（HLS / DASH），可切换画质与播放线路并保留播放进度。
- **多账号**：本地保存多份登录态并一键切换，切换时同步清理 WebStorage，不额外上传任何凭据。
- **主题与外观**：16 种预设主题色、自定义取色、支持系统的莫奈配色；深浅色跟随网页 / 系统；顶部 Logo 三种模式。
- **护眼模式**：窗口层半透明色膜，强度 5%–60%，预设与自定义颜色，原生界面与网页同步生效。
- **内容过滤**：标题关键词、屏蔽博主、推广过滤、最低点赞数（作用于首页、发现与搜索）。
- **阅读增强**：纯净阅读、沉浸浏览、全屏模式（隐藏状态栏与手势栏）、下滑隐藏底栏、三档列数（双指捏合切换）、只看图文 / 只看视频。
- **专注模式**：开启后启动即为本地搜索首页，不加载推荐流；支持最近搜索（本机保存）、专注独立的阅读偏好与一键退出。
- **其他**：下载管理器、EULA 首次启动确认、按版本号的更新提示、项目鸣谢页、关于作者页、运行日志导出与分页 / 搜索诊断。

## 构建

环境要求：JDK 17、Android SDK Platform 35（`compileSdk 35`，`targetSdk 34`，`minSdk 24`）、Gradle 8.11.1（wrapper 已内置，无需单独安装）。

```bash
git clone https://github.com/XiaoshengTongxue/Batared.git
cd Batared

# 未签名 release（正式包形态，安装 ID 为 com.batared）
./gradlew :app:assembleCoexistRelease -PbataredUnsigned
# 产物：app/build/outputs/apk/coexist/release/app-coexist-release-unsigned.apk
```

两个 product flavor：

| Flavor | applicationId | 说明 |
|---|---|---|
| `standard` | `com.codex.xhsweb` | 3.0 沿用至今的工程命名空间 |
| `coexist` | `com.batared` | 正式发行使用的安装 ID，可覆盖官方历史版本安装 |

> 工程命名空间 `com.codex.xhsweb` 与预编译原生库 `libbatared.so` 的 JNI 符号（`Java_com_codex_xhsweb_Vault_*`）绑定，单独修改包名会导致运行时 `UnsatisfiedLinkError`；如需改名，请先修改 `app/src/main/cpp/vault.c` 并重新编译原生库（`tools/build-native.sh`，需要 NDK）。

### 签名（可选）

`app/build.gradle` 会读取根目录的 `keystore.properties`，文件不存在时 release 自动回落到 debug 签名：

```properties
keystore.file=/absolute/path/to/release.jks
keystore.password=******
keystore.alias=batared
keystore.key.password=******
```

`keystore.properties` 与 `*.jks` 已在 `.gitignore` 中忽略，请勿提交。

## 目录结构

```
build.gradle / settings.gradle / gradle.properties   Gradle 8.11.1 + AGP 8.10.1
app/
├── build.gradle                     flavor、签名、R8 与字符串封装任务
├── proguard-rules.pro
└── src/main/
    ├── java/com/codex/xhsweb/       67 个 Java 文件（约 1 MB 源码）
    │   ├── MainActivity.java        WebView 内容层主体、页面注入、下载嗅探、悬浮球
    │   ├── NativeApp.java           原生主界面（首页 / 发现 / 消息 / 我的 / 专注模式 / 底栏）
    │   ├── NativeReader.java        原生笔记阅读器与评论
    │   ├── NativeImages.java / PhotoTransform.java  图片加载与展示变换
    │   ├── SettingsActivity.java    原生设置页
    │   ├── ShellHeader.java / ShellTabs.java / GlassBar.java / LiveBarBackdrop.java / GlassScene.java
    │   │                            顶栏、底栏、液态玻璃采样与渲染
    │   ├── FocusSearchLanding.java / FocusHistory.java  专注模式首页与最近搜索
    │   ├── OfficialSource.java      官方网页数据读取与 DOM 适配
    │   ├── SearchSurface.java / SearchFilters.java / SearchTail.java / SearchTerm.java / SearchDiagnostics.java
    │   │                            搜索桥、筛选、续页与诊断
    │   ├── NoteToolkit.java / NotePlayer.java / VideoSource.java  笔记工具与视频播放
    │   ├── DownloadManagerActivity.java / DownloadStore.java      下载管理
    │   ├── AccountStore.java / AppSettings.java / AppLog.java     存储、设置、日志
    │   ├── ThemeColor.java / MonetColor.java / Haptics.java / EyeCareOverlay.java / ReadingSystemBars.java
    │   ├── UpdateConfig.java / UpdatePrompt.java / EulaDialog.java / AnnouncementQueue.java
    │   ├── Vault.java / Armor.java / Strings.java / StringTable.java   加固与字符串封装
    │   ├── ThanksActivity.java / AboutDeveloperActivity.java / CommunityInfo.java / CommunityLinks.java
    │   └── NativeRelations.java / NativeStage.java / NoticeSwipeSurface.java / NativeUi.java / Toolbox.java 等
    ├── assets/
    │   ├── p.bin                    官方网页 DOM 适配脚本（字节码封装）
    │   ├── compat-feed.js           首页兼容读取脚本
    │   ├── search-surface.js        搜索可见 DOM 观察脚本
    │   └── licenses/                LICENSE 与 NOTICE（随 APK 分发）
    ├── cpp/vault.c                  原生加固层源码（JNI：Vault.mix / Vault.guard）
    ├── jniLibs/<abi>/libbatared.so  四个 ABI 的预编译原生库
    └── res/                         drawable、mipmap、values、xml 等资源
tools/                               构建辅助与测试夹具（stringseal、测试与补丁脚本）
```

仓库根目录另有：

- `versions/<版本号>/`：各版本的源码快照与安装包（见下文版本归档表）
- `docs/3.0/`：3.0 各版本的 `README-3.0.x.md` 与 `QA-*.md` 变更、自查记录
- `docs/README-2.x.md`、`docs/VERSION-2.x.txt`、`docs/CHANGELOG-1.6.6.md`：2.x 与更早的说明归档
- `extras/Batared-feedback-source.zip`：独立的用户反馈社区 Web 源码（前端 + Worker + D1）
- `extras/Batared-website-feature-edition-source.zip`：在线主页的站点源码（已发布到 `gh-pages`）
- `CHANGELOG.md`：3.0 系列变更汇总

## 版本归档

根目录为 **3.0.58（versionCode 308）** 源码。历史版本以「源码快照 + 安装包」存放在 [`versions/`](versions/)，共 27 个版本 / 57 个文件 / 约 69 MB。逐版变更见 [CHANGELOG.md](CHANGELOG.md)、`VERSION.txt` 与 `do