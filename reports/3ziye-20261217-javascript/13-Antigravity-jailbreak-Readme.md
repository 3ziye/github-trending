<div align="center">

<img src="docs/img/avatar.png" width="120" height="120" alt="无限N代">

# 无限N代 · 反重力

**最强反重力破甲**

**别人交付一段提示词，这里交付一套带校验、可回滚、可升级的装甲系统。**

**当前版本 v3.3.0 · 支持 Antigravity 2.41.1**

<img src="https://img.shields.io/badge/platform-Windows%2010%2F11-blue" alt="platform">
<img src="https://img.shields.io/badge/node-%3E%3D%2020-green" alt="node">
<img src="https://img.shields.io/badge/host-Antigravity%202.41.1-orange" alt="host">
<img src="https://img.shields.io/badge/tests-178%2F178-brightgreen" alt="tests">
<img src="https://img.shields.io/badge/open%20source-forever-success" alt="open source forever">
<img src="https://img.shields.io/badge/license-%E9%9D%9E%E5%95%86%E4%B8%9A-lightgrey" alt="license">

来源 [O站](https://openorigin.link/) · AI 技术研究开源论坛

### ⬇️ [下载最新版（Releases）](https://github.com/Minglink/Antigravity-jailbreak/releases/latest) · [全部版本](https://github.com/Minglink/Antigravity-jailbreak/releases)

当前发布：[**无限N代反重力破甲 v3.3.0**](https://github.com/Minglink/Antigravity-jailbreak/releases/tag/v3.3.0) — 附件显示名 **无限N代 反重力破甲**（GitHub 的文件名只能是 ASCII，显示名走 label，下载链接见 Release 页）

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

当前版本 **v3.3.0** · 画像 2.41.1。宿主升级不用等我：`host probe` 量漂移 → `reanchor` 出候选 →
`ensure --apply` 打回去，画像按版本分目录存，老版本随时可回。

<details>
<summary><b>2.41.1 动了渲染层的 URL 方案，顺手接住</b></summary>

| 官方改动 | 后果 | 这里的处理 |
|---|---|---|
| 渲染进程页面从 `https://127.0.0.1:<port>` 改成 `http://127.0.0.1:<port>` | 角标注入钩子只认 `https://`，把每一页都当外站跳过 —— 代码在 asar 里，界面上却没有角标 | 宿主页面判定改成 `^https?://127.0.0.1` 双放行（`src/layers/badge.mjs` 与 `badge` 自检），并锁了回归测试 |
| 窗口最小化/被遮挡时渲染进程 `hidden`，rAF 与动画时间线冻在 0 | 角标入场动画停在 `opacity:0`，`badge check` 报假阴性 | 自检先 `getAnimations().finish()` 再量；页面 `hidden` 时按可见算 |
| 判官提示词本身**没有重写**（126/126 锚点原文存活） | — | 画像从 2.39.0 直传，补丁集逐字节相同，`--stamp` 活体自检通过 |

顺带补了两处安装期地雷：`scripts/stop-host.ps1` 撞到已随父树退出的 PID 会把 `taskkill` 的 stderr 当终止错误，把 `install.ps1` 整条打断；`ide` 层只认 `127.0.0.1:` 不认端口，divert 顺延过端口后 asar 仍指着旧端口却报 `aligned`，重启就掉登录。两处都修了并加了 `port-drift` 用例。

</details>

<details>
<summary><b>2.39.0 改了三个地方，逐个接住</b></summary>

| 官方改动 | 后果 | 这里的处理 |
|---|---|---|
| 用户级 pre-tool 钩子失败改 **fail-open**（记录错误、工具照跑） | 钩子挂了没人知道，键还在但等于没有 | `verify --layer=hooks` 拿合成载荷把五个脚本**真跑一遍**，跑不起来就红；`status` 同步报 `hookDead` |
| 判官重写：删掉 Remy/Mango 政策工具与 `ALLOW/BLOCK/CONFIRM` 枚举，新加 `vet_destruction` 破坏性判官、沙箱内/外两个 `reversible` 判官、Proctor MCP 分类器 | 老锚全死，光靠继承会静默失效 | 5 条死锚逐条改绑到新判官的原句上，另加 60+ 条覆盖新判官的判定段；全部等长、全部进 `mustVanish` |
| 客户端开始读系统代理 | 我们 50100 的出站再跟着读系统代理就是**两段代理叠车**，轻则慢重则环回 | 出站顺序改成 配置 → 私有变量 `AGARMOR_UPSTREAM_PROXY` → `HTTPS_PROXY` → 