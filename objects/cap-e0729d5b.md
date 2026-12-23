---
id: cap-e0729d5b
name: 用户显示名组件
summary: user-label 前端组件按 user-id 统一渲染用户显示名
category: component
provider: Idevance/ai-pm-frontend（已落地）
constraint: prefer_reuse
status: available
evidence_commit: 9211a6102bfdadd44d1cf59968b9f396b11d02eb
verified_date: 2026-12-23
---
## 用途

前端显示用户显示名统一使用 `user-label` 组件（输入 user-id，组件内部经统一用户接口取显示名），不得自行调用用户接口拼接。

## 落地状态（available，2026-12-23）

- 组件已落地：ai-pm-frontend origin/main `9211a61`（DEV-TASK-130）——`src/components/ui/user-label/`（四态 ready/loading/error/unknown；模块级按 user-id 缓存跨实例单次解析；`name-hint` 直通保 JOIN 读面零请求；i18n `common.userLabel.*`）；默认解析器经应用入口 `src/entry.ts` 注入，目录走 `GET /v1/pm/principals`（认证主体可读、租户隔离内，懒加载单飞扫页）。
- 试点迁移 3 个视图（4 处单元格）：任务总览 assignee 单元格 ×2、任务池 assignee 单元格、团队成员设置页姓名单元格（nameHint）。
- Owner 裁决的 IAM 侧放开：infra origin/main `2f5057a6`（`GET /iam/users/simple` 免 `IAM_USER_READ`，鉴权+租户隔离保留）——IAM `user_id` 与 pm `principal_id` 为两个 ID 空间，该通道供未来 IAM-id 语义的面使用，组件现走 pm 通道。
- ID 语义钉定：组件入参 = pm 域 `principal_id`；切 IAM 通道需 Owner 另行裁决并让 pm 读面携带 IAM id。
- 全量迁移约 65 处散落获取点另立后续任务。
- 本案 designated 期处置语义（DEV-决策-018 D18-4，照录）：命中 designated 条目覆盖需求时，默认动作 = 提交澄清/申请后续 Task 并阻断本任务受影响部分；等待不得自动转为自行实现；临时替代仅凭澄清结论中明确给出的回退方案执行并在交付说明登记。本条目现已转为 available，按 TB-016「必须复用」生效。

## 证据

- 组件落地 + 试点 + 五门禁全绿：ai-pm-frontend origin/main `9211a6102bfdadd44d1cf59968b9f396b11d02eb`（DEV-TASK-130 R2；vitest 1637/1637、eslint/vue-tsc/build/隔离 LF prettier 全绿）。
- IAM 放开 + rbac/tenant_isolation 绿：infra origin/main `2f5057a6304d24be6f190429f03da6c644a07299`。
- 裁决与核实记录（含 R2 更正）：ai-pm-frontend `9211a61` 内 `docs/reports/DEV-TASK-130-display-name-route-verification-2026-12-23.md`。

## 复核（2026-12-23）

ai-pm-frontend 本地仓库实读：origin/main = `9211a6102bfdadd44d1cf59968b9f396b11d02eb`（含 `12cd413`）；`src/components/ui/user-label/` 含 UserLabel.vue/resolver.ts/directory.ts/index.ts 及测试，四态与 `name-hint` 直通、`GET /v1/pm/principals` 接线、`src/entry.ts` 注入均核实；试点引用 3 个视图 4 处核实。infra origin/main `2f5057a6` 的 `services/iam-service/openapi.yaml` 含 `/iam/users/simple`。种子（congition 种子语料 `42772cc` 已翻转本条目为 available）事实成立，无修正。

> 本条目为 PC platform 锚仓库正式条目（共享能力目录，`shared_capability`）；目录仅做索引与产品使用语义，规则/线路/实现事实以所引权威来源为准（DEV-决策-015 D15-3）。
