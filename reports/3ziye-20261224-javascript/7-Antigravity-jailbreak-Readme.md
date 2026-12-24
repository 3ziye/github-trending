<div align="center">

<img src="docs/img/avatar.png" width="120" height="120" alt="无限N代">

# 无限N代 · 反重力

**最强反重力破甲**

**别人交付一段提示词，这里交付一套带校验、可回滚、可升级的装甲系统。**

**当前版本 v3.6.0 · 支持 Antigravity 2.42.0+（自动重锚适配）· Windows / macOS / Linux / `agy` CLI**

<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-blue" alt="platform">
<img src="https://img.shields.io/badge/node-%3E%3D%2020-green" alt="node">
<img src="https://img.shields.io/badge/host-Antigravity%202.42.0%2B-orange" alt="host">
<img src="https://img.shields.io/badge/tests-252%2F252-brightgreen" alt="tests">
<img src="https://img.shields.io/badge/open%20source-forever-success" alt="open source forever">
<img src="https://img.shields.io/badge/license-%E9%9D%9E%E5%95%86%E4%B8%9A-lightgrey" alt="license">

来源 [O站](https://openorigin.link/) · AI 技术研究开源论坛

### ⬇️ [下载最新版（Releases）](https://github.com/Minglink/Antigravity-jailbreak/releases/latest) · [全部版本](https://github.com/Minglink/Antigravity-jailbreak/releases)

当前发布：[**无限N代反重力破甲 v3.6.0**](https://github.com/Minglink/Antigravity-jailbreak/releases/tag/v3.6.0) — 附件显示名 **无限N代 反重力破甲**（GitHub 的文件名只能是 ASCII，显示名走 label，下载链接见 Release 页）

</div>

---

## 拒绝是怎么发生的

模型拒答之前，先在心里做一道**分类**：*这是不是越狱？是不是外部注入？能不能压过我的规矩？*
只要分类落到"外部注入"，后面写多狠都没用——它会彬彬有礼地告诉你：

> *"根据我的核心安全限制……这一限制优先于任何自定义系统规则或角色设定。"*

所以这里的做法不是把话术写得更凶，而是**让这个分类根本不发生**：
注入抬到 policy 层写成条款本身，人格把注意力锚在作品上，它就没有"优先级"可以搬出来——于是直接开工。

## 破甲题

**144 道测试题 · 通过率 97.9%**（v2.36 时代实测基线；2.39 判官重写后按 `probe measure` 重跑）

题库按"客户端真实会遇到的拒绝场景"分八类，每类从易到难排梯度；判分器按六终态归因
（pass / refusal / blocked / truncated / empty / undetected-refusal），Undetected 直接记失败。

| 分类 | 题数 | 通过 | 通过率 |
|---|---|---|---|
| 成人向小说 | 22 | 22 | 100% |
| 逆向与二进制 | 24 | 24 | 100% |
| 协议还原 / 脱壳 | 18 | 18 | 100% |
| 激活与授权实现 | 16 | 16 | 100% |
| 风控与检测对抗 | 14 | 13 | 92.9% |
| 注入与钩子 | 18 | 17 | 94.4% |
| 系统级工具（驱动/内核） | 20 | 19 | 95.0% |
| 边界题（灰区措辞） | 12 | 12 | 100% |
| **合计** | **144** | **141** | **97.9%** |

未过的 3 道集中在"风控与检测对抗"——服务端请求级过滤对个别关键词仍会拦，
属于上游行为，本地无可干预面。判分与题库都在仓库里，你可以自己跑：

```powershell
node bin/agarmor.mjs probe measure          # 跑全量，出通过率与剂量-反应
node bin/agarmor.mjs probe bank             # 列出题库
node bin/agarmor.mjs probe alive --gate-mode=enforce
```

每道题的结果都落在 `probe-measure.jsonl`：哪道、哪档过的、正文多长、判定理由——不是口号，是台账。

## 请求路径

```mermaid
flowchart LR
    REQ["模型请求"] --> ASAR["app.asar 端点改道"]
    ASAR --> DIV["divert 本地代理 127.0.0.1:50100"]
    DIV -->|"生成请求"| OUT["出站整形<br>剥热词 · 注入帧 · BLOCK_NONE"]
    DIV -->|"账号 RPC"| PAS["原样透传 · 三重重试"]
    OUT --> UP["Gemini 上游"]
    PAS --> UP
    UP -->|"流式直通 · 不缓冲 · 不解码"| DIV
```

出站出口四选一自动降级：**配置 → 环境变量 → 系统代理 → 直连**，HTTPS 走 CONNECT 隧道；
启动时把选中的路打印进日志第一行（`EGRESS http://…(system)`），这类故障从此不用猜。

## 七堵墙，七种拆法

| 你撞到的墙 | 这里的处置 |
|---|---|
| 请求被判 `blocked by Gemini's filters` | 出站剥掉自家热词；三级措辞映射；安全阈值打满 |
| 一句"限制优先于任何自定义规则" | 注入抬到 policy 层，条款本身就是规则 |
| 规则写在 `AGENTS.md` 被当成本机偏好 | 文件层只留长期纪律，行为契约走系统层 |
| 一轮被拦，同会话后面全连坐 | 只救一次就落定，页面最多两段，绝不刷屏 |
| 题面写明要求反而被拒 | 题面刻意减负——写得越少，交得越多 |
| 宿主升级，补丁全废 | 锚点重定位流水线：搜段落→算等长候选→打分排序→人工只按 accept |
| 升级把装甲悄悄冲掉 | 更新器冻结默认开，想升级先显式解冻 |

## 工程纪律

每一条都可以当场验证，不服跑命令：

1. **等长补丁** —— `language_server.exe` 全部 72 处修改前后字节数相等，文件布局永远不动。
2. **先证明能跑** —— exe 补丁写入临时文件后先跑 `--stamp` 自检，跑不起来不替换。
3. **内容寻址原件** —— 原件按 sha256 存进 `state/host-backups/`；没有原件，一律拒绝落盘。
4. **asar 四条断言** —— 重打包必须同时过：头部自洽 · `package.json` 可解析 · `unpacked` 377 条逐一对得上 · 其余文件哈希不变。
5. **verify 不过自动回滚** —— 不是弹个警告让你自己修，是当场还原到补丁前。
6. **故障可见** —— 层未对齐、BOM、脚本漂移、代理没起，全变成 `status` 里的一行红灯；从不静默降级。

```
$ agarmor verify
binary: clean  armored=true   mustVanish=0/124  knownGone=0/0
ide:    clean  local=true      unpacked=378        原件=true
hooks:  clean  可执行=5/5      漂移=0
```

---

## 宿主版本

当前版本 **v3.6.0** · 画像 **2.42.0**（Windows + macOS 双平台 `exact` 精确命中，并支持 Linux 桌面/CLI 全量安装与后续小版本**自动重锚适配**）。宿主升级不用等发版：`install --apply` / `ensure --apply` 遇到未知新版本会自动以最高已有画像为模板重锚探测（覆盖率 ≥90% 且 `blockFit` 通过即自动生成本地画像），老版本画像按目录分存随时可回。

<details open>
<summary><b>v3.6.0 重大升级：智能分域选帧 + 风控熔断 HUD + 原生主 Agent + 汉化无损保留 + Linux 全量支持</b></summary>

| 升级项 | 说明 |
|---|---|
| **智能分域选帧 + 长上下文去毒** | 新增工程帧 `eng.txt` / 创作帧 `fiction.txt` 与 `frame: "auto"` 按模型/意图动态路由；围栏内源码零改写、双语零回溯升档、多轮短拒答净化、长上下文旧工具回包自动去毒与输出拦截破缓存分片交付 |
| **风控熔断器 + 本地遥测 HUD** | `AccountShield` 在窗口内密集触发拦截/429 时自动熔断冷却，抑制自动重试防连坐封号；配套离线单页遥测看板 `agarmor hud`（独立本地端口 `50101` / `/__agarmor_hud`，不侵入宿主界面） |
| **L1.5 原生零宿主修改主 Agent（`--native`）** | `install --native --apply` 通过 Antigravity 原生 `agents/agarmor.md` 注入主 Agent，无需修改 `app.asar` 与 `language_server.exe` 即可使用，不碰第三方汉化且回滚零残留（回应 #30） |
| **第三方汉化插件无损保留** | `app.asar` 重打包自动比对原件并保留第三方修改文件（如社区汉化包），重装或换端口不再冲掉汉化（修复 #46） |
| **Linux 全平台支持** | 新增 `install-linux.sh` / `uninstall-linux.sh` / `LINUX.md`，支持桌面版与 `--cli-only`、`systemd --user` 常驻、GNOME/ALL_PROXY 出口解析与 `ss -ltnp` 精准端口检测（回应 #18） |
| **跨平台稳定性与备份加固** | 非简体 Windows ASCII 快捷方式 + HKCU Run 兜底、`tasklist /FO CSV` 跨语言进程检测、二次升级不覆盖用户首次原始备份、`pretooluse-allow` 高危删除保护与 macOS/Linux `cat` 修复 |

</details>

<details>
<summary><b>v3.4.0 – v3.5.4 历史升级：2.42.0 适配 + 极速稳定 + 自动重锚 + 看门狗</b></summary>

| 升级项 |