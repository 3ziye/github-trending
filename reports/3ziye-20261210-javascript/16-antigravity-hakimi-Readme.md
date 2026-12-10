# antigravity-hakimi (`哈基米.app`)

> 面向 **macOS Apple Silicon (ARM64)**，直接从官方更新源拉取并验签最新版 Antigravity（无需预先安装原版，也可离线基于本地只读 `/Applications/Antigravity.app`）构建独立增强版桌面客户端 **`/Applications/哈基米.app`**。与官方客户端共享 Google 登录态、历史对话与设置，同时严格保持官方 `/Applications/Antigravity.app`（及 `.orig`）只读不改。

---

## 核心特性

1. **账号地区 / Free-tier 自适应解锁与版本同步检测**
   - [`meter-region-unlock.js`](payload/dist/meter-region-unlock.js) 动态解析 `language_server` Mach-O Go `.gopclntab` 符号表与 `authclient.ValidateAndOnboardAccount` 指令特征，自动定位 `"free-tier"` 限制分支并写入无条件跳转，不依赖写死 SHA-256 或固定偏移。
   - **`agy` CLI 地区解锁（macOS ARM64 & Linux `x86-64` / `arm64`）**：[`meter-cli-unlock.js`](payload/dist/meter-cli-unlock.js) 与独立 Python 版 [`unlock/agy-cli/agy-patch.py`](unlock/agy-cli/agy-patch.py) 支持在 macOS 和 Linux（兼容 ELF64 PIE `.rela.dyn`）上对本机 `agy` CLI 二进制执行自适应地区解锁。
   - **Google Antigravity VSCode 扩展地区解锁**：[`scripts/vscode-unlock.js`](scripts/vscode-unlock.js) 独立适配扩展实际启动的 `~/.gemini/bin/agy --hub` 后端，支持 macOS ARM64 与 Linux `x86-64` / `arm64`，提供 `npm run unlock:vscode`，不接入桌面端构建链路。
   - **语义化版本同步检测**：比对只读官方 `/Applications/Antigravity.app` 与 `/Applications/哈基米.app` 的 `CFBundleShortVersionString`，仅当官方版本**高于**哈基米版本时弹出同步提示；当哈基米通过内置升级超前于本地只读官方版时自动放行。

2. **双源静默自动升级与一键原子冷替换**
   - **官方反重力 + 哈基米本体双源追新**：直接读取 `app-update.yml` 拉取官方最新 `latest-arm64-mac.yml`（兼容仅含 `version` 的极简清单，仅哈基米升级需要底包时自动去 `x-app-version` 重拉完整清单）与 `Antigravity.zip`（校验 `SHA-512` 与 Google LLC Developer ID 代码签名）；同时通过公开 `github.com` Web 端点（`commits/main.atom` + Git Smart HTTP `info/refs` 兜底与轻量 `compare/*.patch` 祖先探测，零 `api.github.com` 调用，避免共享出口 IP 限流）追踪 `cli117/antigravity-hakimi` 的 `main` 提交，基于包内 `hakimi-build-meta.json` 仅在 `ahead` 时触发，避免误降级本地开发版。后台通过 Electron 内置 Node（`ELECTRON_RUN_AS_NODE=1`）完成构建，不依赖本地仓库路径、`git` 或系统 `node`。
   - **仅验证成功才提示**：检测到上游更新后在独立沙盒静默执行全套构建与校验（`region-unlock` + `pack-hakimi-asar` + `ElectronAsarIntegrity` SHA-256 + 自定义图标沿用 + `codesign --verify --strict`）。**只有全部通过**，顶栏才会亮起「重启更新」提示；点击后由零外部依赖的脱离式冷替换进程 [`hakimi-upgrade-helper.js`](payload/dist/hakimi-upgrade-helper.js) 完成零存活退出屏障、`SingletonLock` 清理、同盘 APFS 原子替换（失败通过 `.prev` 自动回滚）与干净环境重启。
   - **失败静默隔离与原生更新器接管**：若官方新版本导致补丁不兼容，顶栏保持安静且不影响当前版本，仅在「设置」面板更新卡片记录具体失败阶段诊断，并跳过该不兼容版本直到哈基米 `main` 有新提交再重试（期间若 `main` 领先仍可回退执行仅哈基米升级）。同时在模块边界包装接管原生 `dist/updater.js`，禁用必然验签失败的 Squirrel.Mac，消除原版更新按钮闪现消失问题。
   - **严格磁盘防囤积**：官方干净 `Antigravity.zip` 仅维护单槽位缓存（对应当前已安装版本，并避免与 `~/Library/Caches/com.google.antigravity/` 重复留存），哈基米源码 tarball 与失败沙盒用完即删，`.prev` 替换成功后立刻清理，启动时自动执行 Orphan GC 清扫异常中断残留。仅限 macOS 本机窗口，Remote SSH 窗口自动隐藏。

3. **macOS 钥匙串多账号冷切换**
   - 入口位于左下角模型额度卡片标题栏人像图标（停留在未登录页且已有备份账号时，左下角自动浮现快捷切回胶囊；「配置」页同步提供管理卡片），支持保存/更新账号快照、自动同步活动账号最新订阅档位（含 `Google AI Ultra 5x` / `20x` 区分）、行内编辑备注名、添加新账号（不吊销原号 Refresh Token）与两步删除 Vault 备份。
   - **外部接力全冷停换盘**：切换时由零外部依赖的脱离式子进程 [`meter-account-cold-helper.js`](payload/dist/meter-account-cold-helper.js) 等待 `哈基米.app`、`language_server` 与 sidecars 全部归零并清理残留 `SingletonLock`，再执行原子换盘与干净环境变量重启（`open -n`），避免运行中热切导致的内存旧状态残留。
   - **防串号、防误覆盖与零明文落盘**：凭据严格存放于 macOS 系统钥匙串（活动槽位 `("gemini", "antigravity")` ↔ Vault `antigravity-hakimi-accounts`），写入走 `/usr/bin/security -i` stdin 管道，状态刷新仅用不带 `-w` 的元数据探测；写入与匹配以钥匙串凭据内嵌身份为准，检测到当前会话与钥匙串凭据不一致时主动告警并阻止误覆盖他人 Vault 或档位。切换时拦截运行中的 `agy` CLI，清理 `credential-user-scope`、降级 Token 文件与缓存 Mendel 开关，并按账号还原 `agy.onboarding.lastLoginUsername` / `lastLoginIsGcpTos` 以免重复弹出引导确认窗，同时保留 `installation_id` 与共享历史对话。
   - **Remote SSH 远端只读选号冷切**：在 Remote SSH 窗口中支持直接选用本机 macOS 钥匙串 Vault 内已保存的账号（隐藏并拦截保存/新增/改名/删除等本地 Vault 变更操作；远端未登录时同样在左下角浮现快捷切入胶囊）。确认后通过一次性内存凭据经 SSH stdin 在停服后以 `0600` 原子写入远端 `~/.gemini/jetski-standalone-oauth-token`、清理远端 `credential-user-scope` / `antigravity-keyring-unavailable`、同步本机 `app_storage.ssh-<hostId>.json` 引导状态并自动重启远端 `language_server` 原地重连（远端运行 `agy` CLI 时自动拦截不中断旧服务，本机桌面端登录态不受影响）。

4. **左下角模型额度卡片、模型显示管理、Effort 速切与自定义快捷键**
   - 独立停靠于左侧栏底部「设置」上方（侧栏收起或手动最小化时自动缩为双/单同心圆环状态点），实时展示当前模型本周额度与可折叠的 5 小时额度，支持一键切换「已用 / 剩余」口径并在每轮对话结束后自动刷新（10 分钟冷却防抖）。
   - 卡片内置当前模型 **Effort 思考档位**速切步进按钮，并配备二级快捷键浮层，支持录制全局组合键以直达指定模型/档位、上下切换模型或调整 Effort。
   - **原生模型列表显示 / 隐藏**：在原生模型下拉框标题栏注入齿轮按钮进入 `Show / Hide` 编辑态，可按模型开关隐藏不常用项（当前激活模型锁定不可隐藏，支持 `Show all` 一键恢复并自动折叠空分组与重复分隔线）；隐藏名单全局跨重启持久化，同步从 `modelNext` / `modelPrev` 快捷键循环中过滤，已绑定的直达模型预设仍保留可用。
   - **拼车本机周期占比（默认关闭）**：在「配置」页折叠卡片「🚗 拼车本机占比」按需开启（实时生效，无需重启）。开启后按账号与配额池自动追踪主周期（`weekly` 等非 `5h` 窗口），在自然到期、官方 `resetTime` 跳变（>10 分钟）或突发回满（残量回弹 ≥10%）时自动清零重计；自动归因本机活跃期间的额度降幅并排除其他设备消耗，支持直填占比校准或单人一键校准、可配置预警阈值（默认 50%）与极简百分比一键复制，并在左下角额度卡片展示原生扁平占比行、在 Token 面板顶部展示账号总用量与本机占比叠加进度条。仅限本机窗口，Remote SSH 窗口自动隐藏。

5. **实时上下文监控、缓存命中率告警与纯 Token 历史看板**
   - 顶栏悬浮胶囊（Context Meter）实时展示当前会话上下文 Token 占用进度、输入/输出速率（`tok/s`）、上下文缓存命中率，以及 8 类失败原因自动分类诊断。
   - 顶栏内置纯图标 `/compact` 快捷压缩按钮；缓存命中率智能区分新会话首轮冷启动与多轮缓存失效（琥珀色/红色告警与悬停构成气泡），并在会话详情提供四维缓存速览卡片。
   - 历史看板统计桌面端、CLI 与已同步的 Remote SSH 远端主机纯 Token 消耗（输入 / 输出 / 缓存读取），提供按需惰性渲染的日/周/月/年/累计热力图、来源筛选（全部 / 桌面端 / CLI / SSH）、按模型与档位分组的输出速率中位数对比，以及订阅套餐（按 `userTier.id` 区分 `Google AI Ultra 5x` 与 `20x`）与 Prompt / Flow 额度池详情；支持归档元数据缓存（60s TTL）、远端只读按天聚合缓存（`~/.gemini/antigravity/remote_token_usage_v1.json`，不污染本机 `br