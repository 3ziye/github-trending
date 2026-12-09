# Middleware Component Lab

[![CI](https://github.com/mengxiangsama/middleware-component-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/mengxiangsama/middleware-component-lab/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**描述业务场景，让 Skill 直接给出对应的解决方案。** [middleware-solutions](#在-codex-项目中使用方案库-skill) 从[场景方案库](docs/scenarios/README.md)检索已收录的方案，说明推荐理由、替代方案、组件分工、接入步骤和实际验证范围。

内容围绕 **业务问题 → 解决方案 → 中间件 → 可运行示例 → 验证证据** 组织。先判断怎样解决问题，再选择所需组件；同一场景可以有多个方案，一个方案可以组合多个组件。

## 项目想做到什么程度

- **选得明白。** 先给有适用条件的推荐，再比较已有替代方案的前提、成本和取舍。信息不足时给有条件的建议，并指出影响选型的关键缺失条件。
- **接得进去。** 说明组件各自负责什么、数据怎样流转、在项目哪里接入，给出最小依赖、配置、代码位置和运行命令。
- **验得出来。** 对照业务前后状态给出成功标准和核对方法，说明重复执行、并发竞争、失败重试、补偿与恢复边界；每个方案分别链接版本、日期、环境和实际验证证据。

覆盖范围以场景页为准。没有匹配方案时明确说明库内缺口，已有方案不适用时说明原因；未验证候选记录在[待办](docs/scenarios/backlog.md)，不作为已验证方案提供。

## 比如：订单超时怎么设计？

可以在该仓库的 Codex 会话中调用 Skill：

```text
$middleware-solutions 订单超过 30 分钟未付款，怎样自动关闭并防止漏处理？
```

[未付款订单到期关单](docs/scenarios/order-unpaid-timeout.md)围绕这个问题比较以下路径：

| 方案 | 适用条件与组件分工 | 当前仓库证据 |
| --- | --- | --- |
| 定时扫描 + MySQL 8.0 条件关单 | 订单和库存同在 InnoDB，扫描找候选，短事务重验状态并归还多个 SKU | [已实测](labs/mysql-order-timeout/README.md)付款争锁与首项失败后整体回滚；非调度器联调 |
| 定时扫描 + PostgreSQL 条件关单 | 订单和库存同在 PostgreSQL、允许一定触发延迟时的起点；扫描器找候选，业务事务重新判断状态和到期时间，并处理库存归还 | PostgreSQL 扫描 SQL 与条件关单事务已独立实测；不等于真实调度器联调 |
| JetStream 到期唤醒 + MySQL 扫描兜底 | 已有 NATS：消息及时触发，扫描独立补漏，共用一套关单逻辑 | [真实组合实测](labs/nats-mysql-order-timeout/README.md)覆盖漏发、真实重投和 Broker 停机跨过到期点 |
| RocketMQ 延时消息 + MySQL 扫描兜底 | 已有 RocketMQ：消息到期唤醒，独立扫描补漏，共用幂等关单事务 | [真实组合实测](labs/rocketmq-mysql-order-timeout/README.md)覆盖延迟、重投和漏发；非云 ONS 联调 |

Skill 的回答应继续说明付款与关单竞争、重复触发和库存释放，链接可运行示例与核对方法，并指出迟到扣款、跨库库存等未覆盖边界。场景页还保留 JDK 进程内定时检查的独立实验及其重启丢任务等限制，不能将它单独当作可靠关单方案。

这里展示选型与回答方式。两种 Broker 的证据分别适用；本地组合验证不等于生产部署或真实支付验证。最新状态见[场景页](docs/scenarios/order-unpaid-timeout.md)与[维护记录](docs/maintenance-log.md)。

## 从哪里开始

| 你要做什么 | 入口 |
| --- | --- |
| 描述业务问题，寻找并比较方案 | 在本仓库使用 [middleware-solutions Skill](#在-codex-项目中使用方案库-skill)，或直接查[场景索引](docs/scenarios/README.md) |
| 已经选定组件，查看能力、接法和相关场景 | [组件目录](docs/components/README.md) |
| 查看示例运行记录及验证边界 | 场景页所链接的 labs 与[维护记录](docs/maintenance-log.md) |
| 查看尚未补齐的方案和联调缺口 | [场景待办](docs/scenarios/backlog.md) |
| 按业务方向逐步学习 | [学习路线](docs/learning-path.md) |

### 已收录的业务场景

| 业务问题 | 场景入口 |
| --- | --- |
| 未登录访问算几次，选多天时登录访问人数怎么算 | [首页访问量与登录人数](docs/scenarios/visit-pv-uv.md) |
| Redis 暂时不可用要重登吗，登录或退出报错能确认没执行吗 | [登录会话故障与恢复](docs/scenarios/login-session-availability.md) |
| 商品已下架，如何防止旧库存消息把页面改回可售 | [库存展示防乱序](docs/scenarios/stock-display-out-of-order.md) |
| 两人同时抢最后一件，怎样不超卖又不留半单 | [下单结算抢库存](docs/scenarios/checkout-stock-reservation.md) |
| 订单超过 30 分钟没付款，怎样关单并避免重复释放库存 | [未付款订单到期关单](docs/scenarios/order-unpaid-timeout.md) |
| 支付回调重复或金额冲突，怎样避免重复履约；App 支付串已生成但查单不存在怎么办 | [支付回调重复与冲突](docs/scenarios/payment-notify-idempotency.md) |
| 优惠后分次退商品，怎样不退超实付、也不差一分钱 | [部分退款金额与额度](docs/scenarios/partial-refund-budget.md) |
| 佣金结算通知重放，怎样不漏流水也不多转余额 | [佣金结算重放](docs/scenarios/commission-settlement-replay.md) |
| 购物车已满 100 元，为什么指定商品优惠券仍不能用 | [限品优惠券门槛](docs/scenarios/coupon-scoped-threshold.md) |
| 仓区配额更新失败怎样保留旧版，发布时怎样避免新旧混读 | [仓区配额热更新](docs/scenarios/warehouse-quota-reload.md) |
| 快递下单超时或同引用运单冲突，怎样查原单并避免误接受 | [快递下单结果未知](docs/scenarios/carrier-create-unknown.md) |
| 发货 Excel 的长订单号、行号和运单号怎样原样导入 | [发货文件导入](docs/scenarios/shipment-file-import.md) |
| 发货任务超时被接管，怎样挡住旧 Worker 的迟到回执 | [发货任务超时重领](docs/scenarios/shipment-task-lease-recovery.md) |
| 发货落库后怎样形成待发布事件，并核对事件件数 | [发货落库后发布事件](docs/scenarios/shipment-outbox-event.md) |

每个场景的已验证部分和未覆盖部分分别列在场景页。组件实验并不自动等于完整业务方案，也不自动成为 Skill 的场景检索入口。

## 在 Codex 项目中使用方案库 Skill

源文件为 [skills/middleware-solutions/SKILL.md](skills/middleware-solutions/SKILL.md)。如要让 Codex 在这份克隆中发现它，从仓库根把它放到项目级 Skill 目录（不会安装到所有项目）：

```sh
mkdir -p .agents/skills
ln -s ../../skills/middleware-solutions .agents/skills/middleware-solutions
```

只在目标不存在时建立链接，不覆盖已有目录或文件。链接存在时，从仓库更新代码便同步读取新的 Skill；如果你的文件系统不支持链接，可复制该 Skill 目录到同一项目位置，更新时手动同步源文件。把安装用的本地链接或副本留在本地，不需要提交。然后在该仓库的 Codex 会话中输入：

```text
$middleware-solutions 订单过了 30 分钟还没付款，怎样关单并避免重复释放库存？
```

也可不安装，直接打开 [场景索引](docs/scenarios/README.md)。目录校验、原生客户端发现和生成回答是三种不同的验收。可以按 [Skill 验收清单](skills/middleware-solutions/references/smoke-checks.md)自行复核；仓库验证不会安装或调用你的客户端。参阅 [OpenAI Skill 使用与项目目录](https://developers.openai.com/codex/skills)。

## 组件手册

[完整组件目录](docs/components/README.md)按类别列出分册和对应组件。

| 想查什么 | 分册与常见组件 |
| --- | --- |
| 应用模块、事件投递与对象映射 | [应用模块化](docs/components/application-modularity.md) · Spring Modulith、ArchUnit、MapStruct |
| 长连接、服务调用和进程间传输 | [网络编程](docs/components/network-programming.md) · Netty、gRPC、Aeron、Protocol Buffers |
| 消息发布、重试和重放 | [消息与事件流](docs/components/messaging.md) · RabbitMQ、RocketMQ、Kafka、Pulsar、Core NATS、NATS JetStream |
| 全文检索、缓存和分析 | [搜索与缓存](docs/components/search-cache.md) · Apache Lucene、Elasticsearch、Redis、Redisson、Lettuce、Memcached、ClickHouse |
| 定时、分片和补跑 | [任务调度](docs/components/scheduling.md) · XXL-JOB、PowerJob、Quartz、JobRunr、ElasticJob、DolphinScheduler |
| 数据库连接、读写和事务通知 | [数据库连接