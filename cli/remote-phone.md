# 用手机远程使用 dcl（ds-harness-remote）

配置完成后，你可以在手机上给家里或公司的电脑派活：发一句话，电脑上的 dcl 去读代码、跑命令、改文件，手机上实时看到过程，需要确认的操作在手机上点“允许”或“拒绝”。电脑不需要公网 IP，也不需要在路由器上开端口。

这项功能借助第三方开源项目 [ds-harness-remote](https://github.com/liguobao/ds-harness-remote)（下文简称 Remote）实现，它不是 DeepSeek Code 的一部分。

## 它是怎么工作的

整个链路有三方：

- **你的电脑（主机）**：运行 Remote 的主机程序，由它在需要时启动 dcl。命令和文件修改都发生在这台电脑上。
- **Remote 服务器**：默认是 Remote 作者提供的 `dsh.r2049.cn`，负责登录账号、让手机找到你的电脑。手机和电脑之间的内容是端到端加密的，服务器读不到你的对话和代码。
- **你的手机**：安装 Remote 的 Android 客户端，用同一个账号登录。

Remote 原本是给 OpenAI Codex 用的，它会执行 `codex app-server` 来驱动 Codex。dcl 提供了一个兼容的 [`dcl app-server`](./app-server.md)，所以只要告诉 Remote“把 codex 换成 dcl”，手机上看到和操作的就是 dcl。

## 准备

- 一台保持开机的电脑，Linux 或 macOS。Windows 没有验证过。
- 这台电脑上已经[安装 dcl](./install.md)，并且[配置好模型](./first-run.md)，能在终端里正常对话。
- 一部 Android 手机。
- 一个 Remote 账号：打开 [dsh.r2049.cn](https://dsh.r2049.cn)，用知乎、GitHub 或 Google 登录即可。

## 第 1 步：确认 dcl 能用

在电脑的终端里依次运行：

```bash
dcl -p "你好，回复一句话即可"
dcl app-server --help
which dcl
```

- 第一条应该得到模型的回复。如果没有，先按[首次启动](./first-run.md)配置模型。
- 第二条应该显示 `Serve the Codex app-server protocol ...`。如果提示没有这个命令，说明 dcl 版本太旧，请更新。
- 第三条显示 dcl 的完整路径，例如 `/usr/local/bin/dcl`，记下来，第 3 步要用。

## 第 2 步：在电脑上安装 Remote 主机

按 Remote 官方的[安装指南](https://github.com/liguobao/ds-harness-remote/blob/main/docs/installation.zh.md)操作，这里概括要点。

**Linux**：登录 [dsh.r2049.cn](https://dsh.r2049.cn) 后，在网页上获取“一键安装”的一次性授权码，然后在终端运行网页给出的安装命令。安装脚本会：

- 安装 Remote 主机，并用授权码把这台电脑绑定到你的账号；
- 注册一个开机自动启动的系统服务 `ds-harness-remote-web`。

注意：Linux 的安装脚本要求 root 权限，主机服务以 root 身份运行。这意味着由它启动的 dcl 也以 root 身份运行，读取的是 root 用户的 dcl 配置，而不是你平时用户的配置。所以还要以 root 身份配置一次模型：

```bash
sudo -H dcl -p "你好，回复一句话即可"
```

如果出现首次启动引导，按提示选择提供商、填写 API Key；能得到回复就说明配置好了。

**macOS**：先安装 DeepSeek Harness 桌面版（或命令行版 `dsh`），再运行官方安装命令，或在桌面版的 **扩展 / 插件管理** 中从 npm 安装 `ds-harness-remote`。安装后在桌面版侧边栏的 **Remote** 入口登录同一个账号。

装好后，在手机或网页 [dsh.r2049.cn](https://dsh.r2049.cn) 上能看到这台电脑显示为在线，就可以进行下一步。

## 第 3 步：让 Remote 使用 dcl

Remote 的设置界面里不能修改 Codex 的启动程序，需要编辑一个配置文件。

1. 找到配置文件。它在 Remote 主机的配置目录 `profiles/<配置名>/cordis.patch.yml`：
   - Linux 一键安装：`/root/.dsh/profiles/web/cordis.patch.yml`。
   - 自己以普通用户运行 `dsh --profile web` 时：`~/.dsh/profiles/web/cordis.patch.yml`。
   - macOS 桌面版：配置名为 `desktop`，一般是 `~/.dsh/profiles/desktop/cordis.patch.yml`（这个位置尚未在 macOS 上实测）。不确定时运行 `ls ~/.dsh/profiles` 查看有哪些配置名。

2. 用文本编辑器打开它（Linux 一键安装的文件属于 root，例如 `sudo nano /root/.dsh/profiles/web/cordis.patch.yml`），在末尾加上下面这段。把 `binary` 后面的路径换成第 1 步 `which dcl` 显示的路径：

   ```yaml
   - id: ds-harness-remote
     config:
       enabled: true
       role: host
       serverUrl: https://dsh.r2049.cn
       codex:
         enabled: true
         binary: /usr/local/bin/dcl
   ```

   - 每行开头的空格要保持原样，YAML 靠缩进区分层级，不能用 Tab。
   - 文件里以 `#` 开头的是说明文字，可以保留。如果文件里已经有一段 `- id: ds-harness-remote`，不要再加第二段，而是在原来那段里修改或补上 `codex` 这几行。
   - 这一段会整体替换 Remote 插件的设置，所以 `enabled`、`role`、`serverUrl` 也要写上。如果你用的是自己搭建的 Remote 服务器，把 `serverUrl` 换成你的服务器地址。

3. 重启 Remote 主机，让配置生效：
   - Linux 一键安装：`sudo systemctl restart ds-harness-remote-web.service`
   - 自己运行的 `dsh`：先退出，再重新运行。
   - macOS 桌面版：完全退出桌面版后重新打开。

## 第 4 步：在手机上使用

1. 从 Remote 的 [GitHub Releases](https://github.com/liguobao/ds-harness-remote/releases/latest) 下载最新的 Android 安装包（APK），安装到手机上。
2. 打开 App，用和电脑相同的账号登录。
3. 在主机列表中选择你的电脑，它应该显示为在线。
4. 选择 CodeX 类型的工作区，或者新建一个：工作区就是 dcl 干活的目录，例如电脑上的某个项目文件夹。
5. 新建会话，发一句话试试：

   ```text
   用Bash工具执行 echo hi，然后简短回复
   ```

   第一条消息需要等几秒：电脑要先启动 dcl。之后同一个会话里的消息会快很多。

看到命令卡片和回复，就说明全部配置成功了。

## 日常使用

- **确认操作**：默认的审批模式下，dcl 和在电脑上的[自动模式](./auto-mode.md)一样，普通的读写文件和命令直接执行，只有危险命令、修改 `.git` 等受保护位置、访问本机或内网地址时，手机上才弹出请求。没有配置自动模式分类器时，第一次访问某个网站也会询问。
  - 点“允许”只放行这一次；选“本会话允许”后，同一个网站或同一条简单命令在这个会话里不再询问（带管道、重定向等的复杂命令每次都会询问）。修改文件的请求每次都会询问，因为它们通常涉及 `.git` 这类受保护的位置。
  - 也可以在会话里把审批模式改为不需要确认，这时 dcl 会直接执行，请只在你信任的项目里这样做。
- **中途停止**：点停止按钮，当前这一轮马上结束，你发的消息会保留，之后可以接着在同一个会话里说话。
- **选模型**：手机上的模型列表来自电脑上 dcl 已经配置好的模型，名称形如 `deepseek::deepseek-flash`。要增加模型，在电脑上用 `dcl config` 配置。
- **在电脑上接着做**：手机上的每个会话都是一个普通的 dcl 会话，回到电脑前可以用 `dcl --resume` 或 Desktop 打开继续。反过来，电脑上的旧会话也会出现在手机的会话列表里。
- **耗电和资源**：每个最近用过的会话在电脑上对应一个 dcl 进程，闲置 10 分钟后自动退出。

## 常见问题

**手机上看不到电脑，或者电脑显示离线**

- 确认电脑开着、能上网，Remote 主机在运行。Linux 一键安装可用 `sudo systemctl status ds-harness-remote-web.service` 查看，状态应为 `active (running)`。
- 确认手机和电脑登录的是同一个账号。

**能看到电脑，但发消息后一直没有回复**

- 多数情况是主机启动的 dcl 没有配置好模型。Linux 一键安装时，用 `sudo -H dcl -p "你好"` 检查 root 用户下 dcl 能否回复，见第 2 步。
- 检查第 3 步的 `binary` 路径是否正确：在终端运行这个路径加 `app-server --help`，应该有输出。
- 改完配置后是否重启了 Remote 主机。

**回复里显示的是 Codex 而不是 dcl**

只是名字沿用了 Codex。只要第 3 步的配置生效，实际干活的就是 dcl。可以问一句“你是谁”，或在电脑上用 `dcl --resume` 找到这个会话来确认。

**会不会不安全？**

- 能登录你 Remote 账号的人，都可以在你的电脑上让 dcl 执行命令。请保管好账号，不再使用的手机或电脑上记得退出登录。
- Linux 一键安装时主机以 root 运行，dcl 也有 root 权限。dcl 的[沙箱](./sandbox.md)默认限制命令能写的目录，可以进一步限制能访问的网站。
- 对话内容在手机和电脑之间加密传输，Remote 服务器读不到。

**不想再用了**

- 只想停用 dcl：把第 3 步那段里 `codex:` 下面的 `enabled: true` 改为 `enabled: false`，然后重启 Remote 主机。
- 完全卸载 Remote：按官方[停用和卸载](https://github.com/liguobao/ds-harness-remote/blob/main/docs/installation.zh.md#停用和卸载)说明操作。电脑上的 dcl 和会话记录不受影响。

## 了解更多

- [Codex 协议服务（dcl app-server）](./app-server.md)：dcl 这一侧支持的功能和技术细节。
- [远程控制](./remote-control.md)：dcl 自带的另一种远程方式，用于从另一台设备接管终端里正在进行的会话。
- [ds-harness-remote 项目](https://github.com/liguobao/ds-harness-remote)：Remote 的功能、网络原理和问题反馈。
