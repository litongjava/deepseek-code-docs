# 接入钉钉（DingTalk）

DeepSeek Code 内置 `dingtalk` 渠道（`crates/im/src/channels/dingtalk.rs`），支持 **企业内部机器人（Open API）** 与 **自定义群机器人 Webhook** 两种接入方式。

## 方式一：企业内部机器人（推荐，支持私聊与单发）

1. 打开 [钉钉开放平台](https://open-dev.dingtalk.com/)，创建企业内部应用并添加 **机器人** 能力。
2. 获取 **AppKey**、**AppSecret** 和 **RobotCode**。
3. 使用 `dcl im login dingtalk` 保存凭据：
   ```bash
   dcl im login dingtalk \
     --app-id dingxxxxxxxx \
     --app-secret your_app_secret \
     --robot-code dingxxxxxxxx \
     --name "钉钉机器人"
   ```
4. 运行 `dcl im` 确认配置生效。

## 方式二：自定义群机器人 Webhook（最简主动推送）

如果只需要向某个钉钉群主动推送通知（例如配合 `ImNotify` 或定时任务 `/schedule`）：

1. 在钉钉群设置中添加 **自定义机器人**，复制 Webhook URL。
2. 保存到 `deepseek-code`：
   ```bash
   dcl im login dingtalk \
     --webhook-url "https://oapi.dingtalk.com/robot/send?access_token=xxxxxxxx" \
     --name "研发通知群"
   ```

## 使用 `ImNotify` 推送消息

```json
{
  "action": "send",
  "channel": "dingtalk",
  "chat_id": "staff_user_id_or_group",
  "text": "每日巡检完成，无异常。"
}
```

- Webhook 模式下会以 Markdown 卡片格式发送到对应群；
- Open API 模式下会通过 `/v1.0/robot/oToMessages/batchSend` 发送给指定 `chat_id`（员工 `userId`）。

## 断开连接

```bash
dcl im disconnect dingtalk
```
