# 通过 `dsh-im` 扩展其余渠道

除了 `deepseek-code` 内置的 7 个纯 Rust 渠道（微信、飞书、Lark、钉钉、Telegram、[Slack](./im-slack.md)、[QQ](./im-qq.md)），如果你还需要接入 **WhatsApp（Baileys）、Discord、Matrix、iMessage、企业微信、企业微信应用、Email** 等长尾平台，可以通过 `dsh-im` 新增的 `deepseek-code` 后端适配器直接连接 `dcd-server`。

## 架构原理

`dsh-im` 全部 14 个渠道共用 `HarnessClient`。我们在 `dsh-im` 中新增了 `src/backends/deepseek-code-api-proxy.mjs`，实现 `HarnessClient` 的 `apiProxy` 接缝：

- 外部通过 HTTP + SSE 对接 `dcd-server` 的 `/api/projects`、`/api/conversations/*`、`/api/providers/models`、`POST /api/chat`、`/permission`、`/answer`、`/compact`；
- 内部将 SSE 事件合成为 `HarnessReplyTracker` 所需的标准事件流与审批/问答帧；
- **零改动复用 14 个渠道**，且完全保留原有 DSH 后端。

## 1. 启动 `dcd-server`

```bash
dcd-server --port 30085 --access-token my-secret-token
```

## 2. 验证连通性

在 `dsh-im` 仓库目录下运行独立检查脚本：

```bash
node bin/dsh-im-standalone.mjs \
  --url http://127.0.0.1:30085 \
  --token my-secret-token \
  --check
```

看到 `Connected to deepseek-code at http://127.0.0.1:30085` 与工作区、模型组数量即表示连通成功。

## 3. 切换 `dsh-im` 后端为 `deepseek-code`

通过环境变量（或在插件配置中设置 `backend: 'deepseek-code'`）：

```bash
export DSH_IM_BACKEND=deepseek-code
export DCD_BASE_URL=http://127.0.0.1:30085
export DCD_AUTH_TOKEN=my-secret-token
```

## 4. 运行适配器单元测试

```bash
cd dsh-im
node --test test/deepseek-code-api-proxy.test.mjs
```

## 5. 实测：QQ 渠道（手机 QQ 扫码）

`dsh-im` 默认作为 DSH 插件运行。若只想把某个渠道接到 `dcd-server`，可以使用独立启动器 `bin/dsh-im-qq-standalone.mjs`，它扫码获取 QQ 机器人凭据后，把 QQ 消息转发给 deepseek-code。

```bash
# 1. 启动 dcd-server（只开 API 即可），并读取访问令牌
dcd-server --port 30085 --no-web
cat ~/.deepseek-code/state/server-token

# 2. 在 dsh-im 仓库安装依赖并启动 QQ 渠道
cd dsh-im
npm ci
node bin/dsh-im-qq-standalone.mjs \
  --token "$(cat ~/.deepseek-code/state/server-token)" \
  --workspace /path/to/project
```

- 首次运行会在终端打印二维码，用**手机 QQ 扫码**即可创建并绑定机器人；凭据保存在 `~/.dsh-im-standalone/qq-credentials.json`，之后无需再扫码。加 `--reset` 可重新绑定。
- 日志出现 `QQ runtime ready: true` 后，在手机 QQ 里给机器人发消息，回复来自 deepseek-code。
- `--workspace` 指定会话所属的项目目录；若 deepseek-code 里还没有对应项目，适配器会自动创建。

### 适配器与 dcd-server 的 API 约定

| 操作 | 接口 |
| --- | --- |
| 列出 / 创建项目 | `GET/POST /api/projects`（创建时目录通过 `folders: [path]` 传入） |
| 创建会话 | `POST /api/projects/{id}/conversations` |
| 发送消息 | `POST /api/chat`（SSE；`model` 必填） |

Code 模式的会话必须属于某个项目，直接 `POST /api/conversations` 创建的会话在发送消息时会返回 `Select a project before sending messages in Code mode`，`dsh-im` 会显示为 `INTERNAL_UNKNOWN`。排查时设置 `DSH_IM_DEBUG=1` 可打印适配器收到的事件流。

## 6. 排障

- 用 `curl` 访问本机 `dcd-server` 时，如果环境配置了 `http_proxy`，请求会被代理转走而卡住，需加 `--noproxy '*'`（Node 的 `fetch` 不受影响）。
- QQ 渠道的自动化测试：`cd dsh-im && npm ci && node --test test/channels/qq/*.test.mjs`。
