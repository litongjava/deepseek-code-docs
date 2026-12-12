# 测试与故障排查

## 建议的验证顺序

1. 应用页面能打开，静态资源正常。文档站不连接应用后端。
2. 所选执行端的健康检查通过。
3. 已认证的只读接口能返回成功状态。
4. 配置模型后验证一次简单对话与 SSE。
5. 在桌面环境验证涉及 `invoke()` 的操作。

每一步独立记录结果，避免用“首页正常”替代“全部业务正常”。如果问题发生在[数据迁移](../maintenance/data.md#布局迁移)、[模型选择](../maintenance/faq.md#添加供应商后-聊天选择器没有模型)或 [CLI 命令](/cli/troubleshooting)，先看相应页面。[日志位置与脱敏](../maintenance/data.md#日志)见数据维护。

## 页面打开但接口连接失败

确认是否只运行了 Vite。`npm run dev` 不会启动 Rust。按[浏览器调试](./browser.md)选择环境，查看 Rust 日志中实际监听的端口和数据库初始化结果。本机应用首屏一直加载时，检查 `get_bridge_endpoint` 是否返回端点以及 `/health` 的 `database` 是否为 `true`。不要在日志里打印端点密钥。

```powershell
Get-NetTCPConnection -State Listen |
  Where-Object { $_.LocalPort -in @(5200, 5201, 30085, 30086, 30087, 30088, 30089) } |
  Select-Object LocalAddress, LocalPort, OwningProcess
```

Linux：

```bash
ss -ltnp | grep -E ':(5200|5201|3008[5-9]) '
```

macOS：

```sh
lsof -nP -iTCP:5200-5201 -iTCP:30085-30089 -sTCP:LISTEN
```

## 401 或浏览器报告 CORS

先在网络面板确认失败请求的来源和路径。侧栏检查 `GET /health`，这也是直连 Bridge 时无需登录的地址。`GET /api/health` 是 [Vite 代理的启动探测](./browser.md#开发代理)，直接发给 Bridge 时可能返回 401。健康检查成功不代表 `GET /api/filesystem/tree` 等接口已经通过认证。读取会话列表的 SQLite 日志不是鉴权错误。

- **401**：本机窗口重启后需重新握手；使用 Vite 时检查[代理读取密钥的路径](./browser.md#开发代理)；使用 `dc-server` 时重新登录。网关令牌和供应商 Key 都不能替代 Bridge 凭据。
- **403 或跨域错误**：核对来源、请求端口和代理转发的 Host。回环数字地址与 `localhost` 即使都被允许，存储也不共享；桌面窗口的存储不会同步到 Chrome。服务器配置见[来源与认证](../guide/web-and-mobile.md#登录、来源与监控)。
- **请求去了其他服务**：检查已保存的服务器地址和[托管账号路由前缀](./architecture.md#http-业务请求)。

## invoke 或安全存储不可用

普通浏览器没有 `__TAURI_INTERNALS__`。切回本机桌面模式测试，或检查[原生命令是否有网页实现](./browser.md#浏览器里的原生功能)。手机应用有 IPC 不等于注册了桌面的全部命令。

## 5200 或 5201 被占用

前端采用固定端口，检查是否重复启动 Vite。确认占用进程属于自己当前开发任务后，在原启动终端停止，再重新启动。

## 聊天能请求但没有内容

查看 `/api/chat` 的状态和响应类型，核对供应商、模型名和实际错误内容。400 见[请求错误卡片](../usage/chat.md#检查结果)；409 时先确认是否已有生成在运行，改用[消息队列](../usage/chat.md#执行中的消息队列)。通过反向代理时检查[缓冲和读取超时](../guide/web-and-mobile.md#让其他设备访问)。

断流后查 `/api/conversations/{id}/stream-status`：`active` 和 `reconnectable` 为 `false` 不代表任务已结束，还要看 `generating`。当前 Bridge 不提供 `/reconnect`，前端通过 `generation-status` 跟踪运行状态。检查监听流时另查空闲和最长时长限制。确认框不消失时检查 `/permission` 的响应和 `tool_permission_resolved` 事件。

## GitHub 连接失败

GitHub 请求由 Bridge 处理。“未连接”时按[GitHub 连接](../guide/quick-start.md#github-连接)填写个人访问令牌，或配置 OAuth 后重新连接；令牌被拒绝时确认它带有 `repo` 权限且未过期。

## 开发检查命令

复查具体功能时，可在应用仓库选择一组测试运行。使用临时项目和隔离数据目录，验证保存后重新读取的结果，不要用真实账号或付费请求做测试。

```sh
npm run test:run -- src/components/CustomizePage.test.tsx src/components/AgentCustomization.test.tsx
npm run test:run -- src/features/project/SidebarProjects.test.tsx src/features/project/projectWorkflow.test.tsx src/features/project/useLastCodeProject.test.ts src/components/ProjectsPage.test.tsx
npm run test:run -- src/utils/modelConfig.test.ts src/components/ModeModelDefaults.test.tsx src/features/model-catalog/useModelCatalog.test.ts
npm run test:run -- src/utils/chatErrors.test.ts src/components/chat/RequestErrorCard.test.tsx src/features/trajectory/streaming.test.ts
```

检查项目切换时，从已有用户消息的 Code 项目会话新建对话，确认工作区栏只有一条。若出现两条，检查控制台是否报告重复的 React `key`。工作区栏和用量栏是同级组件，应分别使用 `workspace:` 和 `usage:` 前缀，不能只用同一个会话 ID。

检查保存失败时，重新读取会话，核对固定状态和项目关联没有部分写入。检查提示词和工具设置时，在保存完成前切页，确认迟到的提示不会出现在另一页。浏览器模拟响应可以检查界面，但不能证明原生文件选择器、系统剪贴板或真实供应商可用。

在应用仓库根目录按变更范围选用以下检查。PowerShell 中可用 `npm.cmd`、`npx.cmd` 替代 `npm`、`npx`。

```sh
npx tsc --noEmit
npm run test:run
npm run build
cargo test --locked -p deepseek-code-foundation -p deepseek-code-toolscript -p deepseek-code-computer-use --lib
cargo test --locked -p deepseek-code-core --lib --tests
cargo test --locked -p deepseek-code-server --lib --tests
cargo test --locked -p deepseek-code-desktop
cargo check --locked -p deepseek-code-desktop --all-targets
```

`build` 只执行 Vite 构建，不代替 TypeScript 检查。Rust 检查需要完整本机构建环境。改 Bridge 时检查 `deepseek-code-server`，不要只测桌面壳；改共享引擎时还需选跑相应的 core 和 CLI 集成测试。

插话消息支持文本、图片和附件。队列提交使用 `UserContent`（字符串或内容块数组），写入聊天状态的 `ChatMessage.content` 时保留文本字符串，并将内容块数组序列化为 JSON 字符串。消息渲染器会解析内容块，保持附件预览与恢复会话后的展示一致。遇到 `UserContent` 不能赋值给 `string` 的类型错误时，检查这两个数据格式的转换。

构建 release 版本、可执行文件和安装包位置见[从源码运行](../guide/quick-start.md#构建-release-版本)。
