# AGY Lab

简体中文 | [English](README.en.md)

AGY Lab 提供 Antigravity 桌面版和独立终端命令 `agy-lab`。桌面版支持 macOS（Apple Silicon 与 Intel）、Windows x64 和 Linux x64，可在原生模型选择器和 Orchestrator 中使用第三方模型，也可保存、切换多个 Google 和 ChatGPT 账号。桌面 Lab 使用独立的应用标识（`com.local.agy-lab`）、数据目录和 `agy-lab://` 登录回调。终端 Lab 也有自己的模型配置、凭据和会话。

> **云端会话不能使用 Lab 添加的第三方模型。** Antigravity 的 [Remote Agents](https://antigravity.google/docs/remote-agents/) 在 Google 的服务器上运行，无法访问本机的模型连接。

> **非官方项目。** AGY Lab 与 Google、Antigravity 或 OpenAI 无官方关联。请使用自己合法取得的官方 Antigravity 桌面应用或 `agy` CLI，在本机生成 Lab 副本。修改客户端或使用实验性订阅登录前，请自行确认适用的许可、服务条款和账号资格。只做分享，不是无风险的，请自行判断。

## 下载

| 安装包 | 怎么选 |
| --- | --- |
| [桌面标准版（ZIP）](https://github.com/Fanch-hui/agy-lab/releases/latest/download/Antigravity-Lab-Installer.zip) | 需要 WSL 2 或 SSH 时选用。原版与包内语言服务版本一致时，可用 SSH 远程主机；Windows 还可用实验性 WSL 工作区。 |
| [桌面 Google 导入版（ZIP）](https://github.com/Fanch-hui/agy-lab/releases/latest/download/Antigravity-Lab-Installer-Google-Import.zip) | 在标准版基础上，增加从 Refresh Token 或 JSON 备份导入 Google 账号。 |
| [桌面精简版 Lite（ZIP，约 5 MB）](https://github.com/Fanch-hui/agy-lab/releases/latest/download/Antigravity-Lab-Installer-Lite.zip) | 只用本机工作区。纯本地工作的首选，保留 Google 登录、ChatGPT 订阅和第三方 API；不含 SSH、WSL、RT导入。 |
| [独立 CLI 安装包（ZIP）](https://github.com/Fanch-hui/agy-lab/releases/latest/download/Antigravity-Lab-CLI-Installer.zip) | 在终端里使用 `agy-lab`。需要官方 agy `1.5.27`、`1.5.26`、`1.5.25` 或 `1.5.16`，可独立于桌面版安装。 |


[桌面安装](#一键安装独立版) · [CLI 安装与用法](#独立终端命令-agy-lab)

## 一键安装独立版

先准备受支持版本的官方 Antigravity，再将选好的桌面 ZIP **完整解压**到可写目录：

| 系统 | 启动安装器 | 默认安装位置 |
| --- | --- | --- |
| macOS | 双击 `Install.command` | `~/Applications/Antigravity Lab.app` |
| Windows x64 | 双击 `Install.cmd` | `%LOCALAPPDATA%\Programs\Antigravity Lab` |
| Linux x64 | 在解压目录运行 `sh Install.command` | `~/.local/opt/Antigravity Lab` |

安装器识别原版、下载并校验缺少的构建材料，在本机生成独立应用；构建完成后即可打开安装位置中的 **Antigravity Lab**，不必保留安装器。macOS 需要已安装的 Python 3.9 或更高版本，不要求安装 Apple 命令行工具。Windows 和 Linux 缺少合适的 Python 时会在解压目录内准备，缺少 Node.js 时各平台也会在此准备。首次下载需要联网。

自定义位置的原版可通过 `--source` 指定。升级时安装器会保留已有的 Lab；要并排安装新版，可按提示选择另一个父目录，或传入 `--install-dir`。三个桌面安装包都会根据原版版本提供可用的界面选项：原版英文（默认）、独立汉化（antigravity-zh）或 **Agy Powertools（带汉化）**。非交互安装默认英文。可用 `--zh` 或 `--powertools` 指定对应检出目录，或用 `--no-zh` / `--no-powertools` 关闭内置项。支持的原版版本和 SSH 配置见[本地构建](#本地构建)。

桌面版可在菜单中点 **检查更新…**，更新时会保留界面模式。独立 CLI 用 `agy-lab update --check` 检查版本，用 `agy-lab update` 安装。

制作安装器 ZIP：在仓库根目录运行 `python3 scripts/package_installer.py`。三个桌面包默认内嵌中文资源和 `Agy Powertools` 资源，需要仓库旁有 `agy汉化补丁`（或 `AGY_LAB_ZH_PROJECT` / `--zh-project`）以及 `build/source/agy-powertools`（或仓库旁 `agy-powertools`、`AGY_LAB_POWERTOOLS_PROJECT` / `--powertools-project`，可加 `--no-powertools` 省略）。标准版和 Google 导入版还内嵌 SSH 语言服务，需要 `build/source/linux-server-2.39.0/language_server-linux-x64`（或用 `AGY_LAB_LINUX_SERVER` / `--linux-server` 指定），脚本会按登记的哈希核验；生成精简版加 `--no-ssh`。发布打包时，用 `--zh-compatible` 列出已验证能使用独立汉化的原版版本；安装器和更新清单共用这份列表。RT 导入独立于上述资源，加 `--google-import` 并把客户端配置放在 `build/source/google-oauth-client.json` 或 `AGY_LAB_GOOGLE_OAUTH_CLIENT_FILE`。例：

```sh
python3 scripts/package_installer.py --output dist/installers/Antigravity-Lab-Installer.zip
python3 scripts/package_installer.py --google-import --output dist/installers/Antigravity-Lab-Installer-Google-Import.zip
python3 scripts/package_installer.py --no-ssh --output dist/installers/Antigravity-Lab-Installer-Lite.zip
python3 scripts/package_cli_installer.py --output dist/installers/Antigravity-Lab-CLI-Installer.zip
```

发布包仅接受已登记摘要的 Powertools 源码；同次发布的桌面包必须统一内嵌或省略 Powertools。本地 `--powertools <目录>` 构建仍可使用自选检出目录。

## 独立终端命令 agy-lab

准备 [Google 官方 agy](https://github.com/google-antigravity/antigravity-cli/releases) `1.5.27`（也支持 `1.5.26`、`1.5.25` 和 `1.5.16`）、Python 3.9+ 和 Node.js 22+。完整解压上方的 CLI 安装包，在含有 `INSTALL-CLI.txt` 的目录运行：

| 系统 | 安装命令 |
| --- | --- |
| macOS / Linux | `python3 scripts/install_cli.py` |
| Windows | `py -3 scripts/install_cli.py` |

安装后运行 `agy-lab init`，它会创建示例配置并打印路径。若终端找不到 `agy-lab`，请用安装器打印的完整路径。默认的 `local` 模式使用 Lab 模型，无需登录 Google。

编辑 `init` 打印的 `connections.json`，把示例中的 `baseUrl` 和 `model` 换成服务商地址及模型名，`apiKeyEnv` 填保存 API Key 的环境变量名。本机免密钥服务可省略该项。每个连接有独立 ID，可选 `wireApi`（`chat` 或 `responses`）、`contextTokens` 和 `effortOverride`。Google 登录模式下，确认模型支持图片后可设 `supportsImages: true`。配置、会话和工具状态保存在 `~/.agy-lab-cli/`，也可用 `AGY_LAB_CLI_HOME` 指定目录。

```sh
agy-lab models
agy-lab --model MODEL_ID
agy-lab --continue --model MODEL_ID -p "继续上一次任务"
```

**便携安装：** 安装时加 `--output <空目录>`，之后运行该目录下的 `agy-lab`（Windows：`agy-lab.cmd`）。可将它移到有 Node.js 22+ 的同平台机器。官方 `agy` 不在 PATH，或下载的可执行文件名为 `antigravity`（Windows 为 `antigravity.exe`）时，用 `--source <程序路径>` 指定；用 Windows x64 或 Linux x64（glibc）的官方程序作输入，也可在其他平台为它构建便携版。

`agy-lab discover <连接 ID>` 列出该服务商提供的模型及推理档位，加 `--add <模型>...` 按同一地址和密钥写入新连接；`agy-lab models --refresh` 从服务商更新已有连接的推理档位，并只补充未设置的上下文。

两种模式都按会话发送缓存路由标识，续聊沿用原标识。CLI 与桌面版使用相同的规划模式缓存处理。多个终端可同时使用同一配置目录，各自的工具调用推理记录会保留。

ChatGPT 订阅：`agy-lab chatgpt login` 在浏览器中授权（可重复执行以添加多个账号），`agy-lab chatgpt` 查看账号，`use <序号>` 切换，`logout <序号>` 移除。登录后运行 `agy-lab discover chatgpt --add <模型>`，或手动添加 `