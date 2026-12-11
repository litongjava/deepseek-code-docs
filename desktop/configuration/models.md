# 模型供应商与会话模型

在原有 **Settings → Models** 页面管理供应商。页面不再显示“对话模型”的 Opus / Sonnet / Haiku 档位分配；新建会话直接按供应商选择已启用的模型。

## 添加供应商

点击供应商列表旁的加号，选择以下一种类型：

- **第三方模型供应商**：目录取自本机安装的 DeepSeek Harness，使用 `@earendil-works/pi-ai@0.85.1` 的公开元数据，共 40 个供应商、1354 个模型。选择供应商后带入地址、原生协议和模型参数；不读取 Harness 中保存的私人凭据。
- **自定义模型 API**：填写 ID、Name、URL、API Key、API 和 Protocol。API 与 Protocol 新建默认均为 `openai-responses`；`openai-responses` 下可选 `openai-responses`（标准）、`openai-codex-responses`（将系统提示词前置为 `developer` 消息以提升多轮 Prompt Cache 复用）或 `azure-openai-responses`，也可切换为 `openai-completions`、`anthropic-messages` 或 `google-generative-ai`。API Key 显示在 URL 下方，默认遮挡。ID 保存后固定，名称和连接参数可继续修改。已保存供应商的顶部 Name 可直接编辑，点击旁边的“保存”即可更新名称。

自定义地址使用服务根地址或 `/v1` 基础地址，例如 `http://127.0.0.1:8317/v1`。先保存供应商，再点击“获取模型列表”；也可以直接手动添加模型。获取列表后点击“保存”应用变更。

OpenCode Go 是目录中的一个特殊供应商：它的全部模型分属四种协议（Chat Completions、Responses、Messages、Gemini），每个模型在目录里自带协议和接口地址，供应商的 Base URL 留空。选择 `OpenCode Go` 后按模型选择即可，不要手工填一个统一的地址，否则其他协议的模型会发到错误的端点。Key 使用 `OPENCODE_API_KEY`，或在该供应商设置里直接填写。命令行侧的说明见[接入 OpenCode Go](../../cli/opencode-go.md)。

![第三方供应商目录](../../assets/providers-builtins.png)

### 从 models.dev 添加已知第三方供应商

如果内置列表没有你要的供应商，点击列表下方的 **已知第三方供应商**。只有展开时，桌面端才通过本地 Bridge 加载 models.dev 目录；浏览目录不需要 API Key，也不会连接列出的供应商。与内置或已保存供应商的 ID 或主机名相同的条目不会重复显示。

1. 按名称、ID 或主机名搜索。每行显示名称、协议、主机名和模型数量；每页最多 8 项，可用上一页、下一页按钮翻页。焦点在列表中时也可按 ← / →；搜索框中的方向键仍用于移动光标。
2. 点击一项打开**自定义模型 API** 表单。检查预填的名称、基础 URL、API 和 Protocol，以及各模型的上下文窗口、最大输出和 Image 输入能力。目录只提供元数据，不保证账号有权调用所有模型。
3. 填入自己的 API Key；如果目录给出了环境变量名，表单会用它作提示，不会读取或代填密钥。根据需要调整模型，再点击「添加供应商」。仅浏览、选择或取消都不会保存。

目录与 CLI 共用同一数据目录中的 24 小时缓存。刷新无法联网时，如果有可用的旧目录，页面会标出缓存日期；没有可用目录时会显示错误，可在网络恢复后点击「重试」。

## 单独配置模型

每个模型可编辑 ID、显示名称、启用状态、Context window、Max output tokens，以及 Text / Image 输入类型。

Token 数量接受正整数与 K / M 写法，例如 `256K`、`1M`、`1.5M`，分别代表 256000、1000000、1500000。输出上限不得超过上下文窗口；从目录初次载入时，超过窗口的输出上限会缩减到窗口大小。未指定输出上限时，后端使用 8192。

模型 ID 是实际发送给供应商的标识，名称只用于显示。Text / Image 控制输入能力，不代表支持生成图片。上下文检查使用估算 Token 数量，最终仍以供应商的实际限制为准。

每个模型还可以单独配置图片处理方式（`imageMode`）：设为 `preserve` 时始终原图直传，设为 `ocr_text` 时在发往模型前由本地 OCR 转成文字；留空时，仅已知纯文本模型自动介入本地 OCR，多模态模型与未知模型默认原图直传。详见[本地 OCR](/cli/ocr)。

修改模型 ID / 名称或点击“获取模型列表”时，会自动识别 Text / Image 输入能力、上下文和已知输出上限：接口明确返回的参数优先，其次参考内置模型目录，再按名称中的 Vision / VL / Multimodal 与 K / M 上下文标记补全。支持带供应商前缀、日期、latest / thinking 后缀的已知模型；72B 等参数量不会被当作上下文。未知上下文留空，仍可手动调整。

获取列表会更新旧的 text 默认值和已识别限制，保留模型显示名称和启用状态；接口明确返回 text-only 时不会因名称推断开启 Image。接口未提供参数且模型未知时，保留已有手动参数。保存后才写入本地配置。

![获取模型后自动识别的视觉输入与上下文](../../assets/models-auto-fetch.png)

![自定义供应商与模型参数](../../assets/providers-custom.png)

## 新建会话与 Effort

### Chat / Work / Study 默认模型

在 **Settings → Models** 顶部的“各模式默认模型”中，分别选择 Chat、Work、Study 的 **Provider** 与 **Model**。修改后自动保存；新会话以及开始会话前切换模式时，使用对应默认模型。已有会话保留其已保存模型；会话中仍可通过模型菜单单独修改。

只可选择已启用的供应商和模型。默认供应商或模型被删除、禁用后，会显示“不可用”，新会话回退到可用选择；不同供应商下相同模型 ID 仍通过 provider/model 组合精确区分。选择“使用当前模型”可清除该模式的固定默认值。

桌面端保存到 `general-settings.json`，浏览器开发环境保存到 `general_settings` localStorage；两种环境的偏好独立。

![三个模式独立默认供应商与模型](../../assets/models-mode-defaults.png)

### 模型菜单

点击输入区的模型按钮，在 **Model** 子菜单中按供应商选择模型。即使两个供应商有相同模型 ID，请求仍携带独立的 `provider_id` 与 `model`，准确选中对应地址和密钥。

每个供应商组内的模型按显示名称升序排列，忽略大小写并按数字自然顺序比较，例如 `gpt-2` 在 `gpt-10` 前；搜索后保持同样顺序。

![模型菜单升序排列](../../assets/models-ascending-menu.png)

**Effort** 子菜单提供 Off、Low、High、Max；当前选择会保存在本机浏览器或 WebView 偏好中，发送消息时交给后端。

- 内置供应商使用 Harness 同版本协议适配器处理推理等级和原生工具消息。
- 自定义 OpenAI 兼容接口发送 `reasoning_effort`；Off 为 `none`。DeepSeek 官方地址同时设置 `thinking` 开关。自定义服务必须支持对应参数及等级。
- 自定义 Anthropic 新版 Claude 使用 adaptive thinking 和 effort；Sonnet 的 Max 映射到其最高支持等级 High。旧版模型使用受输出上限约束的 thinking budget。

![按供应商选择模型](../../assets/providers-model-selector.png)

![Effort 选择](../../assets/providers-effort.png)

## 本地保存与运行要求

桌面端和开发浏览器都通过 Rust 接口保存至数据目录下的 `config/config.json`，默认：

```text
~/.deepseek-code/config/config.json
```

数据目录的解析规则见[数据备份、升级与迁移](../maintenance/data.md#数据位置)。

配置包含供应商 API Key。旧浏览器 `app_providers` 数据会在首次成功连接后迁移，已有同 ID 文件配置优先；原缓存保留为迁移备份。保存失败会返回错误并回滚内存配置，不会显示成功。引擎发送时同步最新供应商配置，使用配置的输出上限与输入类型检查，并按上下文窗口进行后续压缩。

内置供应商运行依赖 **Node.js 22+**。开发和生产构建都会生成 `dist-runtime/provider-runtime.mjs`，Tauri 将其打包到 `runtime` 资源目录。自定义 OpenAI / Anthropic 接口继续由 Rust 直接请求。使用云平台环境认证的供应商还需要该平台的有效环境凭据；目录存在不代表账号自动获得模型权限。

开发浏览器连接方法见[浏览器调试](../development/browser.md)。验证范围与截图见[供应商功能验证](../development/providers-verification.md)。

## 流式请求超时

模型请求默认允许 300 秒读取空闲。只要持续收到数据，流式回复可以超过 300 秒。正文在已有内容后超时时，默认保留部分回复。共享引擎的空闲时限及 Chat Completions 的可选恢复设置见[流式请求超时与重试](../../cli/providers.md#流式请求超时与重试)。恢复行为已在 CLI 中用模拟供应商验证，Desktop 窗口的表现尚未验证。

## 多个供应商与命令行共用

供应商列表可以同时保存多个，互不影响。模型菜单按供应商分组，发送请求时同时携带 `provider_id` 和 `model`，两个供应商有同名模型也不会混用；每个供应商可以单独启用、禁用和删除。

桌面端与命令行读取同一份 `config/config.json`，因此两边的供应商是同一份列表：

桌面端刷新列表时重新读取共享文件，因此命令行保存后的供应商和模型可在刷新后显示。桌面端没有自行选择模型或设置模式默认模型时，使用命令行保存的默认选择。两边必须使用同一个数据目录；隔离测试目录有独立配置。

- 桌面端添加的供应商，命令行执行 `/provider` 就能看到并切换；
- 命令行用 `/provider add` 保存的供应商会出现在桌面端列表里。它保存的是 API Key 的环境变量名，而桌面端直接使用供应商中的 `api_key` 字段，所以需要在供应商设置里补填一次 Key 才能使用；
- 在任意一边删除或禁用供应商，另一边也随之生效。

字段含义和手工编辑的完整示例见[模型与提供商（命令行）](../../cli/providers.md#手工编辑-config-json)。
