---
id: cap-2e84b7c1
name: 文件传输客户端
summary: idevance_file_sdk 统一文件与制品传输客户端
category: sdk
provider: Idevance/infra
constraint: mandatory
status: available
tb_ref: TB-009
evidence_commit: 82529535
verified_date: 2026-12-23
---
## 用途

对 file-service 的文件/制品上传下载客户端；ai-pm 已按 TB-009 切换至 crates.io 版本依赖。

## 怎么用

crate `idevance_file_sdk`（1.9.0）；服务面契约见协议 IVP-LMMS-FILE-001。

## 边界

sem/artifact 共享传输化评估已备、未执行（TB-009 现状）。TB-009 自带「来源为会话记录，登记后需现场复核 SHA」标注——本次复核已在本地 ai-pm 仓库验证 `82529535` 为 PR #80 合并提交（2026-12-20，合并 `ea7fadd4` 与 `1cb0ae60`），`Cargo.toml` 依赖 `idevance_file_sdk = { version = "1.9.0", ... }`。

## 证据

ai-pm `82529535`（PR #80 合并提交，2026-12-20；master 与 origin/master 可达）；infra `172feb92`（`sdk/rust/file-service-sdk`）。

## 复核（2026-12-23）

ai-pm 本地仓库实读：`82529535` 存在且被 origin/master `277ff0b1` 包含，`Cargo.toml` 中 `idevance_file_sdk` 版本 1.9.0；infra `172feb92`（origin/main `2f5057a6` 包含）`sdk/rust/file-service-sdk/Cargo.toml` 为 `idevance_file_sdk` 1.9.0；TB-009 现状措辞修正为「评估已备、未执行」。事实成立，另完成 TB-009 所要求的 SHA 现场复核。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
