# 测试与示例应用

在 [Java SDK 源码仓库](https://github.com/litongjava/deepseek-code-java-sdk)根目录执行以下命令，不是在文档仓库或使用 SDK 的应用中执行。

## 运行测试

```bash
mvn test -Dgpg.skip
```

不设置下面两个环境变量时，端到端测试会跳过。普通协议测试用脚本化的传输层，不启动 CLI；Maven 首次解析依赖仍可能需要联网。

端到端测试 `CliEndToEndTest` 在 JVM 内启动一个 OpenAI 兼容的模拟模型，驱动真实 CLI 走完 MCP 工具、权限、Hook 和控制请求的完整流程，不需要真实密钥。用环境变量启用：

- `AGENT_CLI_PATH`：CLI 路径。
- `AGENT_CLI_MOCK_ARGS`：让 CLI 连接模拟模型的参数，`{url}` 替换为模拟服务地址，`{data}` 替换为临时数据目录。测试按空白拆分 `--选项 [值]`，不是 Shell 命令。测试会设置占位凭据变量，不要传生产凭据。

驱动 `dcl` 的例子：

```bash
AGENT_CLI_PATH=dcl \
AGENT_CLI_MOCK_ARGS="--data-dir {data} --base-url {url} --api-format openai --api-key-env AGENT_SDK_FIXTURE_KEY --model fixture-model" \
mvn test -Dgpg.skip
```

PowerShell：

```powershell
$env:AGENT_CLI_PATH = 'dcl'
$env:AGENT_CLI_MOCK_ARGS = '--data-dir {data} --base-url {url} --api-format openai --api-key-env AGENT_SDK_FIXTURE_KEY --model fixture-model'
mvn test '-Dgpg.skip'
```

查看测试报告中 `CliEndToEndTest` 的跳过数，不要仅凭构建成功判断已测试真实 CLI。

## 示例应用

SDK 仓库的 `examples/tio-boot-agent-demo` 是一个基于 tio-boot 的 Web 服务，展示如何在服务端使用 SDK：一次性查询、SSE 流式输出、多会话管理、回合中查询状态和中断。可以把它作为接入自己服务的起点。
