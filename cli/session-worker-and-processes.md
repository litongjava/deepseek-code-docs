# 会话 Worker 与进程模型

在交互式 dcl 中，终端前台负责显示和输入，常驻 Worker 负责执行回合、维持 MCP 连接。要判断两个进程是不是在重复执行任务，先看会话 ID、进程角色和活动状态，不能只数进程。

## 运行形态总览

| 运行形态 | 在哪里执行回合 |
|---|---|
| 交互式 `dcl` | 一个会话至多绑定一个活跃的常驻 Worker。同一个前台进程可通过 `/resume`、`/new` 切换会话 |
| 非交互式 `dcl -p`、`dcl query`、`dcl agent` | 在当前 dcl 进程内执行工具循环与 MCP，完成后退出，不为这个回合启动常驻 Worker |
| Desktop 或 `dc-server` | 多个会话可以在同一宿主进程内并发运行，不按会话派生 CLI 常驻 Worker。电脑操作辅助进程也不是会话 Worker |

## CLI 交互模式的三进程结构与 IPC 通信

一个终端连接到运行中的 Worker 时，通常能看到三个相关 PID。监督进程启动并看护执行进程；前台通过本机进程间通信（IPC）直接连接执行进程，不经监督进程转发。

```text
监督进程 (supervisor_pid)
  └─ 执行进程 (child_pid) ←── 本地 IPC ──→ 终端前台 dcl
       ├─ 接收回合与 MCP 控制请求
       ├─ 执行模型请求与工具循环
       └─ 持有该会话的常驻 stdio MCP 服务进程
```

### 本地 IPC 端点

本地通信单帧上限为 16 MiB。

- **Windows**：使用命名管道 `\\.\pipe\deepseek-code-session-<worker_id>`，限制为当前用户访问。
- **macOS / Linux**：优先在系统临时目录（`TMPDIR`）下创建 Unix Domain Socket `deepseek-code-<compact_id>.sock`；完整路径不足 104 字节才可用，放不下时改试 `/tmp`（见[故障排查](./troubleshooting.md#启动时报-session-worker-startup-failed)）。

### 磁盘元数据目录

Worker 状态保存在数据目录的 `state/workers/<session_id>/` 下（见[数据目录](./data-directory.md)）：

| 路径 | 作用 |
|---|---|
| `state/workers/<session_id>/current.json` | 指向当前活跃或最近一次 Worker 的 `<worker_id>` |
| `state/workers/<session_id>/startup.lock` | 跨前端串行化 Worker 启动与异常恢复的文件锁 |
| `state/workers/<session_id>/<worker_id>/worker.json` | 记录 `id`、`session_id`、`endpoint`、`status`、`supervisor_pid`、`child_pid`、`heartbeat_ms`、`active_job`、`error` |
| `state/workers/<session_id>/<worker_id>/session-owner.json` | 绑定该 Worker 所属的会话地址与会话实例标识（`incarnation`） |
| `state/workers/<session_id>/<worker_id>/host.lock`、`supervisor.lock` | Host 与 Supervisor 的进程存活锁 |
| `state/workers/<session_id>/<worker_id>/stderr.log` | Worker 标准错误日志，用于排查启动或 MCP 连接失败 |

---

## Worker 生命周期：按需启动、空闲退出与手动停止

1. **按需启动**：提交回合、绑定执行环境或操作 Worker 侧的 MCP 服务时，前台会连接已有 Worker 或启动一个。会话占用记录与 `startup.lock` 防止多个前台同时启动同一会话的 Worker。
2. **600 秒空闲自动退出**：
   - 当会话没有正在进行的回合、没有受管后台 Shell、且没有运行中的受管后台子代理时，空闲计时满 **600 秒（10 分钟）** 后 Worker 会自动退出（`idle timeout (600s)`）。后台子代理刚结束时，从它退出后重新计时。终端前台不必退出。
   - 下次在该会话继续发送消息或操作 MCP 时，会重新拉起一个新的 Worker 实例（生成新的 `worker_id` 以及新的 `supervisor_pid`、`child_pid`）。
3. **手动停止空闲 Worker**：
   - 在交互会话用 `/tasks shutdown-worker`；也可以不打开会话，直接从终端停止指定会话的空闲 Worker：
     ```bash
     dcl sessions shutdown-worker <SESSION_ID>
     ```
4. **崩溃与异常关机恢复**：
   - 若执行进程崩溃或机器异常断电，前台会检查进程锁等信息。需要修复时，只有确认旧进程不再占用，才会把旧指针和占用记录归档到 `state/workers/<session_id>/recovery-<ID>/`。无法确认时不要手动删除锁文件。系统不会自动重放结果不明的任务，详见[异常关机后的后台任务](./data-directory.md#异常关机后的后台任务)。

---

## 会话并发与锁文件

同一个会话可能同时出现在多个终端或 Desktop 中，系统通过三类独立租约区分“界面打开”、“正在执行”和“消息消费”：

| 锁 / 租约路径 | 持有者 | 作用 |
|---|---|---|
| `state/presence/<incarnation>.lock` | 交互式 REPL 前台 | 标识会话处于打开状态，供[会话消息](./session-messages.md)区分“开着但空闲（`next_recipient_turn`）”与“已关闭（`next_resume`）”；非交互 `dcl -p` 不持有此锁 |
| `state/locks/session-execution/<incarnation>.lock` | 当前正在执行回合的一端（Worker Host、非交互 `dcl -p` 或 Desktop） | 保证同一会话同时只有一个执行端推进回合；当另一端正在执行时，交互端可只读观察，避免双写冲突 |
| `state/locks/session-message/<incarnation>.lock` | 当前回合中的消息消费者 | 标识回合正在运行且可接收跨会话插队消息（`next_safe_model_boundary`） |

> 若会话当前仅在交互终端打开且处于空闲（持有 `presence` 锁，未持有执行租约），外部运行 `dcl --resume <ID> -p "..."` 仍可获得执行租约跑完一轮；原交互终端会自动切入只读观察显示过程，结束后恢复可输入状态。反之，若原会话正在执行回合，外部 `--resume -p` 会被拒绝提交。

---

## 除主进程与 Worker 外的其他子进程

一次会话运行过程中，还可能按需派生以下独立子进程（各自拥有独立 PID）：

- **stdio MCP Server 进程**：交互模式下挂在 Worker Host 下随 Worker 生命周期保活（见 [MCP 服务](./mcp.md)）；非交互模式下由当前 `dcl` 进程直接启动并在结束时回收。
- **后台子代理与工作流**：[工作流](./workflows.md)中的 `agent()` 会启动 `dcl -p` 子进程。后台 `Agent` 也可以有自己的进程。相反，[代理团队](./agent-teams.md)的 `TeamSpawn` 在队长回合内并发运行，队员有独立会话不等于各有一个进程。
- **受管后台 Shell 与 PTY Supervisor**：由工具启动的后台命令或交互式 PTY 命令及其看护进程。
- **语言服务器（LSP）**：按工作区与语言按需启动的托管 LSP 进程（见[语言服务器（LSP）](./lsp.md)）。

---

## 常用查看与排查命令

- **查看本机在线登记的 CLI 会话与 Worker（Linux）**：`dcl sessions live` / `dcl sessions live --json`（见[本地协调与运行中的会话](./local-coordination.md)）。
- **查看存活的 MCP Host 与服务器**：`dcl mcp hosts`。
- **停止空闲持久 Worker**：`dcl sessions shutdown-worker <SESSION_ID>`。
- **定位进程日志与卡顿**：
  - Worker 启动/宿主日志：`state/workers/<session_id>/<worker_id>/stderr.log`
  - 前台终端日志：`diagnostics/logs/cli-<PID>.log`
  - Windows 进程树资源采样：`diagnostics/logs/resources/process-<PID>-<启动时间>.jsonl`（详见[故障排查](./troubleshooting.md)）
