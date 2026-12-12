# 测试与故障排查

## 建议的验证顺序

1. 文档站或应用页面能打开，静态资源正常。
2. Bridge 系统状态接口能访问。
3. 带 Key 的只读接口能返回成功状态。
4. 配置模型后验证一次简单对话与 SSE。
5. 在桌面环境验证涉及 `invoke()` 的操作。

每一步独立记录结果，避免用“首页正常”替代“全部业务正常”。

## 页面打开但接口连接失败

检查是否只运行了 Vite。`npm.cmd run dev` 不会启动 Rust。查看 `30085` 是否监听，以及 Rust 是否因为编译、数据库初始化或运行时错误退出。

```powershell
Get-NetTCPConnection -State Listen |
  Where-Object { $_.LocalPort -in @(5200, 5201, 30085, 30086, 30087, 30088, 30089) } |
  Select-Object LocalAddress, LocalPort, OwningProcess
```

Linux：

```bash
ss -ltnp | grep -E ':(5200|5201|3008[5-9]) '
```

## 401 或浏览器报告 CORS

先在网络面板确认失败的请求。侧栏健康检查使用 `GET /health`，不是 `/api/health`。前者无需 Bridge Key；后者返回 401 不表示服务未启动。健康检查成功也不代表 `GET /api/filesystem/tree` 等受保护接口已经通过认证。读取会话列表的 SQLite 日志不是鉴权错误。

核对浏览器来源是否为允许的 `http://127.0.0.1:5200`，并检查 Bridge Key 是否来自当前后端实例。桌面端的存储不会自动同步到 Chrome。

Bridge 的鉴权中间件可能在 CORS 层处理前直接返回 401，因此未授权响应也可能表现成跨域错误。先核对凭据，再判断是否真的需要修改来源列表。

不要用网关登录令牌或供应商 Key 代替 Bridge Key。

## invoke 或安全存储不可用

确认是否在普通浏览器。`__TAURI_INTERNALS__` 缺失是普通浏览器的预期状态。切回桌面窗口测试，或对该功能实现 HTTP 适配。

## 5200 或 5201 被占用

前端采用固定端口，检查是否重复启动 Vite。确认占用进程属于自己当前开发任务后，在原启动终端停止，再重新启动。

## 聊天能请求但没有内容

查看 `/api/chat` 的状态和响应类型，核对供应商、模型名和实际错误内容。若通过反向代理访问 SSE，确认代理没有缓冲流式响应，并设置足够的读取超时。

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

在应用目录运行与变更相关的检查：

```powershell
npx.cmd tsc --noEmit
npm.cmd run test:run
npm.cmd run build
cargo test --locked -p deepseek-code-foundation -p deepseek-code-toolscript -p deepseek-code-computer-use --lib
cargo test --locked -p deepseek-code-core --lib --tests
cargo test --locked -p deepseek-code-desktop
cargo check --locked -p deepseek-code-desktop --all-targets
```

前端的 `build` 脚本执行 Vite 构建，不应把构建成功等同于独立 TypeScript 类型检查通过，类型检查用 `npx.cmd tsc --noEmit`。核心引擎已按依赖层拆出 `deepseek-code-foundation`、`deepseek-code-toolscript` 与 `deepseek-code-computer-use` 三个独立 crate，业务逻辑主体仍在 `deepseek-code-core`（含按 `desktop` feature 门控的前端专用模块）；core 与 CLI 集成测试各自整合为 8 个主题二进制，修改底层引擎或共享 crate 时需按改动范围同步运行对应 Rust 测试。Rust 检查需要完整本机构建环境。

插话消息支持文本、图片和附件。队列提交使用 `UserContent`（字符串或内容块数组），写入聊天状态的 `ChatMessage.content` 时保留文本字符串，并将内容块数组序列化为 JSON 字符串。消息渲染器会解析内容块，保持附件预览与恢复会话后的展示一致。遇到 `UserContent` 不能赋值给 `string` 的类型错误时，检查这两个数据格式的转换。

构建 release 版本和安装包见[从源码运行](../guide/quick-start.md#构建-release-版本)。Cargo 输出在仓库根目录的 `target/` 下（不是 `src-tauri/target`）：可执行文件 `target/release/dcd`（Windows 为 `dcd.exe`），安装包在 `target/release/bundle/`。
