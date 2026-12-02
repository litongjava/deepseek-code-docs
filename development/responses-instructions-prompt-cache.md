# Responses 协议中系统提示词位置对 Prompt Cache 的影响与设计说明

## 1. 背景与现象

在多轮 Agent 会话中，使用 OpenAI Responses 协议（`POST /v1/responses`）时，每轮请求通常包含以下相对稳定的前置内容：

- 系统提示词（通常数千 token）
- 工具定义列表（`tools`，通常数千至上万 token）
- 历史对话与工具调用轨迹（`input`，随轮次递增）

常规直觉认为，将系统提示词放在顶层 `instructions` 字段即可作为最稳定前缀优先命中 Prompt Cache。但在实际多轮会话的 token 归因统计中，观察到以下异常现象：

- **工具定义（`tools`）**与**首条用户消息**能够正常命中 Prompt Cache；
- **顶层 `instructions`** 在所有多轮续写请求中的 `cached_tokens` 始终为 `0`（统计数十次连续多轮请求均如此），即使其文本逐字节未发生任何变化；
- 最终导致多轮会话的整体缓存命中率被拉低至 60%～75%，每轮都重复为数千 token 的系统提示词付费和计算 Prefill。

## 2. 根因分析与对照实验

为了区分「前端报文抖动」「缓存写入延迟」与「后端序列化顺序」，使用完全相同的提示词、工具定义与固定 `prompt_cache_key` 构造两组对照请求（均包含约 19,325 输入 token，其中 `tools` 约 10,552、`instructions` 约 5,507、首条 `user` 消息约 3,264）：

- **方案 A（顶层 `instructions`）**：系统提示词放在请求体顶层 `instructions` 字段，`input` 仅包含用户消息。
- **方案 B（`input` 前置 `developer` 消息）**：顶层 `instructions` 置为 `""`，将系统提示词作为 `input[0]`（`type: "message"`, `role: "developer"`, `content: [{ type: "input_text", text: ... }]`）放在所有对话消息之前。

每组使用同一请求连续发送多次（观察相同输入重放时的缓存归因分布），在低/高推理强度下均得到一致结果：

| 方案 | 第 1 次命中 | 第 2/3 次总命中 | 各段命中明细 | 尾部未命中块（约 123 token）所在位置 |
| --- | --- | --- | --- | --- |
| **方案 A（顶层 `instructions`）** | 0% | 99.4% (`19,200 / 19,325`) | `tools`: 10,552 / 10,552<br>`user`: 3,264 / 3,264<br>`instructions`: 5,384 / 5,507 | **`instructions` 末尾** |
| **方案 B（`input[0]` `developer`）** | 0% | 99.4% (`19,200 / 19,325`) | `tools`: 10,552 / 10,552<br>`developer`: 5,507 / 5,507<br>`user`: 3,141 / 3,264 | **`user` 消息末尾** |

### 关键推导

Prompt Cache 按固定块大小（128 token）对齐，因此一次完全相同请求的重放中，无法凑齐最后一个块的尾数 token（约 123 token）必然落在**后端实际送入模型的 token 序列的最末尾**。

据此可以直接反推出后端对两类报文的实际序列化顺序：

1. **使用顶层 `instructions` 时（方案 A）**：

   ```text
   [tools] → [input 消息列表...] → [instructions]
   ```

   - 单轮原样重放时，`input` 未变，因此整条序列（包括末尾的 `instructions`）都能命中缓存；
   - **进入多轮对话后**，每轮都会向 `input` 追加模型输出、工具调用与工具结果，前缀在 `input` 尾部即发生分叉，排在其后的顶层 `instructions` 每一轮都会位移并完全失效，导致命中恒为 `0`。

2. **将系统提示词放入 `input[0]` 的 `developer` 消息时（方案 B）**：

   ```text
   [tools] → [developer 系统提示] → [user 消息] → [后续多轮工具调用与回复...]
   ```

   - 系统提示词被固定在 `input` 最前端；
   - 无论后续轮次在 `input` 末尾追加多少工具调用、推理块或用户消息，`[tools] → [developer 系统提示]` 前缀始终保持逐 token 一致，每轮都可稳定 100% 命中缓存。

## 3. 设计决策

针对存在上述序列化行为的 Responses 协议端点，采用以下请求结构设计：

- 顶层保留 `"instructions": ""`（空字符串，满足部分端点对字段存在的校验）；
- 将非空系统提示词作为 `input` 数组的首条元素，以 `role: "developer"` 的 `message` 传入：

```json
{
  "instructions": "",
  "input": [
    {
      "type": "message",
      "role": "developer",
      "content": [
        {
          "type": "input_text",
          "text": "<system prompt>"
        }
      ]
    }
  ]
}
```

这也是主流原生 Responses 协议客户端的通行写法：将静态系统提示与动态对话历史统一收敛到按时间严格追加的 `input` 序列中，确保前缀单调递增、不因顶层字段重排而破坏 KV Cache 复用。

## 4. 兼容性与作用边界

并非所有模型协议或 Responses 兼容网关都具有相同的字段校验规则，设计时需要明确边界：

1. **不影响非 Responses 协议**：
   - Chat Completions（`openai-completions`）使用 `messages[0]`（`role: "system"` / `"developer"`）；
   - Anthropic Messages（`anthropic-messages`）使用顶层 `system`；
   - Google Generative AI 使用 `systemInstruction`。
   上述协议与 Responses 的报文构建彼此独立，互不影响。
2. **区分标准 Responses 端点与特定兼容端点**：
   - 部分第三方或定制 Responses 兼容端点可能强制要求顶层 `instructions` 非空，或不识别 `role: "developer"`（仅接受 `system` / `user` / `assistant`）；
   - 因此，若在通用客户端直接修改，应仅对确认支持该行为的协议/端点启用，或通过适配层/网关按目标上游精确转换，而不应无差别覆盖所有自定义 OpenAI 兼容端点。

## 5. 验证方法

验证改动是否生效时，不能只用单轮相同请求重放（单轮重放无法暴露顶层 `instructions` 排在尾部的问题），应使用**至少 2～3 轮递增的多轮对话**：

1. 第 1 轮发送包含系统提示词、工具列表与首条用户消息的请求（冷启动，命中约 0%）；
2. 第 2 轮在 `input` 末尾追加上一轮输出与工具结果后再发送，检查返回 `usage` 中 `cached_tokens` 增量；
3. 若支持字段级归因，确认系统提示词对应的 `developer` 消息命中率为 100%，且总命中量大于 `tools` 与首条用户消息之和。
