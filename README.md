# pc-platform — PC 平台锚认知仓库（platform anchor）

- 定位：[DEV-决策-017](https://github.com/Idevance/dev-ai-om) D17-3 定义的 PC **platform 锚仓库**——承载平台级产品认知（当前：共享能力目录；DEV-决策-018 D18-8）。
- 仓库根 = 锚点根（锚点 `platform:<tenant>`）：`objects/`、`relationships/`、`proposals/`、`decisions/`、`versions/` 与 `INDEX.md` 直接位于根部；无 `products/` 层。
- 内容格式与校验：`Idevance/congition` 的 `crates/pc-catalog`（front matter 方言 + 校验器 + INDEX 分区渲染；字段集经 DEV-决策-018 SC-01 冻结）。
- 消费规则：[TB-016「先查共享能力目录再实现」](https://github.com/Idevance/dev-ai-om)——任务执行方在设计/实现前必须查本目录并优先复用可用条目。
- 更新惯例：新能力交付（SDK 版本、组件落地、服务上线）随交付说明提出目录更新线索；CUT 通道接通后经 CUT 入库（PC 服务实现前由授权任务直接维护）。
- 初始内容：DEV-TASK-129（15 条正式条目，来源逐条复核）。
