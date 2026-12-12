# 代理团队

代理团队让一个会话（队长）创建团队，同时启动多个子代理（队员）并发工作，队员之间可以按名字互发消息。适合可以拆成几个独立部分并行完成的任务。

代理团队是**实验功能**。在项目目录中启动交互会话：

```bash
dcl --agent-teams
```

也可在启动前设置环境变量 `DEEPSEEK_CODE_EXPERIMENTAL_AGENT_TEAMS=1`。进入会话后，可以先试一个只读任务：

```text
用 TeamCreate 创建 docs 团队，再用一次 TeamSpawn 启动两个队员。
guide 检查 README 中的安装步骤，scripts 对照项目脚本检查测试命令。
只读文件，不执行脚本，不改文件。各自用 SendMessage 向 team-lead 报告问题。
等两人都完成后，汇总结果，用 TeamDelete 解散团队。
```

## 相关工具

| 工具 | 作用 |
|---|---|
| `TeamCreate` | 创建团队，当前会话成为队长；一个会话只能带领一个团队 |
| `TeamSpawn` | 仅队长可用；每次传 `team_name` 和 1–8 个 `members`，并发运行，等待全部完成后返回各自的结果 |
| `SendMessage` | `to` 写队员名字或队长的保留名 `team-lead`；`*` 广播给除自己外已有会话且未停止的成员 |
| `TeamDelete` | 解散团队；有队员仍在运行时会失败 |

决定把较大的任务交给队员时，可以先用 [task-template](./skills.md#task-template) 写清每个队员负责的改动、验收步骤和报告要求，再把相应说明交给队员。

## 消息与停止

- **独立会话**：每个队员是一个独立的子会话，权限与队长相同。
- **按需唤起**：队员名字不能重复。队长可唤起自己管理的空闲队员继续处理消息；已停止的队员不能按名字唤起。
- **请求与答复**：队长用 `SendMessage` 的 `shutdown_request` 请求队员停止，队员用 `shutdown_response` 回复。队长用 `plan_approval_response` 答复计划审批。回复时传 `request_id` 和 `approve`，可用 `request_status` 查询请求。发出请求不等于已经停止。
- **取消**：取消正在运行的 `TeamSpawn` 会停止本次启动的队员。若 `TeamDelete` 提示还有队员在运行，先等它们结束。
- **团队配置位置**：保存在[数据目录](./data-directory.md)的 `data/teams/<团队名>/config.json`，解散时清理。

## 相关文档

- [会话消息](./session-messages.md)
- [Super Agent](./super-agent.md)：按计划、开发、测试和审核阶段推进任务。
