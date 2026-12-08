# 自建远程中继服务（Cloudflare Workers）

通过独立仓库 [`io-nexus/deepseek-remote-server`](https://github.com/io-nexus/deepseek-remote-server)，可以在 **Cloudflare Workers + Durable Objects** 上零 VPS 部署一套自己的 `ds-harness-remote` 协议中继服务器，实现跨局域网、端到端 **Noise IK** 加密远程连接 `dc-server` / `ds-go` / `ds-harness`。

## 架构概览

- **无服务器、零运维**：使用 Cloudflare Workers + Durable Objects（SQLite 存储）+ WebSocket Hibernation API；活跃连接与会话均已持久化到 DO Storage，休眠唤醒不丢连接。
- **端到端加密**：客户端与主机之间使用 `Noise_IK_25519_ChaChaPoly_SHA256` 握手与加密，中继服务器无法解密任何业务消息或代码内容。
- **传输策略**：默认配置 `stun:stun.cloudflare.com:3478`（支持 WebRTC P2P 公网打洞），遇严格对称 NAT 时自动回落到 **Noise 加密 WebSocket Relay**；也支持按需接入 **Cloudflare Realtime TURN Server**（每月 1 TB 免费流量）。

## 适用场景与选型建议

| 维度 | Cloudflare Workers + DO | 自建 VPS（常驻中继进程） |
| :--- | :--- | :--- |
| **运维成本** | 极低（免 VPS、免证书、Git 自动部署） | 需准备 VPS + Nginx/Caddy 反代 HTTPS |
| **国内网络延迟** | 偏高（免费版通常绕新加坡/美西，走 WS Relay 来回约 150–300ms，晚高峰可能抖动） | 极低（国内/香港/日本节点直连 20–60ms） |
| **计费与配额** | 按请求/消息帧计次（免费版 10 万次/天，高频流式输出较快消耗配额） | 按带宽计费，不限消息帧次数 |
| **适用场景** | 个人轻度使用、海外网络、或配合 WebRTC P2P / TURN（DO 只做信令） | 国内主力日常使用、团队多人协作、长时间高频流式对话 |

> 协议完全通用：`dc-server`、`ds-go` 与手机端只依赖标准 `https://<你的域名>` 接口，日后可在 Cloudflare Workers 与自建 VPS 之间无缝切换。

---

## 一、通过 Cloudflare 控制台一键部署（推荐）

1. 在 Cloudflare 控制台进入 **Workers & Pages → Create → Import a repository**，选择仓库 `io-nexus/deepseek-remote-server`。
2. 构建与部署配置保持默认：
   - **Build command**：留空（或填 `npm run typecheck`）
   - **Deploy command**：`npx wrangler deploy`
   - **Root directory**：`/`
3. 进入 Worker 的 **Settings → Variables and Secrets**，配置以下变量：

| 名称 | 类型 | 必填 | 说明 |
| :--- | :--- | :---: | :--- |
| `DS_SERVER_ACCOUNT` | Text | 是 | 登录账号邮箱（例如 `owner@example.com`） |
| `DS_SERVER_PASSWORD` | Secret | 是 | 登录密码（建议 12 位以上） |
| `DS_SERVER_STUN_URLS` | Text | 否 | 默认 `stun:stun.cloudflare.com:3478` |
| `CF_TURN_KEY_ID` | Text | 否 | Cloudflare **Realtime → TURN Server** 的 TURN Token ID |
| `CF_TURN_API_TOKEN` | Secret | 否 | Cloudflare **Realtime → TURN Server** 的 API Token |
| `DS_SERVER_TURN_URLS` | Text | 否 | 自建 `coturn` 地址（可选） |
| `DS_SERVER_TURN_SECRET` | Secret | 否 | 自建 `coturn` 共享密钥（可选） |

> **注意**：`DS_SERVER_PASSWORD` 必须选 **Secret** 类型；仓库内 `wrangler.toml` 已启用 `keep_vars = true`，后续 Git 自动部署不会覆盖你在控制台配置的环境变量。如果登录接口返回 `503 {"error":"SERVER_NOT_CONFIGURED"}`，请检查上述两项是否已保存并重新部署。

4. （可选）在 **Settings → Domains & Routes** 绑定自定义域名，例如 `deepseek-remote-server.deepseek-code.app`。
5. 部署完成后验证健康检查接口：

```bash
curl https://deepseek-remote-server.deepseek-code.app/health
```

返回以下 JSON 即表示部署成功：

```json
{"status":"ok","runtime":"cloudflare-workers"}
```

---

## 二、通过本地 `wrangler` CLI 部署

```bash
git clone git@github.com:io-nexus/deepseek-remote-server.git
cd deepseek-remote-server
npm install
npx wrangler login
# 编辑 wrangler.toml 中的 DS_SERVER_ACCOUNT
npx wrangler secret put DS_SERVER_PASSWORD
npm run deploy
```

---

## 三、将本机 / 服务器连接到 `deepseek-remote-server`

### 1. 使用 `dc-server` 连接

`dc-server` 已集成 `deepseek-code-remote-host`，可通过命令行参数或 `DS_REMOTE_*` 环境变量注册到自建中继：

```bash
dc-server \
  --host 127.0.0.1 \
  --port 30085 \
  --remote-server https://deepseek-remote-server.deepseek-code.app \
  --remote-email "owner@example.com" \
  --remote-password "<你的 DS_SERVER_PASSWORD>" \
  --remote-name "my-dc-server"
```

### 2. 使用 `ds-go` 连接（适配手机端 DS Go Flutter App）

如果你希望从手机端 **DS Go** 完整远程控制本机或 Linux 服务器（支持 `dsh_client` 线协议、流式工具执行、文件浏览与模型切换），使用 `ds-go` 启动：

```bash
ds-go \
  --host 127.0.0.1 \
  --port 3096 \
  --no-open \
  --cwd ~/code \
  --remote-server https://deepseek-remote-server.deepseek-code.app \
  --remote-email "owner@example.com" \
  --remote-password "<你的 DS_SERVER_PASSWORD>" \
  --remote-name "mac-deepseek-code"
```

启动后终端会打印本机 X25519 指纹（如 `D4D8 181A 54C8`）与 `online on https://deepseek-remote-server.deepseek-code.app`。

---

## 四、在手机端 DS Go 登录并连接

1. 打开 **DS Go → 侧边栏 → 切换主机 → 管理远程主机 → 自建服务器 · 邮箱登录**。
2. 填写：
   - **服务器地址**：`https://deepseek-remote-server.deepseek-code.app`
   - **邮箱**：`DS_SERVER_ACCOUNT`
   - **密码**：`DS_SERVER_PASSWORD`
3. 登录后在 **DS Remote** 列表点击对应主机，核对首次连接的 12 位指纹并点击 **信任并连接**，即可通过端到端 Noise IK 加密通道跨网远程操控。

---

## 五、常见部署坑与排查

1. **登录接口返回 `HTTP 503 {"error":"SERVER_NOT_CONFIGURED"}`**
   - **原因**：未配置 `DS_SERVER_PASSWORD`，或将其配为 Plaintext 变量后在 Git 自动部署（`npx wrangler deploy`）时被覆盖清空。
   - **解决**：确保仓库内 `wrangler.toml` 已开启 `keep_vars = true`，并在 Cloudflare Worker 的 **Settings → Variables and Secrets** 中将 `DS_SERVER_ACCOUNT` 设为 **Text**、`DS_SERVER_PASSWORD` 设为 **Secret** 后保存部署。
   - **验证**：执行 `curl -i -X POST https://<你的域名>/api/v1/auth/login -H 'content-type: application/json' -d '{}'`，返回 `401 {"error":"AUTH_INVALID"}` 即表示服务端变量已生效（不再是 `503`）。

2. **Cloudflare 控制台添加变量报错 `Another variable with this name already exists in this worker`**
   - **原因**：`wrangler.toml` 的 `[vars]` 段落里已经声明了同名占位符，Cloudflare 不允许在控制台重复添加同名变量/Secret。
   - **解决**：从 `wrangler.toml` 的 `[vars]` 中删除该占位符并重新推送后，再在控制台添加。

3. **手机端登录成功，但远程主机列表为空**
   - **原因**：`GET /api/v1/devices` 返回的设备描述缺少 `membershipId` 字段，手机端 `dsh_remote` 客户端会将其过滤掉。
   - **解决**：确认 `deepseek-remote-server` 已更新到包含 `membershipId` 的最新版本（`src/hub.ts`），并在主机端确认日志出现 `online on https://...`。

4. **连上后空闲约 10 秒就报 `CONNECTION_NOT_FOUND` 或频繁断开**
   - **原因**：Cloudflare Durable Objects 的 WebSocket Hibernation 在空闲约 10 秒后会休眠并清空 JS 内存中的 `Map`。如果活跃连接表 `links` 或会话 `sessions` 只存在内存里，休眠唤醒后转发下一帧就会报 `CONNECTION_NOT_FOUND`。
   - **解决**：更新 `deepseek-remote-server` 到最新版本（已将 `links` 与 `sessions` 持久化到 `ctx.storage`）。

5. **服务端重新部署后，主机端没有断连提示或一直 2 秒死循环重连**
   - **原因**：早期版本未启用定期 `ping` 心跳，且未处理服务端 `error` / `Close(4001)` 帧，导致旧 `access_token` 失效后未自动重新登录。
   - **解决**：更新 `dc-server` / `ds-go`（包含新版 `deepseek-code-remote-host`），支持 25 秒心跳检测、详细断连原因日志与 `4001` 自动清凭证重登。
