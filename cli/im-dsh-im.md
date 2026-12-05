# 通过 `dsh-im` 扩展全量 14 渠道

除了 `deepseek-code` 内置的 5 个纯 Rust 渠道（微信、飞书、Lark、钉钉、Telegram），如果你还需要接入 **WhatsApp（Baileys）、Slack、Discord、QQ、Matrix、iMessage、企业微信、企业微信应用、Email** 等长尾平台，可以通过 `dsh-im` 新增的 `deepseek-code` 后端适配器直接连接 `dcd-server`。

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
