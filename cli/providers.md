# 模型与提供商

**提供商**（provider）是一组连接信息：协议、接口地址、凭据（Key 本身或保存 Key 的环境变量），以及可用的模型列表。dcl 有三种使用方式：

| 方式 | 特点 |
|---|---|
| **临时提供商** | 用命令行参数或环境变量启动，例如 `-m deepseek-flash` 配合 `DEEPSEEK_API_KEY`。不写入配置，`/model` 列不出模型 |
| **内置提供商** | 第一次启动时从列表中选择，粘贴 API Key 即可，见[首次启动与内置提供商](./first-run.md) |
| **保存的提供商** | 用 `/provider add` 保存到数据目录，之后可以用 `/provider`、`/model` 随时切换，Desktop 也能看到 |

关于文字摘要如何复用请求前缀，以及原生 GPT Responses 压缩携带的会话缓存键，见[上下文用量与费用](./context-and-cost.md#responses-原生压缩)。

## 同时保存多个提供商

保存的提供商是一个列表，可以同时存在多个，彼此独立：每个提供商各自记录协议、接口地址、凭据来源和模型列表，用 `/provider` 切换，切换后对话历史保留。

每个会话保存自己的提供商和模型。重启、从另一个终端恢复或交接给 Worker 时，会继续使用原绑定。要改用其他模型，请在会话中显式切换，或在恢复命令中指定 `--model provider::model`。

切换提供商或模型后，历史里由旧模型签发的加密思考不会被原样回放：Responses 的 `encrypted_content`、Anthropic 的 thinking 签名只对签发它们的账号和模型有效，无法验证的不透明状态会被丢弃，会话不会因此中断。Responses 的可读明文摘要不在此列：目标模型允许时（见 [Responses 推理状态与跨轮回放](#responses-推理状态与跨轮回放)），dcl 会剥掉 `encrypted_content` 和该项的 `id`，只把明文部分继续发送。若原会话此前做过 GPT Responses 原生压缩，切换到 DeepSeek 等异源模型后的首次提问或手动 `/compact` 也会自动从保留的可读历史惰性重压缩为当前模型兼容的新边界，并原样保留边界之后的跟进对话与当前提问（详见[Responses 原生压缩](./context-and-cost.md#responses-原生压缩)）。

常见用法：

- 官方接口和代理地址各存一个，网络不通时换一个；
- 国内、国外线路分开保存，出差时不用改配置；
- 本地推理服务和云端接口并存，简单任务走本地模型；
- 同一家厂商的测试 Key 和正式 Key 分开保存。

不同提供商可以包含相同的模型 ID。dcl 发送请求时同时带上提供商和模型，不会把请求发到另一家的地址，也不会用错 Key。启动时需要同时写清楚，用 `provider::model`：

```bash
dcl -m openrouter::anthropic/claude-sonnet-4.5
```

只写模型 ID 而它在多个提供商下都存在时，dcl 会提示：

```text
Model exists in several providers; select --provider or provider::model
```

提供商保存在数据目录下的 `config/config.json`，与 Desktop 共用。Desktop 里添加的供应商，dcl 执行 `/provider` 时同样会列出来。

## 保存一个提供商：`/provider add`

在交互模式里运行 `/provider add`，按提示逐项填写：

```text
❯ /provider add
Provider setup; /cancel cancels. Enter an API key directly, or the NAME of an environment variable that holds it.
Provider ID: llm-proxy
API:
  1. openai-responses — OpenAI Responses API
  2. openai-completions — OpenAI Chat Completions API
  3. anthropic-messages — Anthropic Messages API
  4. google-generative-ai — Google Gemini API
API (1-4) [1]: 1
Protocol:
  1. openai-responses — Standard OpenAI Responses protocol
  2. openai-codex-responses — Codex Responses (developer input for prompt cache reuse)
  3. azure-openai-responses — Azure OpenAI Responses protocol
Protocol (1-3) [1]: 1
Base URL: http://127.0.0.1:8318/v1
API key, or environment variable name (key:<key> forces a literal key): 123456
  The key will be saved in config.json, readable only by you.
  Listing models from http://127.0.0.1:8318/v1…
Models available from http://127.0.0.1:8318/v1:
   1. deepseek-chat
   2. deepseek-reasoner
   3. qwen3-coder
Model numbers (comma separated; first is default, all for every model) [1]: 1,3
Saved llm-proxy (2 models); the API key is stored in config.json (readable only by you).
Switch this session to llm-proxy now? [Y/n]:
```

各项的含义和校验规则：

| 项目 | 说明 |
|---|---|
| Provider ID | 字母、数字、`-`、`_`，例如 `deepseek` |
| API | 输入 `1`、`2`、`3`、`4` 选择 `openai-responses`、`openai-completions`、`anthropic-messages` 或 `google-generative-ai`；新建默认选 `1`（`openai-responses`），编辑时默认回显当前 API |
| Protocol | 按所选 API 列出具体协议变体；`openai-responses` 下默认选 `1`（`openai-responses`），选 `2`（`openai-codex-responses`）会将系统提示词放入 `input[0]` 的 `developer` 消息并置空顶层 `instructions`，以便多轮会话稳定复用 Prompt Cache |
| Base URL | `http://` 或 `https://` 开头，不能包含账号密码、查询参数或片段。DeepSeek 选择 Anthropic 协议时自动补成 `/anthropic`；OpenCode 的网站地址会自动改成对应协议的接口地址 |
| API Key / 环境变量名 | 可以直接粘贴 Key，也可以填保存 Key 的**环境变量名**。全大写的名字（如 `DEEPSEEK_API_KEY`）按变量名处理，其余输入（如 `123456`、`sk-...`）按 Key 直接保存；有歧义时用 `key:` 或 `env:` 前缀强制指定。DeepSeek 地址默认建议 `DEEPSEEK_API_KEY`，OpenCode 地址默认建议 `OPENCODE_API_KEY`，直接回车即可采用 |
| Model IDs | 先列出接口返回的模型，按编号选择；可以输入多个编号（如 `1,3`）、`all`，也可以直接输入模型 ID。第一个是默认模型 |

- **选择模型**：填好地址和凭据后，dcl 会先向该接口查询可用模型，按 `1`、`2`、`3` 编号列出，输入编号即可，例如 `1,3` 保存第 1 和第 3 个，输入 `all` 保存全部，直接回车保存第 1 个。编号顺序就是列表顺序，排在前面的编号是默认模型。
- **查询不到模型时**：地址不通、凭据还只是未设置的环境变量、或接口不提供模型列表时，dcl 会说明原因，并改为手动输入逗号分隔的模型 ID。手动输入同样有效，不会因此中断保存。
- **答错时**：会说明原因并重新询问，最多 3 次；3 次都不合格时放弃，不保存任何内容。
- **直接填 Key**：Key 写入数据目录 `config/config.json` 的 `api_key` 字段，只有当前用户可读，Desktop 也直接使用，不需要再设置环境变量。换 Key 时重新运行 `/provider edit <ID>`。
- **填环境变量名**：配置里只保存名字，Key 留在环境变量中。变量尚未设置时会提示，选择该提供商前先设置：
  - bash / zsh：`export DEEPSEEK_API_KEY=sk-...`
  - Windows：`setx DEEPSEEK_API_KEY sk-...`，设置后需要打开新的终端。
- **保存后切换**：可以直接把当前会话切换到新的提供商，对话历史保留；再用 `/test` 验证连通性。
- **保存后立即检查**：向导保存后会用第一个模型发一个很小的请求，成功显示 `Connected with <模型>.`；失败时显示原因，但提供商仍然保留，可用 `/provider edit <ID>` 修正。Key 来自环境变量且当前终端没有设置时跳过检查。

OpenCode Go 的模型分属四种协议，一个提供商就能覆盖全部模型，建议直接使用预设：

```text
❯ /provider add opencode-go
```

它不经过通用向导，先读取 `OPENCODE_API_KEY`，再列出全部模型供选择，只用所选模型做连接测试。手填 `https://opencode.ai/v1` 时 dcl 会提示并自动纠正地址，详见[接入 OpenCode Go](./opencode-go.md)。

## 凭据从哪里读取

dcl 不把 API Key 写进会话记录，使用时按下面的顺序确定读哪个环境变量：

1. 启动参数 `--api-key-env <变量名>`；
2. 提供商自己记录的环境变量名，即 `/provider add` 时填写的值，保存在 `settings.apiKeyEnv`；
3. 内置提供商目录为它约定的变量，例如 OpenRouter 用 `OPENROUTER_API_KEY`；
4. 模型来源的默认变量，例如 `deepseek` 开头的模型用 `DEEPSEEK_API_KEY`。

前两项属于显式指定：变量不存在或为空时，dcl 直接报错 `API key environment variable ... is empty or unset`，不会用空 Key 发请求。

如果提供商在 `config/config.json` 里直接保存了 `api_key`（即在 `/provider add` 中直接填 Key，或由 Desktop 添加），且没有设置对应的环境变量时，dcl 会直接使用它，不需要再配置环境变量。该字段是明文，请确保数据目录只有本人可读，不要在共享机器上保存正式 Key。

## 切换与管理提供商：`/provider` 面板

在交互式终端里直接运行 `/provider`，会打开交互式提供商面板，包含 `provider`、`Accounts`、`Models` 三个页面（按 `Tab` 切换，`Esc` 关闭）：

- **`provider` 页面**：顶部输入框支持实时搜索筛选；上方 `connected` 列出已保存的提供商（当前会话提供商带 `•` 标记，显示协议、主机、模型数和凭据状态），下方 `add a connection` 列出常用提供商预设（默认首项为 `OpenCode · OpenAI Responses · opencode.ai`，亦内置 `Openference` 等兼容预设，默认接口 `https://api.openference.com/v1`、环境变量 `OPENFERENCE_API_KEY`）。
  - `↑` / `↓`：选择条目；
  - `Enter`：在已连接提供商上查看并切换其模型；在 `add a connection` 预设上打开预填表单；
  - `Ctrl+A`：打开新增连接表单（`name` / `api` / `protocol` / `address` / `key`，`Tab` 或 `↑`/`↓` 切字段，`←` / `→` 或 `Space` 在 `api` 行切换 `OpenAI` / `OpenAI Responses` / `Anthropic` / `Gemini`，在 `protocol` 行切换对应协议变体，如 `OpenAI Responses` 下的 `openai-responses` / `openai-codex-responses` / `azure-openai-responses`）；填写凭据后按 `Enter` 自动抓取模型列表，同时验证连接：地址连不上、超时或密钥被拒绝（400/401/403）时停在表单上，光标回到出错的那一行并显示原因，改正后才能进入下一步；端点能访问但不提供模型列表时，转到手动填写模型；
  - `Ctrl+E`：编辑选中的已连接提供商（保留并可修改其 `api` 与 `protocol`）；
  - `Ctrl+N`：手动添加连接或模型（跳过自动拉取模型列表）；
  - `Ctrl+D`：删除选中的已连接提供商。
- **抓取模型列表**：拉取后展示每个模型的上下文预算与识图能力（未声明时显示 `capabilities not declared`），直接输入关键字搜索，按 `Space` 多选，按 `Enter` 进入确认页。
- **模型确认页**：按 `Enter`（`connect and use`）保存、测试连接并切换当前会话；`Ctrl+S`（`save only`）仅保存不切换；`Ctrl+O` 展开高级设置（上下文预算、最大输出、识图开关）；`Ctrl+F` 重新从端点拉取模型列表；`Esc` 返回。

### 从 models.dev 添加第三方提供商

1. 在 `/provider` 的 `provider` 页，移到 Google Gemini 下面的 **Known third-party providers · models.dev**，按 `Enter` 展开。目录不重复列出内置预设和已连接的提供商。首次加载时显示 `Fetching models.dev…`，仍可移动或退出；24 小时内直接使用本地缓存。刷新失败但有可用旧缓存时，标题显示 `cached 年-月-日`；没有可用目录时，错误显示在标题上，可按 `Enter` 重试。
2. 每页最多显示 8 家，行内依次是名称、协议、主机和模型数。直接输入名称、ID 或主机的一部分即可筛选；底部的 `Page` 显示筛选后的页码。用 `←` / `→` 翻页，`↑` / `↓` 选行，`Tab` 仍切换面板标签。在标题上再按 `Enter` 可收起目录。
3. 在提供商上按 `Enter`，检查预填的名称、协议和地址，输入 API Key 或提示的环境变量名。按 `Enter` 后可从**目录中的模型**选择，不会用这个 Key 向 models.dev 发请求。按 `Space` 多选，按 `Enter` 到确认页，可核对上下文预算、最大输出和识图能力。最后按 `Ctrl+S` 仅保存，或按 `Enter` 保存并使用；只浏览或取消不会保存提供商。

| 命令 | 作用 |
|---|---|
| `/provider` | 打开交互式提供商面板（非交互终端下列出已启用的提供商并选择） |
| `/provider list` | 只列出已启用的提供商，不切换 |
| `/provider <ID>` | 直接切换到指定提供商 |
| `/provider refresh [ID]` | 刷新模型列表；省略 ID 时刷新当前提供商 |
| `/provider edit <ID>` | 修改已保存的提供商 |
| `/model` | 列出当前提供商的模型并选择 |
| `/model <ID>` / `/model list` | 直接切换 / 只列出 |
| `/model refresh` | 刷新当前提供商的模型列表 |
| `/test` | 用当前提供商和模型发一个很小的请求，确认能连通 |

`/provider` 和 `/model` 都接受列表里的编号，输入编号和输入 ID 效果相同，直接回车保持当前选择。在支持方向键的终端里，`/model` 会打开带 `Search…` 搜索框的选择列表（样式与 `/resume` 一致），列出所有已保存且启用的提供商模型，每项按 `<provider_id>:<model_id>(<effort>)` 显示（当前生效模型带 `✔`）；输入文字实时筛选，`←`/`→` 在不清空搜索词的前提下调整本次会话的思考强度，`Enter` 切换模型并保存强度，`Esc` 取消。

切换时对话历史保留，并保存所选提供商和模型作为新会话的默认值。恢复已有会话时使用该会话保存的选择；显式启动参数仍优先于默认值。

如果当前会话用的是临时提供商，`/model` 会说明原因，并列出已保存的提供商，告诉你用 `/provider <ID>` 切换过去。

## 刷新模型列表

上游新增或下线模型后，不需要重新运行 `/provider add`，也不用重启 dcl：

- `/model refresh` 刷新当前提供商的模型列表。
- `/provider refresh <ID>` 刷新指定提供商；省略 ID 时与 `/model refresh` 相同。

刷新按上游返回的完整模型列表同步。上游新出现的模型会加入配置并默认启用；上游不再返回的模型会从该提供商中移除，包括手工添加过的模型。相同 ID 的模型保留本地名称、启用状态、上下文窗口和协议等设置。刷新只改模型列表，地址和凭据保持原样。上游响应不完整时整次刷新会失败，不会用部分结果删除模型：缺少模型 ID、ID 无法保存、分页字段类型错误或分页中途失败都属于这种情况。

如果当前模型被移除，dcl 会在保存前要求选择替代模型，选择后立即切换，对话历史保留。有选择列表时，`Enter` 确认当前高亮项，`Esc` 取消整次刷新，配置不写入任何改动；没有选择列表、改为输入编号或 ID 时，直接回车即取消。输入 `/cancel` 或在查询过程中按 `Ctrl+C` 同样取消。默认模型失效时同样要求选择替代项，可以复用本次刷新选择的模型；刷新前就已经失效的默认模型也会被发现。刷新其他提供商的列表不会切换当前会话。

一次刷新对整次查询使用 20 秒总预算（不是单次请求），查询和替代选择都完成后才写入。地址不通、鉴权失败、返回空列表、分页失败、响应不是 JSON、响应不完整或超过总预算时，dcl 会报告原因并保持配置不变，错误信息不包含 Key 或分页令牌。

错误信息里的 Key 会被隐去，包括上游把它原样回显、做 URL 编码（`%2D` 之类）或 Base64 编码后回显的情况；Base URL 路径中出现的 Key 也会一并隐去，查询地址和令牌同样不会出现在提示里。

Anthropic 和 Gemini 会读完所有分页。OpenAI 兼容接口通常一次返回全部模型；如果响应声明还有下一页，dcl 会拒绝这次刷新并说明原因，而不是只同步第一页。多协议提供商（例如每个模型走不同地址或协议）暂不支持刷新，会明确提示；需要刷新时请改用单协议的提供商或对应的预设。

刷新前请确认凭据可用：直接保存在配置里的 Key 可以直接使用；来自环境变量的 Key 需要在启动 dcl 的终端里设置好。

dcl 的偏好文件和配置文件都先写入临时文件再一步替换。刷新过程中断或保存失败时，之前保存的模型列表、默认模型和偏好设置保持可用，不会被写坏。

## 启动参数

| 参数 | 作用 |
|---|---|
| `-m, --model <ID>` | 模型 ID，也可以写成 `provider::model` |
| `--provider <ID>` | 使用已保存的提供商 |
| `--api-format anthropic\|openai` | 临时提供商使用的协议 |
| `--base-url <URL>` | 临时覆盖接口地址，不写入配置 |
| `--api-key-env <变量名>` | API Key 所在的环境变量；不要把 Key 写在参数里 |
| `--max-tokens <n>` | 每次回复的输出上限，见[输出上限与自动续写](./output-limit.md) |
| `--effort off\|low\|medium\|high\|xhigh\|max` | 思考强度 |

## 非交互地选择默认模型和修改 CLI 提供商：`dcl config`

```bash
dcl config show                           # 查看生效的配置，凭据会被隐藏
dcl config set model 'local::qwen3-32b'   # 选择已保存的 local 提供商下的模型
dcl config set model deepseek-flash       # 在 cli 提供商下添加或选择模型
dcl config reset                          # 只删除 CLI 管理的提供商和偏好
```

用 `提供商ID::模型ID` 选择已有模型时，提供商和模型都必须已启用。成功后会显示 `Updated model: local::qwen3-32b`，只更新新会话的默认模型，不改提供商配置。找不到或已停用时，命令会提示可用的提供商或模型，不保存更改。

只写模型名和写 `cli::模型名` 都指向 CLI 管理的 `cli` 提供商。`base_url`、`api_format`、`api_key` 和 `max_tokens` 也只修改这个提供商，不会切换默认模型。比如默认模型是 `local::qwen3-32b` 时，`dcl config set base_url ...` 不会修改 `local` 的地址。

## 手工编辑 `config.json`

需要批量调整，或者想把配置复制到另一台机器时，可以直接编辑数据目录下的 `config/config.json`。保存后执行 `/provider` 就能看到新的提供商，不需要重启。

```json
{
  "providers": [
    {
      "id": "deepseek",
      "name": "DeepSeek",
      "provider_type": "openai",
      "api_key": null,
      "base_url": "https://api.deepseek.com",
      "models": [
        {
          "id": "deepseek-flash",
          "name": "DeepSeek Flash",
          "enabled": true,
          "max_tokens": 8192,
          "supports_vision": false,
          "supports_text": true,
          "supports_tools": true,
          "supports_streaming": true,
          "context_window": 128000,
          "api": null
        }
      ],
      "enabled": true,
      "is_default": false,
      "settings": { "apiKeyEnv": "DEEPSEEK_API_KEY" }
    },
    {
      "id": "local",
      "name": "本地推理服务",
      "provider_type": "openai",
      "api_key": null,
      "base_url": "http://127.0.0.1:8000/v1",
      "models": [
        {
          "id": "qwen3-32b",
          "name": "Qwen3 32B",
          "enabled": true,
          "max_tokens": 8192,
          "supports_vision": false,
          "supports_text": true,
          "supports_tools": true,
          "supports_streaming": true,
          "context_window": 131072,
          "api": null
        }
      ],
      "enabled": true,
      "is_default": false,
      "settings": { "apiKeyEnv": "LOCAL_API_KEY" }
    }
  ],
  "default_provider_id": "deepseek"
}
```

各字段的作用：

- `id`：唯一标识，只能使用字母、数字、`-`、`_`，切换时用它，例如 `/provider local`。
- `provider_type`：接口协议，`openai` 或 `anthropic`；使用 Gemini 协议时由向导写入 `settings.builtinId`，手写配置一般用不到。
- `base_url`：以 `http://` 或 `https://` 开头，可以带 `/v1` 等路径，不要带账号密码和查询参数。
- `api_key`：直接保存 Key，适合个人机器；写成 `null` 表示从环境变量读取。
- `settings.apiKeyEnv`：环境变量名，和 `api_key` 二选一。两者都写时命令行优先用环境变量，变量没设置会直接报错。
- `models[].id`：发给接口的真实模型 ID；`name` 只用于显示。
- `models[].enabled`：设为 `false` 后不出现在 `/model` 列表里。
- `models[].context_window`：上下文窗口，用来判断什么时候压缩历史；`max_tokens` 是单次输出上限，不填时按 8192 处理。
- `gpt-6-astra` 未填写 `context_window` 时默认使用 256000 tokens（256K），已保存但未设置窗口的模型也会在运行时使用该默认值；显式设置的窗口保持优先。上下文窗口与单次输出上限分别配置。
- `models[].reasoning_replay`：Responses 推理项的回放能力，可选 `none`、`encrypted`、`plaintext`、`both`。未填写时按模型名推断：`gpt-4.1`、`gpt-4o`、`gpt-5`、`gpt-6`、`o1`、`o3`、`o4`、`codex`、`chatgpt` 开头的模型为 `both`，其余为 `plaintext`。`plaintext` 和 `both` 允许切换模型后继续发送异源明文摘要，`encrypted` 只在同一提供商和模型内回放，`none` 完全关闭回放。某个端点拒绝异源明文时，把它设为 `encrypted`。
- `enabled`：整个提供商设为 `false` 后，`/provider` 不再列出。
- `default_provider_id`：新会话默认使用的提供商，也可以给某个提供商写 `is_default: true`。

JSON 写错时，启动会报 `Invalid config` 并指出文件位置；dcl 不会用默认配置覆盖损坏的文件，改回来即可。

## 相关文档

- [接入 DeepSeek](./deepseek.md)
- [接入 OpenCode Go](./opencode-go.md)
- [数据目录](./data-directory.md)：`config/config.json` 和会话数据的位置
- [状态查看](./status.md)：查看当前使用的提供商、模型和接口地址

## 使用 Responses 接口

在 `/provider add` 或 `/provider edit <ID>` 中，API 默认选中 `1`（`openai-responses`），随后再选择 Protocol：

- `1. openai-responses`（默认）：标准 Responses 协议，系统提示词发送在顶层 `instructions` 字段；
- `2. openai-codex-responses`：针对 Codex Responses 兼容端点的缓存复用模式，将系统提示词前置为 `input[0]` 的 `role: "developer"` 消息并将顶层 `instructions` 置为 `""`（详见 [Responses 协议中系统提示词位置对 Prompt Cache 的影响与设计说明](../development/responses-instructions-prompt-cache.md)）；
- `3. azure-openai-responses`：Azure OpenAI Responses 协议。

填写服务商提供的 API 根地址，例如 `https://api.openai.com/v1`，再选择模型。请求发送至该根地址下的 `/responses`；模型列表仍通过 `/models` 查询，不提供列表的服务可以手动输入模型 ID。

`openai-completions` 使用 Chat Completions 协议。第三方声明兼容 OpenAI 时，请按其文档选择实际支持的接口。Responses 支持工具调用及流式输出（含首字节前断连自动重试），切换协议后保留会话历史。发送历史时会把过长的工具调用标识映射为稳定的短标识，保持调用与结果配对。

### Responses 推理状态与跨轮回放

使用 `openai-responses`（`store: false` 无状态传输）时，dcl 会按下述规则保留并回放推理项。回放范围由目标模型的 `reasoning_replay` 能力决定，字段含义见[手工编辑 config.json](#手工编辑-config-json)。

- **同源推理项原样回放**：同一提供商和模型签发的推理项按原始顺序回放。携带 `encrypted_content` 的项，以及经透传代理只返回明文 `summary` / `content` 的项（如 `deepseek-v4.1-flash`），都会保留；只有空壳字段的项会被丢弃。dcl 不会在本地伪造推理 ID，也不会把展示用的思考文本当作推理项发送。
- **异源推理项按能力降级**：切换提供商或模型后，密文和 `id` 都属于签发方，不能复用。目标模型为 `plaintext` 或 `both` 时，dcl 会剥掉 `encrypted_content` 和 `id` 后发送明文部分；目标为 `encrypted` 或 `none`、或者该项只有密文时，整条省略。保留异源 `id` 会让按 ID 解析服务端状态的接口直接报 `Item with id ... not found`，所以即使目标接受明文也不能带。
- **跨用户轮次持久化**：主请求完成且服务端返回了非空推理项时，dcl 会将该步的推理状态随请求轨迹持久化保存在会话数据库中；`encrypted_content` 与明文 `summary` / `content` 都满足保存条件。在同一提供商和模型内发起下一轮对话、恢复会话或分支会话（fork）后，历史中各工具步及最终回复步保存的推理项会自动恢复并继续回放；未经数据库持久化确认的状态会在边界校验时剥离。
- **轮内中途插队与自动压缩重载**：当模型还在工具循环中执行、用户发送排队/插队（steer）消息或触发轮内历史重载前，共享核心引擎会先将本轮已完成步骤的请求快照（包含推理项）统一刷新进 `session.db`，CLI、Desktop、子代理与 SDK 共享这一行为，不会因中途重载而丢失当轮前几步的推理状态或破坏前缀缓存。

服务端是否返回推理项由模型和思考强度决定，没有返回推理项的轮次自然也没有可回放的内容。例如 `gpt-6.2-astra` 经本地 Responses 代理在 `--effort high` 时返回 0 条推理项，`--effort max` 时同时返回 `encrypted_content` 和明文 `summary`。

## 流式请求超时与重试

流式模型请求默认允许 **300 秒读取空闲**，包括等待响应头，以及响应正文迟迟没有新数据的情况。只要模型持续返回数据，整段回复可以超过 300 秒。非流式模型请求仍使用 300 秒的总时限。

所有流式模型请求共享进程级 HTTP/1.1 keep-alive 连接池（按重定向策略与单次替换语义分开），同一协议、主机和端口的相邻请求在连接仍空闲时直接复用 TCP/TLS，避免重复握手。连接在池中保持空闲的上限由 `[http].pool_idle_timeout_secs` 控制，默认 **300 秒**（服务端可能更早关闭空闲连接）。

所有内置流式协议（`openai-completions`、`openai-responses`、`openai-codex-responses`、`anthropic-messages`、`google-generative-ai`、`bedrock-converse-stream`）均支持在收到正文内容前自动重连。网络、HTTP 与内容前的断流重试共用同一尝试额度（默认 `max_retries = 7`，包括首次请求在内最多 8 次）。若在正文开始前收到流内瞬时过载/限流错误（如 `server_is_overloaded`、`service_unavailable_error`、`rate_limit_exceeded`）或携带 `retry-after` / `retry-after-ms` 的错误事件，dcl 会按服务端指定的等待时长（上限 300 秒，可随时取消）自动重试。Chat Completions 仅返回助手角色后断流时，仍可使用剩余额度重连。思考内容、工具参数与有效文本均算内容；正文开始后或收到非瞬时错误、结束标记时，不会触发内容前重连。

在启动目录的 `config/orchestration.toml` 中调整 `[http]`，然后重新启动 dcl（这些参数与代理环境变量都在共享客户端首次构建时读取，运行期修改不会生效）。通过 `-C` 指定目录时，以切换后的工作目录为准。已有文件只需修改其中的 `[http]`；新建文件时可使用以下完整示例，把读取空闲时间设为 120 秒、连接池空闲时长设为 300 秒，并开启内容后超时恢复：

```toml
[tool_loop]
[tools]
[memory]
[bridge]
[logging]
[telemetry]

[http]
request_timeout_secs = 120
pool_idle_timeout_secs = 300
post_content_timeout_recovery = true
```

`request_timeout_secs` 和 `pool_idle_timeout_secs` 都必须是正整数。任一项设为 `0` 时，流式请求都会在连接模型前报告配置错误。

`post_content_timeout_recovery` 默认是 `false`。正文在已有内容后空闲超时时，默认保留部分回复并将本轮标为失败。设为 `true` 后，内置和直连的 Chat Completions 模型可在还有尝试额度且未收到结束标记或提供商错误时，丢弃未提交的部分输出，再请求当前模型步骤一次。每轮最多恢复一次，可在等待时取消，先前完成的工具调用不会重做。启用期间，适用步骤的正文和思考会在该步骤结束时显示。

这项恢复只处理收到内容后的正文读取超时。收到内容后遇到提前 EOF 等其他流错误时，不会触发这项恢复。Chat Completions 响应如果在产生内容前就结束，符合条件时仍可按常规规则在尝试额度内重试。

## 请求追踪与思考强度

模型请求会携带真实客户端信息和追踪 ID，便于在代理日志中按会话定位请求：

- `user-agent`、`x-app`、`originator` 标识 dcl 或 Desktop；`x-dcl-runtime`、`x-dcl-os`、`x-dcl-arch` 描述运行环境。
- `x-dcl-session-id` 对应当前会话 ID，恢复会话后保持不变。子代理使用自己的会话 ID，可取得父会话关系时附带 `x-parent-session-id`。
- `x-dcl-request-kind` 标识请求用途，包括 `turn`、`compaction` 和 `web-search`。压缩和供应商原生搜索也可以用会话 ID 与主请求关联。
- `x-dcl-turn-id` 标识一次引擎执行。同一轮工具循环中的多个模型请求共享它；新一轮或恢复执行会生成新值。
- `x-request-id` 与 `x-client-request-id` 标识一次模型请求，主循环中的值与请求详情中的 ID 一致。同一请求的网络重试保留此 ID；`x-dcl-retry-count` 从 `0` 开始递增。

工具调用 ID、消息 ID、供应商响应 ID 各自用于工具配对、消息存储和响应定位，不能代替会话 ID。一个模型请求可能包含多条历史消息和多个工具结果，因此不使用单一消息 ID 作为请求头。

在交互会话中输入 `/effort xhigh`，当前会话和以后直接运行 `dcl` 新建的会话都会使用 `xhigh`。不带参数的 `/effort` 可以查看当前强度。新建会话时，`dcl --effort low` 只为这次启动指定 `low`，不会改写记住的档位。恢复旧会话会保留该会话自己的设置。输入 `/effort default` 可清除记住的档位，让以后的新会话重新跟随模型默认值。

以 `xhigh` 为例，走 Anthropic Messages 兼容接口的非 Claude 模型或别名会发送：

```json
{
  "thinking": { "type": "adaptive" },
  "output_config": { "effort": "xhigh" }
}
```

支持自适应思考的 Claude 型号使用相同的 effort 字段；旧式 Claude 型号继续使用其支持的 `thinking.budget_tokens`。结构化输出的 `output_config.format` 与 effort 可同时保留。OpenAI Chat Completions 使用 `reasoning_effort`，Responses 使用 `reasoning.effort`。最终可用级别由所选模型和服务端决定。

排查代理链路时，用会话 ID 找到请求，再分别查看入口请求体与上游请求体；协议转换后字段名称可能不同。
