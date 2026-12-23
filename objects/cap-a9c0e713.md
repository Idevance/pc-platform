---
id: cap-a9c0e713
name: PostgreSQL
summary: 平台主数据库（部署事实）
category: infrastructure
provider: Idevance/deploy
constraint: optional
status: available
evidence_commit: dd3f8fe
verified_date: 2026-12-23
---
## 用途

平台主数据库。缓存/消息之外的持久化默认落在 PostgreSQL。

## 现状

单机部署清单（deploy `single-node-all-in-one` compose 服务 `postgres`）已部署；「数据库选型强制 = PostgreSQL」未在技术基线登记册登记——Owner 已于 2026-12-23 裁决维持 optional（DEV-决策-018 D18-5）；如需强制化，由 Owner 声明 + TB 登记升级。

## 证据

deploy `dd3f8fe`（`scenarios/single-node-all-in-one/docker-compose.lmms.yml` 服务键 `postgres`）；deploy HEAD `751a5bf` 仍含该服务键；实例版本证据见部署登记。

## 复核（2026-12-23）

deploy 本地仓库实读：`dd3f8fe` 存在，compose `docker-compose.lmms.yml` 服务键 `postgres` 在位，当前 main HEAD `751a5bf` 该服务键未变。种子「SC-05 待决」表述已过期，修正为 D18-5 裁决结果（维持 optional）。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
