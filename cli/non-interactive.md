# 非交互模式与自动化

`-p`（`--print`）让 `dcl` 执行一轮完整的工具循环后退出，适合脚本、CI，或由其他编码代理调用。

## 基本用法

```bash
dcl -m deepseek-flash --api-format anthropic -p "总结 README 的安装步骤" < /dev/null
```

常用参数：

| 参数 | 作用 |
|---|---|
| `-C, --path <dir>` | 项目目录，默认当前目录 |
| `--output-format text\|json\|stream-json` | 输出格式；`json` 输出单个 JSON 文档，`stream-json` 每行一个事件 |
| `--verbose` | 输出更多事件（配合 `stream-json` 记录完整过程） |
| `--max-turns <n>` | 限制每次提交任务（含后台通知唤醒轮）的模型请求预算；默认不限，模型一直工作到完成任务 |
| `--json-schema <schema>` | 要求最终回复是符合该 JSON Schema 的 JSON，结果在 `json` 输出的 `structured_output` 字段；见[结构化输出](./structured-output.md) |
| `--permission-mode <mode>` | 权限模式，见[权限模式与工具审批](./permissions.md) |
| `--allowed-tools <规则>` | 本次启动无需确认即可使用的工具 |
| `--dangerously-skip-permissions` | 跳过交互式确认；显式 deny 规则仍生效。只在隔离环境中使用 |

## 标准输入

stdin 不是终端时，`dcl` 会读取 stdin 并追加到提示词之后：

```bash
git diff | dcl -p "审查这段改动" 
```

如果父进程保持 stdin 管道打开却一直不写入（常见于代理工具、CI runner、IDE 任务），`dcl` 最多等待 **3 秒**首个字节，超时后在 stderr 输出

```
Warning: no stdin data received in 3s, proceeding without it; redirect stdin from /dev/null to skip this wait
```

并只使用命令行提示词继续。一旦收到首个字节，就会一直读到 EOF，不设超时。确定没有输入时，使用 `< /dev/null` 可以跳过这 3 秒等待。

## 后台任务等待与自动唤醒

当本轮通过 `Bash(run_in_background: true)`、`Monitor` 或后台 `Agent` 启动了受管后台任务时，`-p` 模式不会立即退出：

- 首个回合结束后，只要会话仍持有运行中的受管后台工作，dcl 会以约 150 ms 间隔在本地异步等待（**不发模型请求、不消耗 token**），任务完成后自动以轻量 `<task-notification>` 唤醒下一轮并继续产出结果。
- 唤醒通知只包含任务 ID、状态、摘要与 `<output-file>` 路径，不会把完整日志文件塞进上下文；模型被唤醒后按需用 `Read`、`Grep` 或管道自行读取过滤。
- 若之前已用 `TaskGet` 读到某个托管 Shell 的终态快照，该完成通知会被标记为已认领，不再重复触发唤醒。
- 使用 `Bash(detach: true)` 启动的常驻服务属于非受管后台进程，不会阻止 `-p` 模式退出。
- 在 `--output-format json` 模式下，dcl 会暂存中间回合的结果并在最后一个唤醒轮结束后统一写出，确保 `stdout` 始终只包含**一个**可解析的 JSON 文档。
- 指定 `--max-turns <n>` 时，预算覆盖同一次用户提交期间的全部模型请求（包括通知唤醒轮，即使未启用 `/goal`）；达到上限后不会再发出新的唤醒请求。

## 中断与请求超时

用 `Ctrl+C` 可以取消正在执行的单次任务，包括代理正在启动或正在输出工具结果时。dcl 会先收尾，再以非零状态退出。

长回答只要持续收到数据，就可以超过 300 秒。流式响应在已有内容之后空闲超时、且未启用恢复时，dcl 保留已收到的部分回复，并以非零状态退出。`stream-json` 的 `result` 此时带有 `is_error: true` 和 `stop_reason: "stream_error"`。需要继续同一会话时，可用 `--resume <ID>` 发起新一轮。配置和重试条件见[流式请求超时与重试](./providers.md#流式请求超时与重试)。

## 权限

非交互模式没有人可以回答审批请求。默认的 `ask` 模式下，如果模型调用了需要审批的工具（例如修改文件的 `Edit`、运行非只读命令的 `Bash`、访问新网站的 `WebFetch`），这次调用会被**拒绝**，模型收到

```
Permission to use <tool> was not granted: no approval host is available in this session. Grant it with --allowed-tools or a permission mode.
```

并继续完成本轮回答，退出码为 0。需要让工具真正执行时，用 `--allowed-tools <工具>` 单独放行，或选择合适的 `--permission-mode`。

待办和任务列表这类只影响 dcl 自身状态的工具和 Claude Code 一样不需要审批，`-p` 模式下也会直接执行。

## 压缩会话

`-p` 模式可以对已有会话执行 `/compact`。dcl 直接向提供商请求压缩，跳过普通对话回合：

```bash
dcl -c -p "/compact 保留接口设计的讨论" < /dev/null
```

- 通常配合 `-c`（继续最近的会话）或 `--resume <ID>` 使用；后面的文字是可选的压缩要求。
- 成功时，文本输出显示压缩了多少条消息，`json`、`stream-json` 以 `result` 报告结果。之后继续这个会话时，已调用的技能内容仍然保留，包括委派任务时用过的 [task-template](./skills.md#task-template)。
- 关于摘要中的任务状态和旧工具输出，见[压缩时保留哪些内容](./context-and-cost.md#压缩时保留哪些内容)。

脚本也可以用 `/help`、`/status`、`/context`、`/cost`、`/history` 和 `/model` 在本地查询。支持的参数和同名技能的匹配顺序见 [SDK 与 print 模式的本地斜杠命令](./sdk.md#本地斜杠命令)。

## 记录完整过程

```bash
dcl -m deepseek-flash --api-format anthropic \
  --output-format stream-json --verbose --max-turns 60 \
  -p "$(cat task.md)" < /dev/null > run.jsonl 2> run.err
```

`run.jsonl` 中常用事件：

| `type` | 含义 |
|---|---|
| `tool_start` | 工具调用开始，含 `name` 和 `input` |
| `tool_result` | 工具结果，含 `is_error` 和 `output` |
| `error` | 请求或引擎错误 |
| `request_attempt` | 模型请求尝试和重连通知，`outcome` 为 `retry_wait` 或 `post_content_retry` 时，表示仍在处理本轮 |
| `result` | 最终结果，含 `is_error`、`result`、`session_id` 和用量 |

`stream-json` 同时输出参考协议的 `system`、`assistant`、`user`、`result` 消息，SDK 和多轮会话的用法见 [SDK 与 stream-json 协议](./sdk.md)。

`run.err` 包含引擎日志（`INFO`/`ERROR`），排查接口错误时先看这里。

需要核对实际发给模型的请求体、原始响应和每次 HTTP 重试时，可以加上 `--record-requests`。记录单独保存在数据目录的 `diagnostics/request-records/<会话ID>/`，用 `result.session_id` 对应的 ID 运行 `dcl requests <会话ID>` 查看。正文不脱敏，具体用法与分享前的检查说明见[请求记录](./request-recording.md)。
