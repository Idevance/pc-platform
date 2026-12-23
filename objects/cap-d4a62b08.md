---
id: cap-d4a62b08
name: 用户与身份
summary: iam-service 平台用户、组织与显示名来源
category: service
provider: Idevance/infra
constraint: prefer_reuse
status: available
evidence_commit: 172feb92
verified_date: 2026-12-23
---
## 用途

用户身份、组织结构与用户显示名（display_name）的权威来源；前端显示用户名应经统一组件（条目 cap-e0729d5b「用户显示名组件」）引用，不自行拼装。

## 怎么用

crate `idevance_iam_sdk`（1.9.0）；线路契约 IVP-LMMS-IAM-001（OpenAPI 含 display_name 字段）。

## 边界

经网关的 `member/users/{userId}` 形态路由（Owner 例）未在 infra `172feb92` 网关 OpenAPI 与 `config/routes/` 清单中检出。显示名读取现有两条已核实通道：① pm 域 `GET /v1/pm/principals`（认证主体可读、租户隔离内，user-label 组件已接线；id 语义 = pm `principal_id`）；② IAM `GET /iam/users/simple`（infra origin/main `2f5057a6` 放开免 `IAM_USER_READ`，鉴权+租户隔离保留；IAM `user_id` 与 pm `principal_id` 属不同 ID 空间，组件暂不使用）。详见用户显示名组件条目。

## 证据

infra `172feb92`（`services/iam-service/openapi.yaml` 含 `display_name` 字段）；infra origin/main `2f5057a6`（`services/iam-service/openapi.yaml` 含 `/iam/users/simple`）；ai-pm-frontend origin/main `9211a6102bfdadd44d1cf59968b9f396b11d02eb`（user-label 组件接线 `GET /v1/pm/principals`）。

## 复核（2026-12-23）

种子原句「经网关的用户显示名路由尚未核实存在，登记于 user-label 条目的 designated 说明」已过期：user-label 组件已于 2026-12-23 落地并转为 available（DEV-TASK-130，ai-pm-frontend origin/main `9211a61`）。本条目已改为指向两条已核实通道，并保留「Owner 例举的网关闭合路由未检出」的事实。其余事实（SDK 1.9.0、OpenAPI display_name）成立。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
