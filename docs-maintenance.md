# 文档维护记录

## 2026-12-05：拆分飞书与 Lark 接入指南

CLI 侧栏和 Desktop IM 文档分别链接到[飞书](./cli/im-feishu.md)和 [Lark](./cli/im-lark.md)。[旧地址](./cli/im-feishu-lark.md)保留为选择页。

通过 VitePress 本地预览核对了两个侧栏入口和旧页链接。在国内飞书网页版实测 `/help` 普通文本和模型 Markdown 卡片，飞书指南收录了从创建应用到私聊回复的 8 张截图；Lark 指南保留原有的 10 张截图。`npm run build` 被既有死链阻塞：`cli/mcp.md` 引用了缺失的 `cli/codex-node-repl.md`。
