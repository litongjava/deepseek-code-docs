# IM 渠道接入与测试指南（微信 / 飞书 / Lark / 钉钉 / Telegram / Slack / QQ / `dsh-im`）

DeepSeek Code 提供**双模 IM 集成方案**：

1. **纯 Rust 内置标准渠道（`crates/im`）**：零外部进程，直接在 `dcl`、`dcd`（Desktop）、`dcd-server` 进程内运行，内置 **微信（WeChat iLink）、飞书（Feishu）、Lark、钉钉（DingTalk）、Telegram、Slack、QQ** 七个渠道，全部遵守统一的 `ImChannel` 能力标准。
2. **外部全渠道扩展（`dsh-im`）**：在 `dsh-im` 中新增 `deepseek-code` 后端适配器（`DeepSeekCodeApiProxy`），无需改动 Rust 协议即可通过 `dcd-server` / Desktop Bridge 接入 WhatsApp、Discord、Matrix、iMessage、企业微信等其余渠道。

所有内置渠道的状态与凭据统一保存在共享目录 `<DEEPSEEK_CODE_DATA_DIR>/state/im/state.json`（默认 `~/.deepseek-code/state/im/state.json`，`0o600` 原子写入），`dcl`、`dcd`、`dcd-server` 三端自动共享登录态。

在 `dcl` 交互界面输入 `/im` 可查看各渠道的登录状态和接入指引列表，`/im <渠道>`（如 `/im slack`、`/im qq`）显示该渠道的接入步骤，`/im slack manifest` 打印 Slack 应用清单。`/im` 只读取状态，登录仍在终端用 `dcl im login` 完成。

---

## 1. 快速上手（内置微信 iLink）

### 第一步：查看当前状态或扫码登录

```bash
# 直接查看所有内置渠道状态与已登录账号
dcl im
dcl im --json

# 微信扫码登录（终端直接渲染二维码，可附带 --name 自定义备注名）
dcl im login wechat
dcl im login wechat --name "工作号"

# 为已登录账号设置备注名（微信 iLink 协议本身不返回微信昵称与头像）
dcl im rename wechat <account_id> "个人号"
```

### 第二步：启动前台监听服务

```bash
# 启动内置 IM 监听（默认 Auto 权限模式，工作区为当前目录）
dcl im run

# 指定默认工作区与模型
dcl im run --workspace /path/to/your/project --model deepseek-chat
```

启动后，在手机微信里给机器人发送 `/help` 或任意问题即可收到回复。

> **关于微信单账号与历史消息的说明**：
> 微信 iLink（`bot_type=3`）对同一个微信号只分配一个 bot 对话窗（如 `xxx@im.bot`），因此如果该微信号此前连过 `deepseek-harness`，手机端会保留之前的聊天记录，属正常现象。测试 `deepseek-code` 时请先暂停 `deepseek-harness` 里的微信插件，避免抢占同一个 `getupdates` 轮询流。

---

## 2. 多微信用户严格隔离测试

`dcl im run` 支持**多账号热加载**与**默认严格会话隔离**（`strict_account_isolation = true`）：

1. 终端 1 保持运行 `dcl im run`。
2. 终端 2 运行 `dcl im login wechat`，用**第二个微信号**扫码确认。
3. 2 秒内，终端 1 会自动检测到新账号并打印：
   ```text
   [IM WeChat] Polling active for account_id=<第二个账号ID> user=<用户ID>
   ```
4. **隔离验证**：
   - 微信 A 发送 `/new AliceSecret`，微信 B 发送 `/new BobWork`。
   - 微信 B 发送 `/list`：**只能看到 `BobWork`，看不到 `AliceSecret`**。
   - 微信 B 发送 `/switch <Alice的会话ID>`：**会被拒绝**。
   - 两个微信号的对话上下文、工具审批、10 条 `context_token` 配额完全独立。
5. 如需单独断开某个微信账号：
   ```bash
   dcl im disconnect wechat --account <account_id>
   ```

---

## 3. IM 聊天指令与工具审批（含选项 3）

在微信、Telegram、飞书等任意已接入渠道中，均支持以下统一指令：

| 指令 | 作用 |
|---|---|
| `/new [标题]` | 新建并切换到新会话 |
| `/list` | 查看本账号拥有的会话列表 |
| `/switch <编号或ID前缀>` | 切换会话（严格隔离模式仅限本账号会话） |
| `/model [编号或模型名]` | 查看或切换当前会话模型 |
| `/workspace <绝对路径>` | 切换工作区（`realpath` 校验，禁止相对路径与根目录） |
| `/current` | 查看当前绑定会话与工作区 |
| `/compact` | 压缩上下文 |
| `/cancel` / `/stop` | 中断当前正在生成的回合 |
| `/help` | 显示指令帮助 |

机器人自己发出的文字（指令结果、审批提示、确认消息）跟随 dcl 的界面语言：在 `/config` 里把语言设为中文或英文，未设置时跟随系统语言。修改后重启 `dcl im run` 生效。审批时中英文回复都能识别，例如 `允许` 和 `allow` 等效。

### 权限模式与工具审批

- `dcl im run` 默认使用 **`Auto` 权限模式**，常规只读与低风险操作自动放行。
- 遇到高风险工具调用时，机器人会发送审批提示（Telegram/飞书带原生按钮，微信以编号文本展示）：
  - 回复 **`1`** / `y` / `允许`：仅允许本次调用；
  - 回复 **`2`** / `n` / `拒绝`：拒绝本次调用；
  - 回复 **`3`** / `all` / `始终允许`：**本会话内后续所有工具调用自动放行**（严格限定在当前 `session_id`，不影响其他微信用户）。

---

## 4. 配置其他内置渠道（飞书 / Lark / 钉钉 / Telegram / Slack / QQ）

国内飞书和国际 Lark 使用不同的开放平台与凭证。配置权限、订阅事件和验证私聊的步骤分别见[接入飞书](./im-feishu.md)和[接入 Lark](./im-lark.md)；Slack 与 QQ 的完整步骤见[接入 Slack](./im-slack.md)和[接入 QQ](./im-qq.md)。所有内置渠道共用同一套 `dcl im login` 与 `dcl im run` 命令：

```bash
# 飞书（open.feishu.cn）
dcl im login feishu --app-id cli_xxx --app-secret xxx

# Lark（open.larksuite.com）
dcl im login lark --app-id cli_xxx --app-secret xxx

# 钉钉（Open API 或自定义机器人 Webhook）
dcl im login dingtalk --app-id dingxxx --app-secret xxx --robot-code xxx
dcl im login dingtalk --webhook-url "https://oapi.dingtalk.com/robot/send?access_token=..."

# Telegram（支持长轮询 + 原生按钮 + 原地流式编辑，无需公网 IP）
dcl im login telegram --token 123456:ABC-DEF... --robot-code my_bot_username

# Slack（Socket Mode：Bot User OAuth Token + App-Level Token）
dcl im login slack --token xoxb-... --app-token xapp-...

# QQ（手机 QQ 扫码创建并绑定机器人，或填写已有机器人的 AppID / AppSecret）
dcl im login qq
dcl im login qq --app-id 102xxxxxx --app-secret xxx

# 查看全部 7 个内置渠道状态
dcl im
```

Telegram、Slack、QQ 与微信一样**无需公网 IP**，并支持**运行中热加载**新登录的账号；飞书、Lark、钉钉的入站事件可通过 Desktop / `dcd-server` 的 `/api/im/webhook/{platform}` 接收。

---

## 5. 内置 `ImNotify` 主动推送工具

所有 `deepseek-code` 会话（CLI、Desktop、`dcd-server`、定时任务）都内置了 **`ImNotify`** 工具，Agent 可以主动向你选定的 IM 平台和用户推送消息或本地文件：

1. **查看可推送目标**：
   ```json
   { "action": "list_targets" }
   ```
   返回所有已连接平台、账号及已知接收人（含微信回复窗口是否可用）。
2. **向指定平台与用户推送文本或文件**：
   ```json
   {
     "action": "send",
     "channel": "wechat",
     "account_id": "a8fb22fbb16c@im.bot",
     "chat_id": "o9cq808rXkBiMjXef3IhyZWfveGk@im.wechat",
     "text": "构建已完成，产物见附件。",
     "file_path": "./report.md"
   }
   ```
   - 当同一平台存在多个登录账号且未指定 `account_id` 时，工具会返回 `status: "ambiguous_target"` 与账号列表，由模型/用户明确选择目标，绝不误发。
   - 若微信回复窗口关闭（10 条配额用尽或超时 `-14`/`-2`），消息自动进入 `pending_notifications` 队列，用户下次发消息时自动补发。

你可以直接在 `dcl` 交互会话里测试：
> 「列出我当前已连接的 IM 账号，并给第一个微信用户发一条测试消息」

---

## 6. Desktop（`dcd`）与 `dcd-server` HTTP 接口

`dcd` 和 `dcd-server` 启动时会自动初始化单例 `ImRuntime`，并暴露以下接口：

| 方法与路径 | 说明 |
|---|---|
| `GET /api/im/channels` | 列出全部 7 个内置渠道的状态与能力矩阵 |
| `POST /api/im/channels/{id}/start` / `stop` / `disconnect` | 启停或断开指定渠道 |
| `POST /api/im/channels/{id}/login/start` | 启动微信或 QQ 扫码登录（返回 `qr_content` 与可直显的 `qr_svg`） |
| `GET /api/im/channels/{id}/login/status` | 轮询扫码状态（`qr_ready` / `qr_scanned` / `verify_code_required` / `connected`） |
| `POST /api/im/channels/{id}/login/verify` | 提交微信安全验证码 `{ "code": "..." }` |
| `POST /api/im/channels/{id}/login/cancel` | 取消当前扫码流程 |
| `POST /api/im/notify` | 主动推送消息或文件 |

Desktop 设置面板（**IM 集成 → 微信 → 二维码登录**）已直接对接上述接口。

---

## 7. 外部全渠道扩展：`dsh-im` 接入 `deepseek-code`

如需使用 WhatsApp、Discord、Matrix、iMessage、企业微信等其余渠道，可直接通过 `dsh-im` 新增的 `deepseek-code` 后端连接 `dcd-server`：

```bash
# 1. 启动无界面 dcd-server（例如监听 30085 端口）
dcd-server --port 30085 --access-token my-secret-token

# 2. 在 dsh-im 仓库中测试连通性
cd ../dsh-im
node bin/dsh-im-standalone.mjs \
  --url http://127.0.0.1:30085 \
  --token my-secret-token \
  --check

# 3. 通过环境变量启用 deepseek-code 后端运行 dsh-im 插件/渠道
export DSH_IM_BACKEND=deepseek-code
export DCD_BASE_URL=http://127.0.0.1:30085
export DCD_AUTH_TOKEN=my-secret-token
```

验证 `dsh-im` 适配器单元测试：
```bash
cd ../dsh-im && node --test test/deepseek-code-api-proxy.test.mjs
```

---

## 8. 微信协议环境变量与故障排查

- **客户端版本覆盖**：默认 `iLink-App-ClientVersion` 为 `2.4.10`（`132106`）。如果微信手机端扫码提示版本过低，无需重编译，设置环境变量即可：
  ```bash
  export DEEPSEEK_CODE_WECHAT_ILINK_VERSION=2.4.10
  ```
- **微信 10 条配额提醒**：同一 `context_token` 窗口最多发 10 条出站消息，第 8 条会自动提醒用户回复任意消息以刷新窗口。
- **回复超过 4,000 字**：微信渠道会自动将完整回复写入 `.md` 文件作为附件发送，并在正文中附前 600 字摘要。
