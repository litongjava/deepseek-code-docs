# ACP 服务端（`dcl acp`）

`dcl acp` 通过标准输入/输出（stdio）提供 **Agent Client Protocol（ACP）** 的 JSON-RPC 2.0 服务端，供支持 ACP 的编辑器（如 Zed）或远程客户端（如 `ds-harness-remote`）接入 DeepSeek Code。

## 工作方式

每个 `session/prompt` 请求会在当前工作目录下运行一轮无头 `dcl` SDK 回合（`dcl -p --input-format stream-json --output-format stream-json --permission-prompt-tool stdio`），与 `dcl` 和桌面端共享引擎、工具、权限策略和持久化会话：

- 首轮使用 `--session-id <id>` 创建持久化会话；
- 后续轮次使用 `--resume <id>` 续接上下文。

## 当前支持的方法与事件

| 方向 | 方法 / 更新类型 | 说明 |
| --- | --- | --- |
| Client → Agent | `initialize` | 协议版本协商与能力声明（`protocolVersion: 1`） |
| Client → Agent | `authenticate` | 空操作返回成功 |
| Client → Agent | `session/new` | 在指定绝对目录 `cwd` 创建新会话（需目录已存在） |
| Client → Agent | `session/prompt` | 发送文本、`resource_link` 或内嵌 `resource` 上下文 |
| Client → Agent | `session/cancel` | 中断当前运行中的回合 |
| Client → Agent | `session/set_model` | 为当前会话指定模型（如 `deepseek::deepseek-flash`） |
| Agent → Client | `session/update` | 流式推送 `agent_message_chunk`、`agent_thought_chunk`、`tool_call`、`tool_call_update` |
| Agent → Client | `session/request_permission` | 单次工具审批（`allow_once` / `reject_once`） |

## 环境变量

- `DCL_ACP_MODEL`：可选，新会话的默认模型（例如 `deepseek::deepseek-flash`）。

## 冒烟测试

仓库内置最小 ACP 客户端脚本 `scripts/acp_smoke.py`，可验证多轮对话、工具调用与权限审批：

```bash
cd deepseek-code
cargo build --release --bin dcl

# 默认自动批准工具审批
DCL_ACP_MODEL=deepseek::deepseek-flash python3 -u scripts/acp_smoke.py \
  target/release/dcl /tmp/acpt \
  "用Bash工具执行 echo hi，然后简短回复" \
  "我上一条让你执行了什么命令？一句话回答"

# 验证拒绝工具审批
ACP_REJECT=1 DCL_ACP_MODEL=deepseek::deepseek-flash python3 -u scripts/acp_smoke.py \
  target/release/dcl /tmp/acpt \
  "用Bash工具执行 echo hi"
```

## 待完善项

- `session/list` 与 `session/load`（历史会话发现与回放，供 `ds-harness-remote` 等客户端加载已有会话）；
- 模型列表返回（供客户端选择模型）；
- `ds-harness-remote` Host 插件侧注册 `deepseek-code` ACP 后端。
