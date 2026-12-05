# 接入飞书（Feishu）与 Lark

DeepSeek Code 内置 `feishu`（国内版 `open.feishu.cn`）与 `lark`（国际版 `open.larksuite.com`）两个独立渠道，共用同一套开放平台协议实现（`crates/im/src/channels/feishu.rs`），支持交互卡片、原生审批按钮与卡片原地更新。

## 1. 在飞书 / Lark 开放平台创建应用

## 1.1 在Lark 开放平台创建应用
1. 打开 [Lark Developer](https://open.larksuite.com/),打开"Developer Console",点击"创建企业自建应用"。

   ![Developer Console 应用列表](../assets/im/lark/bot/01.png)

2. 在 **应用能力** 中启用 **机器人**。
3. 在 **权限管理** 中开通以下权限并发布版本：
   - `im:message` / `im:message:send_as_bot`（收发消息）
   - `im:message.p2p_msg:readonly`（接收单聊消息）
   - `im:message.group_at_msg:readonly`（接收群聊 @ 机器人消息）

   ![权限管理中开通消息收发权限](../assets/im/lark/bot/02.png)

4. 记录应用的 **App ID**（`cli_...`）与 **App Secret**。

   ![凭证与基础信息中的 App ID 与 App Secret](../assets/im/lark/bot/03.png)

5. 点击"创建版本"

   ![版本管理与发布：填写版本号与更新说明](../assets/im/lark/bot/04.png)

6. 点击"申请线上发布"

   ![确认提交发布申请](../assets/im/lark/bot/05.png)

7. 在 **事件与回调** 中选择 **使用长连接接收事件**，保存后可点击 **验证** 检查连接状态。

   ![事件与回调：使用长连接接收事件](../assets/im/lark/bot/06.png)

## 1.2 在飞书开放平台创建应用
1. 打开 [飞书开放平台](https://open.feishu.cn/)

## 2. 配置账号

```bash
# 接入国内飞书
dcl im login feishu --app-id cli_xxxxxxxx --app-secret your_app_secret --name "研发飞书"

# 接入国际 Lark
dcl im login lark --app-id cli_xxxxxxxx --app-secret your_app_secret --name "Global Lark"

# 查看状态
dcl im
```

## 3. 接收事件与主动推送

- **启动监听**：运行 `dcl im run` 或启动 `dcd` / `dcd-server` 后，渠道启动时会自动请求并缓存 `tenant_access_token`。
- **Webhook 回调入口**（Desktop / `dcd-server`）：
  - 飞书：`POST http://<host>:<port>/api/im/webhook/feishu`
  - Lark：`POST http://<host>:<port>/api/im/webhook/lark`
- **主动推送（`ImNotify`）**：配置完成后，任意 `deepseek-code` 会话可直接通过 `ImNotify` 向指定 `chat_id` 推送消息：
  ```json
  {
    "action": "send",
    "channel": "feishu",
    "chat_id": "oc_xxxxxxxx",
    "text": "CI 构建完成，全部测试通过。"
  }
  ```

## 4. 能力与特性

- **流式输出**：支持卡片原地 Patch（`StreamMode::CardPatch`）。
- **工具审批**：发送带原生 **允许一次 / 本会话全部允许 / 拒绝** 按钮的交互卡片（`ButtonMode::NativeCallback`）。
- **长文本上限**：单条消息支持最高 30,000 字。

## 5. 断开连接

```bash
dcl im disconnect feishu
dcl im disconnect lark
```
