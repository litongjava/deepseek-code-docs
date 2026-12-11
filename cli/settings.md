# 设置项参考

本页汇总可以调整 dcl 行为的设置项和环境变量。每一项的详细说明见对应的功能文档。

## config/settings.json

位于[数据目录](./data-directory.md)的 `config/settings.json`，JSON 格式。文件不存在时，所有项使用默认值。

```json
{
  "spinnerTipsEnabled": false,
  "promptSuggestionEnabled": false
}
```

`spinnerTipsEnabled` 和 `promptSuggestionEnabled` 与 Claude Code 的同名设置含义一致。

| 键 | 默认 | 作用 |
|---|---|---|
| `assistant_name` | `deepseek code` | 模型在内置系统提示词中的名称，见[助手名称](#助手名称) |
| `spinnerTipsEnabled` | `true` | 运行中是否在状态行下显示提示，见[运行提示](./tips.md) |
| `promptSuggestionEnabled` | `true` | 一轮结束后是否生成下一句建议，见[建议补全](./suggestions.md) |
| `idleCompaction` | `true` | 会话空闲时，在提示词缓存到期前压缩很长的对话，见[空闲时压缩](./context-and-cost.md#空闲时压缩) |
| `summarize_long_command_output` | `true` | 为模型标出长命令输出中省略的字节、整行和相关原文，见[发给模型的工具结果](./context-and-cost.md#发给模型的工具结果) |
| `colorScheme` | `default` | 工具记录的配色，可选 `e-ink`，见[终端配色与工具显示](#终端配色与工具显示) |
| `toolDisplay` | `default` | 工具结果的布局，可选 `compact`，见[紧凑工具记录](./tool-calls.md#紧凑工具记录) |
| `editorMode` | `normal` | 设为 `vim` 时使用 vim 风格编辑，见[vim 模式](./vim-mode.md) |
| `hooks` | 无 | 工具调用前后执行的 hooks |
| `sandbox` | `mode: workspace-write` | 沙箱模式与限制；项目级设置在 `.agents/settings.json`，见[沙箱](./sandbox.md) |
| `shell` | 工具使用 Bash，手动终端保留原默认值 | 共用 Shell 配置，见下文 |
| `python` | 无 | 默认 Python 解释器，见[Python 解释器](#python-解释器) |
| `permissions` | 无 | `allow`、`ask`、`deny` 规则列表，见[权限](./permissions.md#规则) |
| `remoteControlAtStartup` | `false` | 交互会话启动时自动连接远程控制，见[远程控制](./remote-control.md#启动时自动连接) |
| `localCoordination.enabled` | `false` | 开启 Linux CLI 的本地协调，见[本地协调](./local-coordination.md) |
| `localCoordination.registry` | `true` | 开启本地协调后，自动登记 CLI 会话与常驻 Worker |
| `resourceMonitor` | 默认启用 | 内置宿主机 CPU、内存与磁盘压力监控，见[系统资源监控](#系统资源监控) |

`localCoordination.enabled` 和 `localCoordination.registry` 是 `localCoordination` 对象中的字段。嵌套写法见[启用登记](./local-coordination.md#启用登记)。

## 界面语言与 `/config` 面板

`/config` 的 **Config** 页按 `Name / Value / Description` 三列对齐展示所有配置项，长说明会在 `Description` 列内自动换行。操作提示（`Type to filter · Enter/Space to change · ←/→ to switch tabs · Esc to close`）固定显示在页面底部；配置项超出当前终端高度时，底部提示上方会显示当前范围与上下滚动提示（支持 `↑/↓`、`PageUp/PageDown`、`Home/End`）。

在 **Config** 页中选中 **Language**（或直接输入 `/config language auto|en|zh`）可切换 CLI 界面与重连提示语言：

- `auto`（默认）：跟随操作系统 locale。
- `en`：英文。
- `zh`：中文。

设置保存在数据目录的 `config/config.json`（`language` 字段，`auto` 时清除该字段），与桌面端共用，并在当前会话立即生效。

## 终端配色与工具显示

在交互会话中打开 `/config` 的 **Config** 页，输入设置名或完整键（`color-scheme`、`tool-display`）筛选，按 `Enter` 或空格切换值。两项可以独立设置，立即作用于当前记录，并保存在数据目录的 `config/settings.json` 中。下次启动或恢复会话时沿用这些设置。

| 设置 | 默认值 | 另一选项 |
|---|---|---|
| **Color scheme** | `default` 使用当前主题的配色 | `e-ink` 将工具标题、待办和命令输出中原本白色或接近白色的文字改用终端前景色，便于在白底墨水屏上阅读；状态圆点和 diff 仍用原有配色。 |
| **Tool display** | `default` 在工具标题下显示结果预览 | `compact` 将一般工具折叠成可点击的单行标题，收发消息直接显示全文。详见[紧凑工具记录](./tool-calls.md#紧凑工具记录)。 |

也可以直接在会话输入框中设置。例如，在白底终端使用紧凑工具记录：

```text
/config color-scheme e-ink
/config tool-display compact
```

用 `/config color-scheme default` 恢复主题配色，用 `/config tool-display default` 恢复默认结果预览。

## 助手名称

`assistant_name` 决定内置系统提示词开头的 `You are …` 使用哪个名字。名称可以包含中文和空格，不能换行。命令行中给带空格的名称加引号：

```bash
dcl config set assistant_name "星河 助手"
dcl config set assistant_name ""          # 恢复默认名称 deepseek code
```

交互会话中打开 `/config`，搜索 `assistant_name` 即可选中 **Assistant name**。也可以直接输入 `/config assistant_name` 查看当前名称，输入 `/config assistant_name 星河 助手` 设置，或输入 `/config assistant_name clear` 恢复默认；原来的 `assistant-name` 写法仍可用。

修改会在下一轮生成提示词时生效，不改写会话历史。向内置提示词追加指令时仍使用这个名字；如果你用自定义文本完整替换了系统提示词，应用不会在其中插入或替换名字。

## 请求记录

在 `config/settings.json` 中设置 `"requestRecording": { "enabled": true }` 可开启原始模型请求与响应记录，设为 `false` 可显式关闭。默认关闭；`--full-access`（`--yolo`）在未显式配置时自动开启。

优先级是 `--record-requests` 强制开启 → `DEEPSEEK_CODE_RECORD_REQUESTS` 的有效值 → `requestRecording.enabled` → 完全访问模式自动开启。环境变量支持 `1`、`true`、`0`、`false`。请求体不脱敏，完整示例、保存位置与隐私说明见[请求记录](./request-recording.md)。Desktop 使用同一份数据目录配置。

## 流式模型请求

流式请求的读取空闲超时（`request_timeout_secs`）、连接池空闲时长（`pool_idle_timeout_secs`）和内容后超时恢复（`post_content_timeout_recovery`）在 `config/orchestration.toml` 的 `[http]` 段配置。默认分别为 `300` 秒、`300` 秒和 `false`，修改后需重启进程生效。完整配置示例见[流式请求超时与重试](./providers.md#流式请求超时与重试)。

## 记忆开关

在 `/config` 面板中可以分别切换五类记忆：Profile（用户画像）、Global、Project、Session 默认开启，Team 默认关闭。用户画像是跨项目共享的个人资料，不是全局记忆索引；内容与大小限制见[用户画像](./memory.md#用户画像)。

| 操作 | 命令行 | 交互会话 |
|---|---|---|
| 查看画像开关 | `dcl config memory profile` | `/config memory profile` |
| 关闭画像 | `dcl config memory profile off` | `/config memory profile off` |
| 开启画像 | `dcl config memory profile on` | `/config memory profile on` |

在当前会话显式关闭画像后，下一次模型请求就不再附带画像提醒；已经写入的文件和对话历史不会被删除。用 `dcl config memory` 可查看全部开关。其他记忆也可单独切换，例如 `dcl config memory team on` 只启用团队记忆，未绑定团队的会话仍不会收到团队索引。见[索引位置与可见范围](./memory.md#索引位置与可见范围)。

## 联网搜索与网页抓取代理

独立联网搜索（`deepseek_search`）与 `WebFetch` 代理（`web_fetch.proxy`）保存在 `config/config.json`，每次调用实时生效，无需重启：

```bash
dcl config set search.provider deepseek|openai|anthropic
dcl config set search.api_key sk-...
dcl config set search.base_url https://api.deepseek.com/anthropic/v1
dcl config set search.model deepseek-flash
dcl config set fetch.proxy http://127.0.0.1:10808   # 设为空字符串 "" 可清除
```

在交互会话中也可通过 `/search-config`、`/config search`、`/config fetch-proxy`、`/config fetch-playwright [on|off]`，或在 `/config` 面板的 `Config` 页（`Web search` / `Web fetch proxy` / `Web fetch Playwright`）直接配置。详见[联网搜索与深度研究](./web-search.md)。

### `WebFetch` 外部 Reader 与本机无头 Chrome（Playwright）回退

当公网 HTTPS 页面直连失败（如 403/429/5xx）或返回未渲染的前端模板壳时，`WebFetch` 会按顺序尝试外部 Reader（默认内置 Jina Reader，自动读取 `JINA_API_KEY` 与 `DEEPSEEK_CODE_JINA_ENGINE`），全部失败后在 `fetch-playwright` 开启时（默认 `on`）自动回退到由 Playwright 驱动的本机无头 Chrome。多个 `dcl` 与 Desktop 进程共用 `<DATA_DIR>/state/webfetch-playwright/` 下的单个共享守护进程及 `<DATA_DIR>/cache/webfetch-chrome-profile/` 持久化 Profile（复用站点缓存，空闲默认 5 分钟自动退出）；需本机已安装 Node.js、Chrome 以及 `playwright-core`（如 `npm i -g playwright-core`）。

可在 `<DATA_DIR>/config/settings.json` 的 `webFetch` 中自定义开关、Chrome 路径与有序 `readers` 链：

```json
{
  "webFetch": {
    "playwrightFallback": true,
    "chromePath": null,
    "readers": [
      { "type": "jina", "apiKeyEnv": "JINA_API_KEY", "engine": "browser" },
      { "type": "firecrawl", "apiKeyEnv": "FIRECRAWL_API_KEY" },
      { "type": "prefix", "baseUrl": "https://my-reader.example.com/" }
    ]
  }
}
```

- 环境变量覆盖：`DEEPSEEK_CODE_WEBFETCH_PLAYWRIGHT=0|1`、`DEEPSEEK_CODE_WEBFETCH_CHROME_PATH`、`DEEPSEEK_CODE_WEBFETCH_PLAYWRIGHT_IDLE_MS`。
- `WebFetch` 同时支持抓取 `application/pdf`（体积上限 20 MiB），自动提取文本层并对扫描版 PDF 复用本地 OCR 服务（超过 10 页默认读取 `1-10` 页，可通过 `pages` 参数翻页）。

## 系统资源监控

dcl 与 Desktop 共用内置宿主机资源监控器，通过原生系统调用周期性采样 CPU、内存以及当前工作区所在磁盘的可用空间（不额外启动子进程）。持续超限时仅在**活动回合**（回合开始或工具结果边界）向模型注入一条 `<task-notification>`（`task-id` 为 `builtin-resource-monitor`）并向界面推送 `resource_alert` 警告；**会话空闲时不会唤醒模型或向队列写入输入**，回合开始前已恢复的短暂峰值会自动丢弃。

在 `config/settings.json` 中可通过 `resourceMonitor` 调整全部阈值（字段均为可选，缺失或格式非法时回退默认值）：

```json
{
  "resourceMonitor": {
    "enabled": true,
    "intervalSecs": 10,
    "cpuPercentThreshold": 95.0,
    "cpuConsecutive": 3,
    "memoryAvailablePercentThreshold": 10.0,
    "memoryAvailableMinBytes": 2147483648,
    "memoryConsecutive": 2,
    "diskAvailablePercentThreshold": 5.0,
    "diskAvailableMinBytes": 2147483648,
    "diskConsecutive": 2,
    "cooldownSecs": 300
  }
}
```

- **采样与冷却**：`intervalSecs` 限制在 `2`–`300` 秒；`cpuConsecutive`、`memoryConsecutive`、`diskConsecutive` 至少为 `1`；同类告警在 `cooldownSecs`（默认 `300` 秒）内不重复触发，且恢复需越过回差区间以防阈值抖动。
- **触发条件**：CPU 使用率达到 `cpuPercentThreshold`（有效范围 `0`–`100`，超出或非有限数时回退 `95.0`）；内存需**同时**低于可用百分比阈值与最小可用字节数（默认 `10%` 且 `< 2 GiB`）；磁盘在可用百分比或可用字节数**任一**低于阈值（默认 `5%` 或 `< 2 GiB`）时触发。
- **环境变量覆盖**：设置 `DEEPSEEK_CODE_RESOURCE_MONITOR=0`（或 `false`）可强制关闭，`1`（或 `true`）可强制开启，优先级高于 `settings.json`；非法值忽略并沿用文件配置。

## Shell 配置

`shell` 与其他设置共用 `config/settings.json`。模型工具读取 `toolDefault`，dcl 的 `!` 命令读取 `terminalDefault`；工具参数显式指定 `shell` 时优先。

```json
{
  "shell": {
    "toolDefault": "bash",
    "terminalDefault": "auto",
    "bashPath": "D:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

```powershell
dcl config set shell.bashPath 'D:\Program Files\Git\bin\bash.exe'
dcl config set shell.toolDefault bash
dcl config set shell.terminalDefault bash
dcl config show
```

`shell.toolDefault` 决定 `Bash` 和 `Monitor` 提示的默认 Shell。它们的 `shell` 参数只列出本机可用的选项。选择 Git Bash 时会看到 Unix 路径与路径转换提示，选择 PowerShell 或 cmd 时会看到对应语法，原生 POSIX Shell 直接使用其常规语法。

Shell 名称支持 `brush`、`bash`（Windows 交互配置下使用 `git-bash`）、`sh`、`zsh`、`fish`、`cmd`、`powershell`、`pwsh`、`wsl`，所选外部程序需要已安装。`terminalDefault: "auto"` 保留入口原有默认行为；dcl 在 Windows 优先使用 PowerShell 7，找不到时使用 Windows PowerShell。

在交互会话中，可以通过 `/config` 面板的 **Shell** 项或 `/config shell` 命令快速切换：

- `/config shell`：打开上下键枚举选择器（Windows 列出 `brush`、`git-bash`、`pwsh`、`powershell`、`cmd`、`wsl`；选择 `wsl` 时继续通过选择器挑选已安装的发行版）。
- `/config shell brush` / `/config shell git-bash`：一步切换默认工具 Shell（Windows 下不再接受泛称 `/config shell bash`，请显式使用 `git-bash` 或 `brush`）。
- `/config shell show` / `/config shell set <field> <value>`：查看完整解析状态或设置任意 `shell.*` 字段。

### 内置 `brush`（Rust POSIX/Bash Shell）

`brush` 是直接内置在 DeepSeek Code 引擎中的 Rust POSIX/Bash 兼容 Shell（基于 `brush-core` + `brush-builtins` + 全量跨平台 `brush-coreutils-builtins` + `findutils`），无需安装 Git Bash 或启动 WSL2 即可在 Windows/macOS/Linux 上使用标准 Bash 语法和常用 GNU coreutils / findutils（`ls`、`find`、`xargs`、`cat`、`cp`、`mv`、`rm`、`mkdir`、`head`、`tail`、`wc`、`sort`、`uniq`、`tr`、`cut`、`tee`、`date`、`du`、`df`、`mktemp`、`base64`、`sha256sum`、`md5sum` 等，在 Windows 上优先于 `cmd` 同名命令与 `System32\find.exe`）：

```powershell
dcl config set shell.toolDefault brush
dcl config set shell.toolDefault git-bash   # 随时切回 Git Bash
```

- **执行架构**：前台命令、后台任务（`run_in_background: true`）与 `Monitor` 均运行在进程内/专属 OS 线程中，并通过独立的 Windows Job Object（启用 `JOB_OBJECT_LIMIT_BREAKAWAY_OK`，且豁免 `adb` 这类会拉起常驻守护进程的短命客户端，使其守护进程跨调用存活；超时或 `TaskStop` 取消时整棵清理其余子孙进程且不影响宿主 `dcl`）。受管会话下的前台 `brush` 调用同样支持超时自动转后台（`timed_out_to_background: true`）。
- **内置工具命令与 `rg`**：`brush` 内置 `rg`（基于 ripgrep 官方 `grep-regex` / `grep-searcher` / `grep-printer` / `ignore` crate，支持管道 stdin、`.gitignore` 与常用 ripgrep 参数）、`dc-glob`、`dc-read`，以及与 `TodoRead`/`TodoWrite` 共享会话存储的 `dc-todo-read`/`dc-todo-write`，方便在单次 `Bash` 调用中用管道和 `&&` 串联（如 `cargo test && dc-todo-write --completed "Add tests" --in-progress "Update docs"`）。非 `brush` 宿主 Shell 下也会在 `PATH` 中提供 `dc-glob`、`dc-read`、`rg` shim（转发到 `dcl tool <glob|read|rg>`）。
- **内置 MCP 工具命令**：当前会话已启用的 `mcp__<server>__<tool>` 工具会自动去掉 `mcp__` 前缀，以 `<server>__<tool>` 注册为 `brush` 内置命令（支持命令替换 `$()` 与管道），让模型在单次 `Bash` 调用中串行编排多个 MCP 步骤（如 `mobile-mcp__mobile_list_available_devices && mobile-mcp__mobile_click_on_screen_at_coordinates --device <id> --ref @e5 && sleep 1 && mobile-mcp__mobile_take_screenshot --device <id>`）。参数按 JSON Schema 自动做类型转换（支持 `--key value`/`--flag`/`--no-flag`/重复数组、单位置参数绑定、`--json '{...}'`、`--stdin` 管道与 `--help`）；权限校验与原生 MCP 一致（`Plan` 模式放行只读、拒绝写操作）；MCP 返回的图片块除落盘到临时文件外，还会自动将最近 2 张作为多模态附件随本次 `Bash` 结果直接回传给模型看图。
- **独立子进程场景**：仅 `detach: true`（Windows 下使用 `CREATE_NO_WINDOW` 无黑窗启动，且不再套用 kill-on-close Job Object）与启用 OS 沙箱时通过 `dcl brush` 拉起独立子进程；沙箱下的 `dcl brush` 会通过带随机令牌的临时本地回环桥将 `<server>__<tool>` 调用转发回宿主执行并复用宿主权限与图片附着。
- **多调用入口**：`brush` 中的 coreutils/findutils 以独立子进程运行，内部命令行入口是 `dcl applet <工具> [参数...]`（管道里的写日志步骤会显示为 `dcl applet tee build.log`）。该入口只加载指定工具后退出，不读取配置、不创建会话，因此管道、重定向、退出码和取消时的进程树清理都保持真实进程语义；也可以直接在终端调用：

  ```powershell
  dcl applet head -n 2 README.md
  ```
- **提示词与限制**：选择 `brush` 时，环境提示词自动写入 `Shell: brush` 并列出内置 coreutils/findutils（Windows 上请使用 `D:/...` 盘符路径而非 MSYS2 `/d/...`）；`brush` 不提供交互式 PTY 终端（`terminalDefault` 请保持 `auto` 或选择 `git-bash`/`pwsh`/`wsl`，但 CLI 的 `!` 命令模式支持 `brush`）。

Bash 路径优先级：`DEEPSEEK_CODE_BASH_PATH` 环境变量 → `shell.bashPath` → 自动发现。显式路径必须是存在的绝对文件路径；不能填 System32 或 WindowsApps 中的 WSL Bash 别名。路径失效时直接报错。将 `bashPath` 设为 `null` 或删除该字段可恢复自动发现。

`dcl config show` 的 `shell` 项显示保存值、实际程序路径和来源（`environment`、`settings`、`detected`），解析失败时显示原因。文件配置对下一条命令生效；环境变量变更需要重启应用和 Worker。

### WSL

WSL 是独立的 Shell 选项 `wsl`，由 `wsl.exe` 启动所选 Linux 发行版中的 Bash；它不是 Git Bash 的另一个路径。

```powershell
dcl config set shell.wsl.distribution dcl-linux-test
dcl config set shell.wsl.bashPath /bin/bash
dcl config set shell.toolDefault wsl
dcl config set shell.terminalDefault wsl
```

必须明确指定已经安装的发行版，不会使用系统默认发行版。发行版内需要 Bash、`wslpath` 和 `setsid`；`wsl.bashPath` 是 Linux 绝对路径。Windows 项目路径通过所选发行版的 `wslpath` 转换，包含空格和中文的路径按独立参数传递。工作目录按会话和发行版分别保存。

前台超时、取消、后台任务停止会结束本次调用拥有的 Linux 进程组，不会终止整个发行版。主动脱离进程组的守护进程不在这一保证内。启用的沙箱目前不能隔离 WSL 时会明确拒绝执行，不能通过指定 WSL 绕过沙箱。

## Python 解释器

`Python` 工具在不传 `interpreter` 或 `conda` 时使用默认解释器。可以在 `config/settings.json` 中指定：

```json
{
  "python": {
    "path": "/usr/bin/python3"
  }
}
```

```powershell
dcl config set python.path /usr/bin/python3
dcl config set python.path ""        # 清除，恢复自动解析
dcl config show                      # 查看保存值
```

`python.path` 可以是绝对路径，也可以是 PATH 上的程序名。解析顺序是：

1. 工具参数 `interpreter`（绝对路径或 PATH 程序名）；
2. 工具参数 `conda` 指定的 conda 环境；
3. `config/settings.json` 的 `python.path`；
4. 环境变量 `VIRTUAL_ENV`；
5. 环境变量 `CONDA_PREFIX`；
6. 工作区的 `.venv`、`venv`、`env`；
7. PATH：Windows 先试 `py -3`，再试 `python3`、`python`。Windows 会跳过 `WindowsApps` 中的 Microsoft Store 占位程序。

`interpreter` 和 `conda` 互斥，同时传入会直接报错。显式路径不存在、环境名找不到或 PATH 上没有解释器时，工具会列出尝试过的候选并提示用 `Bash` 执行 `py -0p`、`conda env list` 或 `which python`。配置的路径失效不会回退到 PATH，而是明确报错，避免静默使用别的环境。

新会话的环境块会列出默认解释器的绝对路径和版本，和 Node.js 版本并列。工具结果每次仍带 `interpreter` 与 `interpreter_source`；模型预览只在解释器与请求不同，或工作区虚拟环境替换了默认解释器时多显示一行。

## 环境变量

| 变量 | 作用 | 文档 |
|---|---|---|
| `DEEPSEEK_API_KEY` | DeepSeek API Key | [接入 DeepSeek](./deepseek.md) |
| `DEEPSEEK_BASE_URL` | 覆盖 DeepSeek 接口地址 | [接入 DeepSeek](./deepseek.md) |
| `DEEPSEEK_CODE_DATA_DIR` | 数据目录 | [数据目录](./data-directory.md) |
| `DEEPSEEK_CODE_COORDINATION_DIR` | 本地协调目录 | [本地协调](./local-coordination.md) |
| `DEEPSEEK_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | 启用代理团队工具 | [代理团队](./agent-teams.md) |
| `DEEPSEEK_CODE_RESOURCE_MONITOR` | 覆盖内置系统资源监控开关（`0`/`1`/`true`/`false`） | [系统资源监控](#系统资源监控) |
| `CLAUDE_BRIDGE_OAUTH_TOKEN` | 远程控制服务的 token | [远程控制](./remote-control.md) |
| `TEAM_SYNC_TOKEN` | 团队同步客户端 token | [团队同步](./team-sync.md) |
| `TEAM_SERVER_TOKENS` | 团队同步服务端的 token 与团队映射 | [团队同步](./team-sync.md) |
| `NO_COLOR` | 设为任意值时不输出颜色 | |

## 常用启动参数

| 参数 | 作用 | 文档 |
|---|---|---|
| `-m, --model` | 模型 | [模型与提供商](./providers.md) |
| `--api-format` | 协议 | [模型与提供商](./providers.md) |
| `--max-tokens` | 输出上限 | [输出上限与自动续写](./output-limit.md) |
| `--permission-mode` | 权限模式 | [权限模式与工具审批](./permissions.md) |
| `--allowed-tools` | 本次免确认的工具 | [权限模式与工具审批](./permissions.md) |
| `--allow-dangerously-skip-permissions` | 兼容参数；普通启动已允许切换 bypass | [权限模式与工具审批](./permissions.md#权限模式) |
| `--yolo` / `--full-access` | 完全访问：bypass 并忽略命令黑名单、deny 规则和沙箱 | [权限模式与工具审批](./permissions.md#完全访问) |
| `--data-dir` | 数据目录 | [数据目录](./data-directory.md) |
| `--coordination-dir` | 本地协调目录 | [本地协调](./local-coordination.md) |
| `-p, --print` | 非交互执行一次 | [非交互模式](./non-interactive.md) |
| `--json-schema` | 结构化输出 | [结构化输出](./structured-output.md) |

完整列表用 `dcl --help` 查看。

## 环境变量名称迁移

运行控制变量统一使用 `DEEPSEEK_CODE_` 前缀，旧的 `CLAUDE_CODE_` 名称不再生效。

- `DEEPSEEK_CODE_MAX_TOOL_USE_CONCURRENCY`：工具并发上限，默认 10，必须为正整数。
- `DEEPSEEK_CODE_SESSIONEND_HOOKS_TIMEOUT_MS`：退出 Hook 总等待预算，默认 1500 毫秒，必须为正整数。
- `DEEPSEEK_CODE_STOP_HOOK_BLOCK_CAP`：Stop Hook 阻止次数上限，默认 8；0 表示不设上限。
- `DEEPSEEK_CODE_EXPERIMENTAL_AGENT_TEAMS`：启用团队功能，支持 1、true、yes、on。

修改进程环境变量后，重新启动应用及对应 Worker。外部引擎协议变量和敏感信息脱敏中的旧名称不属于旧配置兼容。
