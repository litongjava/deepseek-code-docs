# ACP 服务（dcl acp）

`dcl acp` 在标准输入输出上提供 [Agent Client Protocol](https://agentclientprotocol.com)（ACP）服务。支持 ACP 的编辑器和远程客户端（例如 Zed、ds-harness-remote）可以把 dcl 当作后端：新建会话、发送提示词、实时查看回复和工具调用、审批工具、中断，以及浏览和恢复已有会话。

每个会话的提示词由一个无头 dcl 进程执行，使用的引擎、工具、权限规则和会话存储与终端里的 dcl、Desktop 完全相同。这个进程在提示词之间保留，MCP 服务器等只启动一次；切换模型时换一个新进程，空闲 10 分钟后关闭。ACP 里创建的会话在 `dcl --resume` 和 Desktop 中同样可见，反过来也一样。

## 启动

```bash
dcl acp
```

客户端负责启动这个进程并通过 JSON-RPC 2.0（每行一条消息）与它通信，一般不需要手动运行。常用的启动参数放在 `acp` 之前：

- `--data-dir <目录>`：使用指定的数据目录，默认与 dcl 相同（`DEEPSEEK_CODE_DATA_DIR` 或 `~/.deepseek-code`）。
- `--permission-mode <模式>`：每个回合使用的权限模式，例如 `ask` 让每次需要确认的工具都经客户端审批。不传时沿用 dcl 的默认值。

```bash
dcl --permission-mode ask acp
```

环境变量 `DCL_ACP_MODEL` 可以为新会话指定初始模型（`provider::model` 或模型 ID）。

## 支持的方法

- `initialize`：声明支持加载会话（`loadSession`）和会话列表（`sessionCapabilities.list`）。提示词接受文本、文件链接（`resource_link`）和嵌入的文本资源。
- `session/new`：在已存在的绝对目录中新建会话。第一次发送提示词时创建会话记录。
- `session/prompt`：执行一个回合，结束时返回 `stopReason`（`end_turn`、`max_tokens` 或 `cancelled`）。
- `session/cancel`：中断正在执行的回合。该回合在会话中记为已取消，会话随后可以继续使用。
- `session/list`：按更新时间从新到旧列出会话，可用 `cwd` 只列某个目录的会话，每页 100 条，用返回的 `nextCursor` 继续读取。已归档的会话不列出。
- `session/load`：恢复已有会话。先用 `session/update` 回放保存的对话，再返回响应。回放的工具调用 ID 与实时回合中的相同，客户端可以据此去重。
- `session/set_model`：为之后的回合切换模型。

回合中的输出通过 `session/update` 推送：

- `agent_message_chunk`：回复正文。
- `agent_thought_chunk`：思考内容。
- `tool_call` 与 `tool_call_update`：工具调用、执行结果和状态。Bash 的结果显示为终端输出。
- `user_message_chunk`：仅在加载会话回放历史时出现。

## 模型

`session/new` 和 `session/load` 的响应带有 `models`：

- `availableModels`：所有已启用 provider 中已启用的文本模型，ID 形如 `provider::model`。
- `currentModelId`：新会话为 dcl 的默认模型（`/model` 保存的默认值，或默认 provider 的第一个模型）；加载的会话为它上次使用的模型。

用 `session/set_model` 传入列表中的 ID 即可切换，切换对之后的回合生效。

## 工具审批

需要确认的工具调用会以 `session/request_permission` 发给客户端，选项为单次允许（`allow_once`）、本会话允许（`allow_always`，规则与 [Codex 协议服务的 `acceptForSession`](./app-server.md#审批) 相同，只对当前会话生效）和单次拒绝（`reject_once`）。拒绝的工具不会执行，模型会收到拒绝结果并继续回复。审批等待期间发送 `session/cancel` 会中断该回合，工具不会执行。

哪些工具需要确认，取决于权限模式和[权限规则](./permissions.md)，与终端中的 dcl 一致。

## 快速验证

仓库中的 `scripts/acp_smoke.py` 是一个最小 ACP 客户端，可以在本机检查整条链路：

```bash
python3 -u scripts/acp_smoke.py dcl ~/my-project "用Bash工具执行 echo hi" "上一条执行了什么？"
```

脚本依次发送每条提示词并自动允许审批，然后列出该目录的会话，重启 `dcl acp` 并加载会话，打印回放的历史。设置 `ACP_REJECT=1` 改为拒绝审批；设置 `ACP_CANCEL=6` 会在最后一条提示词发出 6 秒后取消它。
