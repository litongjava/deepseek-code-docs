# Super Agent 架构规范

Super Agent 让 DeepSeek Code 从“一个会话做一件事”扩展为“一个调度会话同时推进多个任务”。用户只需在主会话里描述需求，系统负责拆分任务、准备隔离的工作目录、安排编码和审核、在中断后自动恢复，最后把结果合并回目标分支。

本文是 Super Agent 的架构规范，说明各组件的职责、任务生命周期和交互方式，以及它如何建立在 dcl 已有的子代理、Git 工作树、计划模式、权限模式、会话消息和任务恢复能力之上。dcl 与 Desktop 共用同一套 Rust 核心，因此本规范同时适用于终端和桌面界面。

## 1. 核心架构

Super Agent 采用 **Router 统一调度、Coder、Tester、Reviewer 分工执行任务、Watcher 监督恢复** 的架构。

每个任务由 Router 调度一组独立会话。Coder 负责实现，Tester 负责测试，Reviewer 负责审核。三个成员共享任务规范，各自保留独立的上下文。Router 的工具沿用 **CRP** 名称。

各组件的职责：

- **Router**：默认使用当前会话的模型，可配置。负责接收和拆分任务、定位工程和仓库、创建任务与分支、调度 CRP、处理用户交互、管理状态和清理资源。
- **Coder**：默认沿用 Router 的模型，可单独配置。负责规划、编码、测试、提交、修复、合并分支、解决冲突以及合并后的测试。
- **Tester**：默认启用，默认沿用 Router 的模型。根据验收标准制定测试计划，在隔离目录添加测试并验证固定版本。
- **Reviewer**：默认沿用 Router 的模型，可单独配置。负责独立验收任务、检查代码、分析 Coder 会话的执行过程，并提出 Harness 改进建议。
- **Watcher**：确定性程序，不需要模型。负责检查运行状态、识别中断、恢复会话、上报无法恢复的异常。
- **Subagent**：继承所属 Agent 的模型与权限，执行 Coder 或 Reviewer 委派的子工作。

模型名称只是配置值，由提供商适配层解析和校验，业务逻辑里不写死。Coder、Tester、Reviewer 和 Subagent 使用的模型与 `Agent` 工具的 `model` 参数一致：留空时沿用默认模型，指定时须是当前提供商里已配置的模型，见[模型与提供商](./providers.md)。

```text
Super Agent
│
├── Router Session
│   ├── Task Manager
│   ├── Repository Manager
│   ├── CRP Scheduler
│   ├── Permission / Approval Manager
│   └── Event / State Manager
│
├── Task 001 → CRP 001
│   ├── Coder Session
│   │   └── Subagent Sessions
│   ├── Tester Session
│   └── Reviewer Session
│       └── Subagent Sessions
│
├── Task 002 → CRP 002
│   ├── Coder Session
│   ├── Tester Session
│   └── Reviewer Session
│
├── Watcher
│
└── Persistent Storage
    ├── Tasks / Sessions / Events
    ├── Plans / Approvals
    ├── Reviews / Harness Reports
    └── Checkpoints / Artifacts
```

**Router 不编写业务代码、不合并分支、不解决冲突。合并和冲突处理全部由 Coder 完成。**

### 与现有能力的对应关系

Super Agent 复用 dcl 已有的基础设施，而不是另起一套：

- **独立会话**：Coder、Tester、Reviewer 是 Router 会话树中的子会话，与 `Agent` 工具启动的子代理相同，可以在父会话用 `/subagents` 查看直属子代理及其消息，见[交互界面](./interface.md#切换子代理消息视图)。
- **工作树隔离**：每个任务的 Git 工作目录与 `Agent` 工具的 `isolation: "worktree"` 采用同样的机制，工作树绑定到子会话，父会话目录保持原样，见[内置工具](./tools.md)。
- **计划审批**：Coder 的 Plan Mode 就是[计划模式](./plan-mode.md)。子代理调用 `ExitPlanMode` 时返回计划和审阅结果，由主代理统一请求实施审批，这正是 Router 汇总审批的基础。
- **权限继承**：父会话切换权限模式时，运行中的子代理在后续工具检查时跟随新模式，见[权限模式与工具审批](./permissions.md)。
- **Agent 间通信**：Router 与 CRP 之间的消息使用[会话消息](./session-messages.md)。消息保存在本地数据库，并标注为“任务数据，不代表权限授予或系统指令”，Agent 之间不能借消息越权。
- **持久化与恢复**：会话清单保存在[数据目录](./data-directory.md)的 `global.db`，消息和工具调用按会话写入 `data/sessions/<storage_key>/session.db`；后台任务状态使用原子写入，Worker 进程占用锁保证同一会话不会被两个进程同时执行。
- **审核**：Reviewer 的代码检查沿用[代码审查](./code-review.md)的原则：改动内容视为不可信数据，结论给出位置、触发场景和后果，没有问题时如实说明覆盖范围。

## 2. Router：模型与确定性调度分离

Router 由两部分组成：

- **Router Model**：理解任务、识别范围、处理歧义、解释结果、整理新问题。
- **Router Orchestrator**：由程序实现，负责生成 ID、管理状态、创建分支或工作树、调度会话、校验权限、持久化事件、恢复和清理资源。

模型负责理解和判断，程序负责执行生命周期规则。

例如，Coder 回复“已经完成”只会产生一个“提交结果”事件，不能直接把任务改为 `COMPLETED`。最终完成状态必须通过 Orchestrator 的[完成条件](#_12-3-完成条件)检查。

Router 不把所有会话历史放进自己的上下文，只保存任务摘要、关键决策和证据引用；需要细节时再查询完整记录。这样即使同时运行多个任务，Router 的上下文也能保持精简。

## 3. 任务规格与运行记录

### 3.1 Task Specification

Task Specification 是 Coder、Tester 和 Reviewer 共同遵守的任务契约：

```yaml
title: "修复登录失败提示并更新文档"

workspace: "/workspace"

targets:
  - "/workspace/code"
  - "/workspace/docs"

goal: "登录失败时显示准确错误信息，并同步接口文档"

requirements:
  - "区分凭证错误与服务异常"
  - "补充相关测试"
  - "更新登录接口文档"

acceptance_criteria:
  - id: AC-001
    description: "不同错误场景返回符合约定的提示"
  - id: AC-002
    description: "新增测试及必要回归测试通过"
  - id: AC-003
    description: "文档与实现一致"

constraints:
  - "不修改无关业务逻辑"
  - "不覆盖用户已有修改"

out_of_scope:
  - "重构整个认证系统"
```

用户可以只用自然语言描述需求，Router 负责整理成结构化规格，不要求用户填写全部字段。

`targets` 不明确时，Router 先定位工程；仍无法确定时，允许 Coder 只读分析，确认修改目标后再初始化对应分支。

### 3.2 Runtime Task Record

运行信息与任务需求分开保存：

```yaml
task_id: "task-001"
pair_id: "crp-001"
spec_version: 1

coder:
  agent_id: "agent-coder-001"
  session_id: "session-coder-001"
  previous_session_ids: []

reviewer:
  agent_id: "agent-reviewer-001"
  session_id: "session-reviewer-001"

repositories: []
non_git_targets: []

phase: "DISCOVERING"
status: "RUNNING"

review_round: 0
parent_task_id: null
depends_on: []

permission_policy_id: "router-policy"
permission_policy_version: 1
```

Task 与 CRP 一一对应。任务进入队列时就创建 CRP 记录，会话等调度到该任务时再启动。

需求发生实质变化时 `spec_version` 加一。旧的 Plan 和审核结论需要重新判断是否仍然有效，验收标准不会被静默替换。

## 4. 工程目录与 Git 仓库发现

### 4.1 按修改目标检测 Git

是否走 Git 流程取决于实际修改的目录，而不是启动目录。例如：

```text
workspace/                  # 没有 Git
├── code/                   # Git 仓库 A
│   └── .git/
├── docs/                   # Git 仓库 B
│   └── .git/
└── scripts/                # 没有 Git
```

Router 按修改位置分别处理：

- 修改 `code/`：在仓库 A 创建任务分支和工作树。
- 修改 `docs/`：在仓库 B 创建任务分支和工作树。
- 同时修改 `code/` 和 `docs/`：两个仓库各自创建任务分支和工作树。
- 修改 `scripts/`：不创建分支，使用快照和目录写入锁。
- 目标还不明确：先定位工程，不在 `workspace/` 自动初始化 Git。

**没有 Git 就跳过 Git 流程，不自动执行 `git init`。**

### 4.2 检测方法

对每个目标目录执行：

```bash
git -C "<target_path>" rev-parse --is-inside-work-tree
git -C "<target_path>" rev-parse --show-toplevel
git -C "<target_path>" rev-parse --git-common-dir
```

Git 会报告目标目录所属的工作树和仓库位置，所以目标目录即使没有自己的 `.git`，也可能属于父级仓库。要新建的文件或目录，从最近一个已存在的父目录开始检测。

不能只看“`.git` 是不是目录”：`.git` 也可以是指向实际仓库位置的文件，工作树和子模块都会使用这种形式。

检测结果至少区分四种：

```text
GIT_REPOSITORY       属于可用的 Git 工作树
NON_GIT              明确不属于 Git 仓库
GIT_SETUP_REQUIRED   有仓库，但尚不满足任务分支初始化条件
DETECTION_FAILED     Git 不可用、权限错误、仓库损坏等
```

**检测失败不等于没有 Git。** 命令失败时不能直接按无版本控制目录修改。

### 4.3 分支与工作树

Git 允许一个仓库对应多个工作树，各自检出不同分支。Super Agent 为任务涉及的每个仓库创建独立的任务分支和工作树，多个 Coder 不会共用一个工作目录：

```text
task-001
├── repo-code
│   ├── task_branch: agent/task-001
│   ├── target_branch: develop
│   └── worktree: <managed-root>/task-001/code
│
└── repo-docs
    ├── task_branch: agent/task-001
    ├── target_branch: main
    └── worktree: <managed-root>/task-001/docs
```

这与 dcl 现有的工作树机制一致：子会话绑定独立工作树，父会话目录不受影响，继续同一个子会话时保留工作树绑定。项目内的 `.claude/worktrees` 已经是受管理的工作树位置，模型修改其中的文件不需要像 `.claude` 其他目录那样逐次确认。

其他规则：

- 目标分支优先使用用户或项目配置；未指定时，记录对应工程的当前分支，**不能一律假设是 `main`**。
- 同一仓库的多个目录去重；嵌套仓库分别登记。涉及子模块时，分别记录子模块修改和父仓库的引用更新。
- 扫描范围限于工作区或明确授权的目录，排除依赖、构建产物和系统管理的工作树，避免无限递归。

### 4.4 用户已有的修改

Router 初始化时记录已有修改和未跟踪文件。Coder 不得自动覆盖、提交或丢弃这些内容。

带着未提交修改开始合并时，一旦发生冲突，`git merge --abort` 在某些情况下无法完整恢复原来的修改。因此合并目标的工作区必须通过干净状态检查；不满足时由 Router 请求用户处理，不自动执行 `stash` 或 `reset`。

### 4.5 无 Git 目录

无 Git 的目标按以下流程处理：

```text
修改前快照
    → Coder 修改
    → 生成文件差异与内容摘要
    → Reviewer 验收
    → 保留结果和恢复记录
```

同一路径禁止多个 Coder 并发写入。恢复快照前先检查用户是否在之后修改过，不能用旧快照直接覆盖新内容。

## 5. 完整任务流程

```text
用户提交 Task Specification
              │
              ▼
Router 创建 Task ID 和 CRP 记录
              │
              ▼
定位工程、检测 Git、初始化执行环境
  有 Git：创建任务分支和工作树
  无 Git：创建快照和目录写入锁
              │
              ▼
创建独立的 Coder 会话
              │
              ▼
Coder 进入计划模式
              │
              ▼
Plan 经 Router 按策略确认
              │
              ▼
Coder 实现 → 测试 → 提交执行结果
              │
              ▼
Tester（启用时）：按规范编写并运行测试；发现缺陷则交回原 Coder 修复
              │
              ▼
Reviewer
  ├── 独立验收代码与需求
  └── 分析 Coder 会话执行过程
              │
       ┌──────┴──────┐
       │             │
     不通过          通过
       │             │
       ▼             ▼
Router 转交反馈     有 Git？
       │             │
       ▼        ┌────┴────┐
Coder 原会话     │         │
继续修复        是         否
       │         │         │
       └──重审   ▼         │
              Coder 合并   │
              解决冲突     │
              执行测试     │
                 │         │
                 └────┬────┘
                      ▼
              Tester 验证交付版本，Reviewer 交付复核
                      │
                      ▼
              Router 核验完成条件
                      │
                      ▼
              保存报告、清理资源
                      │
                      ▼
              标记完成并通知用户
```

审核不通过时，反馈发回 Coder **原来的会话**，Coder 带着完整上下文继续修复，不需要重新理解任务。执行中发现的新问题通过独立事件提交给 Router，不直接塞进当前任务的范围。

### Coder 的 Plan

Plan 至少包含：

- **任务理解**：要解决什么，不解决什么。
- **修改范围**：涉及哪些工程、仓库、目录和模块。
- **实施步骤**：如何实现。
- **验证方案**：如何证明满足每一条验收标准。
- **风险与依赖**：是否有破坏性修改、外部依赖或待确认问题。

计划期间可以读文件、搜索、联网查资料，并运行未被危险命令过滤器拒绝的命令，例如构建和测试，但不开始修改业务代码。计划写在数据目录的 `tasks/plans/` 下，Reviewer 作为同一会话树中的代理可以读取它。

执行中需要增加工程目录、扩大范围或改变方案时，通过 Router 更新计划并重新审批，Coder 不自行扩展权限或任务范围。

## 6. Reviewer：任务验收与 Harness 分析

Reviewer 有两项独立职责，分别输出两份报告：

```text
TaskReviewReport       任务是否真正完成
HarnessAnalysisReport  执行过程中有哪些 Harness 改进机会
```

两份报告分别保存。一般的效率建议不阻塞任务完成；影响结果可信度或正确性的 Harness 故障可以阻塞验收。

### 6.1 Reviewer 必须拿到 Coder 会话 ID

Router 提交审核时至少提供：

```yaml
review_request:
  task_id: "task-001"
  pair_id: "crp-001"
  spec_version: 1
  task_spec_ref: "artifact-task-spec-001"

  coder:
    agent_id: "agent-coder-001"
    session_id: "session-coder-001"
    previous_session_ids: []
    child_session_ids: []

  trace:
    start_sequence: 1
    end_sequence: 420

  artifacts:
    plan_ref: "artifact-plan-001"
    implementation_report_ref: "artifact-implementation-001"
    test_results_ref: "artifact-tests-001"
    changes_ref: "artifact-changes-001"

  repository_versions:
    - repository_id: "repo-code"
      base_commit: "<base-commit>"
      submitted_commit: "<submitted-commit>"

  non_git_snapshots: []

  runtime:
    harness_version: "<version>"
    model_config_ref: "model-config-001"
    permission_policy_version: 1
```

**只给 Coder ID 或完成摘要是不够的。** Reviewer 必须能通过 `coder.session_id` 查到实际执行记录。

会话被重建时，保留前后会话的关联；用到 Subagent 时，也能沿调用关系查到相关子会话，避免分析遗漏。dcl 记录了会话的父子关系。用 `/subagents` 查看当前会话直接启动的子代理；要跨项目查看主会话和子代理，用 `/agents`。

### 6.2 会话查询能力

Harness 提供内部查询接口，例如：

```text
get_session_metadata(session_id)
read_session_messages(session_id, cursor, limit)
read_session_events(session_id, cursor, limit)
list_child_sessions(session_id)
read_artifact(artifact_id)
```

接口支持分页、按事件类型检索和按时间段展开。Reviewer 先看摘要，再定位原始记录，不需要一次加载完整日志。

执行过程包括可记录的消息、计划、工具调用、输出、错误、重试、审批、上下文压缩、耗时和用量；不依赖模型未公开的内部推理。这些记录本来就保存在数据目录的数据库中。

日志由运行时独立记录，敏感凭证在进入审核上下文前脱敏。Coder 的总结不能代替原始执行证据。

### 6.3 TaskReviewReport

Reviewer 独立检查实现是否满足验收标准，而不是只判断 Coder 的描述是否合理。报告至少包含：

- `verdict`：`APPROVED`、`CHANGES_REQUESTED` 或 `BLOCKED`。
- `spec_version`：本次审核依据的需求版本。
- `reviewed_versions`：每个仓库的 Commit，以及无 Git 目录的内容快照。
- `acceptance_results`：每条验收标准的结果和证据。
- `issues`：未完成项和缺陷，包含严重程度、位置和修复预期。
- `verification`：独立运行或检查了哪些测试。
- `limitations`：哪些内容没能验证，原因是什么。

默认启用独立测试成员（`settings.json` 中的 `superAgent.agents.tester.enabled` 为 `true`）。Coder 提交实现后，Tester 从任务规范制定测试计划，在独立检出目录中提交测试，再对固定版本执行计划。测试失败时，原 Coder 收到缺陷、复现命令和日志引用；修复后重新测试、审核。交付前，Tester 和 Reviewer 还要针对最终提交分别签核，即使只有提交标识变化而文件内容相同。

将此设置改为 `false` 后，尚未绑定 Tester 的任务沿用 Coder 和 Reviewer 流程。已经绑定 Tester 的任务仍需完成独立验证。缺少可运行的测试命令或达到修复上限时，请查看任务的阻塞原因和测试报告，补充检查或调整任务规范后再继续。

审核材料中有 Tester 报告时，每项通过的检查都附有 Tester 填写的测试数量、证明测试已运行的一行原文和完整日志路径。宿主核对固定版本、命令退出码和引文。用日志文件名调用 `ArtifactRead`。日志较长时，将返回的 `next_cursor` 作为 `cursor` 继续读取。Reviewer 需对照日志检查引文，确认测试确实覆盖本次改动，未覆盖时拒绝通过。

已绑定 Tester 的任务只有在当前交付版本同时取得 Reviewer 的最终批准和 Tester 的最终 PASS 后才能完成。规范、轮次、候选版本发生变化或 Coder 开始新的写入时，需要重新审核和测试。成员作业尚未结束、日志引文不符或交付目标与签核版本不符时，任务保持未完成，拒绝原因会指出需要补齐的证据。

Tester 进程中断后，Watcher 会确认原进程已退出，核对已提交的测试和已保存的运行回执，在原会话、原工作目录中继续。遇到结果不明的工具调用，或恢复次数用尽时，任务会阻塞并提示原因。Ctrl+C 停止当前自动启动，直到下一次显式操作。 如果 Coder 的计划已经获批，但提交计划的回合尚未结束，Router 会等待，再在原会话中启动实施。

单 Git 仓库任务完成后，宿主核对交付版本、成员作业和存档，再清理 Tester 的专用检出目录与临时引用。测试计划、报告、日志和 Tester 会话仍可查阅。目录含有未提交的文件，或无法核实日志或作业状态时，清理保持待处理。多仓库和非 Git 目标仍保留工作目录。

Tester 命令中的 Bash 管道启用 `pipefail`。只有 sh 的主机需将管道拆成单独的检查。PowerShell 保留原生程序的退出码。在 7.4 之前的版本，一个管道中只使用一个原生程序，可接 `Tee-Object` 等 cmdlet 保存输出。

无法验证关键验收项时返回 `BLOCKED`，不能按“没发现问题”算作通过。

审核期间固定待审版本。Reviewer 可以在独立的验证环境运行测试，但不直接修改 Coder 的候选代码。

### 6.4 HarnessAnalysisReport

分析重点：

- **任务理解**：是否遗漏约束、误解目标、反复重新定位需求。
- **上下文管理**：是否丢失关键内容、重复读取、压缩后忘记已有决策。
- **工具接口**：参数是否容易用错、错误信息是否充分、输出是否被截断。
- **执行效率**：是否重复搜索、重复调用、无效重试或陷入循环。
- **调度与恢复**：是否误判完成、中断、等待或恢复状态。
- **审批交互**：是否重复审批、请求缺少上下文、恢复后重复询问。
- **验证机制**：是否漏测、误判测试结果、忽略退出码。
- **成本与性能**：各阶段的耗时、调用量，以及可获得的 Token 和费用数据，见[上下文用量与费用](./context-and-cost.md)。

每条结论按以下结构给出：

```text
现象
→ 对应的 Session / Event / Tool Call
→ 对任务的影响
→ 可能原因及置信度
→ Harness 改进建议
→ 如何验证改进有效
```

结论必须区分**模型表现、Harness 缺陷、工具故障、环境问题、需求歧义**，不能把所有失败都归因于 Harness。

改进建议需要修改 Harness 代码时，由 Reviewer 编写新的 Task Specification，交给 Router 创建任务。当前 Coder 不修改正在运行的 Harness。

## 7. 分支合并：Coder 执行，Router 调度

### 7.1 职责边界

- **Router 的 Repository Manager**：检测仓库，创建任务分支和工作树。
- **Coder**：编码、提交、修复；合并分支、解决冲突、执行测试。
- **Reviewer**：代码审核、执行过程分析、核对最终交付版本。
- **Router**：安排合并顺序、分配仓库锁、核验完成条件、清理任务资源。

### 7.2 合并流程

审核通过后，Router 向 Coder 下发集成指令，包含目标仓库、目标分支、已审核版本和验证要求。Coder 按以下顺序处理：

```text
读取目标分支最新版本
    ↓
在任务隔离环境中准备合并结果
    ↓
解决冲突并运行测试
    ↓
如果产生新的代码变化，提交 Reviewer 复核
    ↓
取得 Router 分配的目标分支写入锁
    ↓
确认目标分支没有偏离本轮集成基线
    ↓
将已验证的合并结果落到目标分支
    ↓
执行合并后验证
    ↓
提交 IntegrationReport
```

目标分支在此期间发生变化时，重新集成和验证，不覆盖其他任务或用户的新提交。

`IntegrationReport` 至少记录目标分支合并前后的 Commit、冲突处理情况、测试结果以及新发现的问题。

### 7.3 最终审核绑定交付版本

**审核通过只对特定的需求版本和代码版本有效。**

解决冲突、新补丁、修复测试都会产生新的待审内容。Reviewer 的交付复核必须覆盖这些变化，以及 Coder 之后的合并和测试记录。

最终代码与已审核版本完全一致时，可以只核对版本和测试证据；有新的代码变化时必须重新审核，不能沿用旧结论。

### 7.4 多仓库任务

一个任务涉及多个仓库时，每个仓库分别记录：

```text
repository_id
reviewed_commit
target_branch
integrated_commit
integration_status
verification_status
```

Super Agent 不承诺跨仓库原子交付。某个仓库已经合并、另一个失败时，任务进入阻塞状态并保留每个仓库的进度，不宣告整个任务完成。

默认只完成本地合并。推送、发布、部署是独立操作，是否执行由任务规格和 Router 策略决定。

### 7.5 清理

最终交付通过后，Router 先保存会话、报告、差异和版本信息，再清理系统创建的工作树和任务分支。

`git worktree remove` 默认要求工作树干净；`git branch -d` 会检查分支是否已经合并到上游或当前 `HEAD`。Super Agent 还会额外核对任务指定的目标分支，不只依赖当前工作目录的分支状态。

默认不使用强制删除。清理失败单独记录为 `cleanup_status: PENDING`，保留资源并提示用户，已经交付成功的任务不会因此被判为失败。

## 8. 新问题与新任务

Coder 和 Reviewer 都可以向 Router 提交 `NewTaskProposed`。发现问题时按性质处理：

- 原任务的要求还没完成：当前任务继续修复。
- 当前修改引入的回归：当前任务继续修复。
- 合并当前改动产生的冲突：当前 Coder 处理。
- 原范围之外的已有缺陷或新需求：编写新的 Task Specification。
- Harness 缺陷或独立的优化项：编写新的 Harness 任务。
- 外部问题导致当前任务无法验证或交付：当前任务进入阻塞，并建立依赖关系。

**不能把当前任务造成的问题拆成新任务，以此让原任务通过验收。**

新任务请求至少包含问题描述、发现证据、建议范围、验收标准，以及与原任务的关系。

Router 负责去重、检查任务预算和依赖、生成新 ID、创建新的 CRP 并排队。独立问题不阻塞原任务；必要的前置问题记录为依赖。

Harness 分析中的一般建议先进入优化记录，达到配置的建任务条件才创建任务，避免每次审核都衍生大量低价值的工作。

## 9. 权限继承与用户交互

### 9.1 权限继承

所有 Agent 使用 Router 的有效执行权限：

```text
Router Permission Policy
    ├── Coder
    │   └── 所有 Subagent
    └── Reviewer
        └── 所有 Subagent
```

Router 处于 `bypass` 时，Coder、Reviewer、Tester 和 Subagent 都继承 `bypass`。Router 切换模式后，运行中的成员在下一次工具调用时使用新模式。

Coder、Reviewer 和 Tester 的原生工具和 ToolScript 调用都受 Router 的启动参数（如 `--disallowed-tools`）、项目设置、已保存的会话规则和 SDK 更新约束。成员自身的启动限制也生效，拒绝优先于询问，询问优先于允许。重新连接 Router 会保留这些规则。成员等待审批期间策略有变，旧审批失效；读不到 Router 策略时，工具调用会被拒绝。

`bypass` 跳过其覆盖范围内的执行审批，显式 deny 规则、工具禁用、Hook 的明确拒绝和沙箱仍然有效，也不会获得操作系统原本没有授予的权限，见[权限模式与工具审批](./permissions.md)。

**执行权限与角色职责分开。** Reviewer 即使继承相同的权限，仍遵守“检查与报告，不直接修复业务代码”的职责约定。

Plan 是否需要用户确认由 `plan_approval` 单独配置，与工具执行审批分开。

### 9.2 所有交互经过 Router

```text
Subagent
    → 所属 Coder / Reviewer
    → Router
    → 用户
```

用户的回复沿关联的请求返回原会话。dcl 已经采用这种方式：普通子代理的计划审批由主代理统一发起，远程控制客户端也会收到同样的审批请求，哪一方先回答以哪一方为准。

每个审批请求包含：

```text
approval_id
task_id / pair_id
source_session_id
parent_session_id
request_type
request_payload
task_spec_version
permission_policy_version
status
```

多个任务同时等待确认时，Router 能准确显示“哪个任务、哪个 Agent、要确认什么”，用户批准后也不会恢复错误的会话。

在 Router 会话中，可以请 Router 用 `CrpSend` 给已经绑定的 Coder、Reviewer 或 Tester 发消息。消息默认进入该会话的队列，在下一个安全的模型调用之间送达，不会因为切换界面而绕过调度和审批。

## 10. Watcher：中断检测与恢复

Watcher 是确定性的监督组件，不依赖模型持续判断终端输出。它同时观察进程或连接状态、心跳、当前工具调用、任务阶段、等待原因以及最近的有效进展。

不同状态下 Watcher 的行为：

- 正常运行、工具仍在执行：不干预。
- 等待 Plan 或权限审批：不自动继续。
- 等待用户回答、依赖任务或人工处理：不自动继续。
- 会话意外结束，但任务未完成：检查后恢复。
- 连接断开、进程崩溃：重新连接，或从 Checkpoint 恢复。
- 没有有效进展，也没有合理的等待原因：尝试恢复。
- 已暂停、已取消、已完成：不自动恢复。
- 超过恢复次数或预算：上报 Router，进入阻塞或失败状态。

**没有聊天输出不等于卡死。** 长时间的测试或构建按工具状态和对应的超时判断。dcl 的后台任务已经使用心跳：心跳失联的任务退出活跃列表并标注结果未知，心跳恢复后重新显示为活跃。

### 恢复动作

内部使用结构化的恢复调用：

```text
resume_session(
  session_id,
  checkpoint_id,
  resume_reason,
  operation_id
)
```

`/continue` 是用户入口。底层按运行时的能力恢复，而不是机械地向输入框重复发送文本；任务仍在后台运行时，`/continue` 直接接回任务，不会重新执行。

恢复之前必须确认没有另一个执行实例在运行。dcl 用 Worker 进程占用锁保证这一点：进程退出或强制关机后锁自动释放，仍在运行的 Worker 不会被接管。如果旧实例仍可能继续写入，先停止或隔离它，再让新实例接管。

对状态不明的提交、合并和外部请求，先核对是否已经执行成功，再决定是否重试，避免重复的副作用。这与 dcl 处理异常关机的原则相同：未完成的任务标记为“结果未知，未自动重跑”，不把未知结果当成成功。

会话无法直接恢复时，可以创建替代会话，但它必须继承任务状态、检查点和历史引用，新旧会话 ID 都要提供给 Reviewer。

## 11. CLI 与 Desktop 交互

### 11.1 角色选择

在 dcl 中，用 `/role` 查看角色，`/role router` 切换为 Router，也可以用 `dcl --role router` 启动。可选角色为 Agent 和 Router。Coder、Tester 和 Reviewer 由宿主绑定到任务。

### 11.2 查看任务和测试证据

在 Router 会话输入 `/status` 查看任务状态，输入 `/tasks` 打开任务列表。用方向键选择任务，按 Enter 查看详情。完成的任务在 `Earlier in this session` 下。也可输入 `/tasks show task-001`，将编号换为实际任务 ID。成员作业详情中的 `t` 打开执行记录。任务状态变化会显示在 Router 终端中。

Tester 的阶段包括编写计划和测试（`AUTHOR`）、验证提交（`SUBMISSION`）和验证交付（`FINAL_DELIVERY`）。详情显示规范版本、轮次、当前或上次结果、各仓库提交、每项检查的数量、日志引文和路径。任务受阻时，先读 `Waiting` 所列原因；验证尚未完成时，`Pinned candidate` 列出本次验证固定的提交或快照。标为 `Previous result` 的报告只供回查。

Router 也可使用 `CrpShow` 读取相同证据。以下是一次通过检查的字段节选，路径和提交随任务变化：

```json
{
  "stage": "FINAL_DELIVERY",
  "verdict": "PASS",
  "spec_version": 1,
  "round": 1,
  "tested_versions": [{"repository_id":"repo","tested_commit_sha":"6fc9f57acf55249e8cba1e872a2e840d4a98ae9e"}],
  "acceptance_results": [{
    "criterion":"AC-001",
    "tests":[{
      "test_id":"content","result":"PASS","count":1,
      "quote":"1 content check passed",
      "log_path":"/tmp/.tmp8X734o/data/tasks/super-agent/task-001/artifacts/test-226bf11d-70ea-4ee1-8383-6bbe6a9af695.log"
    }]
  }]
}
```

### 11.3 成员设置

`/config` 中可编辑 Coder、Reviewer 和 Tester 的模型，以及 Tester 开关。命令行示例：

```sh
dcl config set superAgent.agents.tester.enabled true
dcl config set superAgent.agents.tester.model inherit
dcl config show
```

将 `inherit` 换成 Router 当前提供商下已启用的模型 ID 即可指定模型。指定模型不可用时会回退到 Router 模型并记录原因。Coder 和 Reviewer 的模型键分别为 `superAgent.agents.coder.model` 和 `superAgent.agents.reviewer.model`。开关对尚未绑定 Tester 的任务生效；已经绑定的任务仍需验证。

## 12. 状态、持久化与完成条件

### 12.1 任务阶段与运行状态分开

状态分为四个维度：

- `phase`：`DISCOVERING`、`PLANNING`、`IMPLEMENTING`、`REVIEWING`、`INTEGRATING`、`FINAL_REVIEW`、`FINALIZING`。
- `status`：`QUEUED`、`RUNNING`、`WAITING_USER`、`BLOCKED`、`RECOVERING`、`PAUSED`、`COMPLETED`、`FAILED`、`CANCELLED`。
- `agent_status`：`IDLE`、`RUNNING`、`WAITING_TOOL`、`WAITING_APPROVAL`、`INTERRUPTED`、`STOPPED`。
- `cleanup_status`：`NOT_STARTED`、`PENDING`、`COMPLETED`。

例如：

```yaml
phase: REVIEWING
status: RECOVERING

reviewer:
  agent_status: INTERRUPTED
```

表示任务仍处于审核阶段，只是 Reviewer 正在恢复。

### 12.2 持久化内容

需要持久化的内容：任务规格及其版本、CRP 与会话的关系、仓库与工作目录的映射、Plan 和审批、完整的执行事件、工具结果、审核报告、Harness 分析、集成结果、检查点和恢复记录。

任务成员等共享信息由全局目录管理，消息和工具调用写入各自的会话数据库；较大的日志、差异和测试产物保存为独立文件。状态文件沿用后台任务的写法：临时文件、落盘同步、原子替换，突然断电也不容易丢失状态。持久化数据位于受管理的数据目录，不会随任务工作树的清理而删除。

事件至少包含：

```text
event_id
task_id / pair_id
session_id / run_id
sequence
event_type
causation_id
timestamp
payload_ref
```

重要事件包括：

```text
PLAN_SUBMITTED
APPROVAL_REQUESTED / APPROVAL_RESOLVED
IMPLEMENTATION_SUBMITTED
REVIEW_COMPLETED
HARNESS_ANALYSIS_COMPLETED
INTEGRATION_COMPLETED
NEW_TASK_PROPOSED
SESSION_INTERRUPTED / SESSION_RESUMED
TASK_COMPLETED
```

事件和关键操作都带有去重标识。重启后从持久化状态继续，重复收到同一事件也不会再次合并、再次创建任务或重复通知。

### 12.3 完成条件

以下条件全部成立时，Router 才把任务标记为 `COMPLETED`：

1. **需求一致**：审核对应当前的 `spec_version`。
2. **实现通过**：Reviewer 的最终任务验收通过。
3. **版本一致**：最终交付内容与审核版本一致。
4. **集成完成**：所有 Git 目标都由 Coder 完成合并。
5. **验证完成**：已绑定 Tester 的任务需要交付版本的最终 PASS、宿主回执和匹配的日志引文，且 Reviewer 已批准同一版本。
6. **非 Git 目标完成**：文件差异、快照和验证结果已经登记。
7. **没有阻塞**：没有未处理的交付阻塞问题或审批。
8. **证据已保存**：会话、执行轨迹、审核报告和 Harness 报告已经持久化。

清理状态单独跟踪。只有优化价值、不影响交付的新任务，不影响原任务完成。

## 13. 参考配置

下列 YAML 用于说明架构参数。实际成员配置使用 `settings.json` 的 `superAgent.agents` 或第 11.3 节的命令。

```yaml
router:
  model: default

agents:
  coder:
    model: null
  tester:
    enabled: true
    model: null
  reviewer:
    model: null

permissions:
  inherit_from_router: true
  inherit_to_subagents: true

approvals:
  plan: manual
  execution: inherit_router

git:
  discovery: task_targets
  auto_init: false
  isolation: worktree

  branch_creator: router
  merge_executor: coder
  conflict_resolver: coder
  cleanup_executor: router

  auto_push: false
  force_cleanup: false

review:
  require_coder_session_id: true
  include_previous_sessions: true
  include_subagent_sessions: true
  analyze_execution_trace: true
  generate_harness_report: true
  verify_final_delivery: true
  max_rounds: 5

scheduler:
  max_concurrent_pairs: 3
  serialize_target_branch_writes: true
  serialize_non_git_path_writes: true
  max_spawned_tasks_per_task: 5

watcher:
  heartbeat_interval_seconds: 10
  default_progress_timeout_seconds: 300
  max_recovery_attempts: 3
  retry_backoff: exponential
  resume_waiting_approval: false
  resume_paused_tasks: false
  resume_cancelled_tasks: false

storage:
  persist_sessions: true
  persist_tool_events: true
  persist_checkpoints: true
  redact_secrets: true
```

每个任务还可以单独配置调用预算、执行期限和工具超时。达到限制时上报 Router，不再无限地修复、恢复或衍生新任务。

## 总结

- **Router** 负责调度和交互。
- **Coder** 负责实现、修复、合并和测试。
- **Tester** 负责验证固定版本并提交带日志引文的测试报告。
- **Reviewer** 负责任务验收和执行过程分析。
- **Watcher** 负责中断检测与恢复。
- 在 Router 会话用 **`/tasks`** 查看任务和成员证据，用 **`/role`** 查看或切换角色。

## 相关文档

- [内置工具](./tools.md)
- [计划模式](./plan-mode.md)
- [权限模式与工具审批](./permissions.md)
- [会话消息](./session-messages.md)
- [代理团队](./agent-teams.md)
- [工作流](./workflows.md)
- [代码审查与安全审查](./code-review.md)
- [数据目录](./data-directory.md)
