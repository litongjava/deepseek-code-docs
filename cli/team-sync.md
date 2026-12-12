# 团队同步

团队同步让团队成员共享**团队记忆**，例如架构决定、约定、值班安排，并且可以让模型在回答时参考这些内容。数据通过一个自部署的同步服务交换。

- **只同步显式共享的内容**：只有你用 `team-sync create` 创建或导入的团队记忆会被同步，个人记忆、提供商配置和 API Key 都不会上传。
- **与账号和代理团队分开**：这不是 Claude.ai Team 的 OAuth 登录，也不用于[登录 dc-server](./server-account.md)或[让多个代理分工](./agent-teams.md)。

## 启动服务端

服务端从 `TEAM_SERVER_TOKENS` 读取 JSON 对象，键为令牌，值为团队名。每个令牌至少 16 字节，只对应一个团队。下面的单团队示例假定运维已将随机生成的长令牌安全地放入 `TEAM_SYNC_TOKEN`，仅使用英文字母和数字。不要把令牌写进仓库。

Linux / macOS：

```bash
export TEAM_SERVER_TOKENS="{\"${TEAM_SYNC_TOKEN:?}\":\"engineering\"}"
dcl --data-dir ./team-server team-sync serve
```

Windows PowerShell：

```powershell
$env:TEAM_SERVER_TOKENS = @{ ($env:TEAM_SYNC_TOKEN) = 'engineering' } | ConvertTo-Json -Compress
dcl --data-dir ./team-server team-sync serve
```

默认只绑定本机回环地址，由系统分配端口。保持终端运行，从启动输出的 `listening` 读取实际端口。要固定地址，传 `--bind "数字地址:端口"`；`--tokens-env` 可换令牌映射的环境变量名。服务端数据库在指定数据目录的 `data/team-server.sqlite3`，请妥善备份。跨机器访问时放在 HTTPS 反向代理之后。

## 客户端登录

每个成员在自己的机器上（或用各自的数据目录）登录。在客户端环境里设置本人的 `TEAM_SYNC_TOKEN`。本机测试时把下面的 `38080` 换成实际端口。只有回环地址可以使用 HTTP；地址不能含凭据、查询参数或片段。

```bash
dcl team-sync auth engineering --endpoint http://localhost:38080
dcl team-sync status
```

`auth` 先验证再保存团队、地址和凭据变量名，不保存令牌值。以后运行 `sync` 或启动同步服务的进程仍要能读取该变量。`--credential` 接受的是**环境变量名**，不要填令牌本身；`TEAM_SYNC_URL` 可代替 `--endpoint`。令牌无效或属于另一团队时会返回 HTTP 401。`status` 只显示本地配置。

## 日常使用

| 命令 | 作用 |
|---|---|
| `dcl team-sync create '标题' --content '内容' --tags a,b` | 新建一条团队记忆 |
| `dcl team-sync update ID '标题' --content '新内容'` | 修改；省略 `--tags` 保留原标签，`--tags=` 清空 |
| `dcl team-sync delete ID` | 标记删除，同步后其他成员也能收到删除记录 |
| `dcl team-sync sync` | 上传本地改动并拉取他人的改动 |
| `dcl team-sync list [--include-deleted]` | 列出团队记忆，可选包含删除记录 |

把 `ID` 换成 `list` 中的记录 ID。按 UTF-8 计算，ID 最长 128 字节、标题 4,096 字节、正文 1 MiB；最多 64 个标签，每个最长 256 字节。服务端每批最多接收 1,000 项修改。

## 冲突处理

两个成员同时修改同一条记忆时，后同步的一方会得到冲突，双方版本都会保留：

```bash
dcl team-sync conflicts
# 二选一：保留本地版本用 local；接受远端版本（包括删除）用 remote
dcl team-sync resolve ID --keep local
dcl team-sync sync
```

- 离线或超时时，本地待上传的改动不会丢失，下次同步时重试。
- 重复发送同一个修改不会重复创建记忆，也不会让版本号多加一次。

## 让模型使用团队记忆

默认不会把团队记忆发给模型。在需要的项目里开启：

```bash
dcl team-sync context --enabled true
```

授权绑定当前项目、团队和服务地址。模型可以引用未删除的记忆，例如回答“下个版本的代号是什么”。标题与正文合计每条最多取 4,000 个字符，总共最多 16,000 个字符。要关闭，运行 `dcl team-sync context --enabled false`。这不停止同步。

## 定时同步（前台进程）

间隔单位是秒，默认 60，范围 1–86,400。启动后在另一个终端查看或停止，两个终端要使用同一数据目录。

```bash
dcl services start team-sync --interval 60    # 每 60 秒同步一次，前台运行
dcl services status
dcl services stop team-sync                   # 在另一个终端停止
```

## 导入旧版团队数据

```bash
dcl team-sync import-legacy ./legacy-team --preview
dcl team-sync import-legacy ./legacy-team
```

把 `./legacy-team` 换成原来的 `.claude-code/team` 目录，目标数据目录不能放在源目录内。只读该层的 `.json` 文件，每个不超过 2 MiB。导入保留原来的 ID，源目录不会被修改，旧的 `.team_token` 不会导入。遇到 ID 冲突时整个导入回滚。
