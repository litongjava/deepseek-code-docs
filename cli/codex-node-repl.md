# 接入本机 Codex Node REPL

如果需要让 dcl 在多次工具调用之间保留 JavaScript 变量，或把生成的图片交给当前模型，可以注册本机的 `node_repl`。它是 Codex 桌面安装包自带的运行时，**不是 Codex 模型**。dcl 通过标准输入输出（stdio MCP）调用它，仍使用你在 dcl 中选择的模型。Windows 上已经验证：不启动 Codex 桌面应用，也能运行 JS 和返回图片。不使用此功能就不必安装、注册或启动任何组件。

## 先判断你的平台能做什么

| 平台 | 启动器查找的位置 | 本预设的验证范围 |
| --- | --- | --- |
| Windows | 当前用户注册的 `OpenAI.Codex` Store 包。无需遍历 `WindowsApps`，也不需要从 Codex 配置复制版本路径。 | 真实 dcl 已验证按需加载、JS 状态、长文本和 PNG 传输。Sky 能导入，但窗口枚举失败，没有得到截图。 |
| macOS | `/Applications` 或 `~/Applications` 里的 `ChatGPT.app`、`Codex.app`。 | 官方桌面应用支持 Computer Use。本预设已用测试目录验证运行时发现，**未在 Mac 真机验证** JS、窗口访问或截图。 |
| Linux | 从桌面包的文件清单定位：Debian/Ubuntu 和 Fedora 查 `chatgpt`，Arch 查 `chatgpt-bin`。 | 只有包内组件完整时才尝试 JS；未验证原生 Linux REPL。已在未安装桌面包的 WSL 验证缺失提示。**Linux 桌面预览版不支持 Computer Use**，启动器拒绝 `--with-sky`。 |

仅安装 npm 的 Codex CLI、系统 Node.js，或在 WSL 里能访问 Windows 的 `.exe`，都不等于已安装本平台的运行时。发行范围可查[官方桌面应用](https://learn.chatgpt.com/docs/app)、[Linux 预览版](https://learn.chatgpt.com/docs/linux/linux-app)和[Computer Use 平台与权限](https://learn.chatgpt.com/docs/computer-use)。本预设不挂载 Chrome 或 Codex 内嵌浏览器，也不依赖 dsb。

## 准备与注册

需要已能正常对话的 dcl、Python 3（仅标准库），以及与本机平台匹配的官方桌面安装包。从可信的 **deepseek-code 源码根目录**执行以下命令；该版本应含 `integrations/codex-node-repl/launch.py` 和 `SKILL.md`。前者是启动器，后者是给模型的操作说明；二者均为本项目文件。不需要从第三方安装包复制程序、模块、插件文档或凭据。

先选定 dcl 的[数据目录](./data-directory.md)。下面用 `DEEPSEEK_CODE_DATA_DIR` 或默认目录；如果平时传 `--data-dir`，请改用那个目录。可先用 `dcl --data-dir <目录> mcp list` 查看是否已有 `node_repl`；如有，先核对原配置，不要覆盖。**以下默认只启用 JS 和图片**；只有专门验证 Sky 时才按下文加选项。

### Windows：PowerShell

```powershell
$src = Join-Path $PWD 'integrations/codex-node-repl'
$data = if ($env:DEEPSEEK_CODE_DATA_DIR) { $env:DEEPSEEK_CODE_DATA_DIR } else { "$HOME/.deepseek-code" }
$skill = Join-Path $data 'skills/codex-node-repl'
python -I "$src/launch.py" paths
if ($LASTEXITCODE -ne 0) { throw '缺少运行时，未注册' }
if (Test-Path $skill) { throw "目录已存在，请先检查：$skill" }
New-Item -ItemType Directory -Path $skill -ErrorAction Stop | Out-Null
Copy-Item "$src/launch.py", "$src/SKILL.md" -Destination $skill -ErrorAction Stop
$json = python -I "$skill/launch.py" config
if ($LASTEXITCODE -ne 0) { throw '配置检查失败，未注册' }
$entry = ($json -join "`n" | ConvertFrom-Json).mcpServers.node_repl
$serverArgs = @($entry.args)
dcl --data-dir $data mcp add node_repl $entry.command @serverArgs
if ($LASTEXITCODE -ne 0) { throw '注册失败，未修改已有服务状态' }
dcl --data-dir $data mcp state node_repl on-demand
```

### macOS / Linux：sh

```sh
(
  set -eu
  data=${DEEPSEEK_CODE_DATA_DIR:-"$HOME/.deepseek-code"}
  skill="$data/skills/codex-node-repl"
  src=integrations/codex-node-repl
  py=$(python3 -I -c 'import sys; print(sys.executable)')
  "$py" -I "$src/launch.py" paths
  mkdir -p "$data/skills"
  mkdir "$skill"  # 已存在即停止，不覆盖
  cp "$src/launch.py" "$src/SKILL.md" "$skill/"
  "$py" -I "$skill/launch.py" config
  dcl --data-dir "$data" mcp add node_repl "$py" -I "$skill/launch.py" serve
  dcl --data-dir "$data" mcp state node_repl on-demand
)
```

`paths` 成功时输出 JSON，`node_repl` 应指向实际安装包；`sky_api`、`computer-use`、`browser` 是可选的本地参考路径，值为 `null` 不阻止纯 JS。`config` 只打印配置片段，**不要重定向覆盖 `mcp-servers.json`**。`serve` 由 dcl 启动并通过标准输入输出通信，无须另开终端或后台服务。注册的是个人目录中的启动器，不是工作树或版本化的 Store 路径。

## 验收：从算术到图片

用同一数据目录进入 dcl，在 `/mcp` 中确认有 `node_repl`，状态为 `on-demand`。按需是指模型先看到工具名、加载后才收到完整定义，不保证服务进程直到首次调用才启动。在允许执行工具的普通会话中，按下面的顺序验证；不必放宽全局权限。

**一、确认调用的确实是 REPL。** 可以直接对 dcl 说：

> 请用 ToolLoad 加载 `mcp__node_repl__js`，然后用它执行 `var answer = 6 * 7; nodeRepl.write(String(answer))`。不要用 Shell 或心算代替，报告工具实际返回的值。

工具应返回 `42`。再单独发一条消息，让模型用**同一工具**运行 `nodeRepl.write(String(answer + 1))`，应得到 `43`。这一步能区分一次性 Node 进程和保留状态的 REPL。`js` 的必需参数是 `code`，可选参数是 `title`、`timeout_ms`。`js_reset` 或服务器重启会丢失变量；不要调用宿主专用的 `turn_ended`。

**二、确认长结果能继续读。** 用同一个 JS 工具先执行第一行，再在下一次调用中执行第二行：

```js
var report = 'x'.repeat(200000) + 'END'; nodeRepl.write(String(report.length));
nodeRepl.write(report.slice(-3));
```

预期依次返回 `200003` 和 `END`。实际任务也应先保存结果，再用 `slice(start, end)` 分段读取。一次工具输出可能被截短；这不表示 REPL 里的原字符串也被截短了。

**三、确认图片传输。** 选择支持图片输入的模型，让同一工具执行下面的代码。示例是一张合成的 1×1 PNG，不需要桌面权限，也不会截取屏幕：

```js
var pixel = Buffer.from('iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAIAAACQd1PeAAAADElEQVR4nGP4z8AAAAMBAQDJ/pLvAAAAAElFTkSuQmCC', 'base64');
await nodeRepl.emitImage({bytes: pixel, mimeType: 'image/png'});
```

验收看**下一次模型请求**，不是看终端是否打印了 base64。在本地 OpenAI Chat 测试端点，工具结果后出现 `role: user` 的 `image_url`，解码所得 69 字节与源 PNG 一致。这证明传输，不证明模型识别了内容，更不证明 Sky 能截图。要核查自己的请求，见[请求记录](./request-recording.md)；请用合成图片，不要记录或分享无关窗口和凭据。

## 可选：验证 Sky 桌面访问

仅当目标是访问已授权的本机窗口时才启用。Windows 在首次注册示例中把 `config` 改为 `config --with-sky`；生成的 `serve` 参数会跟随。macOS 在 sh 示例中同时把 `config` 改为 `config --with-sky`、`serve` 改为 `serve --with-sky`。**已经注册过 JS 的用户**无需重复制 Skill：先查看已有服务并记下原启动参数，确认是自己注册的预设，再用 `dcl mcp remove node_repl` 移除此条目；用个人目录中原来的启动器重新执行带选项的配置生成、注册和状态设置。恢复纯 JS 时同样操作，去掉选项。所有操作使用同一数据目录。

1. 运行已安装启动器的 `paths`，按 `sky_api` 与 `computer-use` 指向的**本机版本**阅读 API 和确认规则。导入 `var { sky } = await import('@oai/sky')`，导入成功只说明模块可加载。
2. 在已授权的测试会话中，Windows 用 `nodeRepl.write(String((await sky.list_windows()).length))`；macOS 用 `nodeRepl.write(String((await sky.list_apps()).length))`。先只取数量，不把窗口标题或应用清单发给模型。
3. 枚举成功且用户指定了唯一的测试目标，再按本机 API 调用 Windows 的 `get_window_state` 或 macOS 的 `get_app_state`。只返回该目标的截图；需要验证识别时，在无敏感内容的测试窗口中显示一个模型事先不知道的标记。macOS 的屏幕录制、辅助功能及目标应用授权由用户决定，不能假定 Codex 已有的授权也适用于 dcl。

**Sky 必须经过 Codex 吗？** 不需要 Codex 模型。本集成使用 Codex 安装包提供的运行时。所查 Windows 版 `@oai/sky` 0.7.26 也有不经过 `nodeRepl` 的本地客户端分支，但仍依赖原生服务。实测在未运行 Codex 桌面应用时，使用宿主管道得到“找不到指定的文件”（系统错误 2）；不指定管道时，原生辅助进程启动被拒（`spawn EPERM`）。两次都没有取得窗口列表，未定位到具体拒绝规则，也不能断定只要打开 Codex 就会恢复。遇到任一错误就停止桌面验证，不关闭沙箱、不仿造管道或审批，不向模型报告截图成功。

## 排错

| 现象 | 下一步 |
| --- | --- |
| `paths` 提示找不到完整运行时 | 确认安装了本平台的桌面包，且包含可执行的 `node_repl`、配套 Node、模块目录、同包 Codex CLI。不要只安装 CLI 或硬编码一个旧版本路径。 |
| Skill 能列出，JS 工具却不存在 | 安装 Skill 不等于注册 MCP。核对数据目录、`dcl mcp list` 和 `/mcp` 的连接状态；`on-demand` 下须先由模型调用 `ToolLoad`，到下一次模型请求才能执行 JS。 |
| Plan 中能加载工具，却不能执行 JS | 属于预期行为。该服务能执行任意 JS，服务端的 `readOnlyHint: true` 不会使它变成只读工具。需要执行时回到合适的权限模式并保留正常审批。 |
| Windows 工具已列出，第一次运行就提示 `kernel reset` | 检查是否把系统 `TEMP`、`TMP` 或用户配置目录改到了测试工作区。保留正常的 Windows 用户环境；需要隔离时只隔离 dcl 数据目录和工作区。不要删除 `CODEX_CLI_PATH` 或关闭沙箱。 |
| 只收到图片字符串 | 用 `emitImage` 返回字节和正确的 MIME，不用 `write` 打印 base64；检查当前模型的图像输入能力和请求中的图片块。 |
| Codex 升级后无法连接 | 再跑个人目录中启动器的 `paths`。新启动的服务会重新定位安装包；若组件完整，可在 `/mcp` 重连。重连前先保存需要的 REPL 结果。不要照搬 Codex 的 `startup_timeout_sec`，dcl 的 stdio 配置没有此字段。 |

## 停用与撤销

以下命令默认针对当前数据目录；使用自定义目录时，在 `dcl` 后加 `--data-dir <目录>`。等当前工具调用结束后再操作。

```sh
dcl mcp disable node_repl          # 暂停；保留注册配置
dcl mcp enable node_repl           # 需要时恢复
```

若要撤销接入，而不只是暂停：

```sh
dcl mcp remove node_repl                     # 删除这一个 MCP 注册项
dcl skills state codex-node-repl off          # 隐藏个人 Skill
dcl mcp list                                 # 确认不再列出 node_repl
```

以上命令不卸载 Codex 或 Python，也不删除个人 Skill 文件。若不再保留副本，检查确认后只移除自己安装的 `skills/codex-node-repl` 目录；不要删除整个 `skills/` 或 `mcp-servers.json`。更多状态和权限说明见 [MCP 服务](./mcp.md)与[工具权限](./permissions.md)。
