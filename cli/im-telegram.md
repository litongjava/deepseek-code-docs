# 接入 Telegram

DeepSeek Code 内置纯 Rust Telegram 渠道（`crates/im/src/channels/telegram.rs`），使用官方 Bot API **长轮询（`getUpdates`）**，**无需公网 IP 或域名**，支持多 Bot 热加载、原地流式编辑和原生 Inline 审批按钮。

## 1. 创建 Telegram Bot

1. 在 Telegram 中搜索 `@BotFather`，发送 `/newbot` 按提示创建机器人。
2. 复制返回的 Bot Token（形如 `123456789:AAHxxxxxxxxxxxxxxxxxxxxxxxx`）和机器人用户名（不含 `@`）。

## 2. 配置并启动

```bash
# 保存 Telegram Bot 凭据（支持多次执行绑定多个 Bot，自动严格隔离）
dcl im login telegram \
  --token 123456789:AAHxxxxxxxxxxxxxxxxxxxxxxxx \
  --robot-code my_deepseek_bot \
  --name "Personal TG"

# 查看状态
dcl im

# 启动监听（与微信共用同一个 dcl im run 进程）
dcl im run
```

与微信相同，如果在 `dcl im run` 运行期间新增了 Telegram Bot，2 秒内会自动热加载并拉起独立轮询协程。

## 3. 能力与交互特性

- **原地流式编辑（`StreamMode::EditInPlace`）**：生成回复期间每隔约 600ms 原地 `editMessageText` 更新消息，减少刷屏。
- **原生审批按钮（`ButtonMode::NativeCallback`）**：触发工具审批时直接展示 **允许一次 / 本会话全部允许 / 拒绝** Inline Keyboard 按钮，点击后立即回调并继续执行。
- **输入态提示**：执行期间自动发送 `sendChatAction(typing)`。
- **群聊安全**：默认仅响应私聊、`/` 指令或 `@<bot_username>` 提及。
- **回复上限**：单条消息上限 4,096 字，超出自动分段发送。

## 4. 主动推送与断开

```bash
# 查看已记录的 chat_id 后，可在会话中调用 ImNotify 向指定 Telegram chat_id 推送消息
# 断开指定 Bot 或全部 Telegram Bot
dcl im disconnect telegram
dcl im disconnect telegram --account 123456789
```
