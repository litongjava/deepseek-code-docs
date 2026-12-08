# 桌面操作（Computer Use & Computer Control）

DeepSeek Code 内置两套按需加载（`on-demand`）的桌面自动化工具，默认不占用普通编码会话上下文，模型通过 `ToolLoad` 按需加载并遵循统一权限审批：

| 工具名 | 引擎 | 特点与适用场景 |
| --- | --- | --- |
| **`cua_js` / `cua_js_reset`（推荐）** | `crates/computer-use` + `crates/toolscript` | 纯 Rust 跨平台 **Accessibility 优先、非抢占式** 桌面自动化，内嵌 QuickJS 持久 REPL 编排多步操作，支持**独立后台桌面**与**组合键**。 |
| **`computer_control`（旧版保留）** | `crates/computer-control` | 基于全局坐标键鼠输入与全屏截图的传统桌面控制，适合明确需要全局屏幕级输入时使用。 |

---

## 1. 推荐方式：`cua_js`（Accessibility + QuickJS 持久 REPL）

模型加载 `ToolLoad({"names": ["cua_js", "cua_js_reset"]})`（或简写 `ToolLoad({"names": ["computer_use"]})` 自动同时加载两者）后，可在持久 QuickJS 会话中执行异步 JS；顶层 `var` 变量与 Accessibility `element_index` 快照会跨轮保留，直到调用 `cua_js_reset`。

> **是否可以执行普通 JS？** 可以。`cua_js` 运行在嵌入式 QuickJS（ES2020+）沙箱中，不限于 `cua.*` 调用——你可以直接执行普通纯 JavaScript（如数组/对象处理、正则、JSON、数学计算、顶层 `await`、跨轮 `var` 状态缓存）。出于安全隔离，沙箱内**没有** Node.js 的 `fs`/`child_process`/`http`/`require` 或浏览器 `window`/`fetch`，唯一可访问的宿主接口是 `cua.*` 与 `nodeRepl.*`。

### 常用 API

- **环境与权限自检**：`await cua.diagnostics()`（一键检查辅助功能权限、屏幕录制权限、锁屏状态与可见窗口数）
- **应用与窗口**：`cua.listApps()`（返回 `{ apps: [...] }`）、`cua.listWindows(app)`（返回 `{ windows: [...] }`）、`var app = await cua.getApp(name, { windowId? })`、`await app.listWindows()`（若缓存的 `windowId` 关闭或失效，会自动回退到该应用当前可见窗口）
- **等待与延时**：`await cua.sleep(ms)`（沙箱同样兼容全局 `setTimeout`）与 `await app.waitForSettledState({ settleMs: 150 })`
- **选择性观测**：
  - `await app.getAXState({ disableDiffing? })`：读取目标窗口作用域的 Accessibility 控件树与控件真实屏幕坐标 `frame=(x,y,w,h)`；连续调用同一窗口默认返回增量 Diff（传 `{ disableDiffing: true }` 可强制全量）
  - `await app.findElements(query)`：始终在完整 AX 树中按角色、名称、文本值或关键字快速筛选匹配元素的 `index` 列表
  - `await app.getScreenshot()`：抓取窗口截图并自动作为图片块附带给模型，且**不会清空同一窗口已缓存的 AX 元素索引**（macOS 自动在 `CGWindowListCreateImage` 失败或黑帧时回退到 `/usr/sbin/screencapture -l <wid>`）
  - `await app.getAXStateAndScreenshot()`：一次调用同时返回 AX 树与窗口截图
- **内置 `computer-use` Skill**：默认启用（`user` 状态），随附于 `skills/bundled/computer-use/`（含 `SKILL.md`、`references/api.md`、`references/guidance.md`、`references/confirmations.md`）。当模型通过 `ToolLoad` 加载 `cua_js` / `computer_use` 时，引擎会自动附带 `<system-reminder>` 提醒模型先加载该 Skill 以获取完整 API 契约、AX 优先工作流与高风险操作确认边界。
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

- **TUI 交互**：折叠态以 `● #N cua_js(code…)` / `● #N computer_control(action)` 预览；点击展开后显示完整多行代码/命令、横线分隔符与纯文本输出。
- **模型输入**：`cua_js`、`cua_js_reset` 与 `computer_control` 的 `function_call_output` 均会自动去除冗余包装 JSON 与空字段，以干净纯文本返回给模型；有截图时自动附带多模态图片块。

---

## 2. CLI 子命令与 MCP 服务（`dcl cua`）

除内置工具外，`dcl` 还直接提供零配置子命令，便于外部客户端（如 Codex `node_repl` 或其他 MCP 客户端）调用原生 Computer Use：

```bash
# 安装并启动独立签名 Helper App（推荐，一次授权后所有终端与 SSH 均可直接调用）
dcl cua helper install
dcl cua helper status
dcl cua helper stop

# 一键交互式授权引导（macOS 自动打开对应系统设置并实时轮询直到就绪）
dcl cua setup

# 仅检查状态并打开设置，不阻塞等待
dcl cua setup --no-wait

# 启动标准 stdio MCP 服务（支持 text + image 内容块）
dcl cua mcp

# 单次 CLI 调用
dcl cua call diagnostics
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

## 4. macOS 桌面操作配置指南（按步骤操作）

在 macOS 上让 DeepSeek Code（`dcl` / `dcd`）正常观察与操作桌面，有两种方式：

### 推荐方式：安装独立 Helper App（一次授权，所有终端与 SSH 通用）

由于 macOS 的 TCC 权限绑定在图形会话的宿主应用上，**纯 SSH 会话（`sshd-session`）无法可靠持有屏幕录制与辅助功能权限**。推荐通过 `dcl cua helper install` 安装独立运行的 Aqua 图形会话后台助手：

```bash
# 1. 生成并签名 ~/Applications/DeepSeek Computer Use.app，注册为 Aqua LaunchAgent
dcl cua helper install

# 2. 检查 Helper 与权限状态（diagnostics 中会出现 via_helper: true）
dcl cua helper status

# 3. 引导授权（甚至可以在 SSH 里运行，会在已解锁的本机屏幕上直达系统设置）
dcl cua setup
```

原理与特性：
- Helper App 安装在 `~/Applications/DeepSeek Computer Use.app`（`CFBundleIdentifier = ai.deepseek.code.computer-use`，`LSUIElement = true` 不占 Dock 图标），通过 `~/Library/LaunchAgents/ai.deepseek.code.computer-use.plist`（`LimitLoadToSessionType = Aqua`）常驻图形会话。
- Helper 监听仅当前用户可访问的本地 Unix Socket：`~/.deepseek-code/state/cua-helper.sock`（权限 `0600`）。
- 只要该 Socket 在线，所有本地终端、IDE 终端、**SSH 会话**里的 `dcl`（`cua_js`、`dcl cua call`、`dcl cua setup`）都会自动透明委托给 Helper 执行；若需强制走本进程本地执行，可设置环境变量 `DEEPSEEK_CODE_CUA_LOCAL=1`。
- 你只需要在系统设置中为 **DeepSeek Computer Use** 勾选一次辅助功能/设备控制与屏幕录制权限即可，切换终端或重连 SSH 都无需重复授权。
- **重要提示（避免重复授权）**：Helper App 使用本机 ad-hoc 签名，平时只更新 `/usr/local/bin/dcl` 不会影响已授权的 Helper；授权完成后**请勿反复执行 `dcl cua helper install`**（重新生成签名会改变 CDHash，导致 macOS TCC 要求重新开关权限）。若勾选权限后需要让 Helper 立即生效，**仅重启进程即可**：
  ```bash
  launchctl kickstart -k "gui/$(id -u)/ai.deepseek.code.computer-use"
  dcl cua helper status
  ```

### 传统方式：直接给当前终端 / Desktop 应用授权

如果不安装 Helper App，也可以在本机终端直接运行 `dcl cua setup`（会自动检测缺失权限、识别 SSH 会话、直达系统设置对应页面并实时轮询直到全部 `Done ✓`），或在 Desktop 桌面端使用两步式授权卡片与 Bridge 接口（`GET /api/computer-use/diagnostics`、`POST /api/computer-use/request-permission`），或者按以下 **4 步** 手动完成授权：

### 第 1 步：保持 macOS 桌面已解锁（不要锁屏）
- macOS 在锁屏状态（`CGSSessionScreenIsLocked = true`）下会屏蔽窗口帧渲染并隐藏非活跃窗口，导致截图全黑、部分应用窗口无法枚举。
- 操作前请确保本机物理屏幕或屏幕共享会话处于**已登录且未锁屏**状态（不要合盖休眠，也不要仅通过无图形会话的纯 SSH 登录测试 GUI）。
- 如果希望长时间无人值守运行（或笔记本插电合盖运行），请在「系统设置 → 锁定屏幕」中关闭或延长自动锁屏，并运行 `caffeinate -di` 防止系统与显示器空闲休眠：
  ```bash
  # 前台保持防休眠与防息屏（按 Ctrl+C 停止；注意 - 与 di 之间不要有空格）
  caffeinate -di

  # 后台常驻运行（不占用当前终端）
  nohup caffeinate -di >/dev/null 2>&1 &
  ```
  > 笔记本合盖运行需连接电源并确保合盖不触发休眠/锁屏；合盖后可用 `dcl cua helper status` 确认 `screen_locked: false` 且 `ready: true`。

### 第 2 步：授予「辅助功能（Accessibility / macOS 27 为 Device Control and Data Access）」权限
用于读取应用控件树（AX 树）并向目标应用投递键鼠事件：
1. 打开 **系统设置（System Settings） → 隐私与安全性（Privacy & Security）**：
   - **macOS 26 及更早版本**：进入 **辅助功能（Accessibility）**；
   - **macOS 27 及以上版本**：该项已更名为 **Device Control and Data Access**（注意不是左侧边栏顶层的 `Accessibility`）。
2. 在列表中找到并开启对应应用：
   - **使用 Helper App（推荐）**：开启 **DeepSeek Computer Use.app**；如果列表里尚未出现，可直接把 Finder 中 `~/Applications/DeepSeek Computer Use.app` 拖入列表，或点底部 `+` 后按 `Cmd + Shift + G` 输入 `~/Applications` 选择它；
   - **传统直接授权**：开启运行 `dcl` 的宿主应用（**Terminal / iTerm2 / Warp / Ghostty / WezTerm / Visual Studio Code / Cursor**）或桌面端 **DeepSeek Code**。

   ![macOS 27 System Settings：在 Privacy & Security → Device Control and Data Access 中开启 DeepSeek Computer Use.app](../assets/cli/computer-use/macos-device-control-access.jpg)

### 第 3 步：授予「屏幕录制与系统音频录制（Screen & System Audio Recording）」权限
用于窗口截图（`cua_js` 的 `getScreenshot()`）和全屏截图（`computer_control` 的 `Screenshot`）：
1. 打开 **系统设置 → 隐私与安全性 → 屏幕录制与系统音频录制（Screen & System Audio Recording）**。
2. 找到并开启**与第 2 步相同的应用**（使用 Helper App 时开启 **DeepSeek Computer Use.app**）。

   ![macOS System Settings：在 Screen & System Audio Recording 中开启 DeepSeek Computer Use.app](../assets/cli/computer-use/macos-screen-recording.jpg)

3. **关键步骤：重启对应进程使 TCC 权限生效**：
   - 使用 Helper App：执行 `launchctl kickstart -k "gui/$(id -u)/ai.deepseek.code.computer-use"`（不要重新执行 `helper install`）；
   - 传统方式：完全退出（`Cmd+Q`）并重新打开该终端/应用。
4. 首次截图时，macOS 可能会弹出一次性确认窗（允许绕过隐私窗口选择器直接访问屏幕与音频），点击 **Allow** 即可：

   ![macOS 首次截图确认弹窗：点击 Allow 允许 DeepSeek Computer Use 直接访问屏幕与音频](../assets/cli/computer-use/macos-screen-allow-prompt.png)

### 第 4 步：一键自检与冒烟验证
重新打开终端后，执行以下命令确认全部就绪：

```bash
# 1. 一键检查辅助功能权限、屏幕录制权限、锁屏状态与可见窗口数
dcl cua call diagnostics

# 2. 查看当前可见的桌面应用
dcl cua call list_apps
```

预期 `diagnostics` 返回中满足：
- `"accessibility_trusted": true`
- `"screen_recording_granted": true`
- `"screen_locked": false`
- `"ready": true`

确认 `ready: true` 后，即可在 `dcl` 对话中直接让模型测试，例如：
> 「请用 `cua_js` 打开或连接 TextEdit，观察控件树、输入一段测试文本、截图确认。」

### 常见问题排查
- **截图全黑**：先看 `dcl cua call diagnostics` 中的 `screen_locked` 和 `screen_recording_granted`。锁屏必黑；刚勾选屏幕录制但未 `Cmd+Q` 重启终端也会黑屏或报错。
- **找不到已打开的应用窗口**：锁屏状态下系统会隐藏其他窗口；解锁后确认目标应用至少有一个未最小化的窗口。
- **提示 `Accessibility permission not granted`**：确认授权的是**实际启动 `dcl` 的父终端/IDE 应用**，而不是子 shell（如 `/bin/zsh`）。

---

## 5. 安全边界与当前限制

- **密码管理器拒绝列表**：内置屏蔽 1Password、Bitwarden、KeePass/KeePassXC、LastPass、Dashlane、Enpass、Keychain Access 等，禁止枚举与观测。
- **UIPI 权限检查（Windows）**：目标窗口进程完整性级别高于当前进程时拒绝投递输入。
- **平台边界**：
  - **Windows**：已在本机完成编译与独立后台桌面/控件树/截图/组合键单测；UWP/Store 应用（如 Windows 11 新版计算器）依赖主桌面 `ApplicationFrameHost`，需在主桌面操作；部分 WinUI3/XAML 画布会忽略后台 `PostMessageW` 鼠标拖拽。
  - **macOS**：`cua_js`（AXUIElement + CoreGraphics + `CGVirtualDisplay`）与 `computer_control` 本地截图（原生 `screencapture`）均已支持；需在系统设置中授予终端/宿主**辅助功能（Accessibility）**与**屏幕录制（Screen Recording）**权限。若控制台处于锁屏状态（`CGSSessionScreenIsLocked=true`），截图可能呈纯黑且非活跃窗口不可见，`cua_js` 会在 `notes` 和错误消息中明确提示锁屏状态。
  - **Linux**：AT-SPI2 + X11 已完成代码实现与跨平台契约单测，尚未在对应原生桌面环境真机验收。

工具审批规则见[权限模式与工具审批](./permissions.md)，其他工具见[内置工具](./tools.md)。
