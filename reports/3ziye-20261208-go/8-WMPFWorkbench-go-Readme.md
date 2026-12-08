<div align="center">

# 小程序工作台 · WMPFWorkbench-go

**脱离微信独立运行、支持 MCP 的小程序工作台**

<p>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-0078D4?style=flat-square" alt="platform">
  <img src="https://img.shields.io/badge/Go-1.23%2B-00ADD8?style=flat-square&logo=go" alt="go">
  <img src="https://img.shields.io/badge/MCP-49%20tools-7C3AED?style=flat-square" alt="mcp">
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="license">
  </p>

  **扫码登录 · 小程序搜索 · 独立启动 · 运行时调试 · 代码还原 · 包导出 · Agent 接入**      

> 非官方个人学习与研究作品，与腾讯、微信、应用宝无任何关联。

> [!IMPORTANT]
> 本仓库及其他关联仓库的全部内容**仅供学习与研究使用**。若腾讯官方通过邮件或其他正式渠道联系，要求删除仓库或相关发行物，作者将主动、立即删除，不另行通知。使用本项目即表示你已充分了解相关风险，并对自己的行为完全负责。

</div>

---

## 它解决什么问题

做小程序方向的测试，流程往往被切得很碎：找入口用一个工具，调试换一个窗口，想拿代码又得另想办法。

**小程序工作台把这些步骤连起来——从扫码登录到看到代码，中间不需要换程序。** 它把 WMPF 运行时自产宿主化，让小程序脱离微信客户端也能打开和调试，并把全部能力开放成 MCP 接口供 Agent 直接调用。此项目的意义在于提出一个新的方向，为什么小程序逆向时必须要手工在微信中操作？是否可以直接脱离微信？是否可以完全接入agent实现真正的完全自动化？

<div align="center">

| 扫码登录 | 检索 | 独立启动 | 运行时调试 | 代码还原 | 包导出 | Agent 接入 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 微信扫码<br>账号仅存本机 | 在线 + 本地<br>离线可查 | 自带宿主<br>脱离微信 | 页面/请求/异常<br>可求值 | 加密包离线<br>还原工程 | 任意小程序<br>在线下载 | 49 个工具<br>MCP 开放 |

</div>

---

## 提示

<div align="center">

> ### 搜索与导出依赖应用宝；启动支持「已收录直启」和「未收录二跳」
>
> **搜索**和 `export_mini_program` 走应用宝在线接口，因此要求目标小程序在应用宝渠道可查。
>
> `launch` 对已收录 AppID 直接申请 `f27` 启动信封并独立启动；对未收录 AppID，会自动使用
> `bridge_appid` 指定的已收录小程序作为跳板，通过二跳流程打开目标并进入可调试 runtime。
>
> 二跳要求跳板小程序在当前环境和版本中可用；可用配置 `bridge_appid` 覆盖默认跳板。
> 二跳成功后，跳板小程序会被真实关闭，避免 DevTools fallback 连回跳板。
>
> `f27` 启动信封由应用宝服务端签发，本项目不构造或破解信封。

</div>

<details>
<summary><b>技术细节：直启与二跳</b></summary>

`launch` 在拉起宿主之前，会先调用应用宝的 `/pc_yyb_client/pcyyb_get_app_detail` 校验 appid：

- 服务端返回 `data.apps` 中存在目标 appid → 调用 `/v3/pcyyb_encrypt_wx_mini_program_launch_param`
  申请 `f27` 信封（`iv/data/timestamp/authtag`），本地直接启动；
- 未收录时 → 使用 `bridge_appid` 启动已收录跳板，等待跳板 ready 后通过 JS bridge
  `navigateToMiniProgram` 打开目标，目标 active 后关闭跳板。

本地只做签名请求、protobuf 封装和流程编排，不构造或破解 `f27` 信封内容。

相关代码：`native/internal/launch/inputs.go`、`native/internal/core/service.go`。

</details>

---

## 微信搜索（可选组件）

「微信」搜索来源依赖一个独立分发的外部程序，工作台**不内置、不自动下载**：

1. 前往 [wx-search-dist](https://github.com/yiyihuohuo/wx-search-dist) 下载最新发行版。
2. 解压得到 `wx-search.exe`，放到 `<安装目录>/data/bin/wx-search.exe`（也可用环境变量 `WMPF_WX_SEARCH` 指定路径）。
3. 重启工作台。搜索来源出现「微信」，MCP 的 `search_mini_programs` 多出 `source=wechat` 且成为默认来源。
4. 删除该文件并重启，微信来源会完全消失，不需要改任何配置。

**风险提示**：该组件调用微信客户端同源接口，使用的是你的真实登录态。服务端有风控，**高频、连续或批量调用可能导致账号被临时限制**。请按需单次搜索、保持间隔，不要用于批量数据采集。工作台内置 10 分钟关键词缓存以避免重复请求。**下载并安装即表示你已知晓并自行承担上述风险。**

若不需要该能力，跳过本节即可，工作台的其余功能不受影响。

---

## 界面预览

<div align="center">

### 运行概览
服务状态、会话状态与 MCP 配置一键复制

<img src="docs/images/wx_00.png" alt="运行概览" width="860">

<br><br>

### 扫码与账号
扫码登录后的账号状态与摘要信息

<img src="docs/images/wx_01.png" alt="扫码与账号" width="860">

<br><br>

### 搜索与打开
应用宝在线搜索；已收录 AppID 直启，未收录 AppID 走二跳

<img src="docs/images/wx_02.png" alt="搜索与打开" width="860">

<br><br>

### 在线搜索结果
关键词搜索返回 AppID、名称、类型与匹配方式

<img src="docs/images/wx_03.png" alt="在线搜索结果" width="860">

<br><br>

### 启动后的会话与目标小程序
左侧为工作台会话状态，右侧为二跳打开的目标小程序；两者并排展示，不重叠

<img src="docs/images/wx_04.png" alt="启动后的会话" width="860">

<br><br>

### 云函数捕获
展示真实函数名、参数、返回值与耗时，支持显式重放

<img src="docs/images/wx_05.png" alt="云函数捕获" width="860">

<br><br>

### Userscript
持久脚本保存后按 AppID 自动注入；列表内可点「修改」把脚本载入编辑器就地改源码（MCP 对应 `userscript.get` / `userscript.update`）

<img src="docs/images/wx_06.png" alt="Userscript" width="860">

<br><br>

### wx API 抓包
按 HTTP 语义展示请求/响应，支持筛选、排序、分页、批量删除与重放

<img src="docs/images/wx_07.png" alt="wx API 抓包" width="860">

<br><br>

### 路由地图
主包/分包路由、分类、搜索与导航控制

<img src="docs/images/wx_08.png" alt="路由地图" width="860">

<br><br>

### 敏感扫描
默认扫描当前小程序源码，支持规则编辑与 HTML 报告

<img src="docs/images/wx_09.png" alt="敏感扫描" width="860">

<br><br>

### MCP 工具面板
49 项工具可搜索、分组、逐项或批量开关

<img src="docs/images/wx_10.png" alt="MCP 工具面板" width="860">

<br><br>

### 运行日志
启动链、登录状态与错误诊断集中展示

<img src="docs/images/wx_11.png" alt="运行日志" width="860">

<br><br>

### 关于
版本、主题切换与免责声明

<img src="docs/images/wx_12.png" alt="关于" width="860">

</div>

---

## 快速开始

### 1. 依赖

| 依赖 | 说明 |
|:---|:---|
| Windows 10/11 x64 | 仅支持 Windows |
| **WMPF 运行时 5.10.7300.414** | **必需但不在本仓库分发**；可从专用仓库 [WMPF-Runtime-5.10.7300.414](https://github.com/yiyihuohuo/WMPF-Runtime-5.10.7300.414) 下载，详见下方 |
| Go 1.23+ | 构建登录服务与 MCP/GUI |
| Visual Studio 2022 x64 C++ 工具链 | 构建 C++ 宿主与观测 worker（vswhere 自动查找） |
| WebView2 Runtime | GUI 使用，系统通常已自带 |
| `wxapkg-dump.exe` | Release 包已内置；从源码构建需自行提供或配置 `dump_exe` |
| Chrome / Edge | GUI 打开 DevTools 时需要；系统默认浏览器用于最终展示页面 |

### 2. 运行时依赖（重要）

<details open>
<summary>本项目依赖一整套 WMPF 运行时（约 386 MB），<b>不随主仓库或 Release 分发</b>；已单独发布到 https://github.com/yiyihuohuo/WMPF-Runtime-5.10.7300.414 。</summary>

**先澄清一个容易困惑的点：目录里有 `WeChatAppEx.exe`、`flue.dll`、`wxgame_client.dll` 等微信名字的文件，为什么还说"从应用宝 PC 获取"？**

WMPF 是微信团队开发的"小程序容器"引擎，以微信命名，但作为通用组件被打包进多个腾讯产品（微信桌面端、企业微信、应用宝 PC）。**同一套引擎，不同产品携带的版本不同**。本项目 `hostruntime/validate.go` 锁定了 5