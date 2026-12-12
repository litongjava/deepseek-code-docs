# 工具权限与 Hook

## 工具权限

`canUseTool` 只处理 CLI 发给宿主的审批请求。没设置时 SDK 会拒绝这些请求，**不会拦截本来就允许的操作**。不指定模式时 dcl 普通新会话默认 `auto`；示例显式选择 `DEFAULT`（`ask`），只批准发来确认的 `Read` 请求。若要禁止某个工具，用 `disallowedTools`，不要靠检查命令中的某个子串。

```java
import java.util.Map;

import nexus.io.agent.sdk.AgentOptions;
import nexus.io.agent.sdk.PermissionMode;
import nexus.io.agent.sdk.permission.CanUseTool;
import nexus.io.agent.sdk.permission.PermissionResult;
import nexus.io.agent.sdk.permission.ToolPermissionContext;

public class Permissions {
  public static AgentOptions options() {
    CanUseTool policy = (String toolName, Map<String, Object> input, ToolPermissionContext context) -> {
      if ("Read".equals(toolName)) {
        return PermissionResult.allow();
      }
      return PermissionResult.deny("未批准该操作");
    };
    return new AgentOptions()
        .cliPath("dcl")
        .permissionMode(PermissionMode.DEFAULT)
        .disallowedTools("Bash")
        .canUseTool(policy);
  }
}
```

- `PermissionResult.allow(updatedInput)`：允许，并改写工具输入。
- `PermissionResult.allow(updatedInput, updatedPermissions)`：附带权限更新。`context.getSuggestions()` 只是建议，可能为空。先核对规则、适用范围和保存位置，不要自动接受整批建议。
- `WebFetchHttp`：从 `context.getHttpScopes()` 返回的可选范围中让用户选择，例如只允许一次用 `PermissionResult.allowHttp(HttpScope.ONCE)`，枚举位于 `nexus.io.agent.sdk.permission`。普通 `allow()` 不够。`AskUserQuestion` 也有[专用回复格式](/cli/sdk#dcl-发给宿主的控制请求)。
- `PermissionResult.deny(message)`：拒绝，模型会读到原因并调整做法。
- `PermissionResult.denyAndInterrupt(message)`：拒绝并结束整个回合。

权限模式的含义见 [权限模式与工具审批](/cli/permissions)。

## Hook

Hook 回调运行在你的 JVM 里，可以观察事件，也可以阻止操作。

```java
import java.util.Map;

import nexus.io.agent.sdk.AgentOptions;
import nexus.io.agent.sdk.hook.HookEvent;
import nexus.io.agent.sdk.hook.HookMatcher;
import nexus.io.agent.sdk.json.JsonMaps;

public class Hooks {
  public static AgentOptions options() {
    return new AgentOptions()
        .cliPath("dcl")
        .hook(HookEvent.PreToolUse, HookMatcher.of("Bash", (Map<String, Object> input, String toolUseId) -> {
          Map<String, Object> toolInput = JsonMaps.object(input, "tool_input");
          if (String.valueOf(toolInput.get("command")).startsWith("git push")) {
            return JsonMaps.of("hookSpecificOutput", JsonMaps.of(
                "hookEventName", "PreToolUse",
                "permissionDecision", "deny",
                "permissionDecisionReason", "推送需要人工确认"));
          }
          return JsonMaps.of();
        }).withTimeout(30))
        .hook(HookEvent.PostToolUse, HookMatcher.all((input, toolUseId) -> {
          System.out.println("工具完成: " + input.get("tool_name"));
          return JsonMaps.of();
        }));
  }
}
```

这只是按命令前缀拒绝的示例，不会弹出审批框，也不能当作完整的推送限制。`HookMatcher.of` 在这里按工具名匹配，`HookMatcher.all` 匹配该事件的全部工具，`withTimeout` 把超时秒数传给 CLI。CLI 取消回调时 SDK 尝试中断执行线程；回调中的阻塞操作仍应设置自己的超时。
