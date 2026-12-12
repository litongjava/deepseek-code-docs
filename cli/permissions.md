# 权限模式与工具审批

dcl 的每次工具调用都要经过权限检查：只读的操作通常直接执行，修改文件、运行命令等操作按**权限模式**和**规则**决定是放行、询问还是拒绝。

## 权限模式

| 模式 | 行为 |
|---|---|
| `ask`（默认） | 读文件、搜索等只读操作直接执行，只读的 shell 命令也直接执行；改文件、运行其他命令前询问 |
| `accept-edits` | 文件编辑自动放行，只读的 shell 命令直接执行，其他命令仍然询问 |
| `plan` | 允许非危险 Shell 命令和查询工具，直接编辑仅限计划文件，见[计划模式](./plan-mode.md) |
| `auto` | 普通文件编辑和未命中危险规则的 Bash 直接放行；危险 Bash 逐次询问，其他未明确放行的工具由分类器判断，见[自动权限模式](./auto-mode.md) |
| `dont-ask` | 不询问：需要审批的调用一律拒绝，已放行的规则照常生效 |
| `bypass` | 自动批准工具调用，允许访问工作目录之外的路径；跳过 ask，显式 deny 规则仍生效 |

在深度推理回合中，如果有人能回答问题（包括能回答的 SDK 宿主），`ask`、`accept-edits` 和 `plan` 会要求模型在执行破坏性操作前先向用户确认。在 `bypass`、`auto`、`dont-ask` 下，或在无人应答的 `--print` 或 SDK 会话中，模型不再单独询问：不执行任务不需要的破坏性操作，必须执行的则在最终答复中说明。这条提示不改变上表的工具审批规则。

只读的 shell 命令指 `ls`、`cat`、`grep`、`find`（不含 `-exec`、`-delete`）、`git status`/`log`/`diff` 等只查看内容的命令，用管道或 `&&` 连接时每一段都必须只读。在 ask 和 accept-edits 模式下，这类命令的路径参数还必须都在工作目录内：`cat /etc/hosts`、`ls ..`、以 `~` 开头或含 `$` 变量的参数仍然会询问。显式的 ask 或 deny 规则（例如 `/permissions ask Bash(ls *)`）优先。Plan 模式允许更广泛的非危险 Shell 命令，包括构建、测试和依赖安装，同时保留危险命令拦截和显式规则。

`Python` 工具不是只读命令，也不属于 Plan 模式自动放行的 Shell 命令：计划模式默认拒绝它，显式 `Python(...)` 规则也不能覆盖。需要执行时先切出 Plan 模式。

在 `ask`、`accept-edits`、`plan` 和 `dont-ask` 模式下，Bash 或 PowerShell 遇到 `gh pr create`、`gh pr merge`、`gh pr comment`、`gh issue create` 或 `gh issue comment` 会拒绝执行，并提示对应的 `GitHub` 操作。例如，创建 PR 要用 `pr_create`；工具尚未加载时，先调用 `ToolLoad({"names":["GitHub"]})`。加载不等于批准，写入仍按当前模式审批；`plan` 不允许写入。

`auto` 和 `bypass` 不做这项拦截。其他模式下，如果有显式 allow 规则匹配命令（如 `Bash(gh pr create:*)`），或当前会话不能调用或加载 `GitHub`，Shell 也按原有权限规则处理；命中的 deny 规则仍然优先。

- 启动时指定：`dcl --permission-mode accept-edits`。
- 运行中切换：`Shift+Tab` 按 ask → accept-edits → plan → bypass → auto → ask 循环；也可以用 `/permissions <模式>`。普通 `dcl` 启动即可切换到 bypass，无需额外参数；auto 没有配置分类模型时跳过，直接回到 ask。
- 不带参数的 `/permissions` 和 Claude Code 一样打开分页管理：Recently denied（本会话被拒绝的调用）、Allow、Ask、Deny（`Add a new rule…` 添加规则，选中规则可以删除；命令行和设置文件里的规则只读）、Auto mode（自动模式配置）、Workspace（工作目录和 `Add directory…`），`←`/`→` 切换。
- `--dangerously-skip-permissions` 直接以 bypass 启动；`--allow-dangerously-skip-permissions` 保留兼容，普通启动已经允许切换。默认仍以 ask 开始，切换为 bypass 后才按该模式执行。首次以 bypass 启动时会先确认一次。

### GitHub 工具与 Bash 中的 gh 怎么选

准备 PR、汇总检查、处理审查讨论和写入用 `GitHub`；其他查询直接在 Bash 中运行 `gh`。

| 要做什么 | GitHub 操作 |
|---|---|
| 提交前检查分支；创建或复用 PR | `pr_prepare`（只读）、`pr_create` |
| 汇总 PR 状态、检查和失败日志 | `pr_status`（只读） |
| 列出审查讨论；回复、解决或重新打开讨论 | `pr_review_threads`（只读）、`pr_reply`、`pr_resolve_thread` |
| 评论或合并 PR | `pr_comment`、`pr_merge` |
| 创建或评论 issue | `issue_create`、`issue_comment` |

查看仓库用 `gh repo view`；查看或列出 issue、PR 用 `gh issue view`、`gh issue list`、`gh pr view` 或 `gh pr list`。看差异用 `gh pr diff`，查工作流运行用 `gh run list` 或 `gh run view`，其他 API 查询用 `gh api`。工具的每次写入都按当前模式审批，不会自动重试；提交后若返回 `outcome:"unknown"`，先查 GitHub 核实结果。

### GitHub 工具：准备和创建 PR

在要提交的分支上调用 `GitHub({"operation":"pr_prepare"})`。这是只读检查：它用 `gh` 确认登录账号和 Git 协议；如果当前仓库是 fork，默认向父仓库的默认分支提 PR。可用 `repo:"owner/name"` 和 `base` 改目标，用 `head` 指定另一个本地分支。

`head` 部分列出本地与远端 SHA，以及是否已推送、哪端领先或是否已分叉。工具不执行 `git fetch`；本地缺少判断祖先关系所需的提交时，`state` 返回错误而不猜测。若远端分支存在，`compare` 列出领先和落后的提交数、前 20 条提交标题、改动量最大的 30 个文件及总增删行数。GitHub 的比较接口最多返回 300 个文件；达到上限时 `files_may_be_incomplete:true` 表示统计可能不完整。结果还列出该源分支已有的开放 PR，以及目标仓库的 PR 模板和 CONTRIBUTING 前 40 行的节选。某项查询失败时，可继续使用其他字段。

例如，`GitHub({"operation":"pr_create","title":"修复导出时的空行","body":"保留最后一行的换行符。","push":true,"draft":true})` 会请求创建草稿 PR：

1. 同一目标仓库、目标分支已有来自该源仓库所有者和分支的开放 PR 时，直接返回 `outcome:"existing"`、编号和 URL；即使传了 `push:true` 也不推送。
2. 默认不推送。远端分支不存在或其 SHA 与本地不同时，返回 `not_applied`；请先自行推送，或传 `push:true`。从 fork 向其他所有者提 PR 时，工具自动补全 `owner:branch`。
3. `push:true` 的审批会写明将哪个分支推到哪个**源仓库**。批准后使用 `gh` 对该主机配置的 SSH 或 HTTPS 地址，不使用 `origin` 的 URL，也不强推。推送失败不会创建 PR，结果附上 Git 错误末尾。
4. `draft` 默认为 `false`。正文经 stdin 提交。创建请求发出后若超时或连接中断，结果为 `unknown`，不会自动重试；请先用 `pr_prepare` 查看是否已创建。`pushed:true` 表示本次 Git 推送已成功，不等于 PR 已创建。

### GitHub 工具：PR 审查讨论

想知道 PR 能否合并、哪些检查没过，可调用只读的 `GitHub({"operation":"pr_status"})`。不传 `number` 时查看当前分支的 PR；查看指定仓库的 PR，例如 `GitHub({"operation":"pr_status","repo":"owner/name","number":66,"log_lines":20})`。

结果包含 PR 状态、草稿标记、源分支与目标分支、头提交 SHA、合并状态、审查决定、未解决讨论总数，以及文件数、增删行数和提交数。`checks` 分别统计通过、失败、等待和跳过的检查；`checks.failing` 列出所有未通过的检查及其链接，包括等待和跳过的检查。

最多为 3 个失败的 GitHub Actions 检查附上 `log_tail`：每份取失败步骤日志末尾 40 行，`log_lines` 可改为 0–200（0 表示不查日志），每份最多 8 KiB。外部 CI 只提供链接，不读取日志。如果日志尚不可用或讨论数查询失败，相应字段会返回 `{"error":"…"}`，不影响已经取得的 PR 状态。

需要查看或回复具体讨论时：

- `pr_review_threads`（只读）：按 PR 编号 `number` 查看未解决的讨论；`include_resolved:true` 也列出已解决的讨论。`total_count` 是整个 PR 的讨论数，`unresolved_count` 只统计本页；将 `next_cursor` 作为 `cursor` 传入可继续翻页。
- `pr_reply`（写入）：用列表返回的 `thread_id` 和非空 `body` 回复该讨论，成功后返回新评论的 URL。
- `pr_resolve_thread`（写入）：按 `thread_id` 将讨论标记为已解决；传 `resolve:false` 可重新打开，成功后返回 `resolved` 状态。

### 完全访问

`dcl --yolo`（等同于 `--full-access`）是更彻底的 bypass：除了不询问，还**忽略 deny 规则**，并且命令在[沙箱](./sandbox.md)之外运行。首次使用时显示一次单独的警告。只在可以随时丢弃的机器上使用。

完全访问生效时，`ApplyPatch` 可以通过绝对路径修改工作区外的文件。修改已有文件仍需先读取，文件在读取后有变化则要重新读取。补丁仍会拒绝 `..` 路径和符号链接目标。普通 bypass 下，补丁范围仍限于工作区和通过 `--add-dir` 或 `/add-dir` 添加的目录。

完全访问启动还会自动开启[请求记录](./request-recording.md)，保存未脱敏的模型请求体和原始响应。可用 `DEEPSEEK_CODE_RECORD_REQUESTS=0` 或数据目录 `config/settings.json` 中的 `"requestRecording": { "enabled": false }` 显式关闭；环境变量优先于配置，`--record-requests` 则始终强制开启。

`--dangerously-skip-permissions` 和 `--yolo` 在 bypass 模式下都跳过 Bash 工具内部的危险命令关键字过滤，例如 `shutdown`、`diskpart`。前者仍遵守显式 deny 规则和配置的沙箱；`--yolo` 同时关闭这些限制。切回 ask、plan 等模式后重新按当前权限模式检查。操作系统权限和命令本身的错误仍可能导致执行失败。

bypass 也跳过 `PreToolUse` Hook 提出的 ask 审批，Hook 的明确拒绝仍会阻止执行。父会话切换权限模式时，运行中的子代理跟随新模式；切到 bypass 后，等待中的普通工具审批会自动继续，包括本机和内网的 WebFetch。详见[子代理协作](./plan-mode.md#子代理协作)。

## 审批提示

需要确认时，dcl 先显示要执行的内容，再在输入框的位置给出选项菜单。修改文件时显示这次修改会产生的差异：

```text
Edit file
src/calc.py
      5  def divide(a, b):
      6 +    if b == 0:
      7 +        raise ValueError("division by zero")
      8      return a / b
───────────────────────────────────────────
 Do you want to make this edit to calc.py?
 ❯ 1. Yes
   2. Yes, allow all edits during this session (shift+tab)
   3. Allow for this session
   4. No
 ↑↓ select · enter confirm · tab to amend · esc to cancel
```

- `↑`/`↓` 选择、`Enter` 确认，也可以直接按数字键。
- `Esc` 等同于选"No"：这次调用不执行，这一轮停止，模型知道是你拒绝的。
- 回答后审批框随即清除，和 Claude Code 一样，对话记录里只留下这次调用的结果（例如修改的 diff 或命令输出）。内容超过一屏时，审批框只显示开头部分，末尾标明还有多少行。
- 第 2 项只批准一次之外，还会放宽之后的审批：修改文件时，本会话切换到 `accept-edits` 模式；Bash 使用仅当前运行会话的 Allow for Session（见下文）；其他工具添加以工具名为规则的放行，后者仍写入项目的 `.claude/settings.local.json`。可以用 `/permissions list` 查看、`/permissions remove` 删除；写入文件失败时会提示，规则仍在本会话有效。
- 选"No"时，这一轮停止，和 Claude Code 一样显示 `⎿ Interrupted · What should DeepSeek Code do instead?`，等你输入下一步要做什么。模型收到的结果是"用户拒绝了这次调用，停下来等待用户的指示"。

### 本会话文件编辑授权

文件编辑审批的 **Allow for this session** 批准当前调用，并允许当前运行会话后续的 `Write`、`Edit`、`MultiEdit`、`NotebookEdit` 普通文件编辑，保持当前权限模式。与第 2 项切换到 `accept-edits` 不同，这项授权不写配置或数据库。

- 项目外编辑仅获得本次确切目标文件的访问权限，不放开整个父目录。
- 显式 ask/deny、受保护路径、工具禁用、Hook 和沙箱继续生效；切入 Plan 后仍只能编辑获准的计划文件。
- 同一 Worker 重连保留授权；其他会话、复制会话、子代理和冷启动恢复不继承。
- `/permissions` 的 Allow 页显示 Session edits，选择可撤销；也可运行 `/permissions edit-session show` 或 `/permissions edit-session revoke`。
- 只有审批及参数校验成功才保存授权；拒绝、取消、过期或重复审批不会留下授权。

### 用 Tab 补充说明

选中"Yes"或"No"时按 `Tab`，这一项变成输入框，可以补一句话给模型：

```text
 Do you want to proceed?
 ❯ 1. Yes, use -5 instead
   2. Allow for Session
   3. No
 enter confirm · esc to cancel amend
```

- **Yes + 说明**：这次调用照常执行，执行结果之后，模型会收到你写的这句话，例如"用 -5 代替"，它会据此继续。
- **No + 说明**：这次调用不执行，模型收到拒绝结果和你的说明（例如"保留 README，回复 ok 就行"），然后按说明继续，这一轮不会停止。
- 说明保存在会话记录中，属于你自己的话；之后的对话、恢复和复制会话时都会带上，不会混进工具输出。
- 再按 `Tab` 或 `Esc` 退出输入，回到普通选项；输入框为空时按 `Enter` 等同于直接选这一项。
- 对话记录里，被拒绝的调用显示为 `Rejected` 或 `Rejected: 你的说明`。

Auto 模式允许任务相关的项目外读取，普通文件编辑直接放行；受保护路径仍经过权限审批。分类器拒绝自动放行时，由你决定是否执行；没有审批宿主时不执行。明确的 deny、工具禁用、Plan 边界和操作系统沙箱不因回退而放宽。

### 切换到自动模式

当前模型可用于[自动权限模式](./auto-mode.md)时，菜单在 No 之前增加切换 Auto 的选项；编号随前面的选项变化，例如 Bash 的第 3 项、文件编辑的第 4 项：

```text
   3. Yes, do not ask again · enable and switch to auto mode
```

选它会批准这次调用，并在审批成功提交后把本会话切换到 `auto` 模式，底部状态栏同步更新。首次配置时使用当前模型，并采用 `failure_policy: "manual"`：分类器超出输入预算、超时或不可用时转为人工审批。已有分类器、超时和预算配置保持不变；旧配置中的 `deny` 也会在有交互审批宿主时转人工确认。

Bash 命令的第 2 项允许当前会话后续未命中危险规则的 Bash，包括复合命令；这项会话授权不替代上面五项 GitHub 写入的审批：

```text
Bash command
Run the build
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
npm run build --silent
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
This command requires approval
───────────────────────────────────────────
 Do you want to proceed?
 ❯ 1. Yes
   2. Allow for Session
   3. No
```

- **Allow for Session**：只在当前进程的当前会话内生效，不写入项目配置或数据库。新会话、复制会话、子代理和冷启动恢复均不继承；重新连接仍在运行的同一个 Worker 会保留。
- **危险命令**：不显示此选项，已有会话授权也不会覆盖危险规则，每条命令单独确认。显式 ask/deny、工具禁用、Hook、沙箱继续生效。
- **查看与撤销**：`/permissions` 的 Allow 页显示 Session Bash，选择可撤销；也可用 `/permissions bash-session show`、`/permissions bash-session revoke`。撤销影响后续调用，不中断已经开始的命令。
- 会话授权只在工具参数和权限检查通过后提交。拒绝、取消、过期、重复审批或把参数改成危险命令不会留下授权。
- Bash 先显示说明，再在虚线之间显示完整命令；Python 显示完整代码、`env` 的键值、`cwd`、`interpreter` 或 `conda`，以及 `save_name` 将写入的 `temp/` 路径；其他工具显示工具名和格式化后的输入（最多 12 行）。
- Python 审批不提供 **Allow for Session**，每次调用单独确认。要长期放行，请显式添加 `Python(*)` 规则；该规则等价于放行任意代码，见下文。
- 没有实时界面时（例如输入来自管道），同样的内容以文本显示，输入 `1`/`y` 放行、`2` 放行并记住（有该项时）、切换到自动模式那一项的编号（有该项时），其他输入拒绝。
- 连接了[远程控制](./remote-control.md)时，远程客户端同样会收到这个请求，哪一方先回答就以哪一方为准。

### 访问新网站

在 ask、accept-edits 等需要域名审批的模式下，`WebFetch` 访问一个新主机前会询问：

```text
Fetch
  https://example.com/
  DeepSeek Code wants to fetch content from example.com
───────────────────────────────────────────
 Do you want to allow DeepSeek Code to fetch this content?
 ❯ 1. Yes
   2. Yes, and don’t ask again for example.com
   3. No
```

- 常见文档站点（`docs.python.org`、`developer.mozilla.org`、`doc.rust-lang.org` 等）和 Claude Code 一样预先放行，不询问。
- 第 2 项添加规则 `WebFetch(domain:example.com)`。
- Plan 模式的公网 `WebFetch` 不因访问新域名而询问，不保存永久域名规则，也不切换模式；显式 ask/deny、工具禁用、Hook 和沙箱仍然生效。
- `bypass` 模式直接放行公网访问；`dont-ask` 模式和没有 `--allowed-tools` 的 `-p` 模式拒绝未授权的新域名。
- `/deep-research` 启动的研究代理可以直接访问公网网页（这是你明确发起的联网研究），deny 规则对它们仍然有效。

bypass 模式可以直接访问本机和内网地址。需要审批的模式下，本机和内网地址的 Fetch 使用单次审批，只显示 Yes/No，不提供域名记忆或切换 Auto 选项。普通 allow 规则不会跳过这项审批；批准后仅本次确切 URL 可访问，`dont-ask` 或没有审批宿主时不执行。已配置的审批 Hook 仍可按本次请求作出决定。

沙箱中的命令访问允许列表之外的主机时，也会询问，见[沙箱](./sandbox.md#网络)。

## 规则

Shell 内置拦截的完整列表、匹配方式和边界见[危险命令规则](./dangerous-commands.md)。

规则让某类调用总是放行、总是询问或总是拒绝。在交互模式里管理：

```text
/permissions allow Bash(git status *)
/permissions deny Read(.env)
/permissions ask Edit(src/**)
/permissions list
/permissions remove Bash(git status *)
```

只对本次启动放行时，用启动参数：

```bash
dcl --allowed-tools "Bash(npm test)" --allowed-tools Edit
```

规则也可以写在设置文件的 `permissions.allow`、`permissions.ask`、`permissions.deny` 里，例如项目的 `.claude/settings.local.json`：

```json
{
  "permissions": {
    "allow": ["Bash(npm run *)", "WebFetch(domain:docs.rs)"],
    "deny": ["WebFetch(domain:example.com)", "Read(.env)"]
  }
}
```

`WebFetch` 规则按域名匹配：`domain:example.com` 匹配这个主机，`domain:*.example.com` 匹配它的子域名；解析不了的 URL 不会被放行规则匹配，但会被 deny 和 ask 规则匹配。

### Python 规则

`Python(...)` 匹配的是入参 `code`，不是 shell 命令。代码无法像命令行那样做可靠的前缀审查：

- `Python(*)` 和裸 `Python` 等价于放行任意代码；`Python(import *)` 之类的窄规则只按字符串前缀匹配，不能阻止代码在运行时执行其他操作。只在你确实信任这个会话时使用。
- 代码中常见的括号、`;`、`$` 不会像 Bash 复合命令那样自动降级为询问；Python 规则的粒度实际上就是“放行/不放行”。
- 真正的隔离靠[沙箱](./sandbox.md)和权限模式，不能把 Python 规则当代码审查。
- 计划模式默认拒绝 Python；`bypass` 和 `auto` 仍按各模式的规则处理，不要假设 Python 会被自动放行。

显式的 deny 规则优先于任何模式，包括 `bypass`；只有 `--full-access` 会忽略它。

## 始终需要确认的位置

以下路径即使在 `accept-edits` 模式下，修改也要你确认：

- `.git`、`.agents`、`.vscode`、`.idea`、`.claude` 目录（`.claude/worktrees` 除外）；沙箱中的命令也不能写 `.git/hooks`、`.git/config`、`.agents`、`.claude`，见[受保护文件夹](./sandbox.md#受保护文件夹)；
- `.git`、`.vscode`、`.idea`、`.claude` 目录（`.claude/worktrees` 除外）；
- `.gitconfig`、`.gitmodules`、`.bashrc`、`.bash_profile`、`.zshrc`、`.zprofile`、`.profile`、`.ripgreprc`、`.mcp.json`、`.claude.json` 等配置文件。

## 非交互模式

`dcl -p` 运行时没有人能回答审批。需要审批的调用会被拒绝，模型继续完成回答，退出码为 0。需要让工具真正执行时，用 `--allowed-tools` 或合适的 `--permission-mode`，见[非交互模式](./non-interactive.md#权限)。
