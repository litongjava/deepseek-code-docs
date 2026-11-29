# 会话 Worker 与进程模型

DeepSeek Code **不是**简单的“1 个 Worker = 1 个 Session = 1 个 PID”。进程与会话的映射取决于运行形态（CLI 交互模式、CLI 非交互模式、Desktop 桌面端）以及是否启用了子代理或外部服务。

## 运行形态总览

| 运行形态 | 引擎挂载方式 | 与 Session / PID 的关系 | 说明 |
|---|---|---|---|
| **CLI 交互模式（`dcl` REPL）** | `McpHost::RemoteWorker` ⇄ `McpHost::Resident` | 逻辑上 **1 个活跃会话最多绑定 1 个持久 Worker**；Worker 活跃时共有 **3 个关联进程 PID**，Worker 空闲停止后只剩 **1 个**前台 PID | 前台终端与执行宿主分离；同一前台 PID 可通过 `/resume`、`/new` 切换不同会话 |
| **CLI 非交互模式（`dcl -p` / `query` / `agent`）** | `McpHost::Local` | **1 次执行 = 1 个进程 PID** | 不拉起持久 Worker，直接在当前 `dcl` 进程内执行工具循环与 MCP，完成后退出 |
| **Desktop 桌面端（`dcd` / `dcd-server`）** | 同进程内并发执行 | 所有会话共享**同一个 Desktop / Bridge 进程 PID** | 各会话回合作为异步任务在进程内运行，不按会话派生持久 Worker；`src-tauri/worker/` 是电脑操作（computer-use）辅助进程，不是会话 Worker |

---

## CLI 交互模式的三进程结构与 IPC 通信

交互式 `dcl` 启动并打开会话后，前台界面与实际执行模型的宿主解耦：

```text
终端前台 dcl (PID A, McpHost::RemoteWorker)
  │  负责 TUI 渲染、键盘输入、只读观察与命令分发
  │
  ├── 本地 IPC（Windows 命名管道 / Unix Domain Socket）
  │
  ▼
Worker Supervisor (supervisor_pid, DEEPSEEK_CODE_SESSION_SUPERVISOR)
  │  负责守护、心跳保活与异常退出清理
  │
  └── 派生并看护
        │
        ▼
      Worker Host / Engine (child_pid, DEEPSEEK_CODE_SESSION_HOST, McpHost::Resident)
        ├─ 执行模型请求与工具循环
        ├─ 持有该会话的常驻 stdio MCP Server 子进程
        └─ 监听本地 IPC，接收前台提交的回合与 MCP 控制请求
```

### 本地 IPC 端点

- **Windows**：使用命名管道 `\\.\pipe\deepseek-code-session-<worker_id>`。
- **macOS / Linux**：优先在系统临时目录（`TMPDIR`）下创建 Unix Domain Socket `deepseek-code-<compact_id>.sock`；若路径超过 `sun_path` 长度限制（104 字节），自动回退到 `/tmp`（见[故障排查](./troubleshooting.md#启动时报-session-worker-startup-failed)）。

### 磁盘元数据目录

Worker 状态保存在数据目录的 `state/workers/<session_id>/` 下（见[数据目录](./data-directory.md)）：

| 路径 | 作用 |
|---|---|
| `state/workers/<session_id>/current.json` | 指向当前活跃或最近一次 Worker 的 `<worker_id>` |
| `state/workers/<session_id>/startup.lock` | 跨前端串行化 Worker 启动与异常恢复的文件锁 |
| `state/workers/<session_id>/<worker_id>/worker.json` | 记录 `id`、`session_id`、`endpoint`、`status`、`supervisor_pid`、`child_pid`、`heartbeat_ms`、`active_job`、`error` |
| `state/workers/<session_id>/<worker_id>/session-owner.json` | 绑定该 Worker 所属的会话地址与 incarnation |
| `state/workers/<session_id>/<worker_id>/host.lock`、`supervisor.lock` | Host 与 Supervisor 的进程存活锁 |
| `state/workers/<session_id>/<worker_id>/stderr.log` | Worker 标准错误日志，用于排查启动或 MCP 连接失败 |

---

## Worker 生命周期：按需启动、空闲退出与手动停止

1. **按需懒启动与单活排他**：
   - 打开交互终端时，只有首次提交回合或触发 Worker 侧 MCP 操作时才会调用 `ensure_worker()`。
   - 通过 `SessionClaim` 与 `startup.lock` 保证同一个 `session_id` 在同一时刻最多只有 **1 个**存活的持久 Worker。
2. **600 秒空闲自动退出**：
   - 当会话没有正在进行的回合、没有受管后台 Shell、且没有运行中的受管子代理时，空闲计时满 **600 秒（10 分钟）** 后 Worker 会自动退出（`idle timeout (600s)`），`worker.json` 的 `status` 变为 `"stopped"`，其持有的 `supervisor_pid` 与 `child_pid` 结束，只保留终端前台进程。
   - 下次在该会话继续发送消息或操作 MCP 时，会重新拉起一个新的 Worker 实例（生成新的 `worker_id` 以及新的 `supervisor_pid`、`child_pid`）。
3. **手动停止空闲 Worker**：
   - 可以不打开会话，直接从终端停止指定会话的空闲持久 Worker：
     ```bash
     dcl sessions shutdown-worker <SESSION_ID>
     ```
4. **崩溃与异常关机恢复**：
   - 若执行进程崩溃或机器异常断电，新启动的前端会通过探测进程锁确认旧进程已退出，自动解除旧占用并将旧指针归档到 `state/workers/<session_id>/recovery-<ID>/`，不会丢失已有历史或重放未知任务，详见[异常关机后的后台任务](./data-directory.md#异常关机后的后台任务)。

---

## 会话并发与锁文件

同一个会话可能同时出现在多个终端或 Desktop 中，系统通过三类独立租约区分“界面打开”、“正在执行”和“消息消费”：

| 锁 / 租约路径 | 持有者 | 作用 |
|---|---|---|
| `state/presence/<incarnation>.lock` | 交互式 REPL 前台 | 标识会话处于打开状态（`PresenceLease`），供[会话消息](./session-messages.md)区分“开着但空闲（`next_recipient_turn`）”与“已关闭（`next_resume`）”；非交互 `dcl -p` 不持有此锁 |
| `state/locks/session/<session_id>`（执行租约） | 当前正在执行回合的一端（Worker Host、非交互 `dcl -p` 或 Desktop） | 保证同一会话同时只有一个执行端推进回合；当另一端正在执行时，交互端会自动进入只读观察模式，避免双写冲突 |
| `state/locks/session-message/<incarnation>.lock` | 当前回合中的消息消费者 | 标识回合正在运行且可接收跨会话插队消息（`next_safe_model_boundary`） |

> 若会话当前仅在交互终端打开且处于空闲（持有 `presence` 锁，未持有执行租约），外部运行 `dcl --resume <ID> -p "..."` 仍可获得执行租约跑完一轮；原交互终端会自动切入只读观察显示过程，结束后恢复可输入状态。反之，若原会话正在执行回合，外部 `--resume -p` 会被拒绝提交。

---

## 除主进程与 Worker 外的其他子进程

一次会话运行过程中，还可能按需派生以下独立子进程（各自拥有独立 PID）：

- **stdio MCP Server 进程**：交互模式下挂在 Worker Host 下随 Worker 生命周期保活（见 [MCP 服务](./mcp.md)）；非交互模式下由当前 `dcl` 进程直接启动并在结束时回收。
- **后台子代理（`Agent` / 代理团队 / 工作流）**：如 `workflows` 中的 `agent()` 或后台子代理，会派生独立的 `dcl` 子进程并拥有各自的 `session_id`（见[代理团队](./agent-teams.md)、[工作流](./workflows.md)）。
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
