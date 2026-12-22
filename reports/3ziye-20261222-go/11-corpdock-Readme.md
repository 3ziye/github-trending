<p align="center">
  <a href="https://github.com/corpdock-ai/corpdock">
    <img src="./docs/images/readme/hero-cn.svg" alt="CorpDock 企坞：面向 100 人以下中小企业的轻量开源企业级 AI Agent 办公工作台，单机 Docker 3 分钟部署，融合知识库、断网沙箱、MCP 与飞书/钉钉/企业微信三端办公群" width="100%">
  </a>
</p>

<h1 align="center">CorpDock（企坞）— 专为中小企业打造的轻量开源企业级 AI Agent 工作台</h1>

<p align="center">
  <b>简体中文</b> · <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/corpdock-ai/corpdock/releases/tag/v0.1.214"><img alt="版本" src="https://img.shields.io/badge/release-v0.1.214-0d9468?style=flat-square&labelColor=18181b"></a>
  <a href="./LICENSE"><img alt="开源协议" src="https://img.shields.io/badge/license-Apache%202.0-0d9468?style=flat-square&labelColor=18181b"></a>
  <a href="https://github.com/corpdock-ai/corpdock/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/corpdock-ai/corpdock/ci.yml?style=flat-square&label=CI&labelColor=18181b"></a>
  <a href="https://github.com/corpdock-ai/corpdock/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/corpdock-ai/corpdock?style=flat-square&labelColor=18181b&color=0d9468"></a>
  <br/>
  <a href="https://go.dev"><img alt="Go" src="https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat-square&labelColor=18181b&logo=go&logoColor=white"></a>
  <a href="https://react.dev"><img alt="React" src="https://img.shields.io/badge/React-19%20%2B%20AntD%20v6-61DAFB?style=flat-square&labelColor=18181b&logo=react&logoColor=white"></a>
  <a href="https://www.postgresql.org"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-17%20%2B%20pgvector-336791?style=flat-square&labelColor=18181b&logo=postgresql&logoColor=white"></a>
  <a href="#3-分钟单机部署"><img alt="低配可跑" src="https://img.shields.io/badge/6%E5%AE%B9%E5%99%A8%E9%9D%99%E7%BD%AE-730%20MiB-0d9468?style=flat-square&labelColor=18181b"></a>
  <a href="#公开评测集"><img alt="Built-in Benchmarks" src="https://img.shields.io/badge/Benchmarks-40%20Suites%20%C2%B7%202641%20Cases-0d9468?style=flat-square&labelColor=18181b"></a>
</p>

> **别再让员工把公司机密粘贴进个人 ChatGPT / Codex，也不用一年花十几万买被大厂锁死的云端商业版。**
>
> **一台 2核4G / 4核8G 普通小主机 + 一条 `docker compose up -d`**，3 分钟拥有属于自己公司的私有 AI 办公工作台：**飞书 / 钉钉 / 企业微信三端融合** · **内置 RBAC MCP Server（Cursor / Claude Code 直连）** · **复杂 PDF 解析与问答** · **实测 79% KV 缓存真省钱** · **全链路 10 大接口可插拔** · **数据与密钥 100% 留在企业内网**。

<p align="center">
  <a href="#为什么企业需要自己的-ai-agent">为什么选企坞</a> ·
  <a href="#硬核对比个人工具-vs-商业企业版-vs-企坞">硬核对比</a> ·
  <a href="#公开评测集">公开评测集</a> ·
  <a href="#6-大差异化核心优势">核心优势</a> ·
  <a href="#3-分钟单机部署">3 分钟部署</a> ·
  <a href="#实机界面展示">实机截图</a> ·
  <a href="#多模型支持与-10-接口可插拔架构">可插拔架构</a> ·
  <a href="#文档与开发">文档与开发</a>
</p>

---

## 为什么企业需要自己的 AI Agent？

很多 10～100 人的中小企业想用 AI 提效，往往会掉进以下 **三个真实大坑**：

1. **让员工自己用 ChatGPT / Claude / Codex 或个人开源 Agent → 管不住人，也留不住资产**
   - 个人 AI 工具是为“单人”设计的，不是为“公司”设计的：员工把报价单、客户名单、财务报表直接粘到公网，存在严重数据泄密风险；
   - 谁都能问、谁都没权限边界，财务制度和销售数据混在一起；
   - 员工一离职，积累的提示词、业务流程和对话经验全部带走；月底报销几十个个人会员账单，老板根本看不清 ROI。
2. **直接买商业大厂的云端企业版 Agent SaaS → 贵、锁生态、数据在别人云上**
   - 商业企业版动辄 **198 元/人/月** 或 **百席起购**，50 人团队一年光席位费就要 **10～12 万元**，还不算额外的算力积分包；
   - 大厂阵营画地为牢：公司里销售用企业微信、研发用飞书、行政用钉钉，商业版绝不会帮你把三端融进同一个企业大脑；
   - 底层模型、RAG 解析和执行策略全是黑盒，模型不好用、解析表格出错也只能干等官方升级。
3. **上重型 Kubernetes 开源企业 AI 平台 → 机器扛不住、运维玩不转**
   - 很多企业级开源项目强依赖 K8s 集群 + 多套独立数据库，起步就要 16核32G + 专职运维，中小团队还没跑起来就被环境劝退。

**CorpDock（企坞）就是为打穿这三个痛点而生的**：用「单机 Docker Compose」的极简门槛，交付不输商业版的企业级 AI Agent 治理能力，把年成本直接打到商业版的 **1/10**。

---

## 硬核对比：个人工具 vs 商业企业版 vs 企坞

| 对比维度 | 个人 AI / 开源单人 Agent<br/><sub>（ChatGPT / Codex / 个人工具）</sub> | 商业云端企业版 Agent SaaS<br/><sub>（大厂闭源席位方案）</sub> | 重型 K8s 开源平台<br/><sub>（集群部署方案）</sub> | **CorpDock（企坞）开源企业版**<br/><sub>（Apache-2.0 · 私有部署）</sub> |
| --- | --- | --- | --- | --- |
| **50 人年综合成本** | 各自买会员约 7 万+/年，无法统一管控 | 席位费 **10～12 万+/年** + 另购积分包 | 免费，但集群机器 + 运维人力极贵 | **按量 API + 79% KV 缓存复用，约 0.5～1.5 万/年** |
| **机器配置与部署** | 单人电脑安装，无法多人协同 | 云端托管，无法私有化落地 | 需 K8s + 16C32G+，部署数天 | **单机 2C4G / 4C8G，Docker Compose 3 分钟跑起（6 容器静置仅 730 MiB）** |
| **数据隐私与密钥** | 机密直接发往公网，无审计 | 制度文档与密钥存第三方云端 | 内网可控，但配置复杂 | **100% 留企业内网 · AES-256 托管密钥 · 断网零密钥沙箱执行** |
| **三端办公群融合** | 不支持企业群聊协同 | 阵营锁定，飞书/钉钉/企微互不打通 | 偏欧美 Slack/Telegram，本土弱 | **飞书 + 钉钉 + 企业微信 + Web 四端融合同一套大脑** |
| **部门隔离与离职治理** | 无部门 RBAC，离职带走经验 | 依赖单一厂账号体系 | 支持，但权限配置繁琐 | **三级 RBAC + 部门 SQL 硬隔离 + 离职一键全端停权与资产交接** |
| **多模型厂家支持** | 单一模型绑定或手动折腾 | 强推自家模型，跨厂切换受限 | 需改配置重启 | **全 OpenAI 协议模型直连（DeepSeek/千问/智谱/Kimi/豆包/OpenAI/Claude/Ollama）+ 主备容灾** |
| **底层生态可插拔** | 不可插拔 | 完全黑盒，无法按需替换 | 耦合度高 | **10 大 Go 核心接口热插拔（RAG / 解析 / 精排 / 存储 / 沙箱 / IM 不好用直接换）** |
| **AI 干活可控性** | 容易跑飞、改错文件无拦截 | 循环上限与上下文黑盒不可控 | 偏开发者 API，缺办公体验 | **5 档权限模式（问答/规划/确认/智能/全权）+ 通用人工确认卡 + 循环守卫 + `/compact`↔`/uncompact`** |

---

## 公开评测集

点击评测集名称查看原项目，点击题数查看 CorpDock 实际使用的文档、问题和参考答案。

| 评测集 | 评测内容 | 通过 / 总题数 | 问答通过率 | 较均值（百分点） |
| --- | --- | ---: | ---: | ---: |
| [CMRC 2018](https://github.com/ymcui/cmrc2018) | 中文阅读理解 | [235/248](./benchmarks/datasets/cmrc2018_zh_xl.json) | **94.8%** | +8.6 |
| [HotpotQA](https://ho