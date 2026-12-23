# pc-platform 认知索引

- 定位：PC platform 锚仓库（锚点 `platform:<tenant>`；DEV-决策-017 D17-3）。仓库根 = 锚点根。
- 内容格式：`Idevance/congition` 的 `crates/pc-catalog`（`objects/<id>.md` 平铺条目 + 本文件「共享能力」分区）。
- 消费规则：TB-016「先查共享能力目录再实现」——状态 `available` 且覆盖需求的条目必须复用，`mandatory` 无条件采用。
- 更新惯例：见 [README](README.md)。

## 共享能力

<!-- pc-catalog:shared-capabilities begin -->

| 名称 | 类别 | 一句话 | 约束 | 状态 | ID |
|---|---|---|---|---|---|
| API 网关 | service | api-gateway 平台统一入口路由 | prefer_reuse | available | cap-46c5a873 |
| 令牌服务 | service | token-service 平台 Service JWT 签发与 grant 控制面 | prefer_reuse | available | cap-31e97c4a |
| 审计服务 | service | audit-service 平台审计留存服务 | prefer_reuse | available | cap-88f0d216 |
| 文件服务 | service | file-service 平台文件存取服务 | prefer_reuse | available | cap-7b3d90ef |
| 用户与身份 | service | iam-service 平台用户、组织与显示名来源 | prefer_reuse | available | cap-d4a62b08 |
| 通知发送 | service | notification-service 平台通知发布服务 | prefer_reuse | available | cap-5c1f8a92 |
| 出站 HTTP 共享传输 | sdk | Rust 服务与 SDK 出站 HTTP 统一走 idevance_http_client 共享传输 | mandatory | available | cap-9f21a3d5 |
| 文件传输客户端 | sdk | idevance_file_sdk 统一文件与制品传输客户端 | mandatory | available | cap-2e84b7c1 |
| 用户显示名组件 | component | user-label 前端组件按 user-id 统一渲染用户显示名 | prefer_reuse | available | cap-e0729d5b |
| Markdown 呈现 | package | vditor 统一 Markdown 编辑与呈现组件 | optional | available | cap-6d5f41aa |
| PostgreSQL | infrastructure | 平台主数据库（部署事实） | optional | available | cap-a9c0e713 |
| RabbitMQ | infrastructure | 平台事件消息代理（部署事实 + 方向强制） | mandatory | available | cap-1c47b8e0 |
| Redis | infrastructure | 平台缓存中间件（部署事实） | optional | available | cap-f2b8d069 |
| 服务间认证 | method | 服务间调用统一 Bootstrap Token 换 Service JWT | mandatory | available | cap-b5a3f2c7 |
| 跨程序通信协议优先 | method | 跨仓库/服务通信实施前先查协议目录 | mandatory | available | cap-90d6c534 |

<!-- pc-catalog:shared-capabilities end -->
