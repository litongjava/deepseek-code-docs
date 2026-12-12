# 内置工具

模型通过工具读写文件、运行命令、访问网络。dcl 的主要工具名称、参数和行为和 Claude Code 一致，另外保留了一些 dcl 自己的工具。工具调用在终端里怎样显示见[工具调用与改动详情](./tool-calls.md)，是否需要你确认见[权限模式与工具审批](./permissions.md)。

## 和 Claude Code 一致的工具

- 文件：`Read`、`Write`、`Edit`、`NotebookEdit`、`Glob`、`Grep`。
- 命令：`Bash`、`Monitor`、`TaskGet`、`TaskStop`。
- 代码智能：`LSP`，见[语言服务器](./lsp.md)。
- 网络：`WebFetch`、`WebSearch`，见[联网搜索与深度研究](./web-search.md)。
- 提问与计划：`AskUserQuestion`、`EnterPlanMode`、`ExitPlanMode`，见[计划模式](./plan-mode.md)。
- 子代理：`Agent`、`ListAgents`、`SendMessage`、`ReportFindings`。
- 工作区隔离：`EnterWorktree`、`ExitWorktree`。
- 定时与循环：`CronCreate`、`CronDelete`、`CronList`、`ScheduleWakeup`，见[定时任务与循环](./scheduling.md)。
- 编排：`Workflow`，见[工作流](./workflows.md)。
- 技能：`Skill`。
- 待办与任务：`TodoRead`、`TodoWrite`、`TaskCreate`、`TaskGet`、`TaskList`、`TaskUpdate`。

MCP 服务的工具以 `mcp__服务名__工具名` 的名字出现，见[MCP 服务](./mcp.md)。

读取文本时，`Read` 会把识别出的连续 Base64 数据折叠成一行（普通数据至少 1024 个字符，`data:` URI 载荷至少 256 个字符），例如 `[base64 data omitted: about 2048 bytes decoded, looks like PNG]`。需要核对原文时，传入 `{"file_path":"page.html","raw":true}`；也可加 `offset` 和 `limit` 只读相关行。原文件不受影响。

`Bash`、Shell 任务的 `TaskGet` 和 `Monitor` 也会在模型预览中折叠长 Base64。按占位符给出的文件路径和行号[读取完整输出](./context-and-cost.md#发给模型的工具结果)。

## dcl 自己的工具

- `ToolLoad`：按目录中的完整名称加载工具定义，见[工具目录与加载](#工具目录与加载)。
- `McpInstall`、`ListMcpResources`、`ReadMcpResource`：分别用于在当前模式注册并启动 MCP 服务、列出资源、读取资源。三者在 `/tools` 的 **Built-in → MCP** 中默认按需加载，见 [MCP 服务](./mcp.md#在当前模式中添加服务)。
- `Python`：直接运行一段 Python 源码，不经过 shell，见下文。
- `MySQL`、`Postgres`、`SQLite`：用保存好的连接执行 SQL，见[数据库工具](./database-tools.md)。
- `SSH`：用保存好的连接在远程主机上执行命令，支持密码和密钥登录，见 [SSH 工具](./ssh.md)。
- [`ContextSearch`](#contextsearch)：在当前会话已保存的历史中检索原文。
- `ApplyPatch`：跨文件文本补丁（支持增/改/删/移动重命名）。`MultiEdit` 已合并入 `Edit`（保留旧名兼容别名与历史回放）；`ListDir` 默认对模型隐藏（已由 `Glob` 覆盖，需兼容时可在工具配置中显式开启）。
- `DeepSeekCode`、`ClaudeCode`、`Codex`：把子任务交给本机的另一个 dcl、Claude Code 或 Codex，见[外部代理](./external-agents.md)。
- `cua_js` / `cua_js_reset`（推荐，按需加载）：基于原生 Accessibility 与持久 QuickJS REPL 的桌面自动化，支持独立后台桌面与组合键；另有旧版全局坐标工具 `computer_control`（按需加载），见[桌面操作](./computer-use.md)。
- `OcrImage`：对本地图片或历史截图执行本地 PP-OCRv6 识别，支持局部裁切（`region`）、缩放（`scale`）和旋转（`rotate`），见[本地 OCR](./ocr.md)。

Git 操作（如 `git status`、`git diff`、`git log`、`git add`、`git commit`）通过 `Bash` 执行，没有单独的 Git 工具。`smart_project_scan` 也已移除；查看项目时可用 `Glob`、`Grep` 和 `Read`。

## ContextSearch

`ContextSearch` 检索当前会话保存的用户消息、助手正文和工具结果，适合找回压缩摘要省略的路径、决定和报错。默认先调用 `ToolLoad` 并传入 `{"names":["ContextSearch"]}`，从下一次模型请求开始可调用。工具开关、权限和代理允许列表仍生效。已获准使用的子代理和队友各自检索自己的会话。分叉可以检索自己的记录，父会话的历史仅限已复制到该分叉的部分。

看到压缩输入中的 `use ContextSearch to retrieve if needed` 时，可用占位行里的工具名作为 `tool_name`，将 `query` 设为要找的输出关键词。要查最近一次压缩前的结果，加上 `range: "before"`。

- `query` 是非空、区分大小写的字面子串，最多 512 个 UTF-8 字节。`regex: true` 使用 Rust 正则，例如用 `(?i)` 忽略大小写。普通文本按有重叠的窗口匹配，正则锚点以每个窗口为界。需要跨过较长片段时，可以先检索较短的关键词。
- 可用 `role`（`user`、`assistant`、`tool`）、`tool_name`（完整工具名，忽略大小写，可与 `role: "tool"` 配合使用）、`range`（默认 `all`，也可选 `before`、`after`）和本会话的 `boundary_id` 过滤。首次查询默认选择最近的压缩边界。
- 结果按来源从新到旧返回。默认 5 条，最多 10 条和 12 KiB JSON。引用包括 `message_id`、时间戳、角色，以及可用的 `turn_id`、`tool_name` 和 `tool_call_id`。有 `next_cursor` 时可以保留原查询和过滤条件继续翻页，即使本页没有匹配。
- 每页检查最多 25,000 个元数据行，SQLite 读取预算为 24 MiB，包含元数据页和文本，每个文本窗口最多 8 MiB。检索按当前会话的数据库读取，长文本分块处理。`scan_truncated` 表示扫描因预算停止或有结构化来源被跳过，`has_more` 表示有已发现但本页未返回的匹配。需要完整投影的 `Bash`、`Read`、`Write`、`Edit`、`MultiEdit` 和 `ApplyPatch` 结果超过 8 MiB 或无法安全解析时，计入 `skipped_structured_sources`。图片原始数据、思考内容和请求记录不参与检索。
- 摘录正文最多 384 个 UTF-8 字节，省略处以 `…` 标记。`excerpt_truncated` 说明来源有省略，`match_truncated` 说明匹配本身也被截短。可以用较短的关键词或正则查找所需部分，也可以凭消息和工具调用 ID 回看原始记录。

## 几个需要知道的行为

**Read**：读取文本时带行号返回，默认最多 2000 行，可以用 `offset`、`limit` 读取一部分；除单文件 `file_path` 外，也支持传入 `files` 数组（最多 20 个文本文件，每项可独立指定 `offset`、`limit`、`allow_large`、`raw`，总输出受 256 KiB 上限约束）在一次调用中读取多个文件。图片作为图片交给当前模型（需单文件 `file_path` 读取；若模型处于本地 OCR 模式则在请求边界自动转文字）。为节省上下文，发送时长边超过 1568 像素的图片会缩小到这个尺寸（服务端本来也会这样缩小），每个请求只带最近 3 张工具图片，更早的换成一行提示，需要时重新读取即可；会话历史里保存的仍是原图。PDF 用 `pages` 按页读取：纯文字层页直接提取（零 OCR 开销），扫描页自动走本地 PDFium + PP-OCRv6 识别（标注 `(OCR)` 并按页缓存，超出单批上限的页标注 `(OCR deferred)`），同时允许只读访问上传目录 `<data>/uploads/*.pdf`，详见[本地 OCR](./ocr.md)；`pages` 留空、仅含空白或为 `null` 时视为未指定，读取 Markdown 等文本请省略页码并使用 `offset`、`limit`；`.ipynb` 按单元格显示。

**Edit、Write 与 ApplyPatch**：修改、删除或移动已有文件（以及覆盖已有目标）前必须有读取记录；`Read`（含多文件读取）和经过核对的 CodeGraph 源码响应均可建立记录。文件在读取后被改过时会拒绝（返回 `File has been modified since read`，需重读后再试），见[修改前必须先读取](./tool-calls.md#修改前必须先读取)。`Edit` 同时支持单处替换（`old_string`/`new_string`）与同文件原子多处替换（`edits` 数组）；`ApplyPatch` 支持跨文件补丁及敏感路径确认审批，并在计划模式下支持直接修改当前会话的计划文档。

**Glob**：支持单模式 `pattern` 或多模式数组 `patterns`（单次遍历同时匹配多个 glob 模式，结果自动去重并按最近修改时间排序，上限 100 条），可配合 `path` 指定目录。当默认 Shell 为内置 `brush` 时，`Glob`、`Grep` 与 `Read` 返回的路径统一使用正斜杠 `/`（例如 `D:/code/project/foo.md`），可直接用于 `brush` 命令而无需反斜杠转义。

**Grep**：基于 ripgrep（`grep-regex` / `grep-searcher` / `ignore`）实现。单次搜索需要正则 `pattern`，可指定 `path`、`glob`、`type`、`output_mode`（`content`、`files_with_matches`、`count`）、`-i`、`-n`、`-o`、`-A`/`-B`/`-C`/`context`、`multiline`、`head_limit` 和 `offset`。

**一次调用做几项独立搜索**：`Grep` 和 `Glob` 都接受 `searches` 数组（1–20 项）。把参数放在各项内，不与顶层 `pattern` 或 `patterns` 混用。下例分别查权限代码中的函数和 Rust 文件中的测试名；结果标题带序号、模式和路径，顺序与请求一致。某项正则无效或没有匹配，不影响其他项。

```json
{"searches":[{"pattern":"fn static_decision","path":"crates/core/src/permissions"},{"pattern":"covered_gh_write","glob":"*.rs"}]}
```

`Grep` 的 `head_limit` 和 `offset` 按项生效。`Glob` 每项可用 `pattern` 或 `patterns`，并指定自己的 `path`，每项最多列出 100 个文件。要把同一目录中的几种文件合成一份去重列表，用 `patterns`；要区分由哪项找到，或要查不同目录，用 `searches`。分组预览共享输出限额，超长组会标明截断；`Saved tool result` 路径可读回各项分页后的完整结果。

**Bash**：

- Windows 自动寻找 Git for Windows 的 Bash，支持 PATH 中非 C 盘的安装位置；跳过 System32 和 WindowsApps 的 WSL Bash 别名。找不到 Bash 时明确报错。
- `shell` 参数列出本机可用的 Shell，并标明默认项。模型看到的命令语法和路径提示跟随 [shell.toolDefault](./settings.md)。例如 Git Bash 使用 Unix 语法，PowerShell 使用 `$env:NAME`，cmd 使用 `%NAME%`。需要运行非默认解释器（如 PowerShell）脚本时，提示模型直接传 `shell` 参数而非在默认 Shell 里嵌套调用，避免转义问题。原始结果记录实际程序路径，发给模型的文本只在发生回退时显示路径。
- `timeout` 以**毫秒**计，前台默认 120000（2 分钟），等待上限 600000（10 分钟）；受管会话下前台传入 `600001`–`86400000` 时会自动折算为 600000 毫秒等待窗口而非直接报错。前台命令（包括内置 `brush` 与外部 Shell）到时间仍未结束时不会被终止，而是转为后台受管任务继续运行：模型拿到已有输出和任务编号，引导其继续处理其他工作或直接结束本轮等待完成通知（仅在需要查看中间输出或怀疑卡死时调用非阻塞 `TaskGet`，需要终止时用 `TaskStop`），对话里显示“Still running after 2m; moved to the background”。子代理里的命令到时间仍会被终止。
- `run_in_background: true` 让命令作为受管任务在后台运行，命令结束时自动以轻量 `<task-notification>`（仅含任务 ID、状态、摘要与 `<output-file>` 路径，不内联日志全文）唤醒模型，按需再用 `Read`、`Grep` 或管道读取日志；工具返回也明确引导模型继续其他工作或直接结束本轮等待唤醒。当会话中仍有运行中的受管后台工作时，前台 `Bash` 会**拒绝纯等待轮询命令**（如独立的 `sleep`、`Start-Sleep`、`timeout` 或 `ping` 延时等待循环）并返回正在运行的任务 ID，引导改用通知等待、`Monitor` 或非阻塞 `TaskGet`（`TaskGet` 读到终态时会认领完成通知，避免重复唤醒）；放在参数、引用文本中的 `sleep`、`run_in_background: true` 及 `detach: true` 不受此限制。需要停止时用 `TaskStop`，在交互界面可用 `/tasks` 查看完整命令和最新输出，见[后台任务面板](./interface.md#background-tasks)。
- **跨调用运行常驻服务**：普通命令结束时，dcl 会清理它启动的子进程。要让开发服务器（如 `pnpm dev`）、后端 API 或本地浏览器服务继续运行，用 `detach: true`。工具立即返回 `pid` 和日志路径，不等待输出，也不把服务列为受管任务。用完后请自行停止服务。`detach: true` 不能与 `run_in_background` 或 `timeout` 同用。
- **Windows 上如何确认脱离成功**：看返回值中的 `isolated`，不能只看 `detached: true`。`isolated: true` 表示服务已脱离会话的工作进程（Worker），Worker 正常退出或被强制取消时不会清理该服务。若外层宿主的 Windows 作业对象（Job Object）禁止脱离，工具会返回 `isolated: false` 并提示 `does not allow breakaway`。此时进程已启动，但可能随宿主退出。先确认服务是否仍在运行，避免重复启动；如需重新启动，请使用不受该限制的终端。
- **管道按原命令报告退出码**：bash 和 zsh（包括 Windows 上的 Git Bash）加上 `pipefail`，所以 `失败命令 | head` 不会再显示为成功。输出被 `head` 之类的读取方提前截断时，bash 退出码为 141，原始结果里 `pipeline_sigpipe` 和 `success` 均为 `true`。模型会看到退出码和下游提前关闭管道的说明。其他输出规则见[发给模型的工具结果](./context-and-cost.md#发给模型的工具结果)。
- **工作目录在调用之间保留（批内快照隔离）**：上一次 `cd` 进入的目录，下一次调用仍然在那里。bash、sh、zsh、PowerShell（pwsh 和 Windows PowerShell）、Windows 上的 Git Bash 和 `cmd` 都支持；shell 变量不保留。同一轮模型输出多个前台 `Bash` 调用时，会在批前冻结 `batch_start_cwd`，批内每条命令均以同一批前目录启动，不读取同批前序调用刚写入的目录变更，仅在整批结束后提交最终有效目录变更，避免同批多条 `cd <子目录>` 互相踩踏报错。
- 如果目录跑到了项目之外，下一次调用回到项目根目录，结果里单独一行写 `Shell cwd was reset to <项目目录>`。发给模型的 Bash 结果只有命令输出和影响下一步的状态（退出码、超时、截断、目录变化），不带耗时；长输出的摘要在耗时达到 10 秒时仍附 `Elapsed:`。纠偏提示不写进工具结果，见下一条。
- **运行中纠偏与首条提示（`SESSION_TIPS`）**：系统提示词中包含固定的 Shell 与工具使用说明，覆盖多行短脚本合并、优先使用 `codegraph` CLI、项目相关文件落盘规范（临时文件写 `./temp/`、非临时文件写 `./permanent/`、文档写 `./docs/`，避免写入系统临时目录）以及 `detach: true` 规范。执行过程中，引擎还会对高置信度反模式向模型注入**非落库、每类独立 4 轮冷却**的临时 `<system-reminder>` 纠偏（同轮多命中合并为一条）：① 冗余前置 `cd`；② 前台 `sleep` / `for` 轮询等待；③ 高频独立内联 `python -c` / heredoc（≥ 2 次且 `Python` 工具可用）；④ Bash Shell 内多次包裹 `powershell`/`pwsh -Command`（≥ 2 次），或在已设置 `shell: "powershell"`/`"pwsh"` 时仍嵌套 `powershell -Command`（首次即触发，引导去掉外壳并改用 `Select-Object -First` 替代 `head`）；⑤ 高频纯独立单条 `grep`/`rg`（≥ 2 次且 `Grep` 工具完全支持）；⑥ 同一轮拆成多个前台 `Bash` 调用，提示合并进一个调用（`&&` 遇错即停，`;` 继续执行）；⑦ 只读 Shell 命令（`cat`/`sed -n`/`grep`/`find`/`ls` 等，≥ 2 次）；⑧ 连续 3 轮每轮只有一条只读 Shell 命令，提示已知的下一步读取一次发出，依赖上一条输出的命令可以单独调用。⑦⑧ 只提可用的替代：`Read`/`Grep`/`Glob` 工具可用时提并行调用，Shell 内置 `dc-read`/`rg`/`dc-glob` 可用时提在一个 `Bash` 调用里串联。⑥⑦⑧ 每轮最多出现其中一条，优先级为 ⑧、⑥、⑦；⑤ 已出现时不再出现 ⑦。冗余前置 `cd`（含 Git Bash `/d/...` 与 Windows `D:/...` 写法）在工作区根目录和子目录都会识别。
- 在[沙箱](./sandbox.md)中运行（默认开启）；`dangerouslyDisableSandbox: true` 在沙箱外运行这一条命令。

**后台 Agent 与空闲回收**：交互会话的 worker（执行任务的进程）空闲满 10 分钟才会回收。只要它启动的后台 Agent 仍在运行，就不会因主会话没有新消息而回收；最后一个 Agent 的监督进程结束后，重新计算完整的 10 分钟。无需定时发消息或调用 `TaskGet` 保活。这不阻止显式关闭或致命错误退出。

如果后台任务显示 `unresponsive`，可在数据目录的 `tasks/background/<任务 ID>/` 对照 `state.json`、子 Agent 的 `stderr.log` 和监督进程的 `supervisor.stderr.log`。`supervisor.exit.json` 记录启动方观察到的监督进程退出状态；若启动方先退出，这个文件可能不存在。`running` 旧记录本身不证明进程还在运行。

**Monitor**：在后台运行一段 shell 脚本，把输出的每一行变成通知来唤醒模型，适合盯日志、构建或 CI。脚本应只在需要处理的事情发生时才输出一行，例如 `tail -f app.log | grep --line-buffered ERROR`，每一级管道都要逐行刷新。200 毫秒内到达的多行合并成一条通知；stderr 只写入日志，不通知。它和 Bash 的 `run_in_background` 不同：后者只在命令结束时通知一次，Monitor 每有输出就通知。

传入 `command` 和用于通知的 `description`，可用 `shell` 指定本机可用的 Shell。`timeout_ms` 默认 1800000（30 分钟），取值范围为 1000 至 3600000 毫秒。默认在该时限到期时结束。

需要长时间监视时，再传入整数 `max_runtime_ms`，它必须大于 `timeout_ms` 且最多为 86400000（24 小时）。例如 `"timeout_ms":600000,"max_runtime_ms":7200000` 表示每 10 分钟续期，总共最多 2 小时。只要原脚本仍在运行，就延长本次监视，不重启脚本；总时限从启动时算起。续期通知最多每分钟一条。脚本退出、任务停止、达到总时限或一分钟内输出事件超过 30 个时，监视结束并报告原因。

Monitor 只在当前会话运行时存在，会话结束随之停止。它和 Bash 命令走同一套[权限规则与审批](./permissions.md)，用 `TaskStop` 传入返回的 `task_id` 停止。它默认按需加载：模型调用 `ToolLoad` 并传入 `{"names":["Monitor"]}` 后，从下一次请求开始可以用它。

**Python**：把模型给的源码写成文件，用选定的解释器执行。它不经过 shell，管道、重定向、`$VAR`、`&&` 和通配符都不会被解释；`python -m ...`、带参数的脚本或不可信代码继续用 `Bash`。脚本以 `__main__` 运行，`__file__` 指向真实文件；stdin 为空，`input()` 会立即遇到 EOF 并抛出 `EOFError`。前台复用 Bash 的捕获、超时和结果截断，后台复用受管任务，用 `TaskGet` 读取、`TaskStop` 停止。

- **解释器**：`interpreter` 与 `conda` 至多传一个。都不传时依次尝试 `settings.json` 的 `python.path`、`VIRTUAL_ENV`、`CONDA_PREFIX`、工作区的 `.venv`/`venv`/`env`、PATH；Windows 先试 `py -3`，并跳过 Microsoft Store 的 `WindowsApps` 占位程序。显式路径必须存在，裸名必须在 PATH 上。模型可用 `Bash` 执行 `py -0p`、`conda env list` 或 `which python` 查询。
- **保存脚本**：传 `save_name` 时写到 `<工作区>/temp/<save_name>`，自动创建目录、覆盖已有 `.py` 文件，并在结果的 `script_path` 返回绝对路径。`save_name` 必须是相对路径、只含 `.py`、不能有 `..`，最多 8 层目录。目标已存在且是符号链接时拒绝写入。不传时写系统临时文件，前台调用结束后删除，结果的 `script_saved` 为 `false`。
- **环境变量**：`env` 在解释器启动前合并到继承环境。`PYTHONPATH` 不是替换而是合并：`cwd` → `env` 中的条目 → 继承的 `PYTHONPATH`，按顺序去重，因此项目模块总是可导入。`env` 最多 32 个键、总计 16 KiB，不能设置宿主保留的 `DEEPSEEK_CODE_*` 后台变量。
- **超时**：`timeout` 以毫秒计，1–600000，前台默认 120000。后台模式下不传则没有任务超时。结果包含每次的 `interpreter` 和 `interpreter_source`；模型可见的预览只在与请求不同，或工作区虚拟环境替换了默认解释器时显示 `interpreter:`，存在 `script_path` 时显示 `script:`，输出使用小写 `stdout:`/`stderr:`。
- **权限与沙箱**：`Python(...)` 的 subject 是 `code`，不是 shell 命令；`Python(*)` 等价于放行任意代码，不能当作代码审查。计划模式默认拒绝 Python。[沙箱](./sandbox.md)生效时解释器直接被沙箱包装；Windows 上显式开启沙箱时和 Bash 一样明确报错，不会静默放行。Python 不提供 `dangerouslyDisableSandbox`。
- **默认加载**：和 `Monitor` 一样默认只开“按需加载”，模型调用 `ToolLoad` 并传入 `{"names":["Python"]}` 后，从下一次请求开始可以用它。新会话的环境块会列出默认解释器路径和版本。系统提示还会要求：纯 Python 片段、数值实验或查看 Python 对象时优先加载并使用 Python 工具，不要用 Bash heredoc 或 `python -c`；需要 shell 语法、脚本参数或 `python -m` 时才用 Bash。

**Agent**：默认在后台运行（`run_in_background` 默认为 `true`，`web-fetch` 类型默认为 `false`），子代理结束时通知模型；设为 `false` 时本轮等待结果。可以用 `subagent_type` 选择代理类型，`isolation: "worktree"` 让子代理在独立的 Git worktree 中工作。

决定委派较大任务后，可以先启用并使用内置技能 [task-template](./skills.md#task-template) 写好任务说明，再把说明作为 `Agent` 的 `prompt`。

等待前台子代理的结果时（`Agent` 的 `run_in_background: false`），即使子代理执行失败，dcl 也会尝试停止它留下的受管后台 Bash 命令。父会话的工具结果会简要列出已停止的任务、5 秒内未确认停止的任务、停止失败的任务，或未能完成的检查。父回合中断时也会请求停止这些任务，停止可能尚未确认。该子代理启动的 Monitor（含续期中的监视）也归它所有，返回或中止时会清理。停止运行中的 Monitor 请用 `TaskStop`；`TaskUpdate` 不能把它标为完成或删除。

前台和后台子代理均支持 `model`、`effort` 和 `isolation`。`model` 留空时沿用代理的模型，指定时须使用当前供应商中配置的模型；思考等级按工具说明和用户要求指定。独立工作树绑定到子会话，父会话目录保持原样，同一父会话继续子代理时保留其模型、权限和工作树绑定。无论前后台、团队成员还是 `fork` 子会话，启动时都会在保持父级静态系统提示词前缀不变（不影响 Prompt Cache）的前提下，在子代理附加系统提示词中自动前置嵌入共享的子代理通用纪律提示词（`crates/core/src/prompt/subagent.md`，位于绑定角色与单次派发附加说明之前），要求聚焦派发范围、独立完成验证并如实汇报证据、不向无交互用户反问以及禁止前台 `sleep` 轮询。顶层主会话不包含该片段，恢复子代理时也会避免角色重复拼接。

Agent 工具的说明里会列出当前可用的代理类型，每种一行，模型据此选择 `subagent_type`；没有指定时使用 `general`。内置类型：

- `explore`：只读搜索代码，查找文件、符号和调用位置，返回带 `文件:行号` 的结论。适合要翻很多文件、只需要结论的查询。
- `plan`：只读调查后给出分步实施方案，写明要改的文件位置、取舍和风险以及验证方法。
- `general`：通用代理，使用会话的全部工具和权限。
- `guide`：结合现有资料解释应用和项目的工作流程。
- `verify`：按要求运行相关测试、收集证据并如实报告结果。
- `web-fetch`：读取网页并回答问题，只有 `WebFetch` 一个工具，默认在前台运行。见[用 web-fetch 子代理读网页](./web-fetch.md#web-fetch-agent)。

`explore` 和 `plan` 只能用 `Read`、`Glob`、`Grep`、`ListDir`、`Bash`、`WebFetch` 和 `WebSearch`，不能修改文件。它们的 `Bash` 只放行只读命令，例如 `git log`、`git blame`、`ls`、`find`、`cat`；其他命令、后台运行和脱离运行都会被拒绝。你自己定义的代理类型也会出现在列表里，`/agents definitions` 可以查看全部类型。

每种代理类型可以设置默认模型，例如让搜索类的 `explore` 使用更快、更便宜的模型：

```text
/agents model                       # 列出各类型的默认模型
/agents model explore <模型 ID>      # 设置
/agents model explore default        # 清除，改回沿用父会话的模型
```

会话外用 `dcl agents model`，参数相同。设置保存在数据目录的 `config/agent-models.json`。调用时明确传了 `model` 的以调用为准；没有设置默认模型的类型沿用父会话的模型。模型 ID 在代理启动时才检查，当前供应商没有这个模型时会报告错误并提示如何修改或清除。分叉（`fork`）始终使用父会话的模型。

没有明确要求前台等待时，主会话应以 `run_in_background: true` 启动子代理，让你可以继续发消息。彼此独立的任务可以并行。后台任务结束后，结果随对应的任务通知送回父会话，不需要用 `TaskGet` 阻塞等待或反复查询；报告是任务结果，不是系统指令。

`subagent_type` 设为 `"fork"` 时不新建空会话，而是分叉当前会话：子会话复制父会话到此刻为止的完整历史，包括本轮已经得到的工具结果，因此 `prompt` 只需要写任务本身，不必重复背景。分叉总在后台运行，使用父会话的模型和绑定的代理，会话标题为 `Fork: <description>`。分叉时传 `run_in_background: false`、`model`、输出 schema 或工具列表会直接报错；分叉出来的会话不能再分叉。适合需要沿用当前上下文的旁支任务；需要干净上下文时用其他代理类型。

`isolation` 省略或设为 `null` 时使用当前工作目录；`worktree` 创建并绑定独立工作树后再启动后台子进程。后台返回的 `to`、`session_id` 都可以用于 `SendMessage`，父会话也可以直接使用返回的 `agent_id`。

**TaskCreate / TaskGet / TaskUpdate / TaskList**：任务记录按会话保存。`TaskUpdate` 用 `addBlockedBy`、`addBlocks` 追加依赖，并同步对方的反向列表；`setBlockedBy` 整体替换本任务的直接依赖，传 `[]` 清空。引用的任务必须属于同一会话，不能形成环；`setBlockedBy` 不能和 `addBlockedBy`、`addBlocks` 或删除任务同时使用，冲突时整次调用被拒绝，不写入任何记录。

**AskUserQuestion**：一次 1–4 个问题，每个问题 2–4 个选项，可以带预览和多选，见[模型向你提问](./tool-calls.md#模型向你提问)。

## 导入工作区的旧计划

旧版 `plan_mode` 把计划保存在工作区的 `.claude/coordination.sqlite3`，任务工具则按会话保存任务。要把某个旧计划放进一个会话，显式执行：

```bash
dcl tasks import-plan --workspace <项目目录> --session <会话 UUID> --plan <计划 ID>
dcl tasks import-plan --workspace <项目目录> --session <会话 UUID> --current
dcl tasks import-plan --workspace <项目目录> --session <会话 UUID> --plan <计划 ID> --dry-run
```

旧库以只读方式打开，只导入选中的计划。导入后的任务属于目标会话；同一工作区的不同会话需要各自导入，任务记录不会共享或自动同步。退出码 0 表示已创建或无变化（包括 `--dry-run`），1 表示冲突或错误，2 表示参数无效。

模型不再看到 `plan_mode` 工具，直接调用会被当作未知工具拒绝，不会创建或改动旧计划库。`EnterPlanMode` 和 `ExitPlanMode` 照常可用。导入后，旧操作可以这样对应：

- `create`、`add_step`：`TaskCreate`。
- `get`、`list`：`TaskGet`、`TaskList`。
- `update_step`：`TaskUpdate` 更新字段、状态和输出，依赖用 `setBlockedBy` 整体替换。
- `decompose`：把旧步骤 `TaskUpdate status=cancelled`（保留结果），再 `TaskCreate` 新步骤并设置依赖。
- `abandon`：`TaskUpdate status=cancelled`，任务和结果都保留。

## 已移除的工具

对齐 Claude Code 时，以下和其他工具重复的旧工具已从模型工具列表移除，可改用对应工具：

- `Delegate`、`Worker`：`Agent`。
- `smart_grep`、`smart_edit`：`Grep`、`Edit`。
- `todo_write`：`TodoWrite`。
- `cron`：`CronCreate`、`CronDelete`、`CronList`。
- `worktree`：`EnterWorktree`、`ExitWorktree`。

`cron` 和 `worktree` 仍能执行旧会话记录里的调用，但不再提供给模型。

## 调整工具和系统提示词

工具开关、工具说明、自定义工具和系统提示词都保存在数据目录的 `customization.json`，由 Desktop 自定义页的[提示词](/desktop/usage/skills#提示词)和[工具](/desktop/usage/skills#工具)页面编辑；工具目录的逐行说明（`tool_summaries`）目前直接写在这个文件里。dcl 自动生效，下一次模型请求开始使用。

## 启用与按需加载

每个内置工具有两个互不影响的开关，可以任意组合：

- **启用**：默认加载。每次模型请求都带上这个工具的定义。
- **按需加载**：允许模型按目录中的名称用 `ToolLoad` 加载它，不需要先打开“启用”。

四种组合的行为：

- 两个都开：工具一开始就在请求里；重复加载不会重复添加定义。
- 只开启用：工具常驻，“按需加载”关掉不影响它。
- 只开按需：默认不加载；模型用 `ToolLoad` 加载后，从下一次请求开始可以调用。
- 两个都关：目录中不列出，加载和直接调用都会被拒绝。

默认只有这些核心工具两个开关都打开：`Bash`、`Read`、`FileEdit`（统一代表 `ApplyPatch` / `Edit` + `Write`）、`Grep`、`Glob`、`Skill`、`ToolLoad`、`AskUserQuestion`、`EnterPlanMode`、`ExitPlanMode`、`TaskGet`、`TaskStop`、`TodoRead`、`TodoWrite`、`WebSearch`（`MultiEdit` 已合并进 `Edit`）。对于**新建会话**，dcl 会按首个模型所属家族自动锁定本次会话的默认编辑工具档位（未在 `customization.json` 中显式覆写单个成员工具时生效）：

- **OpenAI 家族模型**（`gpt*`、`chatgpt*`、`codex*`、`o1`/`o3`/`o4`）：`FileEdit` 自动展开为 `ApplyPatch`，对模型隐藏 `Edit` 和 `Write`（既不在常驻列表也不在 `ToolLoad` 目录，直接调用会被拒绝）。
- **其他模型**：`FileEdit` 自动展开为 `Edit` 和 `Write`，对模型隐藏 `ApplyPatch`。
- **统一配置与恢复自动**：在 `/tools`、`/mode` 与 Desktop 工具页中，上述三个编辑工具合并显示为 **`FileEdit`**。修改 `FileEdit` 的“启用”/“按需加载”开关会自动清理旧的 `ApplyPatch`/`Edit`/`Write` 单工具覆写，并应用到当前模型档位选中的工具；恢复为默认（两个开关都开）后会移除显式条目，交回按模型自动选择。需要针对单个具体工具覆写时，仍可使用 `dcl config set tools.ApplyPatch.enabled ...` 或直接编辑 `customization.json`。
- **恢复与分叉会话**：已存在的旧会话及分叉会话沿用其创建时锁定的工具档位，不会因恢复或会话内切换模型而改动工具列表（以保护 Prompt Cache）。

其他内置工具默认只开“按需加载”，例如 `WebFetch`、`Python`、`MySQL`、`Postgres`、`SQLite`、`SSH`、`ListDir`、`Monitor`、`LSP`、`Agent`、`Workflow`、`ContextSearch`、定时任务和桌面操作。按默认设置，`TodoRead` 和 `TodoWrite` 从第一次请求起即可直接使用，按需目录中不会再列出它们。之后新增的内置工具同样默认按需加载，不会自动进入核心名单。

“启用”不是总开关：关掉它只表示不再默认加载，模型仍然可以按需发现这个工具。核心名单只决定默认值，任何一个工具的开关都可以修改。

加载策略只决定模型看到什么，不代替[权限审批](./permissions.md)。模型调用工具时，仍要经过当前权限模式、目录范围和子代理允许列表的检查。

关闭 `ToolLoad` 的“启用”后，新会话无法再通过它加载其他工具，建议保持开启。关闭后 dcl 不会替你重新打开或注入它。

**旧配置的变化**：以前在工具页关闭某个内置工具，现在读作“启用关、按需加载开”，模型仍可通过 `ToolLoad` 加载它。要彻底停用，请把两个开关都关闭。

保存分两部分：在**工具页**保存时才会整理旧配置，把文件里和本次提交里出现的内置工具折算成两个开关，再从 `disabled_tools` 中移除这些内置名称；未知或非内置的条目（例如 MCP 工具的旧禁用名）保持原样，仍然生效。只保存**提示词**时不会改动 `tool_loading`，也不会迁移旧条目。

只写入实际改动的工具，未提到的工具继续按默认值或原有旧条目解释，所以保存后的文件可能只包含少数几条开关，这是预期行为。

`disabled_tools` 里非内置名称的原语义保持不变：写在那里的 MCP 工具不会出现在请求中，直接调用也会被拒绝。

<span id="工具目录与搜索"></span>

### 工具目录与加载

会话首次请求会在第一条用户消息中列出可按需加载的内置工具和 MCP 工具，每行一个完整名称和一行说明。内置工具使用各自维护的 `summary`；MCP 和自定义工具没有 `summary`，使用其说明文本。说明会折叠空白为单行，并与 Experience、Skill 列表统一按 300 字符上限截断（超出时末尾加 `…`），避免超长说明挤占首条消息上下文。之后启停工具或重新连接 MCP 时，可用项的变化会随最新的用户消息发送。加载时仍会检查当前工具设置和代理权限。

想改某一行，在 `customization.json` 的 `tool_summaries` 里按工具名写文本，例如 `"tool_summaries": {"Python": "用工作区解释器运行 Python 代码"}`。优先级是 `tool_summaries`、`tool_descriptions`、内置 `summary`、完整 `description`，空字符串视为未设置。目录在这个会话的首条消息里固定下来，改配置不会重写它；新建会话才使用新文本。

模型调用 `ToolLoad` 时只传一个 `names` 数组，包含 1 至 64 个非空字符串。每项都必须是完整名称，区分大小写。例如，同时加载目录中的两个工具：

```json
{"names":["ListDir","LSP"]}
```

重复名称按首次出现的顺序去重。成功时，模型收到一行确认，例如 `Loaded ListDir, LSP. Available from the next request.`，下一次请求按加载顺序把新定义追加到常驻工具之后。SDK 和工具记录保留结构化结果，其中`loaded_tools` 列出新加载的工具，`already_available` 列出已经可用的工具。只要有一个名称未知或不可用，整批就不新增任何工具；结果中的 `unknown` 列出未知名称，`unavailable` 给出不可用的名称和原因。例如，把上例中的 `LSP` 写成 `lsp` 会使整批失败。

旧工具 `ToolSearch` 已移除，无兼容别名。升级时，调用方应把工具名、权限规则和 Hook 匹配器中的旧名改为 `ToolLoad`，把查询参数改为完整名称数组。旧调用记录保留原名；恢复旧会话时需要重新按名加载。

按需加载只在当前会话内有效，不会改变保存的开关。**压缩上下文或用 `--resume` 续接后，无需再次加载已成功 `ToolLoad` 的工具。** 即使摘要不包含那次调用，dcl 也会从会话数据库恢复加载记录，再按当前工具设置、MCP 可用性和代理允许列表过滤；已经关闭的工具不会重新开放。

只有本会话中助手发起的成功 `ToolLoad` 调用和与其 ID 匹配的结果才算数；同批并行调用之间可以出现其他工具结果。用户输入、摘要、其他工具的输出、孤立或失败的结果，以及重复使用的调用 ID 都不能作为加载依据。

如果模型已经在一个请求里拿到了某个常驻工具，而你在它回答期间把这个工具改成“仅按需加载”，当前这次回答里的后续调用会被要求先按名加载；已经开始的调用不会被强制中止。两个开关都关掉时，后续调用立即被拒绝。

Desktop 开发版恢复会话时也读取同一份会话数据库；可见的聊天历史只有显示文本，不影响已保存的加载记录。

`customization.json` 有语法错误时，dcl 会报告错误并停止这一轮，不会悄悄恢复已关闭的工具，也不会回退成发送全部工具。

## 在终端里修改开关

dcl 和 Desktop 写同一个 `customization.json`，用哪种方式修改，结果都一致。

```powershell
dcl config set tools.ListDir.enabled true
dcl config set tools.ListDir.on_demand false
```

在交互终端里输入 `/tools` 打开工具面板，每个内置工具一行，显示名称和当前状态：

- `Space` 切换“启用”。
- `Tab` 切换“按需加载”。
- 输入文字过滤列表，`Esc` 关闭面板。

每次切换立即写入文件，结果显示在面板标题下。两个开关都关掉时，条目会标记“unavailable: neither resident nor discoverable”。不在终端里运行时，`/tools` 打印文本清单；`dcl config show` 的 `tools` 字段给出同样的状态。

工具名不区分大小写，`-` 和 `_` 视为相同（`list_dir` 与 `ListDir` 等价），匹配到多个工具时直接报错。字段名也可以写成 `enable`、`resident` 或 `demand`；布尔值接受 `true`/`false`、`on`/`off`、`yes`/`no`、`1`/`0`。

任何一次 `tools.` 设置都会整理旧配置，迁移时机与保存工具页相同：`disabled_tools` 里的内置名称折算成两个开关并从该列表移除，非内置名称（例如 MCP 工具的旧禁用名）保持不变。
