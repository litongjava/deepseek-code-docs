# 接入微信（WeChat iLink）

DeepSeek Code 内置纯 Rust 微信通道（`crates/im/src/channels/wechat`），直接对接腾讯 iLink 协议，**无需公网 IP、无需 OpenClaw、无需外部 Node 进程**。

## 1. 扫码登录

```bash
# 发起扫码登录（终端直接渲染二维码，登录成功后自动显示最新状态）
dcl im login wechat

# 扫码时直接指定自定义备注名（便于多账号区分）
dcl im login wechat --name "工作号"
```

Desktop 端也可以在 **设置 → IM 集成 → 微信 → 二维码登录** 直接扫描 SVG 二维码完成绑定；CLI、Desktop、`dcd-server` 共用 `~/.deepseek-code/state/im/state.json`。

### 给已登录账号设置备注名

> 腾讯微信 iLink 协议本身**不返回微信昵称与头像**，接口只提供不透明的 `ilink_bot_id` 与 `ilink_user_id`。

你可以用 `dcl im rename` 为每个账号设置易读备注名，之后 `dcl im` 与 `ImNotify` 都会显示备注名：

```bash
dcl im rename wechat 94d1c0ff7286@im.bot "工作号"
dcl im rename wechat a8fb22fbb16c@im.bot "个人号"
```

## 2. 启动监听与多账号热加载

```bash
# 前台启动监听（默认 Auto 权限模式，工作区为当前目录）
dcl im run

# 指定工作区与模型
dcl im run --workspace /path/to/project --model deepseek-chat
```

### 多微信用户严格隔离

- 保持终端 1 运行 `dcl im run`，在终端 2 再执行 `dcl im login wechat --name "第二个号"` 用另一个微信号扫码。
- 2 秒内，`dcl im run` 会自动热加载新账号并拉起独立的长轮询协程，无需重启。
- 默认开启 **`strict_account_isolation = true`**：两个微信号的对话绑定、`/list`、`/switch`、上下文、审批状态和配额完全隔离，互不可见、不可串会话。
- 单独断开某一个账号：
  ```bash
  dcl im disconnect wechat --account <account_id>
  ```

## 3. 微信交互特性与限制

- **审批交互**：微信无原生按钮，遇到需要审批的工具调用时发送编号文本：
  - 回复 `1` / `y` / `允许`：允许一次
  - 回复 `2` / `n` / `拒绝`：拒绝
  - 回复 `3` / `all` / `始终允许`：本会话内后续所有工具调用自动放行（仅限当前会话）
- **10 条回复窗口配额**：微信每个 `context_token` 窗口最多允许 10 条出站消息；第 8 条自动提醒用户回复任意消息以刷新窗口；主动推送遇到窗口关闭（`-14` / `-2`）时自动入队，待用户下次发消息时补发。
- **超长回复与媒体**：回复超过 4,000 字自动转为 `.md` 文件附件发送（正文附前 600 字摘要）；支持双向收发图片、文件、视频以及微信语音转写。
- **同一微信号的单 bot 限制**：腾讯 iLink（`bot_type=3`）对同一微信号只分配一个 bot 聊天窗口，因此此前用 `deepseek-harness` 绑过该微信号时会看到旧聊天记录。测试 `deepseek-code` 时请先暂停 `deepseek-harness` 的微信插件，避免抢占同一 `getupdates` 轮询流。
- **客户端版本覆盖**：默认 `iLink-App-ClientVersion` 为 `2.4.10`（`132106`）。如遇微信端提示版本过低，无需重编译，设置环境变量即可：
  ```bash
  export DEEPSEEK_CODE_WECHAT_ILINK_VERSION=2.4.10
  ```
