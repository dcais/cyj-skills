# dev-with-cr

`dev-with-cr` 是一个基于 Orca `/orchestration` 的单技能工作流，用于把单任务开发标准化为「**隔离 worktree 实现 → 自动拉起独立只读 CR → 可配置 CR LOOP 返工闭环 → 汇总交付**」的四阶段工程流程。

默认采用 **Antigravity 异模型交叉盲审**：实现（Implementer）默认使用 `antigravity` / `gemini-4-neon`（`high`），独立 CR（Reviewer）默认使用 `antigravity` / `gemini-4-carbon`（`high`）。同时也支持为实现与代码审查显式覆盖为任意不同的 Agent、模型与推理强度（例如 Antigravity 与 Codex 交叉盲审，或切换其他模型/强度），并支持按任务风险配置返工轮次上限、阻塞门槛与复审模式。

## 目录结构

```text
dev-with-cr/
├── README.md
└── SKILL.md
```

## 前置依赖

- 本机已安装并可用 Orca CLI（`orca`），且会话支持 Orca `orchestration` 技能。
- 已安装可供 Orca 调度的本地 Agent：默认配置依赖 `antigravity`（`gemini-4-neon` 与 `gemini-4-carbon`）；如需覆盖为跨 Agent 交叉审查，建议同时具备 `codex`、`claude` 等本地可用 Agent。

## 安装方式

将 `SKILL.md` 复制到全局技能目录 `~/.agents/skills/dev-with-cr/SKILL.md` 即可生效。

### Windows (PowerShell)

```powershell
$target = Join-Path $HOME ".agents\skills\dev-with-cr"
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item .\dev-with-cr\SKILL.md (Join-Path $target "SKILL.md") -Force
```

### macOS / Linux

```bash
mkdir -p ~/.agents/skills/dev-with-cr
cp ./dev-with-cr/SKILL.md ~/.agents/skills/dev-with-cr/SKILL.md
```

安装完成后，开启新会话即可通过 `/dev-with-cr` 显式调用，或在提示词中说明“按实现加自动 CR 闭环推进任务”。

## 核心参数

| 参数 | 默认值 | 可选值 | 说明 |
| :--- | :--- | :--- | :--- |
| `Implementer`（实现模型） | `antigravity` / `gemini-4-neon`（`high`） | 任意本机可用 Agent / Model / Effort | 独立子 worktree 实现 Worker 的默认配置；显式指定时按指定值覆盖 |
| `Reviewer`（独立 CR 模型） | `antigravity` / `gemini-4-carbon`（`high`） | 任意本机可用 Agent / Model / Effort | 独立只读 CR Worker 的默认配置（异模型盲审）；显式指定时按指定值覆盖 |
| `cr_loop` | `2` | `0`, `1`, `2`, `3`, … | 首次 CR 后允许的最大自动「返工 → 复审」轮数；`0` 表示仅做一次独立 CR、不自动返工 |
| `cr_gate` | `P0` | `P0` / `P0+P1` / `P0+P1+P2`（`all`） | 触发自动退回返工的严重级别门槛 |
| `fresh_cr` | `false` | `false` / `true` | `false` 复用原 CR 对话做增量复审；`true` 每轮返工后新开独立只读 CR 对话做全新盲审 |

## 使用示例

```text
# 默认闭环（实现 antigravity/gemini-4-neon high，CR antigravity/gemini-4-carbon high，cr_loop=2, cr_gate=P0）
/dev-with-cr 推进 TODO #12

# 跨 Agent 交叉盲审（覆盖 CR 为 Codex）
/dev-with-cr 推进 TODO #12；CR 用 codex

# 显式指定跨 Agent 双方配置
/dev-with-cr 推进 TODO #12；实现用 antigravity (gemini-4-neon high)，CR 用 codex

# 同 Agent 切换其他异模型交叉审查
/dev-with-cr 推进 TODO #12；实现用 antigravity (gemini-4-neon high)，CR 用 antigravity (claude-opus-5-5 high)

# 提高门槛并增加最大轮次
/dev-with-cr 推进 TODO #12；CR 用 codex，cr_loop=3，cr_gate=P0+P1

# 全清零严格循环（连 P2 一并返工）
/dev-with-cr 推进 TODO #12；cr_loop=3，cr_gate=all

# 只审不自动返工，直接汇总拍板
/dev-with-cr 推进 TODO #12；cr_loop=0

# 每轮返工后全新盲审
/dev-with-cr 推进 TODO #12；cr_loop=2，fresh_cr=true
```

## 项目专属审查项定制

本技能默认保持仓库无关的通用检查清单。如果某个项目有强领域不变量（例如资金/账本约束、冻结产物校验、特定发布顺序等），建议直接写入该仓库根目录的 `AGENTS.md`：协调者在 Stage 0 与 Stage 2 构造 Spec 时会自动依据目标仓库的 `AGENTS.md` 注入对应必查条款，无需把私有业务细节硬编码到全局技能中。
