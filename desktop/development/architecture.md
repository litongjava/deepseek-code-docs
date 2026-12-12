# 通信架构

当前项目同时使用 **HTTP、SSE 和 Tauri IPC**。聊天流式输出采用 SSE；Tauri IPC 不是 WebSocket。

## 请求怎么走

```text
React 前端（Tauri WebView 或普通浏览器）
  ├─ fetch / HTTP(S) ──────→ 本机 Bridge 或 dc-server（默认端口 30085）
  │                           ├─ 全局目录 global.db / 各会话的 session.db / 本地文件
  │                           ├─ 模型与工具执行
  │                           └─ SSE 流式响应 → 前端
  └─ invoke / listen ──────→ Tauri 原生桥接（普通网页没有）

开发时：Vite :5200 提供页面，WebSocket :5201 提供热更新。
```

Desktop 与 `dc-server` 在 Bridge 进程内并发执行会话回合，不按会话派生持久 Worker 进程。这与 CLI 交互模式的[会话 Worker 与进程模型](/cli/session-worker-and-processes)不同。

## 启动握手：端口与密钥

`src/services/bridgeConnection.ts` 区分本机桌面、手机本机、开发代理和服务器连接。桌面和手机应用在本机运行时，按以下步骤发现端点：

1. 应用创建 Bridge，并生成一个随机 API Key。
2. Bridge 先尝试监听本机回环端口 30085，端口被占用则依次尝试 30086 到 30089。
3. 绑定成功后，把「实际端口 + 本次 Key」记录在进程内的端点表里。
4. 前端通过 IPC 命令 `get_bridge_endpoint` 读取这一对值，再用 `/health` 确认 `status` 为 `healthy` 且 `database` 为 `true`，之后才把 Key 写入 `localStorage` 的 `bridge_api_key`，并把请求基地址指向真实端口。
5. 本机启动检查的重试期限为 300 秒。应用重启后需要重新握手，旧 Key 不再适用。

**端口回退不代表可以共用数据库并行启动。** `dc-server` 只尝试指定端口，不自动换端口；与 Desktop 同时运行要分开数据目录。普通浏览器打开 Vite 开发页时也不会跟随回退端口，见[浏览器调试](./browser.md#开发代理)。

## HTTP：业务请求

`src/api.ts` 和 `src/api/client.ts` 使用 `fetch()`，业务接口基地址是所选 Bridge 的 `/api`。`crates/server/src/bridge/mod.rs` 启动 Axum 服务。聊天、会话、供应商、项目、终端、GitHub 和同步等入口见[源码与接口导航](./source.md#常用-http-入口)。

`dc-server` 的成员登录与可选的托管账号是两条链路。后者按 `src/services/accountService.ts` 中的前缀分流，需在构建时配置 `VITE_ACCOUNT_SERVICE_URL`，登录、套餐、用量等请求发往该服务。

## SSE：流式输出

聊天通过 `POST /api/chat` 发送内容。前端读取响应体流，后端以 `text/event-stream` 返回事件。

SSE 建立在 HTTP 上，主要用于服务端持续向客户端发送数据。项目的聊天实现使用 `fetch` 和 `ReadableStream.getReader()`，不必通过 `EventSource` 才算 SSE。

`MainContent` 从 `src/api.ts` 导入发送函数；另有拆分模块 `src/api/chat.ts`。后端 `crates/server/src/bridge/routes/chat.rs` 用 Axum `Sse` 和 `Event` 构造事件。发送请求的响应流和 `GET /api/chat/stream` 的监听流不是同一个入口。断流后先查生成状态与历史，不要直接重发。

### 需要用户确认时

工具执行需要授权时，引擎在 SSE 流里发出 `tool_permission` 事件，前端据此弹出确认框；用户的选择通过另一条普通请求回传：

- 允许或拒绝：`POST /api/conversations/{id}/permission`
- 回答提问：`POST /api/conversations/{id}/answer`

请求会唤醒等待中的工具循环。前端收到 `tool_permission_resolved` 后关闭相应确认框。切换窗口或断线后，应核对当前会话和请求 ID，不能假定丢失的事件都会重放。

聊天入口还做了并发保护：同一会话已有生成在跑时返回 409，提示改用排队输入，而不是让两个请求同时写同一条会话。

## Tauri IPC：原生命令

```ts
import { invoke } from '@tauri-apps/api/core';
const endpoint = await invoke<[number, string] | null>('get_bridge_endpoint');
```

此调用依赖 Tauri 注入的 WebView 桥接环境。Windows 使用 WebView2，Tauri 会借助平台消息机制、自定义协议等实现 IPC；具体底层路径随平台和版本变化，不能当作 `ws://` 连接。

Rust 通过 `#[tauri::command]` 定义命令，并在 `src-tauri/src/main.rs` 注册。前端封装集中在 `src/utils/tauriAPI.ts`，部分组件也直接 `invoke`。

`src/platform/native.ts` 的 `invokeDesktop` 仅在本机桌面模式直接走 IPC。桌面连服务器、普通网页和手机应用使用已登记的 HTTP 或浏览器实现，其他命令抛出 `DesktopOnlyError`。手机本机启动用的 `get_bridge_endpoint` 是单独注册的 IPC 命令。端点包含凭据，不要打印返回值。

大块二进制数据（如录音）直接作为原始 IPC 请求体传递，附带的参数放在请求头里：

```ts
await invokeDesktop<string>('voice_transcribe', audioBytes, {
  headers: { 'x-voice-id': id, 'x-voice-mime': 'audio/webm' },
});
```

Rust 命令接收 `tauri::ipc::Request`，从 `InvokeBody::Raw` 读取字节，不必把音频转换成 JSON 数字数组。这个调用没有网页实现。

后台定时刷新使用 `startVisiblePolling`：上一次请求完成后才开始计时，页面隐藏时暂停，可见时立即刷新一次，适合面板状态这类轮询。

Desktop、移动端和 `dc-server` 使用同一个 Tokio 运行时配置，工作线程栈为 16 MiB。工具调用会嵌套较深的异步调用，这个大小在代码中显式设置，直接运行构建产物时同样生效。

## 鉴权和跨域

本机 Bridge 的受保护接口接受 `Authorization: Bearer …` 或 `x-api-key`。`GET /health` 和本机的 `GET /api/system-status` 可公开读取。`GET /metrics` 默认返回 404，本机可设置 `DEEPSEEK_CODE_ENABLE_METRICS=1` 输出 Prometheus 文本指标。

`dc-server` 还检查请求来源，支持登录 Cookie；系统状态和指标需要认证，默认账号模式下不能开启指标。详见[登录、来源与监控](../guide/web-and-mobile.md#登录、来源与监控)。

## 从手机和其他电脑访问

桌面版的 Bridge 只监听本机回环地址。需要从其他设备访问时，运行 [dc-server](../guide/web-and-mobile.md)，不要开放 Vite 开发代理。部署本文档站不需要开放 Rust Bridge。

## 排错顺序

按[测试与故障排查](./troubleshooting.md)依次核对实际端点、健康检查、认证、聊天流和 IPC。
