# pc-platform — PC 平台锚认知仓库（platform anchor）

- 定位：[DEV-决策-017](https://github.com/Idevance/dev-ai-om) D17-3 定义的 PC **platform 锚仓库**——承载平台级产品认知（当前：共享能力目录；DEV-决策-018 D18-8）。
- 仓库根 = 锚点根（锚点 `platform:<tenant>`）：`objects/`、`relationships/`、`proposals/`、`decisions/`、`versions/` 与 `INDEX.md` 直接位于根部；无 `products/` 层。
- 内容格式与校验：`Idevance/congition` 的 `crates/pc-catalog`（front matter 方言 + 校验器 + INDEX 分区渲染；字段集经 DEV-决策-018 SC-01 冻结）。
- 消费规则：[TB-016「先查共享能力目录再实现」](https://github.com/Idevance/dev-ai-om)——任务执行方在设计/实现前必须查本目录并优先复用可用条目。
- 初始内容：DEV-TASK-129（15 条正式条目，来源逐条复核；正式条目位于 `objects/<id>.md`，索引见 [INDEX.md](INDEX.md)）。

## 更新惯例

- **交付即提线索**：新能力交付（SDK 版本、组件落地、服务上线、强制规则变更）应随交付说明提出目录更新线索——目标条目、来源仓库与提交、核验日期；由控制会话或授权任务按条目字段规范写入/更新 `objects/<id>.md` 并重渲染 `INDEX.md` 共享能力分区。
- **CUT 通道**：CUT 协议接通前由授权任务/控制会话直接维护本仓库（本地提交）；接通后认知更新经 CUT 入库，由 PC 服务按治理流程吸收。
- **证据与保鲜**：条目只做索引与产品使用语义，规则语义归技术决策基线登记册（`tb_ref`）、线路契约归 `protocol/`、提供方实现事实归来源仓库提交。提供方仓库前进后须重新核验，更新 `evidence_commit` 与 `verified_date` 并在正文记录复核结论；不得静默照抄过期内容。
- **字段约束**：`constraint: mandatory` 必须带 `tb_ref`（`TB-<digits>`）；`status: available` 必须带 `evidence_commit`；`status: deprecated` 必须带 `replaced_by`；`verified_date` 为真实日历日；认知内容不得含环境绑定绝对 URL（DEV-决策-015 D15-4）。
- **索引生成**：`INDEX.md`「共享能力」分区位于 `<!-- pc-catalog:shared-capabilities begin/end -->` 标记对之间，按 pc-catalog `render_partition` 语义确定性生成（类别声明序 → 名称字节序 → ID），不得手工改变列或排序。
- **校验门禁**：每次写入/修改后，用 `Idevance/congition` 的 `pc-catalog` 对 `objects/` 全量加载并校验——逐条 `parse_entry` 零错误、`load_catalog` 零 `file_errors`、零 D15-4 警告，且 `INDEX.md` 分区回读与条目渲染一致。
