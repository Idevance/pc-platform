---
id: cap-5c1f8a92
name: 通知发送
summary: notification-service 平台通知发布服务
category: service
provider: Idevance/infra
constraint: prefer_reuse
status: available
evidence_commit: 172feb92
verified_date: 2026-12-23
---
## 用途

平台级通知发布（跨服务消息触达）。需要发通知时调用本服务，不自建通知通道。

## 怎么用

crate `idevance_notification_sdk`（1.9.0）；线路契约 IVP-LMMS-NOTIFICATION-001（字段审查待完成）。

## 边界

种子原注「属 LMMS 平台核心能力（2026-12-21 评估结论：不抽离）」在本地可读来源（dev-ai-om、infra）中未检索到原始记录，本次复核未能证实，已不作为条目断言；如需保留该定位，应由来源持有方补证。

## 证据

infra `172feb92`（`services/notification-service`、`sdk/rust/notification-service-sdk`，Cargo.toml name `idevance_notification_sdk` version 1.9.0）；协议目录 IVP-LMMS-NOTIFICATION-001（字段审查待完成）。

## 复核（2026-12-23）

infra `172feb92` 实读服务目录与 SDK 名称/版本一致，origin/main `2f5057a6` 仍含 `services/notification-service` 与同名 SDK 1.9.0；deploy `dd3f8fe` 与 HEAD `751a5bf` 的 compose 均含 `notification-service`。原「不抽离」评估结论无法在本地来源检出，已从断言中移除。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
