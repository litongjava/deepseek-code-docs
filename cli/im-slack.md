# 接入 Slack

DeepSeek Code 内置 Slack 渠道，使用 Slack 的 **Socket Mode**：`dcl im run` 主动连接 Slack，事件和按钮点击都经这条连接送达，**不需要公网 IP、域名或回调地址**。回复按 Markdown 渲染，生成期间原地更新同一条消息，工具审批带原生按钮。

在 `dcl` 交互界面输入 `/im slack` 可随时查看下面的步骤摘要。

## 1. 用清单创建 Slack 应用

1. 先在终端打印应用清单（manifest），它已经包含所需的权限、事件和 Socket Mode 设置：

   ```bash
   dcl -p "/im slack manifest"
   ```

   交互界面里输入 `/im slack manifest` 效果相同。

2. 打开 [Slack 应用管理页](https://api.slack.com/apps?new_app=1)，点 **Create an App**。在 **Create new app** 对话框里选 **Paste a manifest**，点 **Continue**；在 **Workspace** 下拉中选中要接入的工作区（选定后不能更改），切到 **YAML** 页粘贴清单。

   ![创建应用时选择 Paste a manifest，并在 YAML 页粘贴清单](../assets/im/slack/manifest-yaml.png)

3. 点 **Next** 进入 **Review your app**，确认权限和事件数量不为 0，再点 **Create**。创建后进入应用设置页。

   ![清单复核页显示 4 项权限和 2 个事件](../assets/im/slack/manifest-review.png)

4. 清单申请的机器人权限共四项：`app_mentions:read`（频道里被 @）、`chat:write`（发送和更新回复）、`im:history` 与 `im:read`（接收私信），并订阅 `app_mention` 和 `message.im` 两个事件，同时打开 Interactivity 以接收按钮点击。应用不会读取未 @ 它的频道消息。

## 2. 安装应用并取得两个令牌

1. 在左侧 **Install App** 点 **Install to 工作区名**（按钮上显示你的工作区名），在授权页点 **Allow**。安装成功后页面顶部显示 **Success!**，在 **OAuth Tokens** 复制 **Bot User OAuth Token**，以 `xoxb-` 开头。

   ![安装成功后的 OAuth Tokens 页面，Bot User OAuth Token 已隐藏](../assets/im/slack/install-app.png)

2. 在 **Basic Information → App-Level Tokens** 点 **Generate Token and Scopes**，填 **Token Name**，点 **Add Scope** 选择 `connections:write`，再点 **Generate**，复制以 `xapp-` 开头的令牌。Socket Mode 用它建立连接。

   ![应用级令牌生成结果，令牌值已隐藏](../assets/im/slack/app-level-token.png)

两个令牌都只在本机使用，不要贴进聊天或截图。

## 3. 登录并启动监听

```bash
dcl im login slack --token "$SLACK_BOT_TOKEN" --app-token "$SLACK_APP_TOKEN"
dcl im run
```

PowerShell 登录命令：`dcl im login slack --token "$env:SLACK_BOT_TOKEN" --app-token "$env:SLACK_APP_TOKEN"`。

`login` 会先用 Bot Token 调 `auth.test`、用 App Token 调 `apps.connections.open` 获取连接地址，两者都通过才保存账号；账号名默认是「机器人名 @ 工作区名」，可用 `--name` 改。令牌前缀不对或已失效时会直接报错，不会覆盖已有账号。

`dcl im run` 约每 2 秒检查一次新账号，无需重启。

## 4. 验证收发

1. 在 Slack 左侧 **Apps** 下打开刚创建的应用，切到 **Messages** 页。Slack 会把以 `/` 开头的消息当作命令，直接发 `/help` 只会收到 Slackbot 的「not a valid command」；把命令放进 @ 机器人的消息里发送（`@DeepSeek Code /help`）即可。收到命令列表说明入站和回复都已打通，这一步不依赖模型。

   ![私信中 @ 机器人发送 /help 后收到的命令列表](../assets/im/slack/dm-help.png)

2. 再发一个普通问题，回复会先出现一条消息，并在生成过程中原地更新，最后显示完整的 Markdown 回答。

   ![私信中的 Markdown 回复：加粗小标题和两个项目符号](../assets/im/slack/dm-markdown.png)

3. 在频道里使用：先输入 `/invite @DeepSeek Code` 把应用拉进来（这是 Slack 内置命令，成功后频道里出现「DeepSeek Code was added to …」系统消息），再发 `@DeepSeek Code /help`。机器人的回复出现在该消息下的话题（thread）里；在话题里继续 @ 它会沿用同一个会话。

   ![频道消息下的话题内回复，列出 IM 指令](../assets/im/slack/channel-thread.png)

4. 需要审批的工具调用会显示 **允许一次 / 本会话全部允许 / 拒绝** 按钮，点击后继续执行。

## 能力与限制

- 普通长回答默认按 4,000 字分段，取 `settings.max_reply_chars` 和渠道上限（12,000 字）的较小值。
- 目前只收发文字，不收发文件和图片。
- 机器人只响应私信和 @ 它的消息，其他频道消息和机器人自己的消息都会忽略。

## 主动推送与断开

`ImNotify` 可以向 Slack 会话主动推送文本，`chat_id` 填频道或私信的 ID（`C…` 或 `D…`，在 Slack 中打开频道详情可以看到）：

```json
{ "action": "send", "channel": "slack", "chat_id": "频道ID", "text": "构建完成。" }
```

不再使用时断开一个账号（省略 `--account` 会移除全部 Slack 账号）：

```bash
dcl im disconnect slack --account "账号ID"
```
