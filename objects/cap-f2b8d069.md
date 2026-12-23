---
id: cap-f2b8d069
name: Redis
summary: 平台缓存中间件（部署事实）
category: infrastructure
provider: Idevance/deploy
constraint: optional
status: available
evidence_commit: dd3f8fe
verified_date: 2026-12-23
---
## 用途

平台缓存/轻量队列中间件；infra 侧封装为 `libs/common-cache`。

## 现状

已部署（deploy compose 服务 `redis`）；「缓存选型强制 = Redis」未在技术基线登记册登记——Owner 已于 2026-12-23 裁决维持 optional（DEV-决策-018 D18-5）；认知如实登记现状，不附复用强制；如需强制化，由 Owner 声明 + TB 登记升级。讨论缓存方案时应先对照本条与 infra common-cache，不自建缓存通道。

## 证据

deploy `dd3f8fe`（`scenarios/single-node-all-in-one/docker-compose.lmms.yml` 服务键 `redis`）；deploy HEAD `751a5bf` 仍含；infra `172feb92`（`libs/common-cache`）。

## 复核（2026-12-23）

deploy 本地仓库实读：`dd3f8fe` 存在，服务键 `redis` 在位，HEAD `751a5bf` 未变；infra origin/main `2f5057a6`（含 `172feb92`）仍含 `libs/common-cache`。种子「SC-05 待决」表述已过期，修正为 D18-5 裁决结果（维持 optional）。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
