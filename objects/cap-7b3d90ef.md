---
id: cap-7b3d90ef
name: 文件服务
summary: file-service 平台文件存取服务
category: service
provider: Idevance/infra
constraint: prefer_reuse
status: available
evidence_commit: 172feb92
verified_date: 2026-12-23
---
## 用途

平台文件的存取与管理；客户端走 idevance_file_sdk。

## 怎么用

经 `idevance_file_sdk`（1.9.0）访问；线路契约 IVP-LMMS-FILE-001。

## 证据

infra `172feb92`（`services/file-service`）；deploy `dd3f8fe`（`scenarios/single-node-all-in-one/docker-compose.lmms-extra.yml` 服务 `file-service`）。

## 复核（2026-12-23）

infra origin/main `2f5057a6`（含 `172feb92`）仍含 `services/file-service`；deploy HEAD `751a5bf` 的 `docker-compose.lmms-extra.yml` 服务键仍含 `file-service`；协议 IVP-LMMS-FILE-001 在协议目录在位。事实成立，无修正。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
