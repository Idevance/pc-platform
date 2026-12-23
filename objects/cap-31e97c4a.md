---
id: cap-31e97c4a
name: 令牌服务
summary: token-service 平台 Service JWT 签发与 grant 控制面
category: service
provider: Idevance/infra
constraint: prefer_reuse
status: available
evidence_commit: 172feb92
verified_date: 2026-12-23
---
## 用途

服务间调用的凭据签发：调用方以 Bootstrap Token 换取短时 Service JWT；owner→audience grant 控制面。

## 怎么用

crate `idevance_token_sdk`（1.9.0）；线路契约 IVP-LMMS-TOKEN-001；认证规则语义以 TB-002 为权威。

## 证据

infra `172feb92`（`services/token-service`、`sdk/rust/token-service-sdk`、SJA-01…03 链 `e57c3530`/`879a267c`/`9289d3da` 与 grant 控制面 `0ce6f757`/`e26cf465`）。

## 复核（2026-12-23）

infra `172feb92` 实读：`services/token-service` 存在，`sdk/rust/token-service-sdk/Cargo.toml` 为 `idevance_token_sdk` 1.9.0；SJA-01…03 与 grant 控制面提交在本地仓库均可达；origin/main `2f5057a6` 仍含该服务与 SDK。事实成立，无修正。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
