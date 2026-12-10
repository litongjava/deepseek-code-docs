# SDK 与 stream-json 协议

`dcl` 可以作为 Agent SDK 的后端运行：宿主程序以子进程启动 `dcl`，在 stdin/stdout 上逐行交换 JSON（NDJSON），一个进程内可以连续进行多轮对话，并在对话过程中处理工具审批、Hook 回调和宿主提供的 MCP 工具。协议与参考 CLI 的 stream-json 控制协议一致，为该协议编写的 SDK 可以直接驱动 `dcl`。

Java 项目可以使用 [agent-cli-sdk](https://github.com/litongjava/deepseek-code-java-sdk)，见下文 [Java SDK](#java-sdk)。

## 启动

```bash
dcl --input-format stream-json --output-format stream-json \
    --permission-mode default --permission-prompt-tool stdio
```

- `--input-format stream-json` 要求 `--output-format stream-json`。
- `--include-partial-messages`：额外输出 `stream_event` 增量事件。
- `--replay-user-messages`：回显收到的每条用户消息（带 `uuid`）；回合进行中发送的消息在交付给模型时才回显，见下文“回合进行中发送的消息”。
- `--permission-prompt-tool stdio`：工具审批交给宿主（SDK 模式下默认如此，参数用于兼容）。
- 其它参数（`--model`、`--system-prompt`、`--allowedTools`、`--max-turns`、`--json-schema`、`--resume` 等）与非交互模式相同。

stdin 关闭后，`dcl` 处理完已排队的消息再退出。如果当前会话仍持有受管后台工作（`Bash(run_in_background: true)`、`Monitor` 或后台 `Agent`），即使上游已经关闭 `stdin`，`dcl` 也会继续在本地零请求等待，待任务完成后按 `<task-notification>` 自动运行通知回合、输出后续 `assistant`/`result` 帧，全部收尾后再退出；`Bash(detach: true)` 启动的非受管常驻服务不会阻塞退出。通知回合同样受 `--max-turns` 约束，并在执行期间继续响应 `interrupt`、`set_permission_mode` 与只读查询控制请求（`mcp_status`、`get_context_usage`、`get_settings`）。

## 宿主发送的消息

用户消息：

```json
{"type":"user","message":{"role":"user","content":"列出 src 下的文件"},"parent_tool_use_id":null,"uuid":"6f0c…"}
```

`content` 可以是字符串，也可以是内容块数组（`text`、`image`）。`uuid` 可选；没有时 `dcl` 自动生成。`session_id` 省略、为空或为 `"default"` 时都视为当前会话。

### 本地斜杠命令

SDK 的纯文本 `user` 消息和 `dcl -p` 支持下列八个内置命令。dcl 在本地解析命令，成功结果的 `num_turns` 为 `0`。压缩本身仍会向会话的提供商发送压缩请求。

| 输入 | 用途 |
|---|---|
| `/compact [focus]` | 压缩当前会话，可在命令后写明摘要应保留什么 |
| `/help` | 查看命令目录 |
| `/alias` | 列出当前项目的别名及无效文件 |
| `/status` | 查看会话状态 |
| `/context` | 查看上下文用量 |
| `/cost`、`/cost local` | 查看本地费用统计 |
| `/history` | 读取当前会话的历史记录 |
| `/model`、`/model list` | 查看当前模型或列出可用模型 |

例如，向已有历史的会话发送：

```json
{"type":"user","message":{"role":"user","content":"/compact 保留接口设计的决定"}}
```

手动压缩沿用 [CLI 的重试与摘要回退规则](./context-and-cost.md#responses-原生压缩)。成功时只提交一个压缩边界，SDK 收到带 `reason: "manual_compact"` 和 `boundary_id` 的 `context_reset`、完成提示 `compaction_notice`，最后收到一个 `result`。摘要生成失败时保留原历史，最后的 `result` 带有 `is_error: true`、`subtype: "error_during_execution"` 和说明原因的 `error`。

这些名称优先匹配内置命令。目录中的其他名称若与已安装、可由用户调用的技能同名，会按平常的技能流程执行；否则返回错误，例如 `/debug is not available in SDK mode`。未知的斜杠文本（如 `/foo`）以及含图片的用户帧仍进入普通模型回合。

`/status`、`/context`、`/cost` 和 `/history` 使用表中形式以外的参数时返回 `Unsupported arguments for a headless inspection command`。用 `/model` 尝试切换模型会收到 `Model changes require the set_model control request or the --model option`。

### 回合进行中的用户消息

上一轮还没结束时（工具正在运行、模型正在回答，或正在等待审批）再发送一条普通用户消息，`dcl` 不会打断当前工具。它把消息放进与交互式模式相同的持久队列，在下一个安全边界——当前工具批次全部结束、工具结果记录完成之后，发出下一次模型请求之前——交给模型。模型的下一轮请求同时包含工具结果和这条消息，并把它当作本轮的用户指示继续处理。

- 判断规则与交互式输入一致：纯文本会被引导；以 `/`、`!` 或 `# ` 开头的命令、控制帧、带初始 Hook 的消息、指定其它会话的消息和后台任务通知仍按下一轮处理。
- 多条消息按到达顺序交付，每条只交付一次。若本轮在没有下一个工具边界时结束（例如模型直接给出最终回答），尚未交付的消息作为下一轮的用户消息运行，既不丢失也不重复。
- 取消或中断本轮（`interrupt`）不会丢弃未交付的消息，它们在下一轮运行；`cancel_async_message` 只能取消尚未交付的引导消息，已经交给模型的返回 `cancelled: false`。
- 只有带文本的消息会被引导；`content` 仅为图片的消息仍按下一轮处理。等待工具审批或 Hook 回调时发送的消息同样排队，等审批结束后的工具边界再交付。
- 交付的消息写入会话记录，`--resume` 后的历史包含它，并且不会作为工具结果的附注重复保存。
- 交付时输出事件：`{"type":"queued_input","text":"…","content":"…","origin":"queue-input-<id>"}`。`origin` 是该持久队列项在交接时生成的标识。
- 使用 `--replay-user-messages` 时，引导消息在**交付时**（而不是收到时）以原始信封回显，`uuid` 为宿主发送时提供的值；交付前不会出现在 stdout。
- 宿主关闭 stdin 且本轮仍需要 Hook 或 MCP 回调时，排队中的引导消息与其它待处理消息一起丢弃，只返回一个错误 `result`。

控制请求：

```json
{"type":"control_request","request_id":"req_1","request":{"subtype":"initialize"}}
```

宿主可在 `initialize` 请求的子代理定义中预加载技能，例如在 `request.agents` 下指定 `{"coordinator":{"description":"分派任务","prompt":"为队员准备任务说明","skills":["task-template"]}}`。dcl 将技能正文放入该子代理的上下文。见 [Java 子代理配置](/sdk/java/tools-agents#子-agent-与结构化输出)。

`dcl` 用 `control_response` 回答：

```json
{"type":"control_response","response":{"subtype":"success","request_id":"req_1","response":{…}}}
```

失败时 `subtype` 为 `error`，`error` 字段给出原因。

## dcl 输出的消息

- `system`（`subtype: init`）：每个进程一次，含 `session_id`、`cwd`、`model`、`tools`（含 MCP 与宿主 MCP 工具）、`mcp_servers`、`permissionMode`、`slash_commands`、`agents`。
- `assistant`：每个内容块一条，`message.content` 为 `text`、`thinking` 或 `tool_use`；同一轮模型请求的块共享 `message.id`。
- `user`：工具结果，`content` 为 `tool_result` 块；MCP 工具的结果保留为内容块数组。
  dcl 的前台 `Bash` 事件保留原始结果文本，成功时通常是包含 `stdout`、`stderr`、`exit_code` 的 JSON 字符串；工具失败时也可能是带 `Error: ` 前缀的文本。长 Base64 在模型预览中折叠，stream-json 仍保留原始工具结果。用 `tool_use_id` 关联调用，用 `is_error` 判断调用是否报错。普通后台 Shell 的 `TaskGet` 返回快照，其中的 `output` 和 `result` 是精简文本；控制台任务的终态仍是 JSON 字符串。见 [Java 读取示例](/sdk/java/sessions#读取-shell-任务结果)。
- `stream_event`：仅在 `--include-partial-messages` 时输出，`event` 为 `message_start`、`content_block_start`、`content_block_delta`（`text_delta`、`thinking_delta`、`input_json_delta`）、`content_block_stop`、`message_delta`、`message_stop`。
- `result`：每轮一条，含 `subtype`（`success`、`error_max_turns`、`error_during_execution`）、`is_error`、`result`（本轮最后一次工具调用之后的回复文本；本轮没有工具调用或最后一段为空时是本轮全部文本）、`num_turns`、`duration_ms`、`total_cost_usd`（会话累计）、`usage`、`structured_output`，以及 `permission_denials`（本轮被规则、模式、Hook 或宿主拒绝的工具调用）。
- `prompt_suggestion`：`initialize` 打开 `promptSuggestions` 后，符合缓存条件时可在回合结束后发出。恢复会话时也可收到仍有效的建议，`suggestion` 是文本，`session_id` 是所属会话。
- `request_attempt`：请求尝试诊断，包含 `requestId` 和 `outcome`。`retry_wait` 表示正在等待常规重试，例如收到 HTTP 503 后等待重连，`requestId` 是同一请求各次常规尝试共用的 ID。`post_content_retry` 仅在[开启内容后超时恢复](./providers.md#流式请求超时与重试)时出现，表示即将重新请求当前尚未提交的模型步骤，`requestId` 是将被替换的原超时请求的 ID。两种通知都无需开启 `--include-partial-messages`，此时回合仍在进行。
- `compaction_notice`：`message` 是可向用户显示的压缩提示。回合开始前达到压缩阈值、工具调用之间发生自动压缩，或请求超出上下文限制后压缩重试时，开始提示和完成报告各有自己的帧。宿主按收到的 `message` 显示一次；对应的 `context_reset` 带有 `reason: "auto_compact"` 和新边界 ID。自动压缩失败但下一次请求仍能发出时，宿主可显示警告并继续读取，直到本轮的 `result`。
- `context_reset`：上下文已重置，含 `session_id`、`boundary_id` 和 `reason`。自动压缩失败后继续使用原上下文时，无需等待此帧。
- `resource_alert`：内置宿主机资源监控在活动回合触发告警时发出，包含 `kind`（`cpu`、`memory` 或 `disk`）、`summary`（单行摘要）和 `details`（详细指标），同时会在下一个模型安全边界以 `<task-notification>` 告知模型。空闲会话不会发送该事件；配置与开关见[系统资源监控](./settings.md#系统资源监控)。

以 Chat Completions 为例，如果超时最终导致本轮失败，`result` 帧包含 `is_error: true` 和 `subtype: "error_during_execution"`。等待响应头超时时，dcl 返回 `stop_reason: "error"`。如果在收到内容后因正文读取超时而失败，dcl 可返回 `stop_reason: "stream_error"`，`result` 可包含保留的部分文本。SDK 输入保持可用，宿主仍可发送下一轮。`stop_reason` 由 CLI 提供，可以为 `null` 或省略，例如宿主发起的取消可能只在 `turn.status` 中标记为 `cancelled`。

超限恢复、摘要失败或恢复取消时，最终 `result` 仍使用相同字段结构。已获得的各次尝试用量、模型轮数和工具拒绝会保留并汇总；同一次尝试内按请求 ID 汇总不同模型请求，同一请求的多次累积报告只保留最新已知值，后续缺失或 null 字段不擦除已报告计数。上下文重置后的新消息段也继续计入本轮；未知用量保留为空对象或未报告字段，不当作精确零。`total_cost_usd` 是收尾时读取的会话累计费用，不按尝试相加。最终错误反映实际结束原因；附属诊断日志保存失败会提示，但不会阻断压缩恢复。

会话消息带 `session_id` 和 `uuid`。为兼容旧的脚本，`text`、`tool_start`、`tool_result`、`usage` 等事件行仍然保留，SDK 可以忽略不认识的类型。

## 宿主可以发送的控制请求

会话初始化：

- `initialize`：注册 `hooks`（回调 ID）、`sdkMcpServers`（宿主 MCP 服务器名）、`agents`（子 agent 定义）、`agent`（主线程使用的 agent）、`systemPrompt`/`appendSystemPrompt`、`jsonSchema`、`promptSuggestions`、`agentProgressSummaries`。只能发送一次，返回命令、agent、模型和输出风格列表。

回合控制：

- `interrupt`：通知当前回合取消，并等待该回合完成收尾后返回一次 `error_during_execution` 结果。结果保留中断前按请求 ID 收集的最后已知用量、模型轮数、工具拒绝和实际耗时，轮次状态为 `cancelled`，终态计时事件也只发送一次；未知用量不填成零。压缩恢复期间同样适用，已提交的摘要仍报告保存位置，取消后不继续发送重试请求。
- `cancel_async_message`（`message_uuid`）：取消尚未开始的排队消息，返回 `cancelled`。

宿主要中断回合时，使用 `interrupt`，再读取该轮的 `result`。如果直接给 dcl 发送 `SIGINT`，被当前回合处理的信号只中断这一轮。回合结束后才收到的信号仍可中断 SDK 的输入等待，空闲时收到信号可能使进程退出并报告 `SDK input interrupted`。

会话设置：

- `set_permission_mode`（`mode`）：`default`、`acceptEdits`、`plan`、`bypassPermissions`、`dontAsk`。
- `set_model`（`model`）：后续回合使用的模型。
- `set_max_thinking_tokens`（`max_thinking_tokens`）：映射为思考强度——`0` 关闭，≤4096 为 low，≤16384 为 medium，≤32768 为 high，更大为 max，`null` 恢复默认。
- `apply_flag_settings`（`settings`）：支持 `model`、`effortLevel`、`permissions.defaultMode`，其它键报错。
- `get_settings`：返回合并后的 `effective`、按优先级排列的 `sources`（user → project → local → flag）和实际生效的 `applied.model`、`applied.effort`。

状态查询：

- `mcp_status`：所有 MCP 服务器及状态（`connected`、`pending`、`failed`、`disabled`）。
- `get_context_usage`：上一次请求的上下文占用，按系统提示、工具定义、消息、输出 Schema 分类，含 `totalTokens`、`maxTokens`、`percentage`。

资源操作：

- `mcp_toggle`（`serverName`、`enabled`）、`mcp_reconnect`（`serverName`）：启停或重启已配置的 MCP 服务器。
- `reload_plugins`：重新加载插件，返回命令、agent、插件和 MCP 状态。
- `stop_task`（`task_id`）：停止后台 shell 或后台任务。
- `rewind_files`（`user_message_id`、`dry_run`）：把文件恢复到这条用户消息之前，`user_message_id` 用发送时的 `uuid`。返回 `canRewind`、`filesChanged`、`insertions`、`deletions`；之后有人改过同一文件时拒绝。检查点只在 Git 工作区中记录，见[回退](./rewind.md)。
- `seed_read_state`：接受并校验参数；`dcl` 的编辑工具不依赖读取缓存，因此无需额外处理。

回合进行中可以发送 `interrupt`、`cancel_async_message`、`set_permission_mode` 和所有查询类请求；`set_model` 等其它修改需要等回合结束。`mcp_set_servers` 不支持：MCP 服务器请用 `dcl mcp add` 配置，或通过 `initialize.sdkMcpServers` 由宿主提供。

## dcl 发给宿主的控制请求

- `can_use_tool`：工具审批，含 `tool_name`、`input`、`tool_use_id`。宿主回答 `{"behavior":"allow","updatedInput":{…}}` 或 `{"behavior":"deny","message":"…"}`，可附带 `updatedPermissions`（规则写入会话或设置文件）。
- `hook_callback`：执行宿主注册的 Hook，含 `callback_id`、`input`、`tool_use_id`，回答 Hook 输出对象。
- `mcp_message`：转发给宿主 MCP 服务器的 JSON-RPC 消息，回答 `{"mcp_response":{…}}`。
- `elicitation`：MCP 服务器请求用户输入，回答 `{"action":"accept","content":{…}}`、`decline` 或 `cancel`。

审批或回调不再需要时（例如回合被中断），`dcl` 发送 `control_cancel_request`，宿主可以丢弃对应请求。

## 完整示例

```bash
printf '%s\n' \
  '{"type":"control_request","request_id":"i1","request":{"subtype":"initialize"}}' \
  '{"type":"user","message":{"role":"user","content":"what time is it"}}' \
  | dcl --input-format stream-json --output-format stream-json --permission-mode plan
```

下面是一次实际运行的输出（使用本地测试模型，省略了部分字段，旧格式事件行未列出）。模型请求了一个当前会话中没有的工具，计划模式拒绝了这次调用，拒绝记录出现在 `result.permission_denials` 中：

```json
{"response": {"request_id": "i1", "response": {"commands": "…", "agents": "…", "models": "…"}, "subtype": "success"}, "type": "control_response"}
{"type": "system", "subtype": "init", "session_id": "4472dafa-acf8-4c0a-a281-2f9f0f03398c", "model": "mock-model", "permissionMode": "plan", "tools": ["Skill", "NotebookEdit", "LSP", "…"]}
{"type": "assistant", "message": {"content": [{"id": "time-1", "input": {}, "name": "mcp__app__server_time", "type": "tool_use"}], "id": "msg_f84582da70bb4d758add0ba12f9e1797", "role": "assistant"}, "session_id": "4472dafa-acf8-4c0a-a281-2f9f0f03398c"}
{"type": "user", "message": {"content": [{"content": "Permission denied: Plan mode: write operations are not allowed", "is_error": true, "tool_use_id": "time-1", "type": "tool_result"}], "role": "user"}, "session_id": "4472dafa-acf8-4c0a-a281-2f9f0f03398c"}
{"type": "assistant", "message": {"content": [{"text": "Tool said: Permission denied: Plan mode: write operations are not allowed", "type": "text"}], "id": "msg_73f758984d53411796b0c999fbcc9adf", "role": "assistant"}, "session_id": "4472dafa-acf8-4c0a-a281-2f9f0f03398c"}
{"type": "result", "subtype": "success", "is_error": false, "result": "Tool said: Permission denied: Plan mode: write operations are not allowed", "num_turns": 2, "duration_ms": 108, "total_cost_usd": 0.0, "permission_denials": [{"tool_input": {}, "tool_name": "mcp__app__server_time", "tool_use_id": "time-1"}], "session_id": "4472dafa-acf8-4c0a-a281-2f9f0f03398c"}
```

`system/init.tools` 列出工具名，其中包括 `ToolLoad`。默认常驻的 `TodoRead` 和 `TodoWrite` 无需加载。每次模型请求实际收到的定义取决于加载设置和当前代理。加载调用按普通 `tool_use` 块发送，例如 `"name":"ToolLoad","input":{"names":["ListDir","LSP"]}`；宿主可以用调用 ID 关联对应的 `tool_result`。SDK 收到结构化 JSON 文本，其中的 `content` 是模型所见的一行结果，`tools` 保留已加载的定义。

## Java SDK

[agent-cli-sdk](https://github.com/litongjava/deepseek-code-java-sdk) 是这套协议的 Java 实现（Java 8+，无第三方依赖），把 CLI 路径指向 `dcl` 即可：

```java
import nexus.io.agent.sdk.Agent;
import nexus.io.agent.sdk.AgentOptions;
import nexus.io.agent.sdk.PermissionMode;
import nexus.io.agent.sdk.message.ResultMessage;
import nexus.io.agent.sdk.permission.PermissionResult;

public class DclExample {
  public static void main(String[] args) {
    AgentOptions options = new AgentOptions()
        .cliPath("dcl")
        .model("deepseek-flash")
        .permissionMode(PermissionMode.DEFAULT)
        .canUseTool((tool, input, context) -> "Bash".equals(tool)
            ? PermissionResult.deny("Bash is disabled")
            : PermissionResult.allow());
    ResultMessage result = Agent.query("总结 README.md", options, null);
    System.out.println(result.getResult());
  }
}
```

`dcl` 特有的参数用 `extraArg` 传入，例如 `.extraArg("api-format", "anthropic")`、`.extraArg("data-dir", "/path/to/data")`。选择已保存的提供商时用 `.provider("opencode-go")` 配合 `.model("deepseek-v4.1-flash")`，只写模型 ID 而它在多个提供商下都存在时会报 `Model exists in several providers`。SDK 仓库的 `examples/tio-boot-agent-demo` 是一个完整的 HTTP 服务示例：一次性查询、SSE 流式输出、多轮会话、JVM 内 MCP 工具和服务端工具策略。

## 相关文档

Java 程序可以直接使用 [Java SDK](/sdk/java/)，不需要自己实现这个协议。使用 OpenCode Go 时，提供商和 Key 的准备见[接入 OpenCode Go](./opencode-go.md)。
