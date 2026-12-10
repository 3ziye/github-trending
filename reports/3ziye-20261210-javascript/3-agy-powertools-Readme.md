<div align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Agy Powertools Logo" />
  <h1>Agy Powertools</h1>
  <p><strong>Antigravity 2.0 本地增强插件</strong></p>
  <p>13 种界面语言、上下文与用量统计、多账号切换、额度估算、免 TUN 代理、多设备同步、SSH 与 WSL2 支持、第三方模型子代理</p>
  <!-- plugin-badges:start -->
  <p>
    <a href="https://github.com/WhiteBr1ck/agy-powertools/releases"><img src="https://img.shields.io/github/v/release/WhiteBr1ck/agy-powertools?label=Release&color=2563eb" height="20" alt="Release" /></a>
    <a href="https://github.com/WhiteBr1ck/agy-powertools/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/WhiteBr1ck/agy-powertools/ci.yml?label=CI" height="20" alt="CI" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/WhiteBr1ck/agy-powertools?label=License&color=16a34a" height="20" alt="MIT License" /></a>
    <img src="https://img.shields.io/badge/Antigravity-2.33--2.39%2B-0f172a" height="20" alt="Antigravity 2.33-2.39+" />
    <img src="https://img.shields.io/badge/Node.js-%3E%3D22.13-339933" height="20" alt="Node.js >= 22.13" />
    <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20WSL2-475569" height="20" alt="Platform" />
  </p>
  <!-- plugin-badges:end -->
  <p><strong>简体中文</strong> | <a href="docs/README_ZH_TW.md">繁體中文</a> | <a href="README_EN.md">English</a> | <a href="docs/README_FR.md">Français</a> | <a href="docs/README_JA.md">日本語</a> | <a href="docs/README_KO.md">한국어</a> | <a href="docs/README_DE.md">Deutsch</a> | <a href="docs/README_ES.md">Español</a> | <a href="docs/README_RU.md">Русский</a> | <a href="docs/README_VI.md">Tiếng Việt</a> | <a href="docs/README_PT_BR.md">Português (BR)</a> | <a href="docs/README_TR.md">Türkçe</a> | <a href="docs/README_TH.md">ไทย</a></p>
  <p>
    <a href="#界面预览">界面预览</a> |
    <a href="#主要功能">主要功能</a> |
    <a href="#稳定版与测试版">稳定版与测试版</a> |
    <a href="#安装与卸载">安装与卸载</a> |
    <a href="#配置说明">配置说明</a> |
    <a href="#更新日志">更新日志</a>
  </p>
</div>

<p align="center">
  <img src="docs/images/hero-workspace.png" alt="Agy Powertools 使用界面" width="100%" />
</p>

> 通过本机调试接口挂载在 Antigravity 2.0 内部，只读解析本地会话数据库与日志文件，不修改客户端安装文件，也不打开外部网页。

---

## 界面预览

<table>
  <tr>
    <th width="50%">输入框指标、双环额度与 Git 栏</th>
    <th width="50%">右侧任务进度、当前额度与子智能体</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-composer.png" alt="输入框上下文、会话统计、双环额度浮窗与 Git 分支栏" width="100%" />
      <p>在输入框旁查看上下文分类拆解、近期速度与缓存命中双曲线、5 小时与周限额状态（含 7 天匀速参考刻度，Beta），顶部可选显示当前项目与 Git 分支栏（Beta）。</p>
    </td>
    <td>
      <img src="docs/images/card-overview-panel.png" alt="右侧任务进度、当前额度与子智能体" width="100%" />
      <p>在右侧概览中实时展示步骤进度条、完成清单、工具调用统计、当前账号额度以及关联子智能体列表，支持窄窗固定。</p>
    </td>
  </tr>
  <tr>
    <th>用量概览（浅色）</th>
    <th>用量概览（深色）</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-dashboard-light.png" alt="用量概览浅色主题" width="100%" />
      <p>默认按本轮周限额周期汇总请求次数、Token、缓存命中率、参考费用、活动热力图与模型健康状态，支持按来源与账号筛选。</p>
    </td>
    <td>
      <img src="docs/images/card-dashboard-dark.png" alt="用量概览深色主题" width="100%" />
      <p>跟随客户端自动切换浅色与深色主题，查看各模型的 Token 占比、费用占比、缓存命中率与首字响应耗时。</p>
    </td>
  </tr>
  <tr>
    <th>请求记录与来源筛选</th>
    <th>多账号切换、倒计时与消耗曲线（默认关闭）</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-requests.png" alt="请求记录与来源筛选" width="100%" />
      <p>按账号、来源、模型、会话和结果筛选单次请求，标出短间隔掉缓存、上下文压缩与实际返回模型变化（Beta）。</p>
    </td>
    <td>
      <img src="docs/images/card-accounts.png" alt="多账号切换与额度消耗曲线" width="100%" />
      <p>通过系统凭据管理器本地保存并切换多个 Google 账号，集中查看 5 小时与周限额、重置倒计时和本地消耗曲线（Beta）。</p>
    </td>
  </tr>
  <tr>
    <th>分层设置、13 种语言与自定义主题</th>
    <th>账号选项、免 TUN 独立代理与更新设置</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-settings.png" alt="分层设置与自定义主题" width="100%" />
      <p>设置项按 6 个分类整理并支持跨组搜索，提供 13 种界面语言、本地字体字重、紧凑排版、用户气泡着色与多主题自定义 CSS。</p>
    </td>
    <td>
      <img src="docs/images/card-proxy.png" alt="账号开关与免 TUN 代理设置" width="100%" />
      <p>单独为 Antigravity 配置 HTTP 或 SOCKS5 代理（无需全局 TUN），支持自动检测本机代理、连通性测试以及 Windows 桌面直启快捷方式。</p>
    </td>
  </tr>
  <tr>
    <th>高级功能与外部子智能体（Beta，默认关闭）</th>
    <th>多设备同步、WebDAV 与更新渠道切换</th>
  </tr>
  <tr>
    <td>
      <img src="docs/images/card-ai-assist.png" alt="高级功能与多列模型选择器" width="100%" />
      <p>提供思维过程翻译、标题自动翻译、输入框意图预测、提示词增强，以及基于官方 MCP 的本机 Codex、Claude Code CLI 与自定义模型子智能体。</p>
    </td>
    <td>
      <img src="docs/images/card-channels.png" alt="系统同步与更新渠道切换" width="100%" />
      <p>支持通过共享目录或 SSH 汇总多设备统计，测试版新增 WebDAV 非敏感配置同步；在「关于」栏随时切换稳定版与测试版更新渠道。</p>
    </td>
  </tr>
</table>

---

## 主要功能

- **13 种界面语言**：支持简体中文、繁體中文、English、Français、日本語、한국어、Deutsch、Español、Русский、Tiếng Việt、Português (BR)、Türkçe 与 ไทย，覆盖侧栏、菜单、弹窗、设置与 Swarm 面板，不改动聊天正文与代码块；支持本地 `custom-i18n.json` 自定义词典热重载。
- **上下文、速度与额度指示**：输入框旁可查看上下文分类拆解、缓存复用比例与压缩次数，查看速度码表、近期吞吐与缓存命中双曲线及首字耗时，并可选显示 `5 小时 + 周限额` 同心双环指示器与外框光环。
- **本地用量统计与多设备汇总**：左侧栏提供 `Powertools` 管理页（也可从标题栏快捷浮窗打开），汇总桌面端与 `agy` CLI 用量，支持 16 种显示币种实时汇率与中文 `万/亿` 单位；可选通过共享目录或 SSH 汇总多台设备的统计数据，不同步聊天正文。
- **排版、检索与右侧概览**：支持紧凑排版、用户消息气