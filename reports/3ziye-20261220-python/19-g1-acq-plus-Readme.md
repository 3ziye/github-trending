# 🚨【最新更新 · 2026-12-06】Ultra 开通方法已失效，请等待新的方案……

> [!CAUTION]
> ## ⛔ Ultra 开通方法已全部失效
>
> **本仓库此前公开的所有 Ultra（20TB / 30TB）开通方法目前均已失效，请勿再尝试！**
>
> - ❌ 请**不要**继续使用下方文档中的 Ultra 相关模块、模板与脚本，避免产生意外扣款或订阅异常
> - ⏳ **新的方案正在研究中，请耐心等待……**
> - 🐦 新方案上线会第一时间在官方推特 [`@zixunclub`](https://x.com/zixunclub) 同步，欢迎 **Star / Watch** 本仓库获取更新通知
>
> *以下为历史内容，仅供参考。*

---


# ⚡ 【新功能 · 2026-12-04 · `v11.1`】Pro 试用一键批量叠加（18 SKU 一次搞定）

> [!TIP]
> ## 🆕 v11.1：批量叠加模式
>
> **原来**：`g1stack.py` 只用 `g1.2tb.ai.subs_variant` 的 4 个 offer，逐个拉收银台，每次都要手动点。
>
> **现在**：新增 `--batch` 模式，**18 个候选 SKU 一次查询，全部 $0 免费 offer 塞进同一个 Play 收银台，点一次订阅全部叠上。**
>
> ### 新增候选 SKU 池（18 个，覆盖全网已知免费试用）
> `g1.2tb.ai.subs_variant` · `g1.2tb.ai.18months_eft` · `g1.2tb.ai.12months_eft` · `g1.2tb.ai.9months_eft` · `g1.2tb.ai.6months_eft` · `g1.2tb.ai.4months_eft` · `g1.2tb.ai.3months_eft` · `g1.2tb.ai.2months_eft` · `g1.2tb.ai.1month_eft` · `g1.5tb.ai.12months_eft` · `g1.5tb.ai.6months_eft` · `g1.30tb.ai.12months_eft` · `g1.play.2tb.ai` · `g1.play.2tb.ai.student` · `g1.play.ai` · `g1.ai.2tb.12months_eft` · `g1.ai.5tb.12months_eft` · `g1.gemini.2tb.12months_eft`
>
> ### 用法
> ```bash
> # 双击一键叠加（推荐）
> 04_Pro试用一键批量叠加.bat
>
> # 先扫描看看有哪些免费档（只看不买，零风险）
> 05_扫描全部免费试用SKU.bat
>
> # 命令行
> python g1stack.py --batch              # 批量叠加
> python g1stack.py --batch --dry        # 只扫描不下单
> python g1stack.py                      # 原来的逐个叠加模式（仍可用）
> ```
>
> ### 安全保证
> - 收银台只在应付金额 = **US$0.00** 时才自动点「订阅」，任何非零金额一律不点
> - 自动剔除 15 个月档（已知拉起会被 Play 拒绝）
> - 每个 SKU 只取一个最优 $0 offer，不重复

---

# 🔬 【重大更新 · 2026-12-04 · `v11.0`】SKU 全网深度研究报告 + 20 款 Android 新工具脚本上线！

> [!IMPORTANT]
> ## 🆕 2026-12-04 更新内容
>
> ### 📊 新增：全网 SKU 深度研究报告（[`docs/SKU-新发现-20261204.md`](docs/SKU-新发现-20261204.md)）
> 对 GitHub 全站 7+ 个参考仓库 + 设备端 Play Billing 进行了 **199 个 SKU 全量穷举实测**，核心发现：
> - ✅ **Mode 5 突破**：发现用 `CHARGE_FULL_PRICE`（mode 5）可以将免费叠出来的 Pro 折算升级 Ultra 20TB，**$99.99 换 191 天 Ultra 20TB（等效月费 $15.70，相当于原价 84% off）**——这是 Android 端目前唯一能低价拿到 Ultra 的方法！
> - ⚠️ **`g1.20tb` 和 `g1.30tb` 旧 SKU 已被 Google 下架**（分别在 11-26 和 11-22 下架），土区便宜价线已断
> - ⚠️ **`ip_83p` 折扣档不存在**——社区编造的，Play 服务端不认
> - ⚠️ **`ip_100p`（100% off）不存在**——1600 个候选两个号穷举全部 n=0
> - ✅ 发现 `.acq` 后缀不是必须的，不带 `.acq` 照样上架并返回 `introprice`
> - ✅ 发现 `g1.20tb.v2` 第二条定价线（US$99.99/月，与 `g1.play.20tb` 并列）
> - ✅ 发现 `g1.play.helium.student` 学生版 AI Plus 400GB 新 SKU
> - ✅ 黑五 5 折档：`g1.2tb.3months_ip_50p` / `g1.helium.3months_ip_50p` / `g1.helium.12months_ip_50p`
> - ❌ 拆穿 `thammynakisa/google-ultra-enhanced`「Ultra 30TB $0」假仓库——硬编码的 token 实际是 `g1.play.helium` 的 400GB AI Plus 免费 token
>
> ### 🛠️ 新增：20+ 款 Android 高级工具脚本（位于 [`android-mumu-scripts/`](android-mumu-scripts/)）
> | 文件 | 功能 |
> |---|---|
> | [`g1menu.py`](android-mumu-scripts/g1menu.py) + [`启动菜单.bat`](android-mumu-scripts/启动菜单.bat) | **全新 20 项交互式主菜单**（环境自检/查优惠/下单/叠时长/升 Ultra/手动操作/修复工具） |
> | [`ultra0_opt.py`](android-mumu-scripts/ultra0_opt.py) | **优化版核心库**：adb/frida 封装、PLAN_SPEC（208 个 SKU）、注入模板 |
> | [`g1sweep.py`](android-mumu-scripts/g1sweep.py) | 全量穷举 ~200 个候选 SKU，列出当前账号所有上架档与价格 |
> | [`g1scan_new.py`](android-mumu-scripts/g1scan_new.py) | 扫一批指定的新 SKU |
> | [`g1newdiff.py`](android-mumu-scripts/g1newdiff.py) | 扫全网抽出来的、PLAN_SPEC 里没有的 SKU |
> | [`g1ultra_hunt.py`](android-mumu-scripts/g1ultra_hunt.py) | 专扫 Ultra 的 `ip_` 折扣档（`--wide` 铺 1/6/12 个月） |
> | [`g1ipmatrix.py`](android-mumu-scripts/g1ipmatrix.py) | Ultra 基座 × 百分比(70p\~100p) × 周期 折扣矩阵 |
> | [`g1bfmatrix.py`](android-mumu-scripts/g1bfmatrix.py) | 低百分比档（40p\~69p，黑五那类）矩阵 |
> | [`g1aipro_matrix.py`](android-mumu-scripts/g1aipro_matrix.py) | AI Pro / AI Plus 家族 `ip_` 折扣矩阵 |
> | [`g1probe_upgrade.py`](android-mumu-scripts/g1probe_upgrade.py) | 用现有订阅逐个试「叠加升级」，记录哪些 SKU 能拉起收银台 |
> | [`g1v2proration.py`](android-mumu-scripts/g1v2proration.py) | 对指定 SKU 拉起 proration 升级，读出折算天数 |
> | [`g1stack.py`](android-mumu-scripts/g1stack.py) / [`g1stack2.py`](android-mumu-scripts/g1stack2.py) | 把 Pro 的四档免费 offer 依次叠满 |
> | [`g1region.py`](android-mumu-scripts/g1region.py) | 检测 / 切换 Play 计费区 |
> | [`g1_18m_ultra.py`](android-mumu-scripts/g1_18m_ultra.py) | 18 个月 Ultra 专项 |
> | [`g1_race.py`](android-mumu-scripts/g1_race.py) | 竞态条件测试 |
> | [`g1jio.py`](android-mumu-scripts/g1jio.py) | Jio 运营商通道 |
> | [`g1redeem.py`](android-mumu-scripts/g1redeem.py) | 兑换码工具 |
> | [`megacart.py`](android-mumu-scripts/megacart.py) | 批量购物车 |
> | [`plan_a.py`](android-mumu-scripts/plan_a.py) | 方案 A 自动化 |
> | [`token_buy.py`](android-mumu-scripts/token_buy.py) | Token 购买工具 |
> | [`gpt_promax.py`](android-mumu-scripts/gpt_promax.py) | GPT ProMax 工具 |
> | [`g1fake.js`](android-mumu-scripts/g1fake.js) / [`g1mismatch.js`](android-mumu-scripts/g1mismatch.js) | 实验脚本（订阅状态伪造 / token 跨 SKU 测试，结论见研究报告） |
>
> ### 📱 新增：辅助模块
> - [`android-mumu-scripts/modules/module_910.apk`](android-mumu-scripts/modules/module_910.apk) — 计费辅助模块
>
> ### 📖 新增文档
> - [`docs/SKU-新发现-20261204.md`](docs/SKU-新发现-20261204.md) — 全网 SKU 检索结果与深度分析（13 章完整研究报告）
> - [`docs/工具说明.md`](docs/工具说明.md) — 全部工具功能速查表
> - [`docs/说明-v11.txt`](docs/说明-v11.txt) — 小白教程（从零开始的完整操作指南）
>
> 🐦 **后续动态**：更多发掘