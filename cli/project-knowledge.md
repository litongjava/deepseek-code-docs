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
## 区域地图
- 请求路由: src/router, src/request.rs → routing.md
- 示例工程: examples → (no card)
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
请求从 `Router::dispatch` 进入。新增路由时，一起更新请求类型和分发测试。
```

`paths` 用逗号分隔路径模式；`symbols` 可省略。文件用 UTF-8，概览最多 6 KiB，单张卡片最多 8 KiB（均含文件头）。扫描工作区根目录和非隐藏的一级子目录，不跟随符号链接。同名卡片优先保留根目录版本，最多保留 100 张。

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
