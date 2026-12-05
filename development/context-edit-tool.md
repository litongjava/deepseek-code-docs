# ContextEdit 工具实现规范

## 1. 背景与目标

会话上下文由 `messages`、`tool_calls` 和更早的压缩摘要组成。压缩只能按整个窗口做一次“切边界 + 生成摘要”，无法单独处理一条特别大的工具输出：

- 一次 `Bash` 的 `grep` 可能返回 184 KiB，之后每一轮请求都要重发；
- 结果已经没用了，但压缩保护规则不允许把当前交换压掉；
- 模型自己没有删除或缩短这条输出的手段。

目标：新增内置工具 `ContextEdit`，让 agent 按 `call_id` 把一条**已完成**的 `function_call_output` 从模型视角隐藏或替换成摘要，同时：

- 不改写 `function_call` 的 name/arguments；
- 不删除数据库行，原始输出仍可被 `ContextSearch` 搜到、可被 `restore` 恢复；
- 保持 `function_call` 与 `function_call_output` 成对，任何 API 格式都不会 400；
- 在**同一回合的下一次请求**就生效；
- 结果可审计、可撤销。

成功标准见第 14 节。

## 2. 范围

### 2.1 做

- 新增工具 `ContextEdit`，目标为 `tool_calls` 行（`call_id`）。
- 三个 op：`evict`、`summarize`、`restore`。
- 在 `tool_calls` 上新增模型可见覆盖列 `model_view`，优先级高于现有所有输出投影。
- 新增审计表 `context_edits`。
- 回合内检测并重载：编辑后下一次模型请求使用新历史。
- 权限分类、工具分组、CLI/Desktop 设置可见。
- 单元测试、集成测试、回归文档条目。

### 2.2 不做

- 不做 `ContextList`。可编辑集合是模型可见集合的子集，模型已经能看到所有 `call_id`；列表只会多一个每轮重发的工具结果。需要列表时由 UI 直接读 `context_edits`。
- 不做 `drop` / 真删除。那会级联掉 `model_requests`、`message_turns`、`child_invocations` 等证据表，属于另一个隐私擦除工具。
- 不允许修改 `function_call` 的 `name` 或 `arguments`。要改就删整对重做（不在本规范内）。
- 不允许编辑用户消息或助手文本消息：v1 只做 `tool_calls`，没有 `messages.model_view`。
- 不允许编辑正在写的 assistant segment 的未完成调用、压缩边界及之前的内容、嵌套 ToolScript 调用。
- 不做无标记的 `replace`。工具输出只能被隐藏（`evict`）或改写成带 `[summary by agent: ...]` 前缀的摘要（`summarize`），不能让模型把一段自己写的话伪装成真实工具结果。
- 不做显示层“Edited:”徽标；模型投影编辑和展示修订是两条线。
- 不改会话导出的 v1 线格式。`model_view` 和 `context_edits` 不导出；导入后会话回到完整原文，撤回全部失效。这是有意的取舍，必须写进测试和用户文档。
- 不为某个 provider 单独加分支。OpenAI chat、OpenAI Responses、Anthropic 都走同一套 `model_view` 优先级。

## 3. 定稿决策

| 决策 | 结论 | 理由 |
| --- | --- | --- |
| 工具名 | `ContextEdit` | 与 `Bash`、`Read` 一致；一个工具三种 op，不拆成 `message_recall`/`message_edit` |
| 编辑单元 | 一条 `tool_calls` 行 | 正好对应一个 `function_call` + 一个 `function_call_output`，`call_id` 稳定 |
| 外部 id | `call_id` | 模型在历史里能看到；长 id 可能被 `tool_call_ids::normalize` 改写，查找时要做归一化回退 |
| 覆盖方式 | 新增 `model_view` 列 | 现有 `model_output` 会被 MCP 的 `display_text` 压过，且 `restore_history` 会二次覆盖 |
| 成功返回 | 一行文本 | 工具结果会永久重放；`ok: -77 tokens` 足够 |
| 生效时机 | 同回合下一次请求 | 通过 `context_edits` 的最大 rowid 作为修订号检测 |
| 权限 | 归入 own-state，不弹审批 | 只改本应用数据、不碰项目文件、可撤销 |
| 加载 | 非 core，按需 `ToolLoad` | 常驻定义要花每轮 token，与工具目的冲突 |
| 分支 | 复制 `model_view` | 分支继承同一份精简上下文；仍可 restore |
| 导出 | 不导出覆盖层 | 保持 v1 线格式；导入后回到完整原文 |

## 4. 工具定义

### 4.1 名称与位置

- 名称：`ContextEdit`
- 定义文件：`crates/core/src/tools/context_edit.rs`
- 注册点：`crates/core/src/tools/mod.rs` 的 `get_tool_definitions()`
- 执行入口：`crates/core/src/native_engine/tool_loop.rs` 的 `call_tool()`，紧挨 `ContextSearch` 的分支（约 4867 行）
- 不要放进 `execute_tool_async`/`tool_dispatch!`：那两个入口拿不到 `ExecutorHistory`。

### 4.2 Schema

```rust
pub(crate) fn definition() -> ToolDefinition {
    ToolDefinition {
        name: "ContextEdit".into(),
        description: "Reduce or rewrite what the model sees for one completed tool call, without \
            changing the stored transcript. Target the function_call_output by call_id; evict \
            replaces its output with a short tombstone, summarize substitutes your text with a \
            provenance prefix, restore removes the override. The function_call and its function_call_output \
            always remain paired. Only completed calls after the latest compaction boundary are \
            editable; pending calls, nested ToolScript calls and calls under a message with a live \
            child invocation are refused. The change applies from the \
            next model request in this turn. The original stays searchable through ContextSearch \
            and recoverable through restore. Prefer evicting the largest outputs that later \
            messages do not reference: every edit invalidates the provider's prefix cache after \
            that point.".into(),
        input_schema: json!({
            "type": "object",
            "properties": {
                "call_id": {
                    "type": "string",
                    "maxLength": 128,
                    "description": "call_id of a completed function_call_output in this conversation."
                },
                "op": {
                    "type": "string",
                    "enum": ["evict", "summarize", "restore"],
                    "description": "evict hides the output behind a tombstone; summarize substitutes your text with a provenance prefix; restore removes the override."
                },
                "text": {
                    "type": "string",
                    "maxLength": 8192,
                    "description": "Summary text for summarize. Required for that op; rejected for evict and restore."
                },
                "reason": {
                    "type": "string",
                    "maxLength": 200,
                    "description": "Short reason recorded in the audit row and in the tombstone. Optional for restore."
                }
            },
            "required": ["call_id", "op"],
            "additionalProperties": false
        }),
    }
}
```

### 4.3 返回

成功只返回一行，避免编辑工具自己制造上下文：

```text
ok: -77 tokens
ok: restored
ok: no change
```

失败也返回一行，带机器可读代码和一句可执行的建议：

```text
failed: not_editable — the active user input cannot be hidden; summarize it after the turn.
failed: nested_toolscript — this call is never replayed to the model.
failed: not_found — no completed tool call has this call_id after the latest compaction boundary.
```

错误代码固定为：`not_found`、`ambiguous`、`not_editable`、`not_persisted_yet`、`invalid_request`。不要在结果里回显目标、字节数、修订号或 `context_revision`。

## 5. 语义

| op | 模型看到 | 存储/UI | 说明 |
| --- | --- | --- | --- |
| `evict` | `[elided by agent: <Name>, <bytes> B; reason: <reason>]` | 原文 | 配对保留；tombstone 截断到 256 字节 |
| `summarize` | `[summary by agent: <Name>, <size> KiB]\n<text>` | 原文 | 明确告诉模型这是转述；`text` 非空，最多 8 KiB |
| `restore` | 原文 | 原文 | 把 `model_view` 置 NULL |

硬性规则：

1. **只改输出，不改调用。** `input`/`name` 永远不动。模型看到的 `function_call` 必须和实际执行过的一致。
2. **绝不单边删除。** 不提供删除 `function_call_output` 只留 `function_call` 的 op；Responses 会报 `No tool output found`，Chat/Anthropic 同样要求配对。
3. **重复执行幂等。** 第二次 `evict` 返回 `ok: no change`；`restore` 在未覆盖时返回 `ok: no change`。
4. **user 消息不在 v1。** 本规范只做 `tool_calls`。以后要压缩用户文本，只能加 `summarize`，禁止无标记 `replace`，并单独评审。
5. **原始内容不动。** `tool_calls.output`、`input`、`mcp_tool_outputs.*` 都保持原值；`ContextSearch` 继续能搜到原文。

## 6. 可编辑判定

按以下顺序校验，任何一条不满足就返回对应的 `not_editable` 原因。v1 只接受 tool call 的 `call_id`；`message_id` 不是合法目标。

1. **存在**：`call_id` 精确匹配本会话的 `tool_calls.id`；不匹配时对本会话 boundary 之后的所有 id 做一次 `tool_call_ids::normalize` 后比较，恰好命中一条才继续，多条返回 `ambiguous`。
2. **已完成且已落盘**：`output IS NOT NULL`。同一 assistant 批次里并行产生的调用，如果 `retain_replay_tool` 还没把它收进当前 segment，也返回 `not_persisted_yet`；让模型下一轮再试。`ContextEdit` 自己所在批次的其它调用通常属于这种情况。
3. **不是嵌套调用**：`crate::services::tool_history::nested_ids_for_message` 返回的集合不包含它，否则 `nested_toolscript`。
4. **在边界之后**：`tool_calls.message_id` 对应消息的 `sort_order` 大于最后一个 `is_compact_boundary=1` 的 `sort_order`；边界本身及之前一律拒绝。
5. **不是未完成调用**：`message_id == current_segment` 时只允许 `output IS NOT NULL` 的已完成调用；同一 segment 里还没有输出的调用返回 `not_persisted_yet`。
6. **没有活跃子会话**：`child_invocations.parent_message = message_id` 存在时，拒绝该消息及其名下所有 tool call 的编辑；`restore` 不受此限制。这样与工具 description 的表述一致，也避免子会话结果挂在一段被改写的父历史上。
7. **不是 compacted native window**：`provider_content.compaction == true` 的行不可编辑。

另外：

- `restore` 只要求 `model_view IS NOT NULL`，其余判定可以放宽，但边界和会话归属仍要校验。
- 所有判定与写入必须在**同一个事务**里完成，避免检查后状态被并发改掉。

## 7. 存储与迁移

### 7.1 表结构

```sql
ALTER TABLE tool_calls ADD COLUMN model_view TEXT;

CREATE TABLE IF NOT EXISTS context_edits (
    id              TEXT PRIMARY KEY,
    conversation_id TEXT NOT NULL REFERENCES manifest(id) ON DELETE CASCADE,
    tool_call_id    TEXT NOT NULL,
    op              TEXT NOT NULL CHECK(op IN ('evict','summarize','restore')),
    before_sha256   TEXT NOT NULL,
    before_bytes    INTEGER NOT NULL,
    after_bytes     INTEGER NOT NULL,
    reason          TEXT,
    turn_id         TEXT,
    created_at      TEXT NOT NULL
);
CREATE INDEX IF NOT EXISTS idx_context_edits_target
    ON context_edits(conversation_id, tool_call_id);
```

注意：

- `conversation_id` 在 session shard 里引用 `manifest(id)`（见 `history.sql` 的其他表），不是 `conversations(id)`。
- 不要加 `restored_at`；restore 也是一条新的 audit 行，审计是 append-only。
- `id` 用 `uuid::Uuid::new_v4()`。
- 修订号不需要新列：用 `SELECT coalesce(max(rowid),0) FROM context_edits WHERE conversation_id=?1`。表只增不删，rowid 单调。

### 7.2 迁移

- `crates/core/src/db/session_store/layout.rs`：`SESSION_VERSION` 从 `14` 升到 `15`。
- 新文件 `crates/core/src/db/session_store/session_v15.sql`，内容就是 7.1 的 DDL，供 v14 老库升级使用。
- **不要把 `session_v15.sql` 加进 `initialize()`。** `initialize()` 会把所有版本文件无条件执行一遍，而 `ALTER TABLE ADD COLUMN` 不是幂等语句；全新库通过更新后的 `history.sql` 直接得到这些列和表，再加 v15 会报 duplicate column。现有 v12 能进 `initialize()` 是因为它全部是 `IF NOT EXISTS`。
- `upgrade()` 增加：

```rust
if kind == SESSION && version < 15 {
    tx.execute_batch(include_str!("session_v15.sql"))?;
}
```

- `verify_structure()` 增加 `expected >= 15` 的检查：

```rust
if kind == SESSION && expected >= 15 {
    conn.prepare("SELECT model_view FROM tool_calls LIMIT 0")?;
    conn.prepare("SELECT conversation_id,tool_call_id,op FROM context_edits LIMIT 0")?;
}
```

- 全新库：`history.sql` 的 `tool_calls` 加 `model_view TEXT`，并加 `context_edits` 表与索引。`session.sql` 不需要改。
- 测试里的手工 manifest 插入见 `crates/core/tests/session_db_delivery.rs:756`；如果动了 `manifest` 列才需要改，本方案不动 `manifest`。

### 7.3 现有触发器

`crates/core/src/db/context_search_index.rs` 已有“存储内容变化 → 清空模型投影”的触发器：

- `invalidate_model_tool` 清 `model_output/model_preview/model_search/model_recovery`；
- `invalidate_model_message` 清 `model_content/model_recovery`。

不要改这两个触发器的 `WHEN` 条件，它们还负责派生投影。新增一个独立触发器，专门清理覆盖层：

```sql
CREATE TRIGGER IF NOT EXISTS invalidate_model_view_tool
AFTER UPDATE OF output ON tool_calls
WHEN OLD.output IS NOT NEW.output AND NEW.model_view IS NOT NULL
BEGIN UPDATE tool_calls SET model_view=NULL WHERE id=NEW.id; END;
```

这样 repair、rewind 或任何重写 `output` 的路径都会让旧覆盖失效；而 `ContextEdit` 自己只更新 `model_view`、不改 `output`，不会触发自清空。把触发器放进 `session_v15.sql`，同时加进 `context_search_index::migrate()` 的安装批次，保证全新库也有。

### 7.4 写入路径的保护

- `crates/core/src/db/message_repo.rs` 的 `store_tool_call`/`upsert_tool_call`：`ON CONFLICT` 更新时不要覆盖 `model_view`；但当 `output` 真的变化（`output IS NOT ?4`）时显式 `model_view=NULL`。覆盖是针对旧字节写的，字节变了就不该继续生效。
- `crates/core/src/db/conversation_repo.rs` 的 `branch_conversation`：复制 `tool_calls` 时带上 `model_view`；`messages` 不受影响。
- `crates/core/src/db/session_store/export.rs`：v1 导出字段不含 `model_view`，也不导出 `context_edits`。不要改 `RECORDS`。

## 8. 读取链路

`model_view` 必须是最高优先级。逐处修改并加注释说明原因：

1. `crates/core/src/db/model_results.rs` 的 `read_calls()`：

```sql
coalesce(t.model_view, s.display_text, t.model_output, t.output)
```

同时把同一查询第 8 列的 `result_override` 资格标志改成 `t.model_view IS NULL AND t.model_checked=0 AND t.model_output IS NULL AND s.tool_use_id IS NULL`。否则 `read_calls` 会把 tombstone 当成原始输出去做分页/投影，二次改写它。

2. `crates/core/src/db/model_results.rs` 的 `provider_content()`：

- 增加 `StoredContent::Evicted(String)`，在查询里先取 `t.model_view`；命中时直接返回 Evicted，不再看 `mcp_tool_outputs.model_content_json`。
- `crates/core/src/native_engine/model_tool_output.rs` 的两个调用点按协议包装成文本块（OpenAI 用字符串，Anthropic 用 `{"type":"text","text":...}`）。
- 不要用 `StoredContent::Override` 复用 typed 内容，否则会出现“看起来是结构化输出、其实是 tombstone”的歧义。

3. `crates/core/src/native_engine/mcp_output.rs` 的 `restore_history()`：

- 跳过 `model_view IS NOT NULL` 的行，避免 typed sidecar 在 replay 末尾把 tombstone 冲掉。

4. `crates/core/src/native_engine/model_tool_output.rs` 的 `prepare_native_window()`：

- 压缩窗口是封存的，正常改不到；如果遇到带 `model_view` 的 item，保持原样，不做二次投影。

做一次全局审计：`rg 'model_output' crates/core/src`，确认每一处“喂给 provider”的读取都先看 `model_view`；索引、搜索、UI、导出可以继续读原文。`model_content`/`read_messages` 不在本规范内，不要顺手改。

## 9. 写入链路

新增 `crates/core/src/db/session_store/context_edit.rs`：

```rust
impl SessionDb {
    pub fn context_edit(&self, input: Value, current_segment: Option<&str>) -> Result<String> {
        self.write(|w| w.apply_context_edit(&input, current_segment))
    }
}

impl ExecutorHistory {
    pub(crate) fn context_edit(&self, input: Value, current_segment: Option<&str>) -> Result<String> {
        match self {
            Self::Session(s) => s.context_edit(input, current_segment),
            Self::Shared(db, id) => db.with_conn(|c| {
                crate::db::write_tx(c, "edit model context", super::WRITE_DEADLINE, |tx| {
                    super::context_edit::apply(tx, id, &input, current_segment)
                })
            })?,
        }
    }
}
```

`apply()` 在一个事务里做：

1. 解析并校验 `call_id`、`op`、`text`、`reason`；
2. 按第 6 节做判定；
3. 读 `tool_calls.output` 的**原文**，算 `before_sha256`、`before_bytes`；不要读 `model_view` 或 `coalesce`，否则第二次编辑会把 tombstone 当成原文；
4. 生成 `model_view`（tombstone 或带前缀的摘要），写回；
5. 插入 `context_edits`；
6. 返回一行结果。

关键点：

- 不要调用 `edit_conversation()`。它要独占 `key_lock`（`session_store/mod.rs` 的 `key_lock(..., exclusive=true, ...)`），而回合执行持有共享锁（`SessionDb::acquire_execution()` 把共享锁放进 `lease.lifecycle`）。工具在自己的回合里调用它，会一直阻塞到本回合释放共享锁，也就是自己等自己。
- 用 `SessionDb::write()`（共享锁 + 立即事务）即可；这是单 shard 事务，不需要 `conversation_edit::PENDING` 那套跨 G/分片恢复机制。
- `saved_tokens` 用 `crate::services::skill_usage::estimate_tokens`（`bytes / 4`，与 `turn_context` 一致），不要自己定字符比例。
- tombstone 生成前把 `reason` 里的换行和控制字符替换成空格，总长截到 256 字节，避免破坏消息格式。

## 10. 回合内生效

`conversation_messages` 是内存里的请求历史，只有下面这个条件命中才会重建（`tool_loop.rs` 约 5430 和 6139）：

```rust
if memory_changed
    || !queued.is_empty()
    || !peers.is_empty()
    || (iteration > 0 && self.boundary_changed()?)
{
    self.reload_session_history()?;
    conversation_messages = self.build_anthropic_messages()?;
}
```

实现：

1. `ToolLoopExecutor` 缓存 `last_context_revision: i64`。
2. 新增 `context_revision_changed(&self)`：读 `coalesce(max(rowid),0) FROM context_edits WHERE conversation_id=?`，与缓存比较。
3. 两个 `if` 都加上 `|| self.context_revision_changed()?`。
4. 初始值在 `reload_with_cut()` 里一起读，避免第一次请求就误判。

**落盘顺序**：当前回合刚完成的工具调用可能还在 `self.replay_tools` 里，没进 `tool_calls` 表。`ContextEdit` 执行前必须先 flush：

- 从 `history_replay.rs` 的 `reload_with_cut()` 抽出 `flush_segment(&mut self)`，内容就是现在的 flush 块（`save_segment(segment, SegmentUpdate { tools: &self.replay_tools, ..Default::default() })` + `clear`）。
- `reload_with_cut()` 和 `call_tool()` 的 `ContextEdit` 分支都调用它。
- `SegmentUpdate::persist` 只 upsert，不删除缺失行，所以中途 flush 不会丢前几轮的调用。
- flush 后仍找不到目标，返回 `not_persisted_yet`，提示模型在下一轮再试。

## 11. 注册、权限与设置

1. `crates/core/src/tools/mod.rs::get_tool_definitions()` 加 `defs.push(context_edit::definition());`。
2. `crates/core/src/native_engine/tool_loop.rs::builtin_catalog_for_session(...)`：仅在 `session_search == true`（有可搜索历史）时保留；否则 `retain(|t| t.name != "ContextEdit")`。这与会话相关的 `ContextSearch` 同一条件。
3. `ToolLoopExecutor` 的工具可用性过滤（约 3349 行）加同样条件：`session_search_storage().is_none()` 时移除。
4. `call_tool()` 在 `TOOL_LOAD_NAME` 之后、`ContextSearch` 旁边加分支：

```rust
if tool_name == "ContextEdit" {
    let result = match self.session_search_storage() {
        Some(history) => {
            self.flush_segment()?;
            history.context_edit(tool_input.clone(), self.parent_message_id.as_deref())
        }
        None => Err(anyhow!("ContextEdit requires a stored session")),
    };
    let failed = result.is_err();
    return CallStep::Finished((
        tool_input.clone(),
        result.unwrap_or_else(|error| format!("Error: {error}")),
        failed,
    ));
}
```

5. 权限：`crates/core/src/permissions/manager.rs` 的 `is_own_state_tool()` 加入 `"ContextEdit"`。它只写本应用数据、可撤销，默认路径直接放行，不弹审批。
6. 工具分组：`crates/cli/src/plugins_panel.rs` 的 `TOOL_GROUPS` 在 `"Context & interaction"` 里加入 `"ContextEdit"`，否则 `every_builtin_tool_has_one_group` 会失败。
7. 加载方式：不加入 `crates/core/src/services/customization.rs` 的 `CORE_TOOLS`，保持非 core 默认（`enabled:false, on_demand:true`）。首条消息的按需工具列表会列出它。代价是首次使用要多一次 `ToolLoad`；模型可以在看到大输出后的下一轮加载并撤回，这比让它常驻、每轮多花一份 schema token 更划算。不要把 `enabled` 设为 true。
8. 如果 Desktop 的工具设置页有硬编码的只读/写分类，按 `Context & interaction` 组补齐；不要把 `ContextEdit` 当成文件编辑工具。

## 12. 测试计划

### 12.1 单元测试

放在 `crates/core/src/db/session_store/context_edit.rs` 的 `#[cfg(test)]`，用 `fixture_shard`：

1. `evict` 后 `read_calls` 返回 tombstone，`output` 原文不变。
2. `restore` 后回到原文；重复 `restore` 返回 `ok: no change`。
3. `summarize` 的前缀与长度上限。
4. `call_id` 精确匹配；长 id 归一化后匹配；两个候选返回 `ambiguous`。
5. 嵌套 ToolScript 调用被拒绝。
6. 压缩边界及之前的调用被拒绝；边界之后允许。
7. `message_id` 作为目标被拒绝（`invalid_request`）。
8. 当前 segment 中 `output IS NULL` 的调用被拒绝。
9. 有 `child_invocations.parent_message` 的消息名下所有调用被拒绝。
10. `store_tool_call` 在 `output` 变化时清空 `model_view`，`output` 不变时保留。
11. 分支复制保留 `model_view`。
12. 迁移：v14 → v15 后 `tool_calls.model_view` 与 `context_edits` 存在；`verify_structure` 通过。

### 12.2 集成测试

参考 `crates/core/tests/compaction_cache_prefix.rs` 的本地假 provider（它抓取请求 body）。新增 `crates/core/tests/context_edit.rs`：

1. 模型先调用一个返回大文本的工具，再调用 `ContextEdit(evict)`；第二个请求的 `input`/`messages` 里该 `call_id` 的 `function_call_output` 是 tombstone，原文不出现，且 `function_call` 仍在。
2. 同一 session 里 `ContextSearch` 仍能搜到原文。
3. 一次请求里连续 `evict` 两个 call，两个 tombstone 都在，配对都完整。
4. 对 `message_id` 或未完成调用返回 `invalid_request` / `not_persisted_yet`，请求体不变。
5. OpenAI chat、`openai-responses`、Anthropic 三种格式各跑一遍配对断言。
6. 不使用该工具时，请求体与改动前逐字节一致（防止 `model_view` 的空值影响投影）。

### 12.3 回归

- 按 `docs/cli-regression-tests.md` 选择涉及工具目录、会话历史、压缩、权限的条目。
- 按 `docs/desktop-regression-tests.md` 选择会话历史、工具设置、请求录制相关条目。
- 命令至少包括：

```powershell
cargo test --locked -p deepseek-code-core --lib --tests
cargo test --locked -p deepseek-code-cli
cargo check --locked -p deepseek-code-desktop --all-targets
git diff --check
```

如果改了 `src/` 或 `src-tauri/`，再加 `npx tsc --noEmit` 和 `npm run test:run`。

## 13. 实施顺序

1. 迁移与表结构（第 7 节），先让 `SESSION_VERSION=15` 的 fresh/upgrade 测试通过。
2. 读取优先级（第 8 节），保证空值情况下请求体不变。
3. 写入模块与 `ExecutorHistory::context_edit`（第 9 节）。
4. `flush_segment` 抽取 + `context_revision_changed`（第 10 节）。
5. 工具定义、注册、`call_tool` 分支（第 4、11 节）。
6. 权限与工具分组（第 11 节）。
7. 单元测试、集成测试（第 12 节）。
8. 回归文档条目与验收记录（第 14 节）。

每一步都可以独立编译；不要一次性改完再排查。

## 14. 验收标准

| 编号 | 验收项 | 证据 |
| --- | --- | --- |
| A1 | `evict` 后下一请求不再包含原文，`function_call` 仍在 | 集成测试抓取的请求体 |
| A2 | 原始输出未被删除，`ContextSearch` 可找回 | 单元测试 + 集成测试 |
| A3 | `restore` 恢复原文，重复 restore 无副作用 | 单元测试 |
| A4 | 三种 API 格式配对合法 | 集成测试三组 |
| A5 | `message_id`、边界、嵌套调用、未完成调用被拒绝 | 单元测试 |
| A6 | 不使用工具时请求体不变 | 集成测试快照 |
| A7 | v14 → v15 迁移和新库创建都通过 | `cargo test ... session_db_lifecycle` 等 |
| A8 | 工具出现在 `Context & interaction` 组，默认按需加载 | `cargo test -p deepseek-code-cli every_builtin_tool_has_one_group` + `customization` 的默认加载测试 |
| A9 | 权限默认不弹审批 | `permissions::manager` 单元测试 |
| A10 | 回归清单执行并记录 | `docs/cli-regression-tests.md` / `docs/desktop-regression-tests.md` 的任务记录 |

未执行的项写“未验证”，不要用相邻测试推断。

## 15. 真实示例

模型历史里已有：

```json
{
  "arguments": "{\"command\":\"cd ~/.deepseek-code; grep -rl ...\"}",
  "call_id": "call_e27b2bd757cb4fac8124d793",
  "id": "fc_21916b10b72c4b229b2f4f762cbdd5d6",
  "name": "Bash",
  "status": "completed",
  "type": "function_call"
},
{
  "call_id": "call_e27b2bd757cb4fac8124d793",
  "output": "---\ntotal 43\n-rw-r--r-- 1 Administrator 197121 103 Nov 25 14:28 ...",
  "type": "function_call_output"
}
```

模型调用：

```json
{
  "call_id": "call_e27b2bd757cb4fac8124d793",
  "op": "evict",
  "reason": "turn-completion lookup for a session the task no longer touches"
}
```

工具结果：

```text
ok: -77 tokens
```

下一次请求：

```json
{
  "arguments": "{\"command\":\"cd ~/.deepseek-code; grep -rl ...\"}",
  "call_id": "call_e27b2bd757cb4fac8124d793",
  "id": "fc_21916b10b72c4b229b2f4f762cbdd5d6",
  "name": "Bash",
  "status": "completed",
  "type": "function_call"
},
{
  "call_id": "call_e27b2bd757cb4fac8124d793",
  "output": "[elided by agent: Bash, 412 B; reason: turn-completion lookup for a session the task no longer touches]",
  "type": "function_call_output"
}
```

真实收益在更大的输出上：

```json
{
  "call_id": "call_7c1e0f9a2b3d4e5f60718293",
  "op": "summarize",
  "text": "grep 在 turn-completions 下命中 3 个文件，都在 ~/.deepseek-code/turn-completions；内容只是会话 UUID，没有其他引用。",
  "reason": "keep the conclusion, drop 184 KiB of paths"
}
```

```text
ok: -46000 tokens
```

模型看到：

```json
{
  "call_id": "call_7c1e0f9a2b3d4e5f60718293",
  "output": "[summary by agent: Bash, 184 KiB]\ngrep 在 turn-completions 下命中 3 个文件...",
  "type": "function_call_output"
}
```

## 16. 明确不做与后续

- **不做 `ContextList`**：可编辑目标都在模型可见历史里，`call_id` 直接可见；列表只增加每轮重发的 token。真需要时由 UI 读 `context_edits`，或在 `ContextEdit` 里加 `op: "list"`，不单开工具。
- **不做 `drop`**：真删除会级联证据表，另立隐私擦除规范。
- **不做用户消息**：v1 只做工具调用。用户消息的压缩必须先设计 `summarize` 标记和审批，另开评审。
- **不做显示层修订**：`Edited:` 徽标属于“编辑用户/助手消息”的展示功能，和本工具的模型投影是两条线，不要混在一个工具里。
- **不导出覆盖层**：v1 会话导出不含 `model_view`/`context_edits`；导入后回到完整原文。需要保留时另立导出格式版本。
