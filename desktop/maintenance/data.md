# 数据备份、升级与迁移

数据不全在同一个文件中。区分会话数据库、知识库、前端偏好、凭据与项目文件。

## 数据位置

先确认哪台机器运行引擎，再找数据目录。不要只备份客户端或单个数据库。

- **本机 Desktop**：启动日志的 `Data dir:` 显示实际目录。默认与 dcl 共用；环境变量 `DEEPSEEK_CODE_DATA_DIR` 可改变位置，dcl 还可单独指定 `--data-dir`。见[位置和覆盖方式](/cli/data-directory#位置和覆盖方式)。
- **连接服务器**：会话在服务器。所有者使用服务器数据目录，用户名登录的账号有独立的 `accounts/<账号 ID>/` 和 `workspace/`。整机备份还要包含 `accounts/users.db`，见[账号数据](../guide/accounts.md#数据保存在哪里)。
- **Android 本机运行**：使用应用私有数据目录，不是电脑上的同名目录。卸载或清除数据前先保留需要的资料，见[Android 使用说明](/android/usage)。

布局版本为 2，`layout.json` 记录迁移状态。`global.db` 保存会话清单、项目和共享设置，消息保存在各自的 `data/sessions/<storage_key>/session.db`。共享附件可能在 `data/global-blobs/`；本机选取的附件也可能只登记原路径。知识库在 `data/knowledge/`，项目记忆在 `data/memory/`，用户画像在根目录的 `memory/profile/`。配置、技能、MCP、后台任务、锁、缓存和托管资源的详细位置见[目录清单](/cli/data-directory#目录里有什么)。

`config/settings.json` 可配置钩子，不要直接采用来源不明的配置。模型修改受保护的配置文件可能需要审批。`data/workspaces/` 存放会话工作区，不是设置目录。

偏好和部分兼容配置在 localStorage，WebView 与浏览器彼此独立。安全存储凭据不能假定通过复制数据库迁移。

## 备份步骤

1. 记录版本、运行模式、数据目录、供应商地址与模型 ID。计划恢复测试前，先检查并暂停可能对外发送消息或执行命令的[定时任务](../advanced/tasks.md#修改时间、暂停或删除)。
2. 结束任务，退出共用数据目录的 Desktop、dcl、`dc-server` 和后台 Worker。仅关浏览器不够。
3. 复制**整个数据目录**，包括根目录的文件和子目录、各 SQLite 库及已有的 `-wal`、`-shm`、`-journal` 配套文件。不要只复制 `global.db`，也不要在实例运行中删除 `state/locks/`。
4. 另存项目源目录、按路径引用的附件、外部服务数据，以及设在目录外的[团队记忆](../../cli/memory.md#索引位置与可见范围)（`memory.team_dir`）。备份可能含凭据、连接配置和未脱敏的请求正文，请限制访问并加密保管。
5. 保留原备份，用副本在隔离目录验证恢复。核对会话清单和正文、附件、知识条目、项目路径和账号工作区。确认无误后再恢复定时任务。

只需要一段历史时，在执行端用同一数据目录的 dcl 导出。把 `SESSION_ID` 换成标题菜单里复制的会话 ID，选择未占用的输出文件名：

```sh
dcl sessions export SESSION_ID --output session.jsonl
```

这不是整机备份。外部附件仍需另存。快照内容和完整性校验见[导出一个会话](/cli/data-directory#导出一个会话)。

## 更新

备份后查看维护者的版本说明，再安装或构建新版本。启动后验证会话、供应商、项目与关键扩展。

从共享数据库升级到分库版本时，旧 `deepseek_code.db` 不会自动导入。会话列表为空不代表旧历史已删除，先核对数据目录和登录身份，再看[旧库查阅方式](/cli/data-directory#升级与备份)。

已有分库会在打开时升级。当前 `global.db` 的结构版本为 22，`session.db` 为 17，与目录布局版本不同。旧会话的请求轨迹会按请求拆行，见[请求轨迹表拆分](/cli/data-directory#请求轨迹表拆分-deepseek-code-message-trajectory-requests)。不要用旧程序直接覆盖已升级的库。

## 布局迁移

首次打开旧布局时会自动迁移，生成 `layout.json` 和 `README.md`。`state` 从 `migrating` 变为 `ready` 才算完成。若中断，退出所有共用目录的实例再启动，程序会继续迁移。

出现 `Layout conflict`、未知根目录条目或版本过高，按[布局迁移与诊断](/cli/data-directory#布局迁移)处理。不要删除 `layout.json` 或整个目录。数据库被占用另见 [database is locked](/cli/troubleshooting#database-is-locked)。

如果旧版上传文件、App Studio 项目或记忆保存在系统本地数据目录的 `claude-desktop/` 下，不要指望数据根目录的布局迁移会搬入这些外部文件。先备份，再核对 `data/` 下的对应目录，手动复制需要的内容，避免覆盖同名数据。

## 迁移到新机器

新机器安装相同或兼容版本，确认数据目录。退出应用后按支持方式恢复，再检查工作路径、MCP 可执行程序、环境变量和原生凭据。

用简单对话与只读工具验收后再继续工作。

## 日志

Desktop 的启动日志按天写入进程工作目录下的 `logs/`，文件名以 `app.log` 开头，启动方式可能改变位置。CLI 的终端日志和调试文件在数据目录的 `diagnostics/logs/` 与 `diagnostics/debug/`；请求尝试记录在 `diagnostics/logs/request-attempts/`。

`diagnostics/request-records/` 是另行开启的[请求记录](../configuration/request-recording.md#查看与保留)，其中的实际请求、响应和压缩正文不脱敏，还会定期清理。需要长期保留时先另存。反馈时只提供版本、模式、复现步骤和已遮盖敏感内容的相关错误。
