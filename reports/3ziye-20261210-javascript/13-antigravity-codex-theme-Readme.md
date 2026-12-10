<div align="center">

<h1>antigravity-codex-theme</h1>

<p><strong>Google Antigravity 的 Codex 昼夜主题、中文界面、模型额度、用量分析、活动视图与实时会话统计插件</strong></p>

<p>
  <a href="#快速安装">快速安装</a> ·
  <a href="#按需安装">按需安装</a> ·
  <a href="#功能详解">功能详解</a> ·
  <a href="#自定义与卸载">自定义与卸载</a> ·
  <a href="#致谢与协议">致谢与协议</a> ·
  <a href="#english-overview">English</a>
</p>

<p>
  不修改安装包，通过本地 CDP 实时注入，覆盖 42 个独立模块与 251 项单元测试。<br>
  支持 <code>--only</code> 按需安装、设置面板内一键热更新与 <code>user/</code> 个人配置热重载。
</p>

<p>
  <a href="https://github.com/nkjDSLcvanv/antigravity-codex-theme/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/nkjDSLcvanv/antigravity-codex-theme/ci.yml?branch=main&label=CI&labelColor=363636&logo=githubactions&logoColor=white" alt="CI"></a>
  <img src="https://img.shields.io/static/v1?label=Antigravity&message=2.30.x%20~%202.39.0%2B&color=2B7FFF&labelColor=363636" alt="Antigravity 2.30.x ~ 2.39.0+">
  <img src="https://img.shields.io/static/v1?label=Node.js&message=%3E%3D%2022.13.0&color=339933&labelColor=363636&logo=nodedotjs&logoColor=white" alt="Node.js >= 22.13.0">
  <img src="https://img.shields.io/static/v1?label=platform&message=macOS%20%C2%B7%20Windows%20%C2%B7%20Linux&color=4B5563&labelColor=363636" alt="macOS · Windows · Linux">
  <img src="https://img.shields.io/static/v1?label=version&message=v1.5.10&color=2B7FFF&labelColor=363636" alt="version v1.5.10">
  <a href="LICENSE"><img src="https://img.shields.io/static/v1?label=license&message=MIT&color=10B981&labelColor=363636" alt="MIT License"></a>
</p>

<p>
  <a href="#命令行安装"><img src="https://img.shields.io/static/v1?label=CLI%20INSTALL&message=v1.5.10&color=2B7FFF&style=for-the-badge&labelColor=181818&logo=gnubash&logoColor=white" alt="CLI Install"></a>
  <a href="#ai-一键安装"><img src="https://img.shields.io/static/v1?label=AI%20ONE-CLICK&message=SKILL.md&color=0D9488&style=for-the-badge&labelColor=181818&logo=googlegemini&logoColor=white" alt="AI One-Click Install"></a>
  <a href="#按需安装"><img src="https://img.shields.io/static/v1?label=SELECTIVE%20INSTALL&message=--only&color=6366F1&style=for-the-badge&labelColor=181818&logo=codesandbox&logoColor=white" alt="Selective Install"></a>
</p>

</div>

https://github.com/user-attachments/assets/0d52e37f-f599-410b-8b21-d03185572e04

![](assets/light-dark-themes.png)

| 模块 | 核心能力 | 默认状态 |
| :--- | :--- | :--- |
| **Codex 昼夜主题与自定义字体** | 纯白（`codex-pure-white`）/ 炭灰（`codex-dark`）自动随外观切换；本地扫描系统字体，支持全局或 UI / 对话 / 代码分区设置 | 默认开启 |
| **模型额度（面板 + 侧栏）** | 展示 `5h` / `7d` 剩余额度与重置时间（周限额用完时保留暂停态 `5h`），面板底部和侧栏可分别开关，提供 **6 × 6** 样式组合；开启用量分析后单击侧栏可直接跳转 | 默认开启 |
| **用量与分析** | 在设置页查看本机或已配置 SSH 主机的用量，按时间、模型、项目、推理强度和来源筛选，包含 Token 汇总、趋势与速度图、分时/日历热力图、分布占比和逐次请求明细 | 默认开启 |
| **原生设置面板与热更新** | 嵌入 **设置 → Codex 主题**，按使用场景分组，关闭主开关时自动收起从属项，支持面板内打开用量分析和一键热更新 | 默认内置 |
| **实时会话状态与用量统计** | 底部四态圆点、一/二级用量面板与每轮统计；支持宽/窄自适应换行、**分屏多对话独立统计**、旁路提问与可选 **SSH Remote** | 默认开启（SSH 可选） |
| **中文界面与右键菜单汉化** | 内置 `2,400+` 词条，覆盖主界面、Swarm 看板和 **Electron 原生右键菜单**，原地替换文本并避免误翻项目、分组、分支名与代码/diff 内容 | 默认开启 |
| **侧栏活动视图（Activity View）** | 按 `⌥⌘U` / `Ctrl+Alt+U` 切换，将待处理、失败、未读和运行中的会话置顶，其余按日期分组，支持分区内拖拽排序、卡片内联重命名、两行回复预览与状态筛选 | **默认关闭**（按需开启） |
| **输入框下一句预测** | 回复结束后在空输入框显示 Ghost Text，`Tab` / `→` 补全；多窗格状态相互独立，切回对话保留缓存与在途结果，内置 `agy models` 二级级联模型选择器 | **默认关闭**（按需开启） |

## 快速安装

> **前置要求**：**Node.js >= 22.13.0** 与 Google Antigravity（`2.30.x` ~ `2.39.0+`，支持 **macOS / Windows / Linux**）。部署至 `~/.gemini/antigravity/codex-theme`，**不修改安装包**；若应用此前在无调试端口下运行，重启一次或执行 `node install.mjs relaunch` 即可生效。

### 命令行安装

```bash
git clone https://github.com/nkjDSLcvanv/antigravity-codex-theme.git
cd antigravity-codex-theme
node install.mjs install
node --disable-warning=ExperimentalWarning install.mjs doctor
```

### AI 一键安装

将下面这段提示词直接发给 Antigravity、Claude Code、Codex 或 Cursor：

> 请读取 `https://github.com/nkjDSLcvanv/antigravity-codex-theme.git`，使用 `git clone --depth=1 --filter=blob:none --sparse` 拉取核心文件（参考仓库内的 `SKILL.md`，跳过 `assets/` 和 `tests/`；如需只装部分功能可追加 `--only` 参数），运行 `node install.mjs install`、`node --disable-warning=ExperimentalWarning install.mjs doctor` 和 `verify` 完成安装并确认实时注入正常。

### 按需安装

通过 `--only` 从 `theme`、`i18n`、`metrics`、`fixes`、`analytics`（默认）及 `suggest`、`activity`（可选）中自由组合：

```bash
# 示例：仅启用中文界面与实时统计，保留 Antigravity 原生配色
node install.mjs install --only i18n,metrics
```

<details>
<summary>展开：模块清单、精简拉取（sparse-checkout）与各平台 2.33.0+ 调试端口说明</summary>

| 模块 | 说明 |
| :--- | :--- |
| `theme` | Codex 浅色（`codex-pure-white`）与深色（`codex-dark`）昼夜主题与自定义字体 |
| `i18n` | 中文界面、Swarm 看板与 Electron 原生右键菜单本地化（`2,400+` 条词条，`WeakMap` 原地更新） |
| `metrics` | 实时会话四态指示、一/二级用量面板、每轮统计、分屏多对话支持与模型额度（含可选 SSH Remote） |
| `fixes` | 设置弹窗路由死锁修复与 `Cmd/Ctrl + -/=/0` 缩放快捷键 |
| `suggest` | 输入框下一句预测（Ghost Text + `Tab` / `→` 补全，默认关闭） |
| `activity` | 侧栏活动视图（Activity View，`⌥⌘U` / `Ctrl+Alt+U`，优先/按日分组、两行回复预览与状态筛选，默认关闭） |
| `analytics` | 用量与分析（本机及配置的 SSH 主机；按需安装时同时选用 `metrics` 可启用 SSH） |

**跳过 `assets/` 与 `tests/` 精简拉取（全平台通用）**：

```bash
git clone --depth=1 --filter=blob:none --sparse https://github.com/nk