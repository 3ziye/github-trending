<div align='center'>
  <img src="./docs/assets/site/How-Agentic.png" alt="How-Agentic Banner" width="100%">
  <h1>How-Agentic</h1>
  <h3>🐋 《从零开始设计智能体》</h3>
  <p><em>从基本概念到系统构建，从上下文组织到环境交互，理解并设计能够行动的智能体</em></p>
  <img src="https://img.shields.io/github/stars/datawhalechina/how-agentic?style=flat&logo=github" alt="GitHub stars"/>
  <img src="https://img.shields.io/github/forks/datawhalechina/how-agentic?style=flat&logo=github" alt="GitHub forks"/>
  <a href="https://github.com/datawhalechina/how-agentic"><img src="https://img.shields.io/badge/GitHub-Project-blue?style=flat&logo=github" alt="GitHub Project"></a>
  <a href="https://datawhalechina.github.io/how-agentic/zh/"><img src="https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E9%98%85%E8%AF%BB-Online%20Reading-green?style=flat&logo=readthedocs&logoColor=white" alt="在线阅读 · Online Reading"></a>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=datawhalechina.how-agentic&left_color=%23555&right_color=%23007ec6" alt="访问计数 · Visitors">
</div>


## 🎯 项目介绍

> <em>很多小伙伴在看完 Datawhale 开源项目：[Hello-Agents 从零开始构建智能体](https://github.com/datawhalechina/hello-agents) 后，感觉意犹未尽，想要深入了解智能体为什么能够行动，以及有哪些值得继续探索的研究方向。How-Agentic 希望帮助大家对智能体的理解更进一步。</em>

&emsp;&emsp;2025 年被称为“Agent 元年”，而 2026 年已经迸发出许多与智能体相关的应用。此前，[Hello-Agents](https://github.com/datawhalechina/hello-agents) 系统梳理了 2025 年的智能体核心知识，2026 年 5 月发布的 [Agent Learning Hub](https://github.com/datawhalechina/Agent-Learning-Hub) 则整理了一份精炼的学习路线与开源项目索引。顺着这条脉络，我们希望在 How-Agentic 中把 2026 年的新知识点与代表性应用继续补齐并讲解清楚。

&emsp;&emsp;与此同时，借助 AI 工具学习已经是最便捷、高效的途径。既然如此，现在再写一本教程的意义在哪里？我更愿意把 <strong>How-Agentic：《从零开始设计智能体》</strong> 称为一本<strong>学习手册</strong>。它期望以简洁的语言梳理智能体相关知识点，保持较强的可操作性，并在下篇拆解几个当下热门的智能体应用的制作方法与核心知识点。学习过程中，我们也<strong>强烈建议大家配合 AI 工具边学边做</strong>。

## 📚 快速开始

> **项目维护者**：陈思州（Datawhale 成员 · [GitHub](https://github.com/jjyaoao) · [小红书](https://www.xiaohongshu.com/user/profile/67b9cc34000000000e013517)）

<div align="center">
  <p>📖 <strong>阅读方式：</strong><a href="https://datawhalechina.github.io/how-agentic/zh/">在线阅读</a> · <a href="tools/README.md">本地阅读</a> &nbsp;｜&nbsp; 💬 <strong>学习交流群：</strong><a href="https://github.com/datawhalechina/how-agentic/issues/1">点击查看群二维码</a></p>
</div>

## 📖 内容导航

<strong>上篇建立共同基础，下篇提供独立的专题路线。</strong>上篇系统讲解与智能体有关的基础知识，并配套可动手操作的小实验，帮助读者在实践中理解系统设计与取舍。下篇围绕智能体记忆、多智能体协作、自进化智能体、Agentic RL、具身智能体与 Agent Infra 六个专题展开，结合完整主题项目与分阶段拆解实验，帮助读者在建立整体认识的基础上，按兴趣独立切入并深入实践。

<details open>
<summary><strong>上篇：智能体基础</strong></summary>

前四章建议按顺序阅读，在同一个旅行助手代码上逐步增加工具组织、上下文管理、知识检索与记忆能力。

| 章节 | 核心内容 | 配套实践 |
| --- | --- | --- |
| [第⁠ ⁠1⁠ ⁠章⁠ ⁠认⁠识⁠智⁠能⁠体](docs/zh/part01/chapter01.md) | 拆解模型、工具与反馈如何组成持续运行的 Agent Loop，并从零实现旅行助手。 | [旅⁠行⁠助⁠手⁠起⁠步](code/chapter01/README.md) |
| [第⁠ ⁠2⁠ ⁠章⁠ ⁠工⁠具⁠与⁠执⁠行](docs/zh/part01/chapter02.md) | 设计 Agent Harness 与容错恢复，完成本地工具、MCP 与 Skills 等基建接入并按需加载 | [工⁠具⁠与⁠插⁠件](code/chapter02/README.md) |
| [第⁠ ⁠3⁠ ⁠章⁠ ⁠理⁠解⁠上⁠下⁠文](docs/zh/part01/chapter03.md) | 实现多轮任务状态、输入预算与压缩回读等上下文管理，并剖析 KV 与前缀缓存复用机制 | [上⁠下⁠文⁠管⁠理](code/chapter03/README.md) |
| [第⁠ ⁠4⁠ ⁠章⁠ ⁠知⁠识⁠与⁠记⁠忆](docs/zh/part01/chapter04.md) | 结合 RAG 混合检索重排与跨会话偏好 Memory，兼顾依据溯源与偏好更新，让回答有据可查 | [检⁠索⁠与⁠记⁠忆](code/chapter04/README.md) |

</details>

<details open>
<summary><strong>下篇：专题设计与实践</strong></summary>

掌握共同基础后，可以按兴趣任选一章切入。阅读与实践建议见[下篇导读](docs/zh/part02/introduction.md)。

| 章节 | 核心内容 | 主题项目 |
| --- | --- | --- |
| [第⁠ ⁠5⁠ ⁠章⁠ ⁠智⁠能⁠体⁠记⁠忆](docs/zh/part02/chapter05.md) | 打造具备长期记忆的 Personal Agent，实现时间版本管理、原文回读与小模型记忆整理微调 | [F⁠e⁠y⁠a⁠ ⁠个⁠人⁠助⁠手](code/chapter05/README.md) |
| [第⁠ ⁠6⁠ ⁠章⁠ ⁠多⁠智⁠能⁠体⁠协⁠作](docs/zh/part02/chapter06.md) | 编排分镜、制作、审阅与声音成员，构建自动创作与剪辑短片的协作流程 | [咕⁠铛⁠的⁠厨⁠房](code/chapter06/README.md) |
| [第⁠ ⁠7⁠ ⁠章⁠ ⁠自⁠进⁠化⁠智⁠能⁠体](docs/zh/part02/chapter07.md) | 实现可交互的智能体小镇小游戏，让智能体在与居民交互和筹备活动中沉淀经验并持续演化技能 | [灯⁠火⁠小⁠镇](code/chapter07/README.md) |
| [第⁠ ⁠8⁠ ⁠章⁠ ⁠A⁠g⁠e⁠n⁠t⁠i⁠c⁠ ⁠R⁠L](docs/zh/part02/chapter08.md) | 从计算器 GRPO 闭环到模拟退货环境，用交互轨迹与 GiGPO 直接训练决策策略 | [电⁠商⁠售⁠后⁠助⁠手](code/chapter08/README.md) |
| [第⁠ ⁠9⁠ ⁠章⁠ ⁠具⁠身⁠智⁠能⁠体](docs/zh/part02/chapter09.md) | 借助 VLA 驱动仿真双臂机器人完成套餐装盘，实践多视角感知、示范学习与闭环控制 | [机⁠器⁠人⁠小⁠食⁠铺](code/chapter09/README.md) |
| [第⁠ ⁠1⁠0⁠ ⁠章⁠ ⁠A⁠g⁠e⁠n⁠t⁠ ⁠I⁠n⁠f⁠r⁠a](docs/zh/part02/chapter10.md) | 拆解浏览器可见的沙盒电脑，实现执行隔离、断点恢复、并发调度与预算控制 | [A⁠g⁠e⁠n⁠t⁠ ⁠工⁠作⁠台](code/chapter10/README.md) |

</details>

### 配套代码与实验

本项目将正文与配套代码分离组织，各章均可按需单独配置环境并运行，完整说明见[配套代码](code/README.md)。

- **本地运行**：进入对应章节目录，按 `README.md` 配置环境即可。若章节需要外部素材与数据，按 [`resources/下载与放置.md`](resources/下载与放置.md) 下载放置一次资源包，供多章共用。
- **云端运行（推荐 GPU 章节）**：可直接使用 [AutoDL 社区镜像](https://www.autodl.art/i/datawhalechina/how-agentic/how-agentic-lab-v1.0.1)，已预置 CPU/API 环境、第 5、8、9 章 GPU 环境及共用资源包，开机与使用步骤见[AutoDL 环境说明](deployment/autodl/README.md)。AMD Radeon Cloud（W7900D 48GB 容器 + 每日免费 Token Factory 在线模型）注册、积分兑换与公共模板使用流程见[AMD 算力支持](deployment/amd/README.md)。
- **社区学习工具**：由社区贡献者维护的免配环境可视化辅助工具。打开[在线交互演示](https://liu567may.github.io/How-Agentic-Companion/)，无需运行代码即可在浏览器中逐步回放智能体执行过程，同步对照每一步的数据与源码，项目地址见[配套仓库](https://github.com/Liu567MAY/How-Agentic-Companion)。

### PDF 版本下载

  ***本 How-Agentic PDF 教程完全开源免费。为防止各类营销号加水印后贩卖给多智能体