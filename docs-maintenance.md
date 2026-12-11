# 文档维护记录

## 2026-12-11：界面语言选择器

[通用设置与工作目录](./desktop/configuration/preferences.md#界面语言)补充选择器截图、搜索和切回中文的方法，列出 20 个语言选项。用网页版切换简体中文、繁体中文、英语、日语和阿拉伯语，核对刷新和阅读方向；移除了所有面板均已完整翻译的说法。沿用原侧栏入口。

## 2026-12-11：定时任务修复后复测

[定时任务](./desktop/advanced/tasks.md)更新列表、运行记录和编辑错误的七张实测截图。使用独立服务器核对本地时间、网页关闭期间的两次命令输出，以及 Cron 和成员权限错误后保留的草稿。运行记录和错误截图现在都直接来自任务界面。

## 2026-12-10：网页版定时任务操作图解

[定时任务](./desktop/advanced/tasks.md)补充每分钟运行命令的完整示例、关闭网页前后的上次运行时间、Cron 报错后的恢复方法，以及成员创建系统命令和 Webhook 时的权限提示。截图区分了网页能看到的状态和服务器保存的输出，保留原有侧栏入口。

## 2026-12-10：网页版知识库修复后复测

[知识库与记忆](./desktop/usage/knowledge.md)更新新建草稿、空标题提示和引用连线的说明与截图。复测在独立账号中进行：核对空草稿不增加条目、标签不沿用，以及选中笔记后切换图谱和调整窗口大小都能看到连线。

## 2026-12-10：网页版知识库操作图解

[知识库与记忆](./desktop/usage/knowledge.md)按两个测试账号的浏览器实测补充截图：用正文搜索笔记、粘贴 Markdown 后识别导入条目、核对图谱节点，以及删除前的检查。补充图谱空白和空笔记的排查办法，保留原侧栏入口。

## 2026-12-10：服务与团队操作图解

[服务与团队](./desktop/configuration/services.md)补充网页版操作截图，区分预览与创建、本地保存与团队同步，并说明空目录导入的两种错误。新增界面语言切换说明，保留原 Desktop 配置侧栏入口。

## 2026-12-10：服务与团队、网页版知识库和定时任务

Desktop 配置侧栏新增[服务与团队](./desktop/configuration/services.md)。[知识库与记忆](./desktop/usage/knowledge.md)说明如何在浏览器中粘贴 Markdown，以及多人账号之间的隔离；[定时任务](./desktop/advanced/tasks.md)区分服务器调度和服务页的定时提示词，并说明哪些任务需要服务器所有者权限。`npm run build` 通过，已核对生成页面中的侧栏入口、文内链接和锚点。

## 2026-12-10：远程 MCP 端点支持多人账号

[远程 MCP 端点](./desktop/guide/remote-mcp.md)新增“多人服务器”一节，[多人账号](./desktop/guide/accounts.md)删去“暂不支持”的说明并链接到该节。内容按本地 `dc-server --enable-mcp-server` 实测核对：授权前的账号登录页、标明账号和工作区的授权页，以及集成测试覆盖的授权、令牌交换、工具调用、工作区限制和停用后失效。

## 2026-12-09：多人账号

新增[多人账号](./desktop/guide/accounts.md)和 CLI [登录服务器账号](./cli/server-account.md)，两篇分别加入 Desktop 和 CLI 侧栏。[在浏览器和手机上使用](./desktop/guide/web-and-mobile.md)的登录说明改为账号或访问令牌，并链接到新篇。页面内容按本地 `dc-server` 实测核对：首个管理员注册、关闭注册后的登录页、添加账号、最后一位管理员保护、成员视图，以及 `dcl server login/status/chat` 的真实对话。

## 2026-12-05：拆分飞书与 Lark 接入指南

CLI 侧栏和 Desktop IM 文档分别链接到[飞书](./cli/im-feishu.md)和 [Lark](./cli/im-lark.md)。[旧地址](./cli/im-feishu-lark.md)保留为选择页。

通过 VitePress 本地预览核对了两个侧栏入口和旧页链接。在国内飞书网页版实测 `/help` 普通文本和模型 Markdown 卡片，飞书指南收录了从创建应用到私聊回复的 8 张截图；Lark 指南保留原有的 10 张截图。`npm run build` 被既有死链阻塞：`cli/mcp.md` 引用了缺失的 `cli/codex-node-repl.md`。

- 2026-12-02：在 CLI 手册新增[接入本机 Codex Node REPL](./cli/codex-node-repl.md)，并从 CLI 侧边栏和 [MCP 服务](./cli/mcp.md)链接到该篇。`npm run build` 成功；检查生成的 HTML，两个入口、篇内 9 个节锚点和 4 个本地目标页均有效。
