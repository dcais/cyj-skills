---
name: dev-with-cr
description: >-
  基于 Orca /orchestration 的「隔离实现 → 自动独立 CR → 可配置 CR LOOP 返工闭环」标准工程工作流。
  默认使用 antigravity / gemini-4-neon (high) 实现、antigravity / gemini-4-carbon (high) 独立 CR，支持为实现（Implementer）与代码审查（Reviewer）显式覆盖任意不同的 Agent、模型与推理强度（例如 Antigravity 与 Codex 交叉盲审），并支持显式指定 CR LOOP 轮次上限、触发返工的严重级别门槛（P0 / P0+P1 / P0+P1+P2）以及复审方式。
  当用户调用 /dev-with-cr，或要求“按实现加自动 CR 闭环推进任务”、“做完自动拉独立审查再汇报”时使用；
  纯问答、单文件微小直改或无需汇报的单向 handoff 不使用此技能。
---

# 开发 + 自动独立 CR 编排闭环（`dev-with-cr`）

本技能把单任务开发固化为 **Coordinator（当前会话）驱动的四阶段自动闭环**：隔离 worktree 实现 → 实现验收通过后**自动**拉起独立只读 CR → 有阻塞自动退回返工复审 → 通过后一次性汇总给用户拍板合入与发布。

> 前置依赖：使用前必须已按 `orchestration` 技能加载与本机 `orca` 二进制版本匹配的指南（`ORCA skills get orchestration`），并严格遵守目标仓库根目录 `AGENTS.md`（或项目规范文档）中的领域不变量、数据安全、测试与授权边界。

---

## 角色与跨 Agent / 跨模型配置

实现与 CR **必须在不同对话上下文中运行**（禁止让实现 Worker 自审），且**可以自由组合不同的 `--agent`、`--model`、`--effort`**：

| 角色 | 默认隔离与生命周期 | 默认 Agent / Model / Effort | 显式覆盖与选择规则 |
| :--- | :--- | :--- | :--- |
| **Implementer（实现）** | `--worktree new-child --name <slug> --setup skip --keep-open`（独立子 worktree，与主工作区未提交改动隔离） | `--agent antigravity --model gemini-4-neon --effort high`（`neon high`） | 未显式指定时使用默认 `antigravity` / `gemini-4-neon`（`high`）；用户指定了实现 Agent、模型或推理强度时按指定值覆盖传参。 |
| **Reviewer（独立 CR）** | `--worktree current`（**严格只读**审查实现 worktree，不新建多余 worktree；默认不加 `--keep-open`，结单后自动释放，用户要求围观时再加） | `--agent antigravity --model gemini-4-carbon --effort high`（`carbon high`） | 未显式指定时使用默认 `antigravity` / `gemini-4-carbon`（`high`）执行**异模型独立盲审**；用户指定了 CR Agent、模型或推理强度时按指定值覆盖（如 `codex` 审 `antigravity`，或切换同 Agent 其他模型/强度），绝不复用实现会话。 |

### 模型参数校验与 CR LOOP 配置

每次调用 `/dev-with-cr` 时，默认即启用 `neon high` 实现 + `carbon high` 独立 CR，并可按需显式覆盖模型配置与 **CR LOOP 策略**：

| 参数 / 维度 | 默认值 | 可选配置 | 语义说明 |
| :--- | :--- | :--- | :--- |
| **Implementer（实现模型）** | `antigravity` / `gemini-4-neon`（`high`） | 任意本机可用 `--agent` / `--model` / `--effort` | 独立子 worktree 实现 Worker 的默认模型配置；用户显式指定时按指定值覆盖。 |
| **Reviewer（独立 CR 模型）** | `antigravity` / `gemini-4-carbon`（`high`） | 任意本机可用 `--agent` / `--model` / `--effort` | 独立只读 CR Worker 的默认模型配置（与实现模型异构盲审）；用户显式指定时按指定值覆盖。 |
| **`cr_loop`（返工复审最大轮数）** | `2` | `0`、`1`、`2`、`3` … `N` | 首次 CR 后允许的自动「返工 → 复审」最大轮数。`0` 表示仅做 1 次独立 CR、不自动返工，直接汇总给用户拍板；`N` 表示最多自动返工复审 `N` 轮。 |
| **`cr_gate`（触发返工的级别门槛）** | `P0` | `P0` / `P0+P1` / `P0+P1+P2`（`all`） | 命中该级别及以上的未关闭 CR 意见时自动退回实现 Worker 返工；低于门槛的意见不阻塞出环，统一在 Stage 4 汇报给用户。 |
| **`fresh_cr`（复审上下文模式）** | `false`（复用原 CR 对话） | `false` / `true` | `false` 通过 `send --to dispatch:<cr_dispatch>` 让原 CR 增量核验修复（省上下文、快）；`true` 每轮返工后新开独立只读 CR 对话彻底盲审。 |

- 启动带显式 `--model` / `--effort` 的 Worker 前（含默认 `gemini-4-neon` / `gemini-4-carbon`），可先运行 `ORCA agent models --environment local --agent <id> --json` 核实精确 model ID 与支持的 effort。
- 若 `worker-start` 返回 `invalid_argument`（例如某模型暂不支持某个 effort 档位或本机未配置默认 Agent），**不得静默降级**，必须立刻把报错与可选档位回报用户确认后再启动。
- **常见调用示例**：
  - 默认闭环（实现 `antigravity / gemini-4-neon high`，CR `antigravity / gemini-4-carbon high`，`cr_loop=2, cr_gate=P0`）：`/dev-with-cr 推进 TODO #X`
  - 跨 Agent 交叉审（覆盖 CR 为 Codex）：`/dev-with-cr 推进 TODO #X；CR 用 codex`（或显式指定双方：`/dev-with-cr 推进 TODO #X；实现用 antigravity (gemini-4-neon high)，CR 用 codex`）
  - 同 Agent 切换其他异模型审：`/dev-with-cr 推进 TODO #X；实现用 antigravity (gemini-4-neon high)，CR 用 antigravity (claude-opus-5-5 high)`
  - 指定 CR LOOP 轮次与门槛：`/dev-with-cr 推进 TODO #X；CR 用 codex，cr_loop=3，cr_gate=P0+P1`
  - 全清零严格循环（连 P2 一起自动返工）：`/dev-with-cr 推进 TODO #X；cr_loop=3，cr_gate=all`
  - 只审不自动返工：`/dev-with-cr 推进 TODO #X；cr_loop=0`
  - 每轮全新盲审：`/dev-with-cr 推进 TODO #X；cr_loop=2，fresh_cr=true`

---

## 四阶段自动闭环流程

### Stage 0：准备与基线快照（Coordinator 只读执行）
1. 在当前主工作区运行只读 `git status -sb`，记录所有已有未提交/未跟踪文件。
2. 明确任务目标、可编辑范围、测试验收标准与硬禁止项；若当前主工作区有与本任务潜在重叠的未提交改动（例如共享契约文件、配置清单、任务追踪文档等），将其作为**合并注意事项**写入实现与 CR 两份 Spec。
3. 若任务目标在另一关联仓库（如跨仓协同服务或独立子项目），按 `orchestration` 指南的 `references/placement-and-remote.md` 核对 `ORCA host list --json` 与 `ORCA project setups --environment local --json`，为 `worker-start` 传精确 `--repo id:<repoId>`，并在 Spec 末尾附加 `Placement: ...` 行。
4. 多行 Spec 与 follow-up 消息一律先用文件工具写入 scratch 目录再通过 `--spec-file` / `--body-file` 传入（禁止 heredoc `<<` / `<<<`）。

### Stage 1：隔离实现（Implementer Worker）
1. 在独立子 worktree 拉起实现 Worker（默认 `--agent antigravity --model gemini-4-neon --effort high`，用户显式覆盖时按指定参数替换）：
   ```text
   ORCA orchestration worker-start --environment local --spec-file <impl_spec> --task-title "<title>" --worktree new-child --name <slug> --agent <impl_agent: 默认 antigravity> --model <impl_model: 默认 gemini-4-neon> --effort <impl_effort: 默认 high> --keep-open --setup skip --json
   ```
   > 若目标仓库新建子 worktree 时的默认基线与预期开发分支不一致（例如指向 `main` 而非目标开发分支），在 Spec 中明确提示实现 Worker 先核对基线并在必要时对齐目标分支 `HEAD`。
2. 结束回合等待 Orca 唤醒（禁止轮询）：
   - 收到 `ask`：答案可从任务目标与当前仓库事实唯一推导的直接 `reply`；涉及业务规则、外部服务或契约取舍的先请示用户再 `reply`。
   - 收到 `worker_done`：检查 `outcome` 与离线验证证据。若未通过测试或存在未解释失败，直接通过 `send --to dispatch:<impl_dispatch>` 退回修复，**未通过基本验证不进入 CR**。

### Stage 2：自动独立只读 CR（Reviewer Worker）
1. 实现 Worker 结单且离线验证达标后，协调者**无需等待用户手动催促**，立即构造只读 CR Spec 并启动独立 Reviewer 对话（默认 `--agent antigravity --model gemini-4-carbon --effort high`，用户显式覆盖时按指定参数替换）：
   ```text
   ORCA orchestration worker-start --environment local --spec-file <cr_spec> --task-title "CR: <title>" --worktree current --agent <cr_agent: 默认 antigravity> --model <cr_model: 默认 gemini-4-carbon> --effort <cr_effort: 默认 high> [--keep-open] --json
   ```
2. **CR Spec 必须包含项目必查清单**（要求 Reviewer 直接读源码与 `git -C <impl_worktree> diff`，不盲信实现报告）：
   - **领域核心不变量与数据一致性**：对照目标仓库 `AGENTS.md` 或项目架构规范，核查关键状态机、幂等性、事务原子性、并发隔离与不可变历史记录等硬约束是否被破坏。
   - **冻结产物与兼容性契约**：不得篡改已发布/冻结的产物、快照或 schema 版本；若改动触及公共接口、指纹/校验和或兼容层，核查相关锁文件、清单或兼容声明的同步更新策略。
   - **发布顺序与前后端/上下游兼容**：检查是否存在严格校验或接口变更要求“先后端后前端”、灰度切换或原子发布。
   - **上下游副作用与合并冲突**：对照父工作区当前未提交改动逐文件检查行段与语义交互。
   - **工程卫生**：测试覆盖真实边界（无假绿断言）、无无关全库格式化、临时测试目录/构建产物已清理、无越权重启服务/写库/推送。
3. 要求 Reviewer 返回统一格式：
   - 总体结论：`APPROVE` | `APPROVE_WITH_NITS` | `REQUEST_CHANGES`；
   - 分级意见：`P0 阻塞`、`P1 重要建议`、`P2 细节优化`（每条附精确文件与行号、触发条件/风险、最小修复建议）；
   - 已核对安全的路径清单 + 合入主分支 Checklist。

### Stage 3：可配置 CR LOOP（自动返工与复审闭环）
在进入 Stage 3 前，协调者锁定本轮参数（`cr_loop` 默认 `2`，`cr_gate` 默认 `P0`，`fresh_cr` 默认 `false`），按轮次计数 `round = 0` 开始循环：

1. **判定是否出环**：
   - 检查最新一次 CR 结果中命中 `cr_gate` 的未关闭意见数（`P0`：仅看 P0；`P0+P1`：看 P0/P1；`all`：看 P0/P1/P2）。
   - **满足任一条件即退出 CR LOOP，进入 Stage 4 汇报**：
     - 命中 `cr_gate` 的未关闭意见数为 **0**（达标通过）；
     - `round >= cr_loop`（已达指定最大轮数上限，含 `cr_loop=0`）；
     - **防死循环熔断**：连续两轮同一核心问题无实质进展，或实现与 CR 存在明确业务/架构契约分歧需要用户拍板。
2. **执行一轮返工 + 复审（`round += 1`）**：
   - 协调者把命中 `cr_gate` 的具体分级意见（精确文件、行号、风险与修复要求）写入 scratch 文件，通过 `ORCA orchestration send --environment local --to dispatch:<impl_dispatch> --body-file <rework_file>` 退回原实现 Worker 修复并重跑验证；
   - 实现返工 `worker_done` 且验证通过后，按 `fresh_cr` 发起复审：
     - `fresh_cr=false`：向原 CR Worker 发送复审指令（`send --to dispatch:<cr_dispatch>`），要求逐条核对原意见关闭情况与新改动是否引入回归；
     - `fresh_cr=true`：释放旧 CR 会话并按 Stage 2 新开独立只读 CR 对话做全新盲审；
   - 收到复审 `worker_done` 后返回步骤 1 重新判定。
3. **最终汇报必含 Loop 轨迹**：在 Stage 4 中如实列明实际执行了 `round / cr_loop` 轮、触发门槛 `cr_gate`、每轮关闭的问题以及剩余（低于门槛或触达上限的）意见。

### Stage 4：单次汇总交付与受控合入
1. 一次性向用户汇报：
   - 实现改动清单、核心设计与离线验证证据（实际命令与结果）；
   - 独立 CR 结论（标注实现与 CR 各自使用的 Agent/模型/推理强度）与 P1/P2 摘要；
   - 合入主分支的冲突/派生清单刷新注意点与部署顺序要求。
2. **默认不越权动作**：未获用户明确确认前，不执行合入主分支、`git commit`、`git push`、修改生产环境配置/清单、重建或重启线上服务/容器、或删除子 worktree。
3. 获得用户确认合入后，按明确文件清单合入并复测；获确认释放后，使用 `ORCA orchestration worker-release --dispatch <id>` + `ORCA worktree rm --worktree <selector> --delete-branch` 清理已合入子 worktree。

---

## 反模式提醒
- **不要**让实现 Worker 自己做 CR，或在同一对话里“换个身份自审”。
- **不要**用裸 Task DAG `--deps` 替代协调者条件门控（上游 `succeeded` 即使测试失败也会机械解锁下游）。
- **不要**为只读 CR 额外创建新 Git worktree；直接只读审查实现 worktree 即可。
- **不要**在未确认 `invalid_argument` 原因前私自降级默认或用户指定的模型或 effort。
