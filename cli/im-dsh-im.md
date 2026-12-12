# 通过 `dsh-im` 扩展其余渠道

内置渠道已经支持[微信、飞书、Lark、钉钉、Telegram、Slack 和 QQ](./im.md)。需要 WhatsApp（Baileys）、Discord、Matrix、iMessage、企业微信、企业微信应用或 Email 时，可以使用外部 `dsh-im` 的 `deepseek-code` 后端。它保留原有 DSH 后端，通过 HTTP 和 SSE（服务器发送事件）连接 `dc-server`，转发消息、审批和问答。

下面的脚本和环境变量属于外部项目，不随 `dcl` 安装。先确认所用的 `dsh-im` 版本包含对应的独立启动器和后端。只用 QQ 建议直接[扫码登录内置渠道](./im-qq.md)。

## 1. 启动本机服务器

在第一个终端启动[独立服务器](../desktop/guide/web-and-mobile.md)。只用 API 时可以不提供网页：

```bash
dc-server --port 30085 --no-web
```

默认仅监听本机。访问令牌代表[服务器所有者](../desktop/guide/accounts.md#访问令牌)，不要交给不可信的程序或用户。下文在同一数据目录配置下获取令牌，不把它写进命令历史；传入脚本时仍可能出现在进程参数中。若使用自定义令牌文件，启动和读取时都要传同一个 `--token-file`。

## 2. 验证连通性并选择后端

在第二个终端进入已核实来源的 `dsh-im` 仓库根目录，安装依赖，设置环境变量并检查连接。

Linux / macOS：

```bash
npm ci
export DSH_IM_BACKEND=deepseek-code
export DCD_BASE_URL=http://localhost:30085
export DCD_AUTH_TOKEN="$(dc-server --print-token)"
node bin/dsh-im-standalone.mjs --url "$DCD_BASE_URL" --token "$DCD_AUTH_TOKEN" --check
```

Windows PowerShell：

```powershell
npm ci
$env:DSH_IM_BACKEND = "deepseek-code"
$env:DCD_BASE_URL = "http://localhost:30085"
$env:DCD_AUTH_TOKEN = (dc-server --print-token)
node bin/dsh-im-standalone.mjs --url $env:DCD_BASE_URL --token $env:DCD_AUTH_TOKEN --check
```

看到连接成功提示、工作区与模型组数量后，在这个终端运行插件。也可在插件配置中设置 `backend: 'deepseek-code'`。`--check` 只检查服务器连接，不测试平台收发。

## 3. 可选：独立启动 QQ 渠道

不通过 DSH 插件运行时，可使用独立启动器。不要同时让内置渠道监听同一个机器人。

```bash
node bin/dsh-im-qq-standalone.mjs --token "$DCD_AUTH_TOKEN" --workspace /path/to/project
```

```powershell
node bin/dsh-im-qq-standalone.mjs --token $env:DCD_AUTH_TOKEN --workspace "D:\projects\demo"
```

首次运行用手机 QQ 扫码。启动器把凭据保存在自己的 `.dsh-im-standalone/qq-credentials.json`，与内置渠道分开；`--reset` 可重新绑定。看到 `QQ runtime ready: true` 后，发消息验证回复。`--workspace` 指定会话的项目目录，适配器会尝试创建缺少的项目。

## 4. 核对接口与排障

1. 用 `GET /api/projects` 查项目，需要创建时向 `POST /api/projects` 传 `folders: [path]`。用 `POST /api/projects/{id}/conversations` 创建项目会话。
2. 用 `GET /api/providers/models` 查模型。`POST /api/chat` 使用 SSE，需传 `conversation_id`、`messages` 和 `model`。Code 模式下会话必须属于项目；若看到 `Select a project before sending messages in Code mode` 或适配器报 `INTERNAL_UNKNOWN`，先检查项目归属。
3. 审批、问答与压缩分别用 `POST /api/conversations/{id}/permission`、`/api/conversations/{id}/answer` 和 `/api/conversations/{id}/compact`。

本机请求被代理转走时，给 `curl` 加 `--noproxy localhost`。外部适配器可用 `DSH_IM_DEBUG=1` 查看事件流，勿公开凭据或会话内容。要检查适配器和 QQ 渠道，在同一仓库根目录运行：

```bash
node --test test/deepseek-code-api-proxy.test.mjs
node --test test/channels/qq/*.test.mjs
```
