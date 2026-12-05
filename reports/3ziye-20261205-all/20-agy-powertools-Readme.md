<div align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Agy Powertools Logo" />
  <h1>Agy Powertools</h1>
  <p><strong>Antigravity 2.0 原生增强插件</strong></p>
  <p>13 种界面语言、上下文与用量统计、紧凑排版、会话分支与编辑、多账号切换、免 TUN 代理、多设备同步、SSH 与 WSL2 支持</p>
  <!-- plugin-badges:start -->
  <p>
    <a href="https://github.com/WhiteBr1ck/agy-powertools/releases"><img src="https://img.shields.io/github/v/release/WhiteBr1ck/agy-powertools?label=Release&color=2563eb" height="20" alt="Release" /></a>
    <a href="https://github.com/WhiteBr1ck/agy-powertools/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/WhiteBr1ck/agy-powertools/ci.yml?label=CI" height="20" alt="CI" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/WhiteBr1ck/agy-powertools?label=License&color=16a34a" height="20" alt="MIT License" /></a>
    <img src="https://img.shields.io/badge/Antigravity-2.35.x-0f172a" height="20" alt="Antigravity 2.35.x" />
    <img src="https://img.shields.io/badge/Node.js-%3E%3D22.13-339933" height="20" alt="Node.js >= 22.13" />
    <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20WSL2-475569" height="20" alt="Platform" />
  </p>
  <!-- plugin-badges:end -->
  <p><strong>简体中文</strong> | <a href="docs/README_ZH_TW.md">繁體中文</a> | <a href="README_EN.md">English</a> | <a href="docs/README_FR.md">Français</a> | <a href="docs/README_JA.md">日本語</a> | <a href="docs/README_KO.md">한국어</a> | <a href="docs/README_DE.md">Deutsch</a> | <a href="docs/README_ES.md">Español</a> | <a href="docs/README_RU.md">Русский</a> | <a href="docs/README_VI.md">Tiếng Việt</a> | <a href="docs/README_PT_BR.md">Português (BR)</a> | <a href="docs/README_TR.md">Türkçe</a></p>
  <p>
    <a href="#界面预览">界面预览</a> |
    <a href="#主要功能">主要功能</a> |
    <a href="#安装与卸载">安装与卸载</a> |
    <a href="#配置说明">配置说明</a> |
    <a href="#更新日志">更新日志</a>
  </p>
</div>

<p align="center">
  <img src="docs/images/hero-workspace.png" alt="Agy Powertools 使用界面" width="100%" />
</p>

> 通过本机调试接口挂载在 Antigravity 2.0 内部，只读解析本地 SQLite 和 JSONL 会话记录，不修改客户端安装文件，也不打开外部网页。

> [!IMPORTANT]
> **更新通知**：新版本起，**阶段汇报**默认关闭（已保存过设置的老用户不受影响）。如需开启或关闭，可随时前往 **Powertools -> 设置 -> 统计与增强 -> 会话增强** 调整。

---

## 界面预览

<table>
  <tr>
    <th width="50%">上下文、生成速度与双环额度</th>
    <th width="50%">右侧任务进度、当前额度与子智能体</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-composer.png" alt="上下文窗口、速度趋势与双环额度" width="100%" />
      <p>在输入框旁查看上下文拆解、近期吞吐折线图、同心双环 5 小时与周限额，外框可选显示剩余额度光环。</p>
    </td>
    <td>
      <img src="docs/images/card-overview-panel.png" alt="右侧任务进度、当前额度与子智能体" width="100%" />
      <p>实时解析步骤清单并展示 3D 粒子球、20 点阵进度条、当前额度与子智能体摘要，支持折叠与窄窗固定。</p>
    </td>
  </tr>
  <tr>
    <th>用量概览（浅色）</th>
    <th>用量概览（深色）</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-dashboard-light.png" alt="用量概览浅色主题" width="100%" />
      <p>默认按本轮周限额周期统计请求次数、Token、缓存命中率、参考费用、53 周热力图和模型健康状态。</p>
    </td>
    <td>
      <img src="docs/images/card-dashboard-dark.png" alt="用量概览深色主题" width="100%" />
      <p>随客户端切换浅色和深色主题，对比各模型的 Token 与费用占比、缓存命中率和平均速度。</p>
    </td>
  </tr>
  <tr>
    <th>请求记录与缓存异常</th>
    <th>多账号切换与额度（默认关闭）</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-requests.png" alt="请求记录与缓存异常" width="100%" />
      <p>按账号、设备、模型、会话和状态筛选单次请求，标出短间隔异常掉缓存和上下文压缩记录。</p>
    </td>
    <td>
      <img src="docs/images/card-accounts.png" alt="多账号切换与额度管理" width="100%" />
      <p>通过系统凭据管理器本地保存和切换多个 Google 账号，集中查看 5 小时和周限额。</p>
    </td>
  </tr>
  <tr>
    <th>分层设置与 13 种语言</th>
    <th>免 TUN 独立代理与自动检测（默认关闭）</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-settings.png" alt="分层设置与多语言外观" width="100%" />
      <p>按 6 个分类整理设置并支持跨组搜索，提供 13 种界面语言、本地字体字重、紧凑排版与用户气泡着色。</p>
    </td>
    <td>
      <img src="docs/images/card-proxy.png" alt="免 TUN 独立代理与自动检测" width="100%" />
      <p>单独为 Antigravity 配置 HTTP 或 SOCKS5 代理，内置一键自动检测、连通性测试、强制 HTTP/1.1 与应用内更新。</p>
    </td>
  </tr>
  <tr>
    <th colspan="2">思维过程翻译与输入框意图预测（Beta，默认关闭）</th>
  </tr>
  <tr>
    <td colspan="2">
      <img src="docs/images/card-ai-assist.png" alt="思维过程双语翻译与输入框意图预测" width="100%" />
      <p>支持将思考块翻译为当前界面语言（内置免费翻译或自定义 AI 模型，保留代码块与标识符）；空闲空输入框按需显示下一步续写提示，按 Tab 填入。</p>
    </td>
  </tr>
</table>

---

## 主要功能

- **13 种界面语言**：支持简/繁中文、英、法、日、韩、德、西、俄、越、巴西葡语、土耳其语与泰语，翻译侧栏、菜单、权限弹窗、设置页与 Swarm 面板，不改动聊天正文和代码块，支持 `custom-i18n.json` 自定义词典热重载。
- **上下文、速度与双环额度**：在输入框旁查看上下文占用（含分类拆解、本步缓存复用、压缩次数与 Orchestrator 分模型进度）、速度码表（含近期吞吐折线图、首字延迟与会话参考费用）以及可选的 `5 小时 + 周限额` 同心双环指示器；支持静谧灰与仅图标样式。
- **本地用量看板与多设备同步**：左侧栏新增 `Powertools` 页面（支持标题栏快捷浮窗直接打开），合并桌面端与 `agy` CLI 用量，包含 53 周热力图、压缩请求计价、短间隔缓存异常标红、报错复制、16 种主流币种实时汇率与 `万/亿` 单位；可选通过共享目录或 SSH 汇总多设备统计（不同步聊天正文）。
- **紧凑排版、阶段汇报与全文检索**：保留客户端字号，收紧行高与间距；Agent 调工具时简短汇报进度，完成后自动折进顶部用时栏；增强原生放大镜搜索，同步检索历史对话正文、代码块与终端命令并跳转对应轮次。
- **会话分支、原位编辑与输入效率**：可从任意历史回答或菜单无损分支出新会话（支持含子智能体的会话）；点击已发消息直接在原位用原生输入框修改重发；支持粘贴长文本自动转 `.txt` 附件（默认关闭）、拖入超过 20 MB 文件自动转原生引用、拖拽文件夹创建项目，以及文件右键「打开方式 >」（含 `#L:C` 行号跳转）。
- **右侧概览增强与未读提醒**：右侧概览实时解析原生步骤清单，展示 3D 粒子球、20 点阵