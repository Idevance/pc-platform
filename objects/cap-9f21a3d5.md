---
id: cap-9f21a3d5
name: 出站 HTTP 共享传输
summary: Rust 服务与 SDK 出站 HTTP 统一走 idevance_http_client 共享传输
category: sdk
provider: Idevance/infra
constraint: mandatory
status: available
tb_ref: TB-001
evidence_commit: 172feb92
verified_date: 2026-12-23
---
## 用途

Idevance 系 Rust SDK / 服务的出站 HTTP 调用统一传输组件，含认证失败恢复等集中策略。

## 怎么用

crate `idevance_http_client`（1.10.0，crates.io）；凭据获取/刷新由凭据提供方负责，不自建 `reqwest::Client`。规则语义以 TB-001 为权威。

## 边界

sem/artifact/runner 的推广状态见 TB-001 现状与登记册 §5。

## 证据

infra `172feb92`（`sdk/rust/idevance-http-client`，Cargo.toml name `idevance_http_client` version 1.10.0）；TB-001 登记册条目。

## 复核（2026-12-23）

evidence_commit `172feb92` 在本地 infra 仓库 tree 实读：`sdk/rust/idevance-http-client/Cargo.toml` 为 `idevance_http_client` 1.10.0；当前 infra origin/main `2f5057a6`（包含 `172feb92`）该版本未变；TB-001 规则与现状原文一致。事实成立，无修正。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
