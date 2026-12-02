# Middleware Component Lab

[![CI](https://github.com/mengxiangsama/middleware-component-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/mengxiangsama/middleware-component-lab/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

本仓库按组件介绍用途、适用场景、接入方法和常见搭配。组合用法从实际问题出发，写清组件分工、数据怎么走，以及如何验证结果。

## 从哪里开始

| 你想了解什么 | 入口 |
| --- | --- |
| 某个组件能做什么、怎么接、能和谁搭配 | [组件目录](docs/components/README.md) |
| 手头的问题要用哪些组件一起解决 | [按业务场景查学习路线](docs/learning-path.md) |
| 订单落库后怎样可靠地向其他服务发布消息 | [RocketMQ 事务消息实验](#run-locally)，启动 Broker 和示例应用，用 HTTP 请求观察提交、回滚、事务回查和消费去重。 |
| 订单付款截止后怎样触发一次检查 | [RocketMQ 延时与定时消息](docs/components/messaging.md#订单定时消息)，用 Broker 和 Java 客户端对照计划投递、实际存储与消费时间。 |
| 订单库和库存库怎样一起提交或回滚 | [Apache Seata AT + PostgreSQL](labs/seata-at-jdbc/README.md)，准备 JDK 25 和 Seata Server 后运行 `./mvnw -B -ntp -f labs/seata-at-jdbc/pom.xml -Dservice.default.grouplist=127.0.0.1:38091 clean verify`，核对订单、库存与回滚日志。 |
| 结算查询库存时怎样区分无订阅者和应答超时 | [Core NATS + Go](labs/nats-core-request-reply/README.md)，核对两实例分发、取消订阅和沉默订阅。 |
| 订单支付消息重投后怎样避免积分重复发放 | [NATS JetStream + SQLite](labs/nats-jetstream-sqlite/README.md)，实测 Worker 提交后断开、Broker 重投与数据库去重。 |
| 两个 Worker 更新同一个批次进度时怎样避免覆盖 | [NATS JetStream KV + Go](labs/nats-kv-cas/README.md)，运行 `(cd labs/nats-kv-cas && go run -mod=readonly .)` 检查版本冲突与重试。 |
| 发货消费者重启与补数时怎样控制读取位置 | [Kafka 消费位点恢复与独立重放](labs/kafka-offset-replay/README.md)，运行 `./mvnw -B -f labs/kafka-offset-replay/pom.xml clean verify`。 |
| 两个 Worker 怎样领取同一分区的独立发货任务 | [Kafka Share Group + Java](labs/kafka-share-group/README.md)，启动 Kafka 4.4.0 后运行 `./mvnw -B -ntp -f labs/kafka-share-group/pom.xml -Dkafka.bootstrap.servers=127.0.0.1:19092 clean verify`，核对逐条确认和释放后重投。 |
| 多个发货消费者怎样分摊订单并保持同一订单的事件顺序 | [Pulsar Key_Shared + Java](labs/pulsar-key-shared/README.md)，运行 `sh labs/pulsar-key-shared/verify.sh` 核对同键路由和状态顺序，并验证 [A 掉线后 B 接手未确认事件](labs/pulsar-key-shared/README.md#auto_split-消费者接手)。 |
| 坏的订单消息总是处理失败时怎样隔离 | [ActiveMQ Artemis + Jakarta JMS](labs/artemis-jms-dead-letter/README.md)，运行 `./mvnw -B -f labs/artemis-jms-dead-letter/pom.xml clean verify` 核对重投、死信与正常提交。 |
| 收到 Broker 确认后怎样核对消息确实有路由 | [RabbitMQ + Java 发布确认](labs/rabbitmq-publisher-confirms/README.md)，运行 `sh labs/rabbitmq-publisher-confirms/verify.sh` 对照入队和 `NO_ROUTE` 返回。 |
| 设备短时断网后怎样接回离线指令 | [Mosquitto + Paho MQTT](labs/mosquitto-offline-qos1/README.md)，安装实验依赖后运行 `python labs/mosquitto-offline-qos1/verify.py` 核对会话恢复。 |
| 同一服务内，订单支付后怎样给用户发积分 | [Spring Modulith 订单积分实验](#spring-modulith-订单积分实验)，用集成测试复现失败重投、重复投递和投递记录清理。 |
| 客户端怎样建立长连接并双向收发消息 | [Netty WebSocket 回显实验](labs/netty-websocket/README.md)，建立连接、核对文本回显并正常关闭。 |
| gRPC 进程已启动时怎样判断能否接库存流量 | [gRPC Java + grpc_health_probe](labs/grpc-health-probe/README.md)，用标准 Health RPC 核对就绪、存活和恢复。 |
| 订单 API 改了字段结构，怎样让新旧客户端共用一个地址 | [Spring MVC + Spring Boot 4 API 版本](labs/spring-mvc-api-version/README.md)，准备 JDK 17 后运行 `./mvnw -B -ntp -f labs/spring-mvc-api-version/pom.xml clean verify`，核对旧默认版本、新版本和无效版本。 |
| GraphQL 查询订单列表时怎样避免逐单查询仓库 | [Spring for GraphQL + H2](labs/spring-graphql-batch-orders/README.md)，准备 JDK 17 后运行 `./mvnw -B -ntp -f labs/spring-graphql-batch-orders/pom.xml clean verify`，核对返回内容和实际 SQL 次数。 |
| 订单服务调用库存时怎样共用请求的超时预算 | [gRPC + Protocol Buffers](labs/grpc-deadline/README.md)，运行 `./mvnw -B -f labs/grpc-deadline/pom.xml clean verify` 验证两跳调用和取消。 |
| 发货资格检查变慢时怎样查达标次数 | [Micrometer Timer + Actuator + Prometheus](labs/micrometer-actuator-timer/README.md)，查询检查通过和拒绝的次数及耗时桶。 |
| 告警上线前怎样验证等待、触发与恢复 | [Prometheus 告警规则实验](labs/prometheus-rules/README.md)，用固定样本检查短暂故障、持续故障和等待时间重置。 |
| 两个订单实例同时出故障时怎样只发一条告警 | [Prometheus + Alertmanager](labs/alertmanager-webhook/README.md)，在本地 Webhook 核对合并后的触发和恢复通知。 |
| 库存 API 错误比例过高时怎样自动卡住发布 | [Grafana k6 + HTTP 库存 API](labs/k6-http-release-gate/README.md)，准备 Python 3.9+ 和 k6 2.4.0 后运行 `python3 -B labs/k6-http-release-gate/verify.py --k6 /path/to/k6`。 |
| 发布前怎样发现 Helm 环境参数填错 | [Helm 参数校验实验](labs/helm-values-schema/README.md)，用 `values.schema.json` 检查端口类型、取值范围和键名拼写。 |
| Java 项目怎样用 Maven 导出分层镜像并核对变化 | [Jib Maven + OCI](labs/jib-java-layered-tar/README.md)，准备 JDK 17 和 Python 3 后运行 `python3 labs/jib-java-layered-tar/verify.py`。 |
| 仓库操作员怎样只查询本仓库的运单 | [Open Policy Agent + Python HTTP 网关](labs/opa-shipment-authorization/README.md)，安装 OPA 1.23.0 后运行 `OPA_BIN=opa python3 -B -m unittest discover -s labs/opa-shipment-authorization -v` 核对授权与失败响应。 |
| 同一结算服务怎样只对指定门店启用新功能 | [OpenFeature + flagd](labs/openfeature-flagd/README.md)，运行 `sh labs/openfeature-flagd/verify.sh` 核对试点门店、普通门店和缺少旗标三种结果。 |
| 预发和生产怎样共用发布清单并拦截错误字段 | [Kustomize + kubeconform](labs/kustomize-overlays/README.md)，对照环境差异，并用 Kubernetes Schema 校验渲染结果。 |
| 新版应用如何在启动时升级旧订单表 | [Spring Boot + Flyway](labs/flyway/README.md)，验证自动迁移、重启和脚本校验失败时的启动行为。 |
| 发版失败时怎样撤销新列并保留旧订单 | [Liquibase + H2 按标签回退](labs/liquibase-rollback/README.md)，运行 `./mvnw -B -f labs/liquibase-rollback/pom.xml clean verify` 检查列结构、订单数据和迁移记录。 |
| 订单表怎样从主库同步到报表库 | [PostgreSQL 逻辑复制](labs/postgres-logical-replication/README.md)，运行 `./mvnw -B -f labs/postgres-logi