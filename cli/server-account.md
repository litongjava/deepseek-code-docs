# 登录服务器账号

`dcl` 默认在本机运行。团队部署了 `dc-server` 并开启[多人账号](../desktop/guide/accounts.md)时，可以在终端登录自己的账号，和服务器上的同一份会话、模型和设置对话。命令、文件读写和模型调用都在服务器上进行。

不登录时 `dcl` 的一切行为不变。

## 登录

```bash
dcl server login https://dc.example.com
```

按提示输入用户名和密码，密码不回显。也可以直接给出用户名：

```bash
dcl server login dc.example.com -u alice
```

地址不写协议时使用 HTTPS；`localhost` 和 `127.*` 使用 HTTP。

在脚本中登录时，用 `--password-stdin` 从标准输入读取密码，或设置环境变量 `DCL_SERVER_PASSWORD`：

```bash
printf '%s\n' "$PASSWORD" | dcl server login dc.example.com -u alice --password-stdin
```

登录信息保存在数据目录的 `config/server-login.json`，只有当前用户可读。它只保存登录凭据，不保存密码。

## 对话

发送一条消息，回复输出到标准输出：

```bash
dcl server chat "总结一下 workspace 里的 README"
```

不带消息时逐行读取输入，每行发送一次，`/exit` 或 Ctrl+D 退出：

```bash
dcl server chat
```

开始时会打印会话 ID。用 `--conversation` 继续之前的会话，网页上开始的会话也可以：

```bash
dcl server chat --conversation 51d1d77d-3a4a-4974-93ab-166e4ed5a0be "继续"
```

模型默认使用会话已选的模型，新会话使用账号在服务器上的第一个可用模型。用 `--chat-model` 指定，格式为“供应商 ID::模型 ID”：

```bash
dcl server chat --chat-model 'deepseek::deepseek-chat' "你好"
```

账号在服务器上还没有模型时，先在网页的“设置 → 模型”中添加供应商。

工具调用显示为 `● 工具名`。工具需要确认时，终端询问是否允许：`y` 允许一次，`a` 本会话内允许，直接回车拒绝。没有终端（例如输入来自管道）时自动拒绝。权限模式沿用账号在网页“工具权限”中的设置，需要少确认时在网页上调整。

## 查看和退出

```bash
dcl server status     # 当前登录的服务器和账号
dcl server logout     # 在服务器上退出，并删除本机保存的登录
```

登录 30 天内有效，使用期间自动续期。密码被修改或重置后，命令提示重新运行 `dcl server login`。
