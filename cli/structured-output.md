# 结构化输出

`--json-schema` 要求最终回复是符合给定 JSON Schema 的 JSON，适合把 dcl 的结果交给脚本处理。

## 用法

```bash
dcl --output-format json --json-schema '{"type":"object","properties":{"capital":{"type":"string"}},"required":["capital"],"additionalProperties":false}' -p "法国的首都是哪里？" < /dev/null
```

PowerShell 7.3 及以上使用默认原生参数传递时，去掉末尾的 `< /dev/null`。`--json-schema` 接收 JSON 字符串，不是文件路径。

先检查[退出码](./non-interactive.md#退出码、中断与请求超时)和 `is_error`，再读 `structured_output`。`json` 输出一个文档，`stream-json` 从本轮 `result` 帧取值。下面只列部分字段：

```json
{"type":"result","is_error":false,"structured_output":{"capital":"Paris"}}
```

## 校验规则

- **Schema 本身**：必须是有效的 JSON Schema 对象，重新序列化后不超过 1 MiB；`$ref`、`$dynamicRef`、`$recursiveRef` 都只能引用文档内部（以 `#` 开头）。约束的结果可以是数组等其他 JSON 值。
- **回复内容**：必须能解析为 JSON 并通过 Schema 校验，否则这次运行失败，报错为下面两种之一：
  - `Structured output is not valid JSON`；
  - `Structured output does not match JSON schema: ...`（最多列出三项不匹配）。
- **代码块包裹**：回复外面包了一层 Markdown 代码块（```` ```json ````）时会自动去掉，`structured_output` 里是干净的对象。

## 不同接口的实现方式

| 接口 | 方式 |
|---|---|
| Messages、Chat Completions | 分别发送 `output_config.format`、`response_format`。兼容服务不一定支持这些字段 |
| 上述两种协议的基础地址包含 `deepseek.com` | 改把 Schema 写进系统提示词，要求只输出 JSON。判断依据是地址，不是模型名；经其他域名代理时不自动走这条分支 |
| Responses | 使用 `text.format` 指定 JSON Schema |

两种方式最终都经过同样的本地校验，脚本拿到的结果格式一致。

## 相关文档

- [非交互模式](./non-interactive.md)
