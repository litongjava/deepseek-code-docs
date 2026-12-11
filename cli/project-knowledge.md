# 项目知识：概览与区域卡片

想知道「请求从哪儿进、跨了哪些模块、改动后该跑哪些测试」，可以给这个区域写一张知识卡片。卡片和概览都放在仓库的 `.agents/knowledge/` 下，随代码提交。它们和[项目经验](./doctor.md#不经模型的检查)解决的问题不同：经验记一次故障的症状、根因和修复；卡片说明一片代码如何协同工作。

## 用概览找到卡片

`OVERVIEW.md` 是项目总图，可写架构、主流程和跨模块约束。用 `## 区域地图` 或 `## Area map` 开始区域列表，每行写「区域名、工作区相对路径、卡片文件名」。还没有卡片的区域写 `(no card)`：

```markdown
---
name: overview
verified_at: a1b2c3d
watch: Cargo.toml, crates/*/Cargo.toml
---
## Area map
- 示例工程: examples → (no card)
- 请求路由: src/router, src/request.rs → routing.md
```

`watch` 列出值得重新核对概览的结构文件。区域列表用逗号分隔**实际路径**，不是表格；其他 Markdown 可以照常写，不参与区域检查。把示例里的 `verified_at` 换成你核对过代码的提交哈希，可用 `git rev-parse --short HEAD` 获取。

## 写一张卡片

例如 `.agents/knowledge/routing.md`：

```markdown
---
name: routing
description: 修改路由选择或请求分发时阅读
paths: src/router/**, src/request.rs
symbols: Router::dispatch
verified_at: a1b2c3d
---
## Responsibility
把请求交给对应的处理器。
## Entry points and flow
请求从 `src/request.rs` 进入，经 `src/router` 的 `Router::dispatch` 选择处理器。
## Invariants and pitfalls
未知的请求类型不能落入默认处理器。
## Change together
新增路由时，一起更新请求类型和分发测试。
## Tests
分别验证已注册和未知的请求类型。
```

`paths` 用逗号分隔路径模式；`symbols` 可省略。文件用 UTF-8，概览最多 6 KiB，单张卡片最多 8 KiB（均含文件头）。扫描工作区根目录和非隐藏的一级子目录，不跟随符号链接。同名卡片优先保留根目录版本，最多保留 100 张。

## Agent 如何维护，怎样审查修改？

引导语要求 Agent 先看概览；区域有卡就先读卡，再用源码核实。标为 `stale` 的卡只是线索。若本轮为弄懂一个区域查过多个文件，结束前应新建或更新卡片，只记核实过的文件和符号。引导语按本次请求可用的编辑工具说明怎么写：有 `ApplyPatch` 就用它，否则用 `Write` 新建、`Edit` 更新；没有编辑工具则报告需要改什么。核实旧卡后更新 `verified_at`，区域已删除才移除卡片。不要存凭据或原始日志。

卡片用上例的五个英文小标题；正文沿用概览的语言。有卡但没有概览时，引导语要求探索后创建 `OVERVIEW.md`，依次使用 `What it is`、`Layers and dependency direction`、`Main flow`、`Area map`、`Global invariants`、`Build and verify`。地图按区域名排序，每个区域一行。

概览会进入新会话的首条消息，不需要每轮都改。只有增删或移动区域或 crate、主流程入口改变、发现全局不变量或新增卡片时才更新。让概览改动单独成一个 `docs(knowledge): …` 提交。审查时可用 `git show <提交> -- .agents/knowledge/OVERVIEW.md` 单看地图差异：逐项查路径和入口符号，确认不变量仍成立，再运行 `dcl doctor knowledge --strict`。诊断可发现失效路径，不能替你判断文字是否正确。

## 模型什么时候看到这些内容？

会话第一次请求时，首条用户消息在 `# Experience` 之后带上 `# Project knowledge` 提醒。它包含概览正文和地图中的过期标记；没有概览时，改发每张卡片的路径和说明，索引太长则只发数量和搜索提示。**卡片正文不会随索引发送。** 工作区没有可用概览或卡片、使用内部草稿工作区，或首次请求时已关闭开关，都不会出现这个块。接收项目经验的子代理也按自己会话的工作区和开关加载。

首条消息在会话内保持不变，恢复会话也不会重写它。开启开关时，后续回合在当前用户消息上报告 `New knowledge:`（新卡片的索引行）、`Removed knowledge:`（移除的名称）和 `Overview updated:`（只列新增或改写的正文行），不重发整份概览。

当 `Read`、`Grep`（内容或文件列表）、`Glob` 或 CodeGraph 的 `codegraph_explore` 结果涉及 `paths` 覆盖的路径时，工具结果末尾会提示该读哪张卡片。例如：

```text
This area has a project knowledge card: .agents/knowledge/routing.md (read it before exploring further).
```

每个结果最多提示三张，每张卡片在同一会话只提示一次。如果已经用 `Read` 读了卡片，就不再提示；退出后恢复同一会话也不会重新提示。关闭开关后不发新的变化提醒或工具提示；要让首条消息也不带已有的知识块，请新建会话。

## 开关与诊断

`/config` 中的 **Project knowledge** 默认开启。也可以用命令行查看或更改同一个设置：

```bash
dcl config show
dcl config set knowledge.enabled false
dcl config set knowledge.enabled true
dcl doctor knowledge
dcl doctor knowledge --strict
```

诊断不会修改文件，关闭开关后也能运行。它列出概览大小、每张卡片的文件和状态，以及相应索引行的 token 估算（不是已发送的用量）。`unknown base` 表示无法用本地 Git 历史确认基准；`N files changed` 包含基准以来的提交和当前未提交的改动，同一文件只计一次。区域引用的路径或卡片不存在，或引用的卡片已过期，也会使概览标为过期。核对并修订内容后，再更新 `verified_at`。

报告末尾还会列出被跳过的文件及原因，并按近 30 天触及目录的提交数推荐最多五个尚无卡片的活跃区域。CI 可加 `--strict`：概览过期或超限、记录无法解析或卡片被跳过时返回非零。单纯没有概览不算失败。
