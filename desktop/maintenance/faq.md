# 常见问题

## 安装包用户也要安装 Rust 吗？

不需要。Rust 和 Node.js 是[从源码运行](../guide/quick-start.md)的环境要求。使用安装包时，外部工具可能仍需自己的 Node.js、Python 或 Git。

## 自托管就是完全离线吗？

不是。它使用自己配置的服务；远程供应商仍需网络。只有实际使用本机模型及兼容能力时，才可能形成相应离线流程。

## 添加供应商后，聊天选择器没有模型？

确认当前执行端的供应商和模型都已启用并保存。**模型名称**只用于显示，**模型 ID** 必须受供应商支持。见[单独配置模型](../configuration/models.md#单独配置模型)和[模型菜单](../configuration/models.md#模型菜单)。

## 浏览器能打开页面却不能用全部功能？

[登录服务器](../guide/web-and-mobile.md)后可使用知识库、定时任务和[服务与团队](../configuration/services.md)，操作的是服务器数据。需要桌面原生命令的操作不一定有网页实现，见[浏览器里的原生功能](../development/browser.md#浏览器里的原生功能)。

## Tauri IPC 是 WebSocket 吗？

不是。IPC 是桌面窗口调用原生命令的通道；聊天主要用 HTTP 与 SSE。开发环境的 `5201` WebSocket 用于 Vite 热更新。见[应用架构](../development/architecture.md)。

## 知识库、记忆与会话有什么不同？

知识库保存自己整理的笔记；文件记忆让助手按可见索引查阅约定，不是每轮自动检索全文；会话保存对话和执行历史。见[知识库与记忆](../usage/knowledge.md)。

## 关闭浏览器后，定时任务还会运行吗？

会，前提是服务器仍在运行。服务器重启、账号任务恢复和日期限制见[运行时机](../advanced/tasks.md#运行时机)。本机 Desktop 退出后不会继续调度。

## 创建项目会自动读取全部文件吗？

不会。项目目录和说明提供工作范围，不等于把目录中的文件全部发送给模型。看[工具调用记录](../usage/chat.md#工具调用分组)确认实际读了哪些内容。

## 怎么交付给别人？

桌面用户需要安装包和模型配置说明。浏览器用户需要可访问的 [dc-server 和登录方式](../guide/web-and-mobile.md)，不是静态前端文件。发布[文档站](/deployment)只发布说明。

## 仍未解决？

页面、Bridge、登录和流式回复见[桌面故障排查](../development/troubleshooting.md)；数据迁移和[日志位置](./data.md#日志)见数据维护；命令行报错见 [CLI 故障排查](/cli/troubleshooting)。
