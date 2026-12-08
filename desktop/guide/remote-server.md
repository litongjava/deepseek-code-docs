# 自建远程中继服务（Cloudflare Workers）

通过独立仓库 [`io-nexus/deepseek-remote-server`](https://github.com/io-nexus/deepseek-remote-server)，可以在 **Cloudflare Workers + Durable Objects** 上零 VPS 部署一套自己的 `ds-harness-remote` 协议中继服务器，实现跨局域网、端到端 **Noise IK** 加密远程连接 `dcd-server` / `ds-go` / `ds-harness`。

## 架构概览

- **无服务器、免费额度够用**：使用 Cloudflare Workers + Durable Objects（SQLite 存储）+ WebSocket Hibernation API。
- **端到端加密**：客户端与主机之间使用 `Noise_IK_25519_ChaChaPoly_SHA256` 握手与加密，中继服务器无法解密任何业务消息或代码内容。
- **传输策略**：默认配置 `stun:stun.cloudflare.com:3478`（支持 WebRTC P2P 公网打洞），遇严格对称 NAT 时自动回落到 **Noise 加密 WebSocket Relay**；也支持按需接入 **Cloudflare Realtime TURN Server**（每月 1 TB 免费流量）。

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

### 1. 使用 `dcd-server` 连接

`dcd-server` 已集成 `deepseek-code-remote-host`，可通过命令行参数或 `DS_REMOTE_*` 环境变量注册到自建中继：

```bash
dcd-server \
  --host 127.0.0.1 \
  --port 30085 \
  --remote-server https://deepseek-remote-server.deepseek-code.app \
  --remote-email "owner@example.com" \
  --remote-password "<你的 DS_SERVER_PASSWORD>" \
  --remote-name "my-dcd-server"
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
