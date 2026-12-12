# 工作流

工作流是一段 JavaScript 脚本，按固定步骤编排多个子代理。让模型通过 `Workflow` 在后台启动脚本，用 `/workflows` 查看进度或停止。`/workflows run` 执行的是另一种 Markdown 任务说明，不是 JavaScript。

工作流可能启动很多子代理、消耗大量 token。明确告诉模型要运行的脚本、文件范围和预算。例如把下面的脚本保存为 `.claude/workflows/review-changes.js`，然后输入：`用 Workflow 运行 review-changes，args 为 {"files":["README.md"]}`。

决定委派后，可以用 [task-template](./skills.md#task-template) 写清每个子任务的范围和验收条件。

## 脚本格式

脚本是普通 JavaScript（不是 TypeScript），必须以 `export const meta = {...}` 开头，`meta` 只能是字面量：

```javascript
export const meta = {
  name: 'review-changes',
  description: 'Review the specified files',
  phases: [{ title: 'Review' }],
}

const files = args.files
const reviews = await parallel(files.map(file => () =>
  agent(`Review ${file} for bugs. List concrete findings.`, { label: `review:${file}`, phase: 'Review' })
))
log(`reviewed ${reviews.length} files`)
return reviews
```

| API | 作用 |
|---|---|
| `agent(prompt, { label?, phase?, schema?, model? })` | 启动一个新的子代理，返回它的最终回答；给了 `schema`（JSON Schema）时返回符合它的对象。失败时抛出异常 |
| `parallel(tasks)` | 并发执行一组函数或 promise，按顺序返回结果 |
| `pipeline(items, ...stages)` | 每一项依次经过各阶段，各项之间互不等待 |
| `phase(title)`、`log(...values)` | 报告进度 |
| `args` | 调用时传入的参数，原样提供 |

- 脚本可以使用顶层 `await`，用 `return` 返回结果。
- 每个 `agent()` 是一个独立的 `dcl -p` 子进程，沿用当前会话的提供商、模型和权限模式；同时最多运行 4 个。
- 脚本最大 512 KiB，在 dcl 内置的 QuickJS 引擎中执行，不需要安装 Node.js。Android 构建不支持脚本运行器。
- 工作流只能从主会话启动，子代理里不能再启动工作流。

## 保存的工作流

把脚本保存为 `.js` 或 `.mjs` 文件，就可以按名字调用：

- 项目：`.claude/workflows/名称.js`
- 用户：[数据目录](./data-directory.md)下的 `tasks/workflows/名称.js`

项目里的同名文件优先，同一目录先找 `.js` 再找 `.mjs`。`Workflow` 按 `scriptPath`（文件）、`script`（内联脚本）、`name`（保存的名称）的顺序取脚本。

## 运行和恢复

- 调用返回任务 ID 和运行 ID。用任务 ID 交给 `TaskGet` 查进度、`TaskStop` 停止；结束时通知模型。
- 每次运行都保存一份 `script.js`，返回 `script_path`。要修改，让模型编辑这份副本，再用 `scriptPath` 指向它。
- `agent()` 的结果按（提示词、选项）缓存。用 `resumeFromRunId` 恢复之前的运行时，没有改动的调用直接使用缓存结果，只有修改过或新增的调用重新执行。恢复前先停止原来的运行。

## /workflows

在交互模式中输入 `/workflows`，列出本会话的工作流运行，最新的在前，每项显示状态、当前阶段、子代理数和开始时间。选中一项查看详情：

- 每个阶段和其中的子代理：运行中、完成、缓存、失败或已停止；
- 最新的日志；
- 运行中每秒刷新两次，按 `s` 停止。

交互会话没有可用的全屏终端时，`/workflows` 以文本列出运行记录。运行记录保存在数据目录的 `tasks/workflows/<会话ID>/<运行ID>/` 下：`run.json`（启动信息）、`progress.jsonl`（阶段、子代理和日志事件）、`status.json`（结束状态）。`resumeFromRunId` 只能引用同一会话的运行 ID；缓存键不包含文件内容，文件变了但提示词和选项没变时，应发起全新运行。

也可以用 `/tasks` 查看后台任务，在任务视图里停止。

`/workflows list`、`/workflows show 名称`、`/workflows run 名称 [参数]` 用于另一种保存的工作流：放在同样两个目录里的 `.md` 文件，内容是一段任务说明，`run` 会把它作为后台任务交给模型执行。

## 内置的深度研究

启用 `deep-research` 技能后，`/deep-research 问题` 运行内置的研究工作流，见[联网搜索与深度研究](./web-search.md#deep-research)。它只在你明确输入这个命令时运行，模型不会自行启动。
