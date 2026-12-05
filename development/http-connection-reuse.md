# 大模型 HTTP 连接复用实现规范

## 0. 给实现会话的说明

- 代码仓库：`D:\code\project\project-harven\deepseek-code`（下文路径都相对它）。
- 先读仓库根目录的 `AGENTS.md`，再读本规范；两者冲突时以代码现状和 `AGENTS.md` 为准，并停下来报告冲突。
- 本规范只做一件事：让所有大模型**流式**请求共享进程级 HTTP 连接池，并让连接池的空闲时长可配置。不要顺手改供应商选择、路由、重试预算、`single_post` 语义或 UI。
- 文中的行号是 2026-11-25 的现状；代码可能已经漂移，落地时用函数名和符号定位，不要盲目按行号改。
- 改动集中在 `crates/core`。完成后按 `docs/cli-regression-tests.md` 与 `docs/desktop-regression-tests.md` 选跑回归，并在任务记录里为每条验收项留下命令、结果与证据。

## 1. 背景与目标

大模型请求全部走 `reqwest`。传输层本身支持 HTTP/1.1 keep-alive，但当前代码的**客户端生命周期**让连接几乎无法跨请求复用：

- 内置供应商（`builtin_id` 非空，例如 deepseek、openai、google、bedrock 等目录项）的每一次模型请求都会新建 `reqwest::Client`，因此每次都要重新做 TCP + TLS 握手。
- `ToolLoopExecutor` 每个用户轮次新建，`OpenAIClient` / `AnthropicClient` 也随之新建；即便实例内部用 `OnceLock` 缓存了流式客户端，缓存也活不过一轮。
- 标题生成、压缩摘要、后续建议、权限分类、多代理、Hook 等旁路请求各自新建客户端，彼此不共享。
- 唯一比较接近复用的情况是自定义（非内置）供应商：同一轮工具循环内复用同一个客户端实例；跨轮仍然新建。

目标：

1. 所有模型**流式**请求共享进程级连接池；同一个 origin 的相邻请求在连接仍空闲时直接复用 TCP/TLS。
2. 保留当前每条路径的语义差异：重定向策略、`single_post` 的“一次物理 POST”保证、读空闲超时、请求级重试预算都不变。
3. 新增 `[http].pool_idle_timeout_secs`，默认 `300` 秒，允许用户按网络环境调整；空闲连接数设一个有界上限。
4. 让收益可验证：用本机回环 keep-alive 服务器统计 accept 次数，断言两次顺序请求只建立一次连接。

成功标准：同一个 provider host 上，两次流式模型请求在 `pool_idle_timeout_secs` 内完成时，第二次请求不再新建 TCP 连接；跨用户轮次、同一轮工具循环、标题/压缩/建议/多代理等路径都自动受益。

## 2. 现状与证据

### 2.1 传输层事实

`crates/core/Cargo.toml:12`：

```toml
reqwest = { version = "0.12", features = ["json", "stream", "multipart", "rustls-tls", "blocking"], default-features = false }
```

- 解析到的版本是 `reqwest 0.12.28`。
- 没有启用 `http2` feature；`cargo tree -p deepseek-code-core -e features` 中 hyper 只有 `http1`。因此模型流量全部是 **HTTP/1.1 keep-alive**，没有多路复用。
- `crates/core/src/native_engine/model_http.rs:59-64` 只设置 `read_timeout` 和重定向策略，没有改连接池参数，使用 reqwest 默认值：

| 参数 | 默认值 | 来源 |
|---|---:|---|
| `pool_idle_timeout` | 90 秒 | `reqwest-0.12.28/src/async_impl/client.rs:301` |
| `pool_max_idle_per_host` | `usize::MAX` | 同上 |
| `tcp_keepalive` | 15 秒 | 同上 |

代码没有设置 `Connection: close`；该头只出现在测试夹具里。

### 2.2 客户端在哪里创建

| 调用点 | 代码位置 | 当前行为 |
|---|---|---|
| 主对话，内置供应商 | `openai_client.rs:543-560` → `provider_runtime::stream_body` | `builtin_vision = Some(...)`，每次都走 `model_http::streaming_client(Redirect::None)`，**每个请求新建客户端** |
| 主对话，自定义 OpenAI 兼容供应商 | `openai_client.rs:670-674` → `self.streaming_client()` | 每个 `OpenAIClient` 实例用 `OnceLock` 缓存一个 `Redirect::Default` 客户端 |
| 主对话，自定义 Anthropic 供应商 | `anthropic_client.rs:535-539` → `self.streaming_client()` | 每个 `AnthropicClient` 实例缓存一个 `Redirect::None` 客户端 |
| 内置供应商的非流式 `send_message` | `openai_client.rs:248-275` → `provider_runtime::stream_with_options` | `provider_runtime.rs:260` 每次新建客户端 |
| 标题生成 | `engine_core.rs:2167,2195` | 每次 `OpenAIClient::new()` / `AnthropicClient::new()` |
| 压缩摘要 | `generation.rs:1542,1609` | 每次新建客户端 |
| 后续建议 / 内置视觉请求 | `followup.rs:109-141` | 每次新建，或使用独立的 `single_post` 客户端 |
| 权限分类 | `auto_permissions.rs:459,504` | 每次新建 |
| 多代理 / 子代理 / Hook | `multiagent/mod.rs`、`services/tool_hooks_*.rs` | 每次新建 |
| 替换请求 / suggestion guard | `openai_client.rs:670-674`、`anthropic_client.rs:535-539`、`provider_runtime.rs:290-294` | 使用 `single_post_client()`（禁重定向、禁 reqwest 内部重试） |

### 2.3 当前复用矩阵

| 场景 | 能否复用 TCP/TLS | 原因 |
|---|---|---|
| 内置供应商，同一轮内相邻两次模型请求 | 否 | 每次请求新建 `Client` |
| 自定义供应商，同一轮内相邻两次模型请求 | 是 | 实例内 `OnceLock` 缓存 |
| 跨用户轮次（任何供应商） | 否 | 每轮新建 `ToolLoopExecutor` 与客户端 |
| 标题 / 压缩 / 建议 / 分类 / 多代理 / Hook | 否 | 每次新建 |
| 同一次请求的重试 | 部分 | 同一次请求内复用同一客户端，但连接级失败后仍需新建 |
| 取消或流提前 drop | 否 | 响应体未读完，连接无法回池 |

### 2.4 结论

问题不在 reqwest，而在客户端对象的生命周期。只要把流式客户端提升到进程级缓存，所有调用点都会自动汇聚到同一个池；剩下需要刻意保留差异的只有**重定向策略**和 **`single_post` 语义**。

## 3. 范围

### 3.1 做

- 在 `model_http` 内建立进程级共享客户端缓存，按重定向策略区分。
- 让 `OpenAIClient` / `AnthropicClient` 的 `streaming_client()` / `single_post_client()` 返回共享客户端；测试注入 `stream_override` 仍然优先。
- 新增 `[http].pool_idle_timeout_secs`，默认 `300`，启动期校验，`0` 在发请求前报配置错误。
- 设置 `pool_max_idle_per_host` 固定上限（建议每个共享池每 host `32`），避免大量并发 Agent 把空闲 socket 无限保留。
- 增加连接复用、重定向策略隔离、`single_post` 语义、配置校验的测试。
- 同步 `config/orchestration.toml` 注释、`docs/cli-regression-tests.md` 与用户文档中的 `[http]` 说明。

### 3.2 不做

- 不启用 HTTP/2 或 HTTP/3；不改变“HTTP/1.1 一次一条连接”的并发模型。
- 不改变 `request_timeout_secs` 的语义（每次读取的空闲超时），也不把它当作连接池参数。
- 不改变重试预算、退避、内容后超时恢复、`single_post` 的一次物理 POST 保证。
- 不改供应商目录、模型选择、请求头、鉴权或代理配置。
- 不为每个 provider / model 单独建池；池的 key 仍是 reqwest 的 scheme + host + port。
- 不强制复用：服务端 `Connection: close`、取消、超时都允许连接关闭。

## 4. 目标设计

### 4.1 进程级 `SharedClients`

在 `crates/core/src/native_engine/model_http.rs` 内新增：

```rust
use std::sync::OnceLock;
use std::time::Duration;

const POOL_MAX_IDLE_PER_HOST: usize = 32;

struct SharedClients {
    follow_redirects: OnceLock<std::result::Result<reqwest::Client, String>>,
    no_redirects: OnceLock<std::result::Result<reqwest::Client, String>>,
    single_post: OnceLock<std::result::Result<reqwest::Client, String>>,
}

static SHARED: SharedClients = SharedClients {
    follow_redirects: OnceLock::new(),
    no_redirects: OnceLock::new(),
    single_post: OnceLock::new(),
};
```

要点：

- `OnceLock` 存 `Result<Client, String>`，因为 `anyhow::Error` 不能克隆；取出时用 `anyhow::Error::msg` 还原。
- 构建失败也会被缓存，后续请求得到同一个配置错误，不会重复尝试建连。
- `get_or_init` 在并发首次调用时可能多构建一个客户端，最终只保留一个；无害。

### 4.2 为什么不能只用一个客户端

当前不同路径的重定向语义不同，必须保留：

- `OpenAIClient::streaming_client()` 使用 `Redirect::Default`（`openai_client.rs:181`），历史上就允许有限次重定向。
- `AnthropicClient`、`provider_runtime`、`followup` 使用 `Redirect::None`（`anthropic_client.rs:186`、`provider_runtime.rs:260,293`、`followup.rs:123`）。
- `single_post_client` 使用 `Policy::none()` + `retry(reqwest::retry::never())`，保证一次授权替换只产生一次物理 POST。

因此缓存分成三个槽：

| 槽 | 构建方式 | 使用者 |
|---|---|---|
| `follow_redirects` | `Client::builder().read_timeout(...).redirect(Policy::default())` | 自定义 OpenAI 兼容供应商的主对话 |
| `no_redirects` | 同上，`Policy::none()` | 内置供应商、Anthropic、`provider_runtime`、`followup` |
| `single_post` | 同上，`Policy::none()` + `retry(never)` | 替换请求、suggestion guard |

不要把 `single_post` 并入普通池，否则两个语义会混在一起，后续很容易误改。

### 4.3 构建参数

新增统一的构建函数，所有流式客户端都带相同的池参数：

```rust
fn build_streaming_client(
    idle: Duration,
    pool_idle: Duration,
    redirect: Redirect,
) -> Result<reqwest::Client> {
    if idle.is_zero() {
        bail!("model stream idle timeout must be positive");
    }
    if pool_idle.is_zero() {
        bail!("model pool idle timeout must be positive");
    }
    reqwest::Client::builder()
        .read_timeout(idle)
        .pool_idle_timeout(pool_idle)
        .pool_max_idle_per_host(POOL_MAX_IDLE_PER_HOST)
        .redirect(redirect.policy())
        .build()
        .context("building the model streaming client")
}
```

`single_post` 使用同样的池参数，再追加：

```rust
fn build_single_post_client(idle: Duration, pool_idle: Duration) -> Result<reqwest::Client> {
    if idle.is_zero() {
        bail!("model stream idle timeout must be positive");
    }
    if pool_idle.is_zero() {
        bail!("model pool idle timeout must be positive");
    }
    reqwest::Client::builder()
        .read_timeout(idle)
        .pool_idle_timeout(pool_idle)
        .pool_max_idle_per_host(POOL_MAX_IDLE_PER_HOST)
        .redirect(reqwest::redirect::Policy::none())
        .retry(reqwest::retry::never())
        .build()
        .context("building the single-attempt model streaming client")
}
```

### 4.4 配置读取与校验

新增两个辅助函数，保持现有 `configured_idle()` 的失败先行语义：

```rust
pub(super) fn configured_idle() -> Result<Duration> {
    crate::config::OrchestrationConfig::init_global()?;
    idle_seconds(crate::config::OrchestrationConfig::request_timeout_secs())
}

fn configured_pool_idle() -> Result<Duration> {
    crate::config::OrchestrationConfig::init_global()?;
    pool_idle_seconds(crate::config::OrchestrationConfig::pool_idle_timeout_secs())
}

fn idle_seconds(seconds: u64) -> Result<Duration> {
    if seconds == 0 {
        bail!("[http].request_timeout_secs must be positive; zero would abort every model stream as soon as it is idle");
    }
    Ok(Duration::from_secs(seconds))
}

fn pool_idle_seconds(seconds: u64) -> Result<Duration> {
    if seconds == 0 {
        bail!("[http].pool_idle_timeout_secs must be positive; zero would close every idle model connection immediately");
    }
    Ok(Duration::from_secs(seconds))
}
```

对外入口：

```rust
pub(super) fn streaming_client(redirect: Redirect) -> Result<reqwest::Client> {
    let slot = match redirect {
        Redirect::Default => &SHARED.follow_redirects,
        Redirect::None => &SHARED.no_redirects,
    };
    slot.get_or_init(|| {
        let idle = configured_idle().map_err(|error| format!("{error:#}"))?;
        let pool = configured_pool_idle().map_err(|error| format!("{error:#}"))?;
        build_streaming_client(idle, pool, redirect).map_err(|error| format!("{error:#}"))
    })
    .clone()
    .map_err(anyhow::Error::msg)
}

pub(super) fn single_post_client() -> Result<reqwest::Client> {
    SHARED
        .single_post
        .get_or_init(|| {
            let idle = configured_idle().map_err(|error| format!("{error:#}"))?;
            let pool = configured_pool_idle().map_err(|error| format!("{error:#}"))?;
            build_single_post_client(idle, pool).map_err(|error| format!("{error:#}"))
        })
        .clone()
        .map_err(anyhow::Error::msg)
}
```

`streaming_client_with_idle(idle, redirect)` 保留给测试使用，保持现有签名，内部调用 `build_streaming_client(idle, Duration::from_secs(90), redirect)` 即可；不要让它读写全局缓存，否则测试之间会互相污染。`single_post_client_with_idle` 如果落地后没有调用方，直接删除。

### 4.5 客户端结构体的调整

`crates/core/src/native_engine/openai_client.rs`：

- 删除 `stream_client: OnceLock<Client>` 和 `single_client: OnceLock<Client>` 字段及初始化。
- 保留 `stream_override: Option<Client>`，测试注入仍然优先。
- `streaming_client()` / `single_post_client()` 改为直接返回 `model_http` 的共享客户端：

```rust
pub(super) fn streaming_client(&self) -> Result<Client> {
    if let Some(client) = &self.stream_override {
        return Ok(client.clone());
    }
    super::model_http::streaming_client(super::model_http::Redirect::Default)
}

pub(super) fn single_post_client(&self) -> Result<Client> {
    if let Some(client) = &self.stream_override {
        return Ok(client.clone());
    }
    super::model_http::single_post_client()
}
```

`crates/core/src/native_engine/anthropic_client.rs` 做同样处理，但 `streaming_client()` 使用 `Redirect::None`。`AnthropicClient` 原本没有 `single_client` 字段，不需要新增。

`provider_runtime.rs`、`followup.rs`、`generation.rs`、`multiagent`、Hook 等调用点**不需要改**：它们要么调用 `model_http::streaming_client(...)`，要么通过上面两个客户端的方法拿到共享实例，自然受益。

### 4.6 生命周期与配置固化

- 共享客户端在进程内第一次调用时构建，之后所有 `Client::clone()` 都指向同一个连接池。
- `request_timeout_secs` 与 `pool_idle_timeout_secs` 在首次构建时读取，运行期修改 `config/orchestration.toml` 需要重启进程才生效。这与当前 `OrchestrationConfig` 的全局 `OnceCell` 行为一致，但影响范围从“单个客户端实例”扩大到“整个进程”，必须在配置注释和用户文档里写明。
- `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` 也在首次构建时被 reqwest 读取；同一进程内后续修改环境变量不会生效。这是可接受的现状，但要在风险说明里列出。

## 5. 代码改造清单

### 5.1 `crates/core/src/native_engine/model_http.rs`

1. 新增 `OnceLock` 导入、`POOL_MAX_IDLE_PER_HOST` 常量、`SharedClients` 与 `SHARED`。
2. 新增 `build_streaming_client` / `build_single_post_client`。
3. 新增 `configured_pool_idle` / `pool_idle_seconds`。
4. 重写 `streaming_client` / `single_post_client` 为共享缓存入口。
5. 保留 `streaming_client_with_idle` 作为测试辅助；删除不再使用的 `single_post_client_with_idle`。
6. 文件头注释补充“进程级共享连接池”的说明，避免以后有人再把客户端建回每次请求。

### 5.2 `crates/core/src/native_engine/openai_client.rs`

1. 结构体删除 `stream_client`、`single_client`。
2. `new()` 删除对应初始化。
3. `streaming_client()` / `single_post_client()` 按 4.5 改写。
4. `with_http_client` 保持不变；`stream_override` 仍然同时覆盖流式与 `single_post`。

### 5.3 `crates/core/src/native_engine/anthropic_client.rs`

1. 结构体删除 `stream_client`。
2. `new()` 删除对应初始化。
3. `streaming_client()` 按 4.5 改写，使用 `Redirect::None`。
4. `send_message_stream*` 与 `stream_body` 不需要改。

### 5.4 `crates/core/src/config/mod.rs`

1. `HttpConfig` 新增：

```rust
#[serde(default = "default_pool_idle_timeout_secs")]
pub pool_idle_timeout_secs: u64,
```

2. 新增默认值工厂：

```rust
fn default_pool_idle_timeout_secs() -> u64 { 300 }
```

3. `Default for OrchestrationConfig` 的 `http` 初始化补上该字段。
4. 新增访问器：

```rust
pub fn pool_idle_timeout_secs() -> u64 { Self::get().http.pool_idle_timeout_secs }
```

5. 更新 `test_default_values`，并新增缺省键、显式值、旧文件兼容的解析测试。

### 5.5 `config/orchestration.toml`

在 `[http]` 段、`request_timeout_secs` 之后增加：

```toml
# How long an idle keep-alive connection stays in the model client pool.
# Must be positive. Reuse only happens for the same scheme + host + port and
# only while the connection is still idle; servers may close it earlier.
pool_idle_timeout_secs = 300
```

### 5.6 P1（可选，不阻塞本规范）

把 `OpenAIClient::new()` / `AnthropicClient::new()` 里那个 300 秒总超时的 `self.client` 也做成进程级共享（例如 `model_http::buffered_client()`）。它只影响自定义供应商的非流式 `send_message`、标题/压缩和权限分类；收益小于流式池，建议单独 PR，避免和主改动混在一起。

## 6. 改动后的复用场景

前提始终是：**同一个 scheme + host + port**、连接已完整读完并归还连接池、距上次使用不超过 `pool_idle_timeout_secs`。

### 6.1 会复用

| 场景 | 说明 |
|---|---|
| 内置供应商同一轮内的相邻模型请求 | 工具执行耗时小于池空闲时长时，直接复用 |
| 连续两轮用户对话 | 默认 300 秒窗口覆盖大多数对话间隔 |
| 快速追问、steer、Hook 唤醒 | 主请求刚结束就发起，几乎必然复用 |
| 同一次请求的重试 | 同一个客户端，HTTP 状态重试可直接复用 |
| 标题生成、压缩摘要（内置供应商） | 走 `provider_runtime` 的共享 `Redirect::None` 池 |
| 后续建议、内置视觉请求 | 走共享 `Redirect::None` 池 |
| 多代理、子代理、后台 Task、Hook（流式） | 与主对话共享池；不同轮次、不同 executor 都不再新建客户端 |
| 同一 host 上的多个 provider 配置 | 池只按 origin 区分，凭据仍按请求头携带 |
| 并发请求结束后的下一次请求 | 空闲连接被任意请求取用 |

### 6.2 不会复用

| 场景 | 原因 |
|---|---|
| 相邻请求间隔超过 `pool_idle_timeout_secs` | 连接已被客户端关闭 |
| 工具执行时间超过池空闲时长 | 同一轮内也会断开 |
| 不同 provider / 不同 base_url / 不同端口 | 池按 origin 区分 |
| 替换请求、suggestion guard | 使用独立的 `single_post` 池 |
| 自定义供应商的非流式 `send_message` | 仍使用每实例的 300 秒缓冲客户端；P1 才共享 |
| 自定义供应商的标题 / 压缩 | 同上，走 `self.client` |
| 响应体被取消或提前 drop | 连接无法回池 |
| 服务端返回 `Connection: close` | 由服务端决定 |
| 并发数超过空闲连接数 | HTTP/1.1 没有多路复用，必须新建 |
| 冷启动第一个请求 | 池为空 |

### 6.3 容易误判的边界

- **不是“永远复用”**：默认 300 秒只是上限；服务端 keep-alive 更短时，连接会先被对端关闭。hyper 会检测并丢弃失效连接，重试层仍是最终兜底。
- **不是“并发也只开一条”**：HTTP/1.1 没有多路复用；共享池只节省“空闲后再用”的握手，不减少同时在途请求所需的连接数。
- **不是“所有请求一个池”**：`Redirect::Default`、`Redirect::None`、`single_post` 是三个独立池，这是刻意设计。

## 7. 测试计划

### 7.1 `model_http` 单元测试

在 `crates/core/src/native_engine/model_http.rs` 的 `tests` 模块内增加一个可复用的 keep-alive 服务器：

```rust
async fn keep_alive_server(
    responses: usize,
) -> (String, Arc<AtomicUsize>, tokio::task::JoinHandle<()>) {
    let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
    let base = format!("http://{}", listener.local_addr().unwrap());
    let accepts = Arc::new(AtomicUsize::new(0));
    let counted = accepts.clone();
    let task = tokio::spawn(async move {
        loop {
            let Ok((mut socket, _)) = listener.accept().await else { return };
            counted.fetch_add(1, Ordering::SeqCst);
            tokio::spawn(async move {
                for _ in 0..responses {
                    // read one request (headers + Content-Length body)
                    if read_request(&mut socket).await.is_none() { return; }
                    socket.write_all(
                        b"HTTP/1.1 200 OK\r\ncontent-length: 2\r\ncontent-type: text/plain\r\n\r\nok",
                    ).await.unwrap();
                    socket.flush().await.unwrap();
                }
            });
        }
    });
    (base, accepts, task)
}
```

现有 `read_request` 返回 `()`，需要改成返回 `bool` 或 `Option<()>` 以便判断对端是否关闭；改动只影响本模块测试。

用例：

1. `two_stream_requests_reuse_one_connection`
   - 起 `responses = 2` 的 keep-alive 服务器。
   - 调用 `streaming_client(Redirect::None)` 两次拿到同一个共享客户端（或调用一次、连续 post 两次）。
   - 两次顺序 POST 都读到 `ok`。
   - 断言 `accepts == 1`。
2. `redirect_policies_stay_separate`
   - 服务器 A 返回 `302`，`Location` 指向服务器 B；B 返回 `200`。
   - `streaming_client(Redirect::Default)` 跟随重定向，最终状态 200。
   - `streaming_client(Redirect::None)` 不跟随，状态 302。
3. `single_post_never_follows_or_retries`
   - `single_post_client()` POST 到 302 服务器：返回 307/302，目标服务器 accept 为 0，源服务器只有 1 次物理 POST。
4. `pool_idle_timeout_must_be_positive`
   - 沿用现有“子进程 + 临时 cwd”的模式（参考 `configured_zero_idle_fails_before_any_model_post`）。
   - 写 `pool_idle_timeout_secs = 0`，调用 `streaming_client(Redirect::None)`，断言错误文本包含 `pool_idle_timeout_secs`，且本地服务器收到 0 次连接。
5. `sequential_requests_after_parallelism_reuse_an_idle_connection`（可选）
   - 先并发 4 个请求（至少 4 条连接），全部结束后再发 1 个请求，断言 accept 总数不增加。

测试隔离要求：

- 共享客户端是进程级的，测试必须使用各自的随机回环端口；不要断言跨端口的连接数。
- 需要自定义配置的用例放在子进程里跑，避免污染同一测试二进制内的全局 `OnceLock`。
- 现有 `streaming_client_with_idle` 的用例保持独立客户端，不参与共享池。

### 7.2 配置单元测试

在 `crates/core/src/config/mod.rs` 增加：

- 缺省 `[http]` 时 `pool_idle_timeout_secs == 300`。
- 显式 `600` 时得到 `600`。
- 旧文件（没有该键）仍能加载。
- `OrchestrationConfig::default()` 的断言与字段保持一致。

### 7.3 回归命令

```powershell
cargo test --locked -p deepseek-code-core --lib --tests
cargo test --locked -p deepseek-code-cli
cargo check --locked -p deepseek-code-desktop --all-targets
npx tsc --noEmit
npm run test:run
git diff --check
```

如果只改了 `crates/core`，至少执行前三条；`src/` 未改时 `tsc` 与前端测试可选，但要在记录里写明未执行原因。

### 7.4 手工验证

1. 用本机 mock 服务器（或临时把 provider 指向回环地址）连续发两条消息，观察服务器 accept 次数：默认配置下两条顺序请求应在同一连接上完成。
2. Windows 可用 `Get-NetTCPConnection -RemotePort 443` 或 `netstat -ano` 观察同一远端端口的 ESTABLISHED 连接是否保持；不要只看 TIME_WAIT。
3. 把 `pool_idle_timeout_secs` 设为 `1`，等 2 秒再发第二条，应看到新的 accept；改回 `300` 后再次复用。
4. 取消一个正在输出的流，再发下一条：不应复用被取消的那条连接。

## 8. 风险与边界

| 风险 | 处理 |
|---|---|
| 运行期改配置不生效 | 配置本来就在启动期加载；在 `orchestration.toml` 注释和用户文档写明需重启 |
| 代理环境变量首次构建时固化 | 文档说明；如需运行期切换代理，需重启或后续单独设计 |
| 服务端 keep-alive 更短 | hyper 会丢弃失效连接；不为它新增重试，现有重试预算兜底 |
| 大量并发 Agent 保留过多空闲 socket | `pool_max_idle_per_host = 32` 限制每个共享池每 host 的空闲数；在途连接不受影响；三个池理论上最多 96 条空闲连接 |
| 取消/超时导致连接被关闭 | 预期行为；不要为了复用而延迟取消失败流 |
| 同一 host 不同凭据共享连接 | HTTP 鉴权按请求头，连接复用不影响身份隔离 |
| 测试之间共享全局池 | 每个测试用独立回环端口；需要不同配置的用例放子进程 |
| `single_post` 被误并入普通池 | 三个槽分开；代码评审重点检查 |
| HTTP/2 未启用导致的并发连接数 | 不在本规范范围；如未来启用，需要重新评估多路复用与池上限 |

## 9. 验收标准

落地时把“证据”列填成实际命令、场景与结果路径，不要只写“已验证”。

| # | 验收项 | 证据（待填） |
|---|---|---|
| 1 | 所有生产流式请求都走 `model_http` 的共享缓存，不再按请求新建 `Client` | `rg -n "Client::builder" crates/core/src/native_engine`：只应命中 `model_http`（共享池）、`openai_client.rs` / `anthropic_client.rs` 的 300 秒非流式缓冲客户端（P1 前保留）和 `provider_runtime.rs` 的 Google 令牌交换 |
| 2 | 同一回环 keep-alive 服务器上两次顺序 POST 只 accept 一次 | `cargo test --locked -p deepseek-code-core --lib native_engine::model_http::tests -- --nocapture` |
| 3 | `Redirect::Default` 与 `Redirect::None` 语义与改动前一致 | 重定向用例通过 |
| 4 | `single_post` 不跟随重定向、不产生第二次物理 POST | 对应用例通过 |
| 5 | `pool_idle_timeout_secs = 0` 在建立请求前失败，且 0 次连接 | 子进程用例通过 |
| 6 | 缺省值 300、显式值解析、旧文件兼容 | `cargo test ... config::tests` |
| 7 | 现有超时、重试、内容后恢复、流解析用例不回归 | `cargo test --locked -p deepseek-code-core --lib --tests` |
| 8 | CLI 与 Desktop 构建/测试不回归 | 7.3 的 CLI/Desktop 命令 |
| 9 | 手工验证跨轮次复用与超时失效 | 7.4 的场景记录 |

## 10. 文档同步

代码落地后同步以下内容：

- `config/orchestration.toml`：新增 `pool_idle_timeout_secs` 与注释。
- `docs/cli-regression-tests.md`：在 HTTP/流式请求相关段落补充“连接复用”用例与命令。
- `deepseek-code-docs/cli/providers.md` 的“流式请求超时与重试”一节：说明连接池空闲时长、默认 300 秒、0 为非法值、修改后需重启。
- `deepseek-code-docs/cli/settings.md`：在 `[http]` 说明处补一句连接池参数。
- 如果 Desktop 的设置文档也列出 `[http]`，同步更新；没有则不新增章节。

## 11. 提交建议

建议一个 PR 完成，提交信息：

```text
feat: share the model HTTP connection pool across requests
```

PR 描述必须写清：

- 改动前：内置供应商每个模型请求新建客户端，跨轮与旁路请求不复用。
- 改动后：进程级共享三个池（Default / None / single_post），新增 `pool_idle_timeout_secs`。
- 明确未验证项：不同操作系统的 TLS 行为、HTTP/2、代理切换。
- 附上 7.1 的测试结果与 7.4 的手工观察。

如果拆成两个 PR：PR1 只做共享客户端与测试（行为不变，默认池空闲仍为 90 秒亦可），PR2 再加配置项并把默认值调整为 300。任一 PR 都应能独立回滚。
