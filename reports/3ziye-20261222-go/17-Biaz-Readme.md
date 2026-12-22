<p align="center">
  <img src="web/public/brand/baize-cinnabar-c-v1.png" width="88" alt="Baiz">
</p>

<h1 align="center">Baiz · 白泽</h1>

<p align="center">
  面向 Android 应用与后端 API 的本地安全审查工作台
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-2ea44f"></a>
  <img alt="Go 1.25+" src="https://img.shields.io/badge/Go-1.25%2B-00ADD8?logo=go&logoColor=white">
  <img alt="Node.js 22.13+" src="https://img.shields.io/badge/Node.js-22.13%2B-339933?logo=nodedotjs&logoColor=white">
  <img alt="macOS + Windows" src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-555">
  <a href="https://github.com/Seren0721/Biaz/actions/workflows/local-web.yml"><img alt="CI" src="https://github.com/Seren0721/Biaz/actions/workflows/local-web.yml/badge.svg"></a>
  <a href="https://github.com/Seren0721/Biaz/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Seren0721/Biaz?include_prereleases&sort=semver"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#它能做什么">功能</a> ·
  <a href="#工作流">工作流</a> ·
  <a href="#架构">架构</a> ·
  <a href="#安全与隐私">安全</a> ·
  <a href="#合规使用">合规</a> ·
  <a href="README.en.md">English</a>
</p>

![Baiz 工作总览](assets/screenshots/overview.png)

> **数据留在本机。** 工作台、SQLite 和证据都在你的电脑上；只有你主动配置外部模型时，任务上下文才会发送到对应服务地址。

Baiz 把一次移动应用安全审查拆成可复核的步骤：选样本、定范围、跑 Agent、留证据、出报告。客户端和服务端可以放在同一个任务里——页面从哪里取数据、服务器实际返回什么、账号和对象是否对得上，都能沿着证据编号查回当时的版本和记录。

## 为什么是 Baiz

- **证据先行，而不是一句话结论。** 每个发现都引用证据编号；报告把已确认漏洞、候补漏洞、受阻项和测试缺口分开写。
- **客户端 + 服务端联动。** 同一个任务里可以同时分析 APK、Hook、明文流量和后端接口，核对页面显示与响应对象是否一致。
- **本地优先。** Go 服务、React 工作台和 SQLite 都跑在测试人员自己的电脑上；只有你主动配置外部模型时，任务上下文才会发到对应服务地址。
- **有边界的自动化。** 命令和 HTTP 请求经过护栏策略；破坏性方法默认拦截；每次操作写入审计日志。
- **能交付的报告。** 正式报告固定五章，同时输出 Markdown 和 Word，附证据引用、复现方式和免责声明。

## 它能做什么

| 方向 | 能力 |
| --- | --- |
| **客户端** | APK 解析、Manifest / 组件 / 权限、反编译与 Dex 索引、Frida Hook、本地凭证与信任边界分析 |
| **服务端** | 接口测绘、认证 / 对象 / 功能授权、SQL 注入最小证明、RCE 能力点验证、流量重放 |
| **设备** | ADB / 模拟器管理、界面观察与点击、HTTPS CA、VPN 抓包、PCAP 与流量索引 |
| **任务** | 统一执行队列、暂停 / 恢复、多 Agent 分工、上下文预算、模型调用记录 |
| **证据** | 证据编号、流量附件、截图、命令记录、验证收据、五章报告 |
| **沉淀** | 情报库、端点资产、知识库、日志 / 护栏审计、项目导出 |

## 界面

![创建项目](assets/screenshots/new-project.png)

创建项目时填写授权范围并选择执行设备；任务、证据和报告都归在同一个项目空间里。

## 快速开始

### 方式一：下载发布包（推荐给普通用户）

到 [Releases](https://github.com/Seren0721/Biaz/releases/latest) 下载对应系统的压缩包，解压到可写目录，双击启动脚本。

| 系统 | 发布包 | 启动方式 |
| --- | --- | --- |
| macOS（Apple Silicon） | `baiz-darwin-arm64.tar.gz` | 双击 `start-baiz.command` |
| Windows x64 | `baiz-windows-amd64.zip` | 双击 `start-baiz.bat` |

发布包已包含宿主程序和前端资源。使用工作台只需对应架构的系统、可写目录和浏览器。

macOS Intel 机器请从源码构建。若 macOS 提示“无法验证开发者”，右键点击脚本 → **打开**，或在终端执行一次 `xattr -d com.apple.quarantine start-baiz.command`。

### 方式二：从源码一键启动（推荐给开发者）

源码启动器在 macOS / Linux 上使用 Bash，在 Windows 上使用 Windows PowerShell。首次构建会从 npm 和 Go 模块源下载本机尚未缓存的依赖。

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| Go | 1.25+ | 后端、Agent 运行时 |
| Node.js 与 npm | Node.js 22.x，至少 22.13 | React 工作台 |
| C 编译器 | macOS 用 Xcode Command Line Tools，Linux 用 GCC 或 Clang，Windows 用 MinGW-w64 GCC | SQLite（CGO） |
| Python（可选） | 推荐 3.13，与 CI 一致 | 手动构建、设备助手校验和发布打包时使用 |
| Android SDK / ADB | 可选 | 设备、模拟器相关任务 |
| Frida | 可选 | 动态 Hook 相关任务 |

**macOS / Linux**

```sh
git clone https://github.com/Seren0721/Biaz.git
cd Biaz
./start.command
```

也可以在 Finder 里双击 `start.command`。首次运行会安装前端依赖并编译，之后只在源码变化时重建。如果提示没有执行权限，先运行 `chmod +x start.command`。

**Windows**

```bat
git clone https://github.com/Seren0721/Biaz.git
cd Biaz
start.bat
```

也可以双击 `start.bat`，或在 PowerShell 中运行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\start.ps1
```

脚本会检查 Go / Node.js / C 编译器，按需执行 `npm ci`、`npm run build` 和 `go build`，然后在 `http://127.0.0.1:39190` 启动工作台。关闭终端窗口即停止服务。

常用参数：

| 用途 | macOS / Linux | Windows |
| --- | --- | --- |
| 强制重新构建 | `--rebuild` | `-Rebuild` |
| 不自动打开浏览器 | `--no-open` | `-NoOpen` |
| 换监听地址 | `--addr 127.0.0.1:39195` | `-Addr 127.0.0.1:39195` |
| 换数据目录 | `--data-dir ./work2` | `-DataDir .\work2` |

### 方式三：手动构建

macOS / Linux：

```sh
npm --prefix web ci
python3 scripts/build.py
./bin/baiz -open
```

Windows PowerShell（先准备好 MinGW-w64 GCC）：

```powershell
npm --prefix web ci
python scripts/build.py
.\bin\baiz.exe -open
```

`scripts/build.py` 会额外校验仓库自带的 Android 设备助手，需要 Python 3。只跑宿主时，一键脚本已经足够。

### 第一次打开

1. **先注册设备。** 在「设备与模拟器」注册 ADB 真机或模拟器。项目创建需要选择执行设备。
2. **创建项目。** 在「项目空间」或总览页点击「创建项目」，填写项目名称、授权范围和执行设备。授权范围可以留空，但留空只表示不额外过滤 HTTP(S) 地址。
3. **配置模型。** 在「设置 → 快速接入模板」填写模型服务，支持 OpenAI Responses、Chat Completions 和 Anthropic Messages 三种格式。任务执行需要模型；样本库、设备管理和流量采集可以先独立使用。
4. **数据目录。** 默认是仓库下的 `work/`。可以备份、迁移，或用 `-data-dir` 指向其他位置。

## 工作流

1. **建项目，写授权范围。** 授权范围可以是 URL、域名或 IP；留空不会额外过滤 HTTP(S) 地址，但采集到第三方地址不代表已授权测试。
2. **选材料，定方向。** 选择 APK、执行设备和测试方向（服务端 / 客户端 / 两端）。不知道 API 时，可以只选服务端、留空入口，先做被动采集。
3. **启动任务。** 任务进入统一队列；Agent 按节点执行，必要时派发子 Agent。任务可以暂停、恢复或取消，已有材料保留。
4. **核对证据。** 在「证据」页看原始记录，在「发现」页看验证状态、严重度和证据引用。模型漏填的证据编号，宿主会尝试从同一任务中唯一关联的记录补回。
5. **生成报告。** 正式报告固定五章：App 信息、已打通漏洞、漏洞详情、候补漏洞、免责声明。Mar