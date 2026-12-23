---
id: cap-b5a3f2c7
name: 服务间认证
summary: 服务间调用统一 Bootstrap Token 换 Service JWT
category: method
provider: Idevance/infra
constraint: mandatory
status: available
tb_ref: TB-002
evidence_commit: 172feb92
verified_date: 2026-12-23
---
## 用途

完成服务间调用时必须遵守的认证方法：调用方持 Bootstrap Token 向 token-service 换短时 Service JWT（sub=owner、aud=目标服务）；签发侧校验 grant，接收侧校验签名/有效期/精确 aud。

## 怎么用

接入方使用 `common-jwt` 统一实现，不自建铸造/续期逻辑。规则语义以 TB-002 为权威。

## 证据

infra `172feb92`（`libs/common-jwt`、SJA-01…03 `e57c3530`/`879a267c`/`9289d3da`、grant 控制面 `0ce6f757`/`e26cf465`）；TB-002 登记册条目。

## 复核（2026-12-23）

infra `172feb92` 实读：`libs/common-jwt` 存在，SJA-01…03 与 grant 控制面提交可达；origin/main `2f5057a6`（含 `172feb92`）未变；TB-002 规则与执行要点原文一致。事实成立，无修正。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
