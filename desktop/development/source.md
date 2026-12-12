# 源码与接口导航

以下路径相对于应用仓库 `deepseek-code`。查模型与工具执行看 `crates/core`，查 Desktop、移动端与 `dc-server` 共用的 HTTP 服务看 `crates/server`，查原生窗口和 IPC 看 `src-tauri`。部署本文档站不需要应用源码。

## 前端入口

- `src/main.tsx`：React 启动入口。
- `src/App.tsx`：布局、路由与初始化流程。
- `src/components`、`src/features`：界面与功能模块。
- `src/stores`：Zustand 状态。
- `src/services/bridgeConnection.ts`：本机、开发代理和远程服务器的选择、握手及登录。
- `src/platform/native.ts`：`invokeDesktop` 和可替代桌面命令的网页实现。
- `src/api.ts`：现有综合请求层。
- `src/api/client.ts`、`src/api/chat.ts`：拆分的请求和聊天流处理。
- `src/utils/tauriAPI.ts`：Tauri 命令及事件封装。
- `src/services/secureStorage.ts`：桌面安全存储抽象。

综合请求层与拆分模块同时存在，修改前先通过组件 import 确认实际调用链。

## Rust 入口

- `src-tauri/src/main.rs`：应用初始化、数据库、后台服务及 Tauri 命令注册。
- `src-tauri/src/lib.rs`：共享运行时初始化和移动端入口。
- `crates/server/src/bin/dc-server.rs`：独立服务参数、静态目录、账号和启动流程。
- `crates/server/src/bridge/mod.rs`：Bridge 状态、CORS、监听端口。`server_mode.rs` 处理来源与凭据，`accounts.rs` 分派账号请求。
- `crates/server/src/bridge/routes/mod.rs`：HTTP 路由汇总。下文的 `routes/` 均指这个目录。
- `src-tauri/src/commands`：Tauri 命令。
- `crates/core/src/native_engine`：模型和工具执行核心（与 CLI 共用）。
- `crates/core/src/prompt`：系统提示词。
- `crates/core/src/tools`：内置工具及 `ToolLoad` 的参数定义。按请求筛选目录和加载工具的逻辑在 `crates/core/src/native_engine/tool_loop.rs`。
- `crates/core/src/db`：SQLite 及迁移相关逻辑。
- `crates/core/src/permissions`：工具权限管理。
- `crates/core/src/mcp`、`crates/core/src/skills`、`crates/core/src/memory`：MCP、技能和记忆。内置任务说明模板位于 `crates/core/src/skills/bundled/skills/task-template/SKILL.md`。

## 常用 HTTP 入口

下面是源码路由导航，不是完整 API 契约。具体请求体、响应和业务约束以对应 handler 为准。

- `GET /health`：公开的健康检查。`GET /api/system-status` 在本机 Bridge 公开，在 `dc-server` 上需认证。见 `routes/system.rs`。
- `POST /api/chat`：流式聊天，见 `routes/chat.rs`。
- `GET /api/chat/stream?conversation_id=<会话ID>`：监听已有流，找不到时返回 404；不是发送消息的入口。同上。
- `GET /api/conversations`、`POST /api/conversations`：列出和创建会话，见 `routes/conversations.rs`。
- `GET /api/conversations/{id}`：读取会话。该路径下还有 `GET /messages`、`GET /generation-status`、`GET /stream-status` 和 `POST /stop-generation`，同上。
- `GET /api/conversations/{id}/queue`、`POST /api/conversations/{id}/queue`：查看队列、加入消息，见 `routes/input_queue.rs`。
- `GET /api/providers`、`POST /api/providers`：供应商列表与创建，见 `routes/providers.rs`。
- `PATCH /api/providers/{id}`、`DELETE /api/providers/{id}`：修改、删除供应商。同一资源下的 `POST /fetch-models` 发现模型，见同一文件。
- `POST /api/peripheral`：外围服务命令，见 `routes/peripheral.rs`。知识库和定时任务另见 `routes/knowledge.rs` 和 `routes/scheduled_tasks.rs`。

除明确公开的端点外，调用前配置 Bridge 鉴权。以原生 `EventSource` 连接受保护的 SSE 端点时，它不能像 `fetch` 一样直接添加任意 Authorization 请求头，应检查调用点是否已提供适配。

## 新增功能的建议路径

先确定业务逻辑所属 Rust 模块，再决定是否提供 HTTP、IPC 或两种入口。需要同时支持桌面和浏览器时，把业务逻辑放在共享模块中，让不同传输层复用。

前端统一调用一个能力层，避免组件散落环境判断。对浏览器不支持的原生功能提供明确交互，而不是让用户点击后只看到 Console 异常。

修改完成后验证正常响应、错误响应、鉴权失败以及流式中断等与该功能有关的行为。
