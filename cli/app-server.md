# Codex 协议服务（dcl app-server）

`dcl app-server` 在标准输入输出上提供与 `codex app-server` 兼容的 JSON-RPC 协议。为 Codex 编写的客户端只要把启动的程序从 `codex` 换成 `dcl`，就能以 dcl 为后端：新建和恢复线程、发送消息、实时查看回复和工具调用、审批、中断，以及浏览已有会话。

例如 ds-harness-remote 的 CodeX 后端会执行 `<程序> app-server`，把它的 codex 命令配置为 `dcl` 即可，Remote 端不需要改动。从安装到在手机上使用的完整步骤见[用手机远程使用 dcl](./remote-phone.md)。

每个线程的回合由一个无头 dcl 进程执行，使用的引擎、工具、权限规则和会话存储与终端里的 dcl、Desktop 相同。这个进程在回合之间保留，MCP 服务器等只在第一个回合启动一次；切换模型、思考强度、权限模式或目录时换一个新进程，空闲 10 分钟后关闭。一个线程就是一个 dcl 会话，在 `dcl --resume` 和 Desktop 中同样可见。

需要标准 ACP 的编辑器请使用 [ACP 服务](./acp.md)。

## 启动

```bash
dcl app-server
```

客户端负责启动这个进程，每行一条 JSON 消息。与 Codex 相同，消息里没有 `jsonrpc` 字段。常用的启动参数放在 `app-server` 之前：

- `--data-dir <目录>`：使用指定的数据目录，默认与 dcl 相同。
- `--permission-mode <模式>`：所有回合固定使用这个权限模式，忽略客户端的审批策略。

## 支持的方法

- `initialize`，以及随后的 `initialized` 通知。
- `account/read`：不需要 OpenAI 登录，返回 `requiresOpenaiAuth: false`。模型凭据来自 dcl 自己的 provider 配置。
- `model/list`：所有已启用 provider 中已启用的文本模型，ID 形如 `provider::model`。`isDefault` 标出 dcl 的默认模型。
- `project/list`、`project/create`：列出 dcl 项目的目录，以及已有会话所在、不属于任何项目的目录。新建项目会在 dcl 中创建同名项目并信任该目录，同一目录重复创建会返回已有的项目。
- `thread/start`、`thread/resume`、`thread/fork`：新建、恢复或复制线程。新线程在第一个回合时才写入会话存储，在此之前读取会得到空的回合列表。
- `thread/list`：按更新时间列出会话，支持 `cwd`、`archived`、`searchTerm`（按标题）、排序和分页。
- `thread/read`、`thread/turns/list`：读取线程和保存的回合。每条用户消息开始一个回合，回合 ID 是该用户消息的 ID。正在运行的回合使用实时的回合 ID。回放的思考和工具输出每条最多约 8 KiB，超出时保留开头和结尾并注明省略的字数；会话里保存的完整内容不变。
- `thread/name/set`、`thread/archive`、`thread/unarchive`、`thread/unsubscribe`、`thread/settings/update`。
- `turn/start`：开始一个回合，立即返回回合 ID，输出通过通知推送。输入支持文本、图片 URL（含 data URL）、本地图片和文件提及。
- `turn/steer`：向正在运行的回合追加消息。
- `turn/interrupt`：中断正在运行的回合。该回合记为已中断，用户消息保留在其中，线程随后可以继续使用。

## 回合中的通知

- `turn/started`、`turn/completed`：回合开始和结束。结束状态为 `completed`、`interrupted` 或 `failed`。
- `thread/status/changed`：回合运行时为 `active`，等待审批时带 `waitingOnApproval`，结束后为 `idle`。
- `item/started`、`item/completed`：每个条目开始和完成。
- `item/agentMessage/delta`、`item/reasoning/textDelta`：回复正文和思考内容的增量。

dcl 的输出按以下方式转换为 Codex 条目：

- 回复正文为 `agentMessage`，思考内容为 `reasoning`。
- Bash 为 `commandExecution`，带输出和退出码。
- Edit、MultiEdit、Write、NotebookEdit、ApplyPatch 为 `fileChange`，带文件路径和改动内容。
- MCP 工具为 `mcpToolCall`，其他工具为 `dynamicToolCall`。

## 沙箱

客户端在 `thread/start`、`thread/resume` 或 `turn/start` 中设置的 `sandbox`（或 `sandboxPolicy`）按以下方式传给该会话的 dcl 子进程：

- `read-only`：以 `--sandbox read-only` 启动，命令只能写系统临时目录，dcl 的写文件工具一律拒绝；
- `danger-full-access`，或 `sandboxPolicy` 为 `externalSandbox`：以 `--sandbox danger-full-access` 启动，命令不进 dcl 的沙箱；
- `workspace-write`，或客户端没有设置：不传参数，按 dcl 自己的[沙箱设置](./sandbox.md)运行（默认就是 `workspace-write`）。客户端通常默认发送这个值，不显式传递，是为了在没有沙箱后端的平台（例如 Windows）上命令照常运行。

会话中途改变沙箱选择时，下一轮会启动新的子进程并恢复同一会话。

## 审批

客户端设置的审批策略按以下方式对应 dcl 的权限模式：

- `never`：使用 dcl 的 `bypass` 权限模式，工具不经确认直接执行，`workspace-write` 不额外限制写入目录。只读沙箱（`read-only`）配合 `never` 时，需要确认的工具会被拒绝。
- `on-request`（Codex 的默认策略），或客户端没有设置策略：使用 dcl 的 [`auto` 权限模式](./auto-mode.md)。普通的读写文件和命令直接执行，危险命令、受保护路径、本地/内网地址等仍发给客户端审批。没有配置自动模式分类器时，访问未预先放行的公网网站也会发给客户端审批。
- 其他策略（例如 `untrusted`）：使用 `ask` 权限模式，需要确认的工具都会发给客户端审批。哪些工具需要确认，取决于 dcl 的[权限规则](./permissions.md)。

文件工具的审批请求为 `item/fileChange/requestApproval`，其他工具为 `item/commandExecution/requestApproval`。客户端回复 `accept` 时只允许这一次。回复 `acceptForSession` 时允许这一次，并在本会话剩余时间内不再询问同类调用：

- `WebFetch`：同一个网站；
- `Bash`：完全相同的简单命令。含有管道、重定向、`;`、`&&`、`$`、括号或换行的命令只允许这一次，因为 dcl 的命令规则不匹配这类命令；含有 `*` 或 `\` 的命令也只允许这一次，因为它们在规则中有通配和转义含义；
- `Python` 和文件修改（`Write`、`Edit`、`MultiEdit`、`NotebookEdit`、`ApplyPatch`）：只允许这一次。对文件工具整体放行会连带放行受保护路径（`.git`、shell 配置文件等）的修改，所以不这样做；在 `auto` 模式下普通文件修改本来就不需要确认；
- 其他工具（例如 MCP 工具）：同一个工具。

这些规则只对当前会话生效，不写入设置文件。回复 `decline` 时拒绝，条目状态为 `declined`。回复 `cancel` 时拒绝并中断回合。审批结束或回合先结束时，服务会发送 `serverRequest/resolved`。

## 快速验证

仓库中的 `scripts/app_server_smoke.py` 是一个最小客户端，可以在本机检查整条链路：

```bash
python3 -u scripts/app_server_smoke.py dcl ~/my-project "用Bash工具执行 echo hi" "上一轮执行了什么？"
```

脚本在同一线程中依次执行每条消息，自动接受审批，然后列出该目录的线程，重启服务并恢复线程，打印保存的回合。设置 `APP_DECLINE=1` 改为拒绝审批。设置 `APP_INTERRUPT=8` 会在最后一个回合开始 8 秒后中断它。`APP_APPROVAL` 设置线程的审批策略，默认为 `on-request`。`DCL_APP_ARGS` 用于传入额外的 dcl 参数，例如 `--data-dir`。
