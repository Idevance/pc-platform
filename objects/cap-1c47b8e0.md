---
id: cap-1c47b8e0
name: RabbitMQ
summary: 平台事件消息代理（部署事实 + 方向强制）
category: infrastructure
provider: Idevance/deploy
constraint: mandatory
status: available
tb_ref: TB-014
evidence_commit: dd3f8fe
verified_date: 2026-12-23
---
## 用途

跨服务事件经 RabbitMQ 发布；infra 侧封装为 `libs/common-event`。

## 边界

TB-014 为原则级强制：事件走 RabbitMQ + 向事务性 outbox 收敛；统一事件契约（命名/信封/投递语义）尚无已批准规范，不得据未批准 ADR 实施线路行为。

## 证据

deploy `dd3f8fe`（`scenarios/single-node-all-in-one/docker-compose.lmms-extra.yml` 服务 `rabbitmq`）；infra `172feb92`（`libs/common-event`）；TB-014 登记册条目。

## 复核（2026-12-23）

deploy 本地仓库实读：`dd3f8fe` 存在，服务键 `rabbitmq` 在位，HEAD `751a5bf` 未变；infra origin/main `2f5057a6`（含 `172feb92`）仍含 `libs/common-event`；TB-014 原文（原则级强制、方法未完整设计、不得据未批准 ADR 实施）一致。事实成立，无修正。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
