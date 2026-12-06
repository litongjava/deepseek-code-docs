# 桌面操作（Computer Use & Computer Control）

DeepSeek Code 内置两套按需加载（`on-demand`）的桌面自动化工具，默认不占用普通编码会话上下文，模型通过 `ToolLoad` 按需加载并遵循统一权限审批：

| 工具名 | 引擎 | 特点与适用场景 |
| --- | --- | --- |
| **`cua_js` / `cua_js_reset`（推荐）** | `crates/computer-use` + `crates/toolscript` | 纯 Rust 跨平台 **Accessibility 优先、非抢占式** 桌面自动化，内嵌 QuickJS 持久 REPL 编排多步操作，支持**独立后台桌面**与**组合键**。 |
| **`computer_control`（旧版保留）** | `crates/computer-control` | 基于全局坐标键鼠输入与全屏截图的传统桌面控制，适合明确需要全局屏幕级输入时使用。 |

---

## 1. 推荐方式：`cua_js`（Accessibility + QuickJS 持久 REPL）

模型加载 `ToolLoad({"names": ["cua_js", "cua_js_reset"]})` 后，可在持久 QuickJS 会话中执行异步 JS；顶层 `var` 变量与 Accessibility `element_index` 快照会跨轮保留，直到调用 `cua_js_reset`。

### 常用 API

- **应用与窗口**：`cua.listApps()`、`cua.listWindows(app)`、`var app = await cua.getApp(name)`
- **选择性观测**：
  - `await app.getAXState()`：仅读取 Accessibility 控件树（快、无截图开销）
  - `await app.getScreenshot()`：抓取窗口截图并自动作为图片块附带给模型
- **控件与键鼠操作**：
  - `await app.click(elementIndex | [x, y])`
  - `await app.setValue(elementIndex, text)`（写后自动回读校验）
  - `await app.typeText(text)`（支持中文与 Unicode 文本）
  - `await app.pressKey(key)`（支持单键与**组合键**，如 `Enter`、`Tab`、`Escape`、`F1`–`F12`、`Ctrl+S`、`Ctrl+Shift+Z`、`Alt+F4`、`Win+R`、`Cmd+C`、`Ctrl++`）
  - `await app.scroll(direction, opts)`、`await app.drag(fromX, fromY, toX, toY)`
  - `await app.waitForSettledState({ settleMs: 150 })`
- **独立后台桌面（不打扰主桌面）**：
  - `await cua.createDesktop()`：在 Windows 通过 `CreateDesktopW` 创建隔离后台桌面（macOS 通过 `CGVirtualDisplay` 创建虚拟显示器）
  - `await cua.launchInDesktop('mspaint.exe')`：直接在独立后台桌面拉起应用
  - `await cua.closeDesktop({ terminateProcesses: true })`：关闭后台桌面并清理其内进程

### 使用示例

```js
// 1. 在独立后台桌面启动应用并观测控件树
await cua.createDesktop();
await cua.launchInDesktop('notepad.exe');
var app = await cua.getApp('notepad');
var state = await app.getAXState();
nodeRepl.write(state.rendered_tree);
```

```js
// 2. 复用上一轮的 app 变量，输入内容、发送组合键并截图确认
await app.setValue(0, 'Hello from DeepSeek Code');
await app.pressKey('Ctrl+S');
await app.waitForSettledState({ settleMs: 150 });
await app.getScreenshot();
```

### TUI 展示与模型输出

- **TUI 交互**：折叠态以 `● #N cua_js(code…) (click to expand)` 预览代码；点击展开后显示完整多行代码与格式化后的纯文本输出。
- **模型输入**：`cua_js` 的 `function_call_output` 会自动去除 `fresh_vm`、`mime_type: null`、`screenshot_path: null`、`tool_calls` 等空字段与元数据，以干净纯文本返回给模型；有截图时自动附带多模态图片块。

---

## 2. CLI 子命令与 MCP 服务（`dcl cua`）

除内置工具外，`dcl` 还直接提供零配置子命令，便于外部客户端（如 Codex `node_repl` 或其他 MCP 客户端）调用原生 Computer Use：

```powershell
# 启动标准 stdio MCP 服务（支持 text + image 内容块）
dcl cua mcp

# 单次 CLI 调用
dcl cua call list_apps
dcl cua call get_app_state --args '{"app":"Notepad","include_screenshot":false}'
```

---

## 3. 旧版全局坐标控制：`computer_control`

当需要直接操作当前主屏幕全局坐标时，可按需加载 `computer_control`（参数与旧版 `computer_use` 兼容）：

| action_type | 功能 | 参数与默认值 |
|---|---|---|
| `MouseMove` | 移动鼠标 | `coordinate: {"x": 100, "y": 200}`，屏幕像素坐标 |
| `MouseClick` | 单击 | 可选 `coordinate`；`button` 默认 `Left` |
| `MouseDown` / `MouseUp` | 按住 / 松开鼠标按钮 | `button` 默认 `Left` |
| `MouseScroll` | 滚动 | `scroll_x` / `scroll_y` |
| `KeyPress` / `KeyDown` / `KeyUp` | 键盘操作 | `key`，例如 `Enter`、`Tab`、`Escape`、`a`、`F1` |
| `TypeText` | 输入文字 | `text` |
| `Screenshot` | 截取主屏幕并保存文件 | 保存到 `~/.deepseek-code/cache/screenshots/` 并自动附带给模型 |
| `Wait` | 等待 | `duration_ms`，默认 `1000` |

---

## 4. 安全边界与当前限制

- **密码管理器拒绝列表**：内置屏蔽 1Password、Bitwarden、KeePass/KeePassXC、LastPass、Dashlane、Enpass、Keychain Access 等，禁止枚举与观测。
- **UIPI 权限检查（Windows）**：目标窗口进程完整性级别高于当前进程时拒绝投递输入。
- **平台边界**：
  - Windows 已在本机完成编译与独立后台桌面/控件树/截图/组合键单测；UWP/Store 应用（如 Windows 11 新版计算器）依赖主桌面 `ApplicationFrameHost`，需在主桌面操作；部分 WinUI3/XAML 画布会忽略后台 `PostMessageW` 鼠标拖拽。
  - Linux（AT-SPI2 + X11）与 macOS（AXUIElement + CoreGraphics + `CGVirtualDisplay`）已完成代码实现与跨平台契约单测，尚未在对应原生桌面环境真机验收。

工具审批规则见[权限模式与工具审批](./permissions.md)，其他工具见[内置工具](./tools.md)。
