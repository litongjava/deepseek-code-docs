# 远程 MCP 端点

`dc-server --enable-mcp-server` 把 DeepSeek Code 的内置工具以 MCP 的形式开放给远程客户端，例如 Gemini 网页版的 Developer Mode。远程模型负责规划，工具在运行 `dc-server` 的电脑上执行：读写文件、运行命令都发生在本机工作区。远程模型消耗的是客户端一侧的额度，`dc-server` 不调用模型；只有在 `auto` 权限模式下判断某个调用是否需要确认时，会用到已配置的分类模型。

端点使用 Streamable HTTP 和 OAuth 2.1（授权码 + PKCE）。HTTPS 由前面的隧道或反向代理提供，例如 Cloudflare Tunnel。

## 启动

```bash
dc-server --enable-mcp-server --mcp-public-url https://mcp.example.com
```

`--mcp-public-url` 是客户端访问到的地址，用于 OAuth 元数据。不传时从 `X-Forwarded-Proto` 和 `Host` 请求头推断。

查看要填进客户端的 Client ID 和 Client secret：

```bash
dc-server --print-mcp-client
```

第一次运行时生成，保存在数据目录的 `mcp/server/client.json`，之后每次打印同一对。

## 用 Cloudflare Tunnel 开放到公网

`dc-server` 保持只监听本机，由 `cloudflared` 把公网 HTTPS 转发进来：

```bash
cloudflared tunnel --url http://127.0.0.1:30085
```

命令会打印一个 `https://<随机名>.trycloudflare.com` 地址，把它作为 `--mcp-public-url` 传给 `dc-server`。长期使用建议建一个命名隧道并绑定自己的域名，地址就不会每次变化。

## 在 Gemini 网页版中连接

1. 打开 Gemini 设置里的 Developer Mode，新建一个 MCP 连接。
2. MCP Server URL 填 `https://<公网地址>/api/mcp/code/gemini`。
3. 展开 Additional settings，填入 `--print-mcp-client` 打印的 Client ID 和 Client secret，点 Next。
4. 勾选风险确认，点 Connect，在 Google 的账号关联提示里点 Agree and continue。
5. 浏览器打开授权页：输入 `dc-server --print-token` 显示的访问令牌，选择开始时的工作区，点 Allow。开启了[多人账号](./accounts.md)的服务器先显示登录页，用自己的账号登录，见下文[多人服务器](#多人服务器)。
6. 回到 Gemini，确认应用名称后点 Connect。名称不能与已有应用相同。

完成后，Tool schemas 里能看到工具列表，只读工具带有 Read-only 标记。

### 使用建议

- 模型选 Auto，或切到 Task 模式。在 Deeper analysis 模型下，Gemini 有时在工具都执行成功后仍回复“没有工具权限”。
- 写文件、运行命令的工具每次会弹出确认。Allow once 只放行这一次，Always allow 之后不再询问。
- DeepSeek Code 更新后如果工具参数有变化，在 Developer Mode 的 Tool schemas 页点 Sync schema，Gemini 才会用新的参数。
- 公网地址变化后（例如 trycloudflare 的临时地址），要在 Gemini 里重新连接并授权。

## 模式

地址中 `/api/mcp/` 之后的一段是 DeepSeek Code 的模式（`dcl mode list`），工具集合跟随该模式：

- `/api/mcp/code/gemini`：默认模式，提供全部内置工具。
- `/api/mcp/pi/gemini`：只有 Bash、Read、Edit、Write。
- `/api/mcp/bash/gemini`：只有 Bash。
- 自己建的模式同样可用。

每个模式在客户端里单独建一个连接。授权时签发的令牌只能用于对应模式的地址。

## 工具

除了模式里的内置工具，端点还提供：

- `get_project_context`：当前工作区、平台、项目说明（`AGENTS.md`、`CLAUDE.md`）、权限模式、沙箱和可用工具。建议开始任务前先调用。
- `workspace_list`：列出工作区（DeepSeek Code 的项目），标出当前工作区。
- `workspace_create`：创建并信任一个工作区。`name` 必填；`path` 可以是一个或多个绝对路径，省略时为 `<第一个工作区根目录>/<name>`。目录不存在会先创建。
- `workspace_switch`：按 ID、名称或文件夹路径切换到另一个已信任的工作区。

Gemini 每次调用工具都会新建一个连接会话。当前工作区和已加载的工具按授权保存，之后的调用会接着用；服务重启后也会恢复。

需要模型或交互的工具不提供，例如子代理、`SendMessage`、`AskUserQuestion` 和计划模式。Git 通过 Bash 使用。

## 设置

端点的设置在数据目录的 `mcp/server/config.json`：

```json
{
  "permission_mode": "auto",
  "workspace_roots": ["/home/me/projects"]
}
```

- `permission_mode`：默认 `auto`，可改为 `bypass` 或其他权限模式。
- `workspace_roots`：`workspace_create` 允许使用的目录，默认是用户主目录。

`settings.json` 里的权限规则同样生效，例如 deny 规则在任何模式下都会拒绝对应调用。Bash 按沙箱设置运行，`bypass` 下沙箱仍然生效。

当前版本没有审批通道：需要用户确认的调用会直接返回拒绝说明。只读调用在 `auto` 下直接执行。

## 多人服务器

开启[多人账号](./accounts.md)时（`dc-server` 的默认设置），每个账号连接自己的 MCP 客户端：

- 授权页先要求用账号登录。从 Gemini 跳转过来时浏览器不会带上网页的登录状态，所以每次授权都会先显示登录页。展开“Use the server access token”可以改用访问令牌，代表服务器所有者；用 `--hide-key-login` 启动时不提供这个选项。
- 授权页写明工具将在哪个账号中运行。开始时的工作区只能选这个账号的工作区或其中的项目。
- 客户端的工具在这个账号中运行，使用它的项目、模型和设置，路径同样限制在它的工作区内。`workspace_create` 只能在它的工作区中创建。
- 账号被停用、修改或重置密码后，它授权过的客户端立即失效，需要重新连接并授权。
- 全服务器共用一组 Client ID 和 Client secret（`--print-mcp-client`），授权记录统一保存在服务器数据目录的 `mcp/server/grants.json`，每条记录标明所属账号。

## 安全

- 端点只接受本服务签发的 OAuth 令牌，`dc-server` 的访问令牌不能直接调用工具。访问令牌有效期 1 小时，刷新令牌 30 天，刷新时轮换。
- 数据目录只保存令牌的哈希。删除 `mcp/server/grants.json` 即撤销所有已授权的客户端。
- 只读工具可以按需放行；写文件和运行命令的工具，建议在客户端每次确认，不要一次性全部允许。
