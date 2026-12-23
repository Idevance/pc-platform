---
id: cap-6d5f41aa
name: Markdown 呈现
summary: vditor 统一 Markdown 编辑与呈现组件
category: package
provider: 上游开源 vditor
constraint: optional
status: available
evidence_commit: 12cd413
verified_date: 2026-12-23
---
## 用途

前端 Markdown 编辑/呈现组件（上游开源项目 vditor）。前端已有使用。

## 现状

「全前端统一采用、不得引入第二套」是否升为强制：Owner 已于 2026-12-23 裁决维持 optional（DEV-决策-018 D18-5）；认知如实登记现状，不附复用强制；如需强制化，由 Owner 声明 + TB 登记升级。

## 怎么用

npm 包 `vditor`（^4.0.1，ai-pm-frontend `package.json`）；构建经 `scripts/sync-vditor-assets.js` 脚本收纳资源。

## 证据

ai-pm-frontend `12cd413`（`package.json` 中 `vditor: ^4.0.1` 与 `sync:vditor` 脚本）；origin/main `9211a61` 仍为 `vditor: ^4.0.1` 且 `scripts/sync-vditor-assets.js` 在位。

## 复核（2026-12-23）

ai-pm-frontend 本地仓库实读：`12cd413` 为 origin/main `9211a61` 祖先，`package.json` 版本约束与脚本一致且当前未变。种子「SC-05 待决」表述已过期，修正为 D18-5 裁决结果（维持 optional）。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
