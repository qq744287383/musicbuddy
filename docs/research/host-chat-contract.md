# 宿主对话与账号契约（Agent2API 提供商插件）

票 #4（wayfinder:research）。本文只记结论与源文件行号，不含实现代码。

## 0. 取证口径与版本

- 宿主源码根（下称 `H`）：`/home/cattle/java/issue/Agent2API/desktop-tauri/src-tauri/server/src/server/core`（实际路径前缀 `/home/cattle/java/issue/Agent2API/desktop-tauri/src-tauri/server/src/server/core/...`）。
  - 宿主版本：`desktop-tauri/../package.json` `"version": "3.4.2"`；仓库 HEAD `a61a61ab`（2026-11-09）。
  - 宿主依赖的协议 crate 固定为 Agent2Providers `tag = "v3.4.0"`：`desktop-tauri/src-tauri/server/Cargo.toml:70`。
- SDK / 示例 / 文档根（下称 `S`）：`/home/cattle/java/DSH/musicbuddy/.scratch/Agent2Providers`，克隆 HEAD `06f39dd`（2026-12-06），比宿主新（3.6.x 世代）。协议 crate 的 v3.4.0 版本已用 raw.githubusercontent 逐文件核对（`methods.rs` / `account.rs` / `model.rs` / `chat.rs` / `provider.rs`），与宿主 3.4.2 的用法一致。
- 已发现的**版本落差**（下文会再点出）：
  - 宿主 3.4.2 的 `wasm.json` 能力白名单**没有** `http.timeout.v1`（`H/plugin_host/wasm/manifest.rs:8-15`），而 SDK 文档/示例（3.6.x）要求声明它（`S/docs/writing-provider-plugin.md:107,127`）。宿主 3.4.2 的 wasm 服务里也没有 `timeout_ms` 消费点（全目录 grep 无命中）。
  - SDK 的 `account_disabled` 读 `record["usageQueryCall"]` / `accountMaintenanceCall`（`S/wasm/sdk/src/lib.rs:84-89`），宿主 3.4.2 源码里找不到这两个键的写入点（全目录 grep 无命中）。
  - 结论按“以宿主 3.4.2 为准，SDK 新特性标注为未核实/新于宿主”。

## 1. 入口与清单

### 1.1 生命周期方法

- `init`：唯一握手。宿主调 `INIT`（`H/plugin_host/wasm/host.rs:50`），把返回的原始 JSON 先交给 `provider_settings::parse` 取 `settings_schema`（`host.rs:57`），再反序列化为 `Vec<ProviderInfo>`（`host.rs:58`），并要求**恰好 1 个**且 `id` 等于清单里的 provider（`host.rs:59`）。
- `ping`：协议定义为存活探测（v3.4.0 `crates/provider-protocol/src/methods.rs`，`PING` 常量，注释“插件应立刻回 null”）。宿主 3.4.2 的 wasm 路径**没有调用点**（grep `PING` / `"ping"` 无命中）。示例实现返回 `true`（`S/wasm/commandcode/src/lib.rs:43`）。
- `provider.info`：协议定义在 `methods.rs`（`ACCOUNT_*` 附近）；宿主 wasm 路径无调用点，只有脚本宿主实现（`H/plugin_host/script/host/provider.mjs:159`）。示例返回同一份 metadata（`S/wasm/commandcode/src/lib.rs:44`）。
- `shutdown`：协议定义（`methods.rs`），宿主 wasm 路径未检索到调用点（未深挖，宿主停插件即丢实例）。
- SDK 导出入口：`sdk::export_provider!(handle)` 导出 `a2a_abi_version` / `a2a_message_limit` / `a2a_alloc` / `a2a_call`（`S/wasm/sdk/src/lib.rs:142-157`）；`ABI_VERSION = 1`（`lib.rs:30`）；`MAX_MESSAGE = 128 MiB`（`S/wasm/sdk/src/abi.rs:160-164` 附近）。
- 宿主传给 `init` 的契约 JSON 含 `abi`、`capabilities`（允许的能力名）、`limits`（messageBytes、streamChunkBytes 64 KiB 等）（`H/plugin_host/wasm/mod.rs:60-62`）。

### 1.2 `ProviderInfo` 字段（v3.4.0 `crates/provider-protocol/src/provider.rs:431-521`）

| 字段 | 说明 | 行号 |
|---|---|---|
| `id` | provider id，落盘契约 | 433 |
| `label` | 界面显示名 | 435 |
| `order` | 列表排序 | 438 |
| `capabilities` | 静态能力位，握手缓存 | 441 |
| `login_methods` | 登录方式（界面据此画“添加账号”表单） | 444 |
| `default_models` | 内置默认模型清单（`ModelRecord` 数组） | 451 |
| `needs_proxy` | 是否默认走出网代理 | 454 |
| `refusal_finishes` | 内容策略拒答的 `finish_reason` 集合 | 461 |
| `refusal_markers` | 正文里的“本账号配额耗尽”标记 | 472 |
| `admin_panels` | 管理面板枚举 | 492 |
| `account_features` | 账号行渲染申报（可缺省） | 503 |
| `checkin` | 签到能力申报（可缺省） | 511 |

- `settings_schema` **不在** `ProviderInfo` 里：它是 init 数组元素上的额外顶层键，由宿主在反序列化前单独解析（`H/plugin_host/provider_settings/schema.rs:162-175`）。声明了 `settings_schema` 才能带 `settings_group`，单独带 `settings_group` 会报错（`schema.rs:166-170`）。
- 登录字段（`login_methods` / `web_login` / `checkin`）属于登录票范围，本票不展开。

### 1.3 `capabilities` 各字段（v3.4.0 `provider.rs:63-172`，默认值见 `provider.rs` 的 `impl Default for Capabilities`）

- `chat`（默认 true）：有推理转发能力。
- `stateful`（默认 false）：上游是多步会话协议 → 网关分流到 `conversation` 而不是 `chat`（`methods.rs` CONVERSATION 注释）。**musicbuddy 若要走 conversation，必须 true。**
- `refresh`：能主动续期凭证（后台凭证维护的入场券）。
- `model_refresh`：有远程模型目录可拉（目录刷新排期）。
- `usage`：能查余额/积分（账号卡“积分”按钮与批量查询的目标集合；`H/plugin_host/rpc.rs:751-753` 的 `supports_usage` 直接读这一位）。
- `checkin` / `claims` / `web_login`：签到、领取活动、网页登录。
- `sse_model_rewrite`：下发 SSE 帧时把 `model` 改写成客户端请求名。
- `sse_strip_newline_chunks`：丢掉整片只有换行的 content 分片。
- `anonymous_default_session` / `env_credentials`：无账号时走环境变量/默认登录态转发。
- `system_proxy_when_unset`：未配代理时跟随系统代理。
- `refresh_uses_account`（默认 true）：目录刷新是否按账号维度。
- `supports_default_model`：认“默认模型”概念（未指定 model 时网关可注入默认值）。
- 判不出来一律 `false`（`provider.rs:59-61` 注释口径）。

### 1.4 `account_features` 各字段（v3.4.0 `provider.rs:186-304`）

- `usage`：界面给“余额列 + 积分按钮”的入口（与 `capabilities.usage` 区分：前者是界面入口，后者是后端实现）。
- `credit_detail`：会产出 `credits[]`（逐份积分包）。
- `credit_expiry`：`credits[]` 带 `expireAt`（毫秒）。
- `usage_detail`：余额列走“套餐徽标 + 点击弹层”的两行形态。
- `edition`：有国内/国际版概念（公开视图带 `edition`）。
- `identifier`：账号标识在公开视图的哪个键，默认 `["userId"]`，按序取第一个有值的键（`provider.rs:228-234`）。
- `expiry`：有效期在公开视图的哪个键（候选列表，`provider.rs:235-248`）。
- `long_lived`：主凭证长期有效（`provider.rs:249-260`）。
- `claim` / `plan_channel` / `email_as_name` / `concurrency_default` / `default_limiters`：领取体验套餐、套餐通道设置、邮箱当名字、并发上限默认、缺省限制规则（`provider.rs:261-303`）。

### 1.5 `default_models`

- 类型 `Vec<ModelRecord>`，`ModelRecord = serde_json::Value`，**至少**要有字符串 `id`（v3.4.0 `model.rs:15-19`）。
- 宿主握手登记时写入模型缓存（`H/plugin_host/bootstrap.rs:519-523`，`rpc_cache::set_defaults`）。
- 网关对外字段映射读：`id`、`name`、`credits`、`maxOutputTokens`、`maxInputTokens`、`supportsImages`、`supportsVideo`、`supportsToolCall` 等（`H/models/shape.rs:53-100` 起）。
- musicbuddy 若无静态目录，写 `[]` 即可。

### 1.6 `settings_schema` 与设置读取

- 宿主解析规则：每项是 provider 设置项（`kind` 支持 `string` / `number` / `boolean` / `select` 等；`select` 必须给非空 `options`；`pattern` 长度 ≤1024 且为正则；`min/max`、`min_length/max_length` 上限 8192；默认值必须已规范化；凭据不得放这里，提示“凭据应通过账号入口保存”）（`H/plugin_host/provider_settings/schema.rs:143-157`）。
- 存储键：`plugin.<provider>.<field>` 存在网关 `config.json` 的原始配置里（`H/plugin_host/provider_settings/mod.rs:17,31-36`）。
- 插件读取：宿主能力 `settings.get`，参数 `{key}`，返回存储值（`H/plugin_host/wasm/services.rs:96-101`；SDK `S/wasm/sdk/src/settings.rs:86`）。
- 网关侧读取覆盖值：`settings.overrides`（`H/plugin_host/provider_settings/mod.rs:104`；SDK 常量 `S/wasm/sdk/src/settings.rs:5`）。
- 能力依赖：`settings.schema.v1` 必须同时声明 `settings.v1`（`H/plugin_host/wasm/manifest.rs:68-70`）。SDK 里 `settings::CAPABILITY = "settings.schema.v1"`（`S/wasm/sdk/src/settings.rs:4`）。

### 1.7 `wasm.json` 与 `pack.json` 该写什么

`pack.json`：
- `protocol` 固定 `1`；`providers` 仅允许 1 个；禁止 `ui` 字段与包内 `ui/` 目录（`H/plugin_host/wasm/manifest.rs:51-56`；`S/docs/writing-provider-plugin.md:95-97`）。
- `entry` 必须存在且以 `.wasm` 结尾（`H/plugin_host/wasm/manifest.rs:97-99`）。

`wasm.json`（`H/plugin_host/wasm/manifest.rs:17-31,57-100`）：
- 字段：`abi`（必须等于宿主 ABI=1，`manifest.rs:60`）、`requires`、`origins`、可选 `helpers` / `memory_mib`（默认 64，范围 8–128，`manifest.rs:79-80,25-28,33`）、`concurrency`（默认 8，范围 1–16）、`verified`。未知字段会被拒（`#[serde(deny_unknown_fields)]`，`manifest.rs:18`）。
- `requires` 每项必须在宿主白名单内，否则安装失败（`manifest.rs:8-15,60-66`）。宿主 3.4.2 白名单：`http.v1`、`websocket.v1`、`accounts.cas.v1`、`settings.v1`、`sessions.v1`、`clock.v1`、`random.v1`、`locks.v1`、`catalog.v1`、`chat.stream.v1`、`login.forms.v1`、`checkin.rolling.v1`、`errors.v1`、`accounts.identity.v1`、`catalog.accounts.v1`、`state.v1`、`resources.v1`、`images.v1`、`tasks.v1`、`login.interaction.v1`、`login.callback.v1`、`login.captcha.geetest.v1`、`native.helpers.v1`、`settings.schema.v1`。**不含 `http.timeout.v1`**。
- 依赖约束：`settings.schema.v1 → settings.v1`；`catalog.accounts.v1 → catalog.v1 + accounts.cas.v1`；`accounts.identity.v1 → accounts.cas.v1`；`login.interaction.v1 → login.forms.v1 + state.v1`；`login.captcha.geetest.v1 → login.interaction.v1`（`manifest.rs:68-78`）。
- `origins`：最多 32 条，每条必须是精确的 `https://host[:port]`，不含路径/查询/片段/账号密码，且 `origin().ascii_serialization()` 必须等于原文（`manifest.rs:87-95`）。发请求时宿主用 `check_url` 校验 scheme 必须是 https 且 origin 命中清单（`manifest.rs:115-126`），不匹配返回 `forbidden`。
- musicbuddy 最小 `requires`（按 3.4.2 宿主）：
  - 必选：`http.v1`（访问站点）、`accounts.cas.v1`（读账号/写账号）、`chat.stream.v1`（推流）、`errors.v1`（错误规则，若用 `error_rules`）、`catalog.v1`（若用 models.list/models.refresh / `catalog.get`）。
  - 视实现加：`state.v1`（保存会话/账号状态，如 AG-UI threadId）、`locks.v1`（`AccountLock` 串行化）、`clock.v1`（`sdk::now`）、`random.v1`（随机 id）、`sessions.v1`（短时临时会话）、`accounts.identity.v1`（若声明，宿主会校验 identity 非空、≤512、无 NUL：`H/plugin_host/wasm/host.rs:14-19`）、`settings.v1` + `settings.schema.v1`（若有设置项）。
  - **不要**写 `http.timeout.v1`（3.4.2 宿主不认）。
- `origins` 写 musicbuddy 站点的精确 origin（如 `https://<站点 host>`）；具体 host 由 site-api 票定，本票不编造。

## 2. 对话：`conversation`

### 2.1 分流

- `capabilities.stateful = true` → 网关调 `conversation`；否则调无状态的 `chat`（v3.4.0 `methods.rs` 中 `CONVERSATION` 注释；宿主 adapter 的 `forward_conversation` 见 `H/plugin_host/rpc.rs:1005` 起）。
- 对 musicbuddy：应声明 `stateful: true`，实现 `conversation` 方法。

### 2.2 入参（宿主 3.4.2 组装）

宿主传给插件的 `params` 是 JSON 对象：
- `provider`、`timeouts{connectSeconds, headersSeconds, streamIdleSeconds, bodySeconds}`：所有网关方法都带（`H/plugin_host/rpc.rs:305-316` 的 `base()`）。
- `account`：账号记录 id（`rpc.rs:1019`）；`with_account()` 用于 `usage.query` 等（`rpc.rs:319-323`）。
- `proxy`：`rpc.rs:1020` 插入，但 wasm 运行时在调插件前会**删掉** `proxy` / `proxy_override` / `plugin_trace`（`H/plugin_host/wasm/runtime.rs:118-124`）。插件实际出网走宿主 `http.open`，代理由宿主按账号配置自动用（`services.rs:166-182` 会用账号 `public.userAgent` 覆盖 UA）。
- `body`：客户端请求体（已过网关的模型改写；`messages` 原样在内）（`rpc.rs:1021`、`rpc.rs:1043-1046` 取 `wire_model`）。
- `headers`：客户端入站头（小写键），宿主会**剔除** `authorization` / `x-api-key` / `api-key` / `cookie` / `proxy-authorization`（`runtime.rs:125-128`）。
- `stream`：**恒为 `true`**（`rpc.rs:1029` 及注释 `rpc.rs:1009-1018`）：非流式由网关自己把 SSE 帧聚合成完整 JSON，插件只写一条流式路径。
- `session`：客户端会话标识，来自 `ah-thread-id` / `x-opencode-session` / `x-session-id` / `x-session-affinity` / body `prompt_cache_key`（`H/upstream/route_state.rs:194-230`，经 `H/upstream/mod.rs:269-272` 过滤长度 ≤1024、无 NUL；空串表示无会话标识）。`rpc.rs:1030`。
- `wire_model`：网关改写后的发送名（`rpc.rs:1046`）；`reasoning` 在 v3.4.0 的 `ConversationRequest` 里**没有**（v3.4.0 `chat.rs` 的 `ConversationRequest` 只有 provider/account/proxy/body/headers/stream/session/wire_model）。
- `plugin_trace`：仅 wasm 时携带，但运行时删掉（`rpc.rs:1035`、`runtime.rs:120`）。
- 宿主在调用前会自动执行一次 `account.get`（若 `params.account` 非空），所以插件里 `sdk::account()` 已能拿到当前账号记录（`H/plugin_host/wasm/runtime.rs:117`）。

### 2.3 流式输出格式

- 三阶段：`head` → `chunk`* → 最终 `result: null`（v3.4.0 `methods.rs` CONVERSATION 注释；宿主 `H/plugin_host/stream.rs`）。
- `stream.head`：SDK `stream_head(status)` 固定发 `content-type: text/event-stream`（`S/wasm/sdk/src/lib.rs:114-116`）。宿主校验：必须声明 `chat.stream.v1`；status 100–600；headers ≤64 条、整包 ≤32 KiB；只能发一次（`H/plugin_host/wasm/services.rs:218-232`）。宿主固定把 upstream 类型记为 `Chat`（`services.rs:230`）。
- `stream.chunk`：SDK `stream_bytes` 每 64 KiB 一块 base64 发（`lib.rs:117-123`），`stream_event(value)` 等价于发 `data: {json}\n\n`（`lib.rs:124-126`）。宿主要求先发 head；单次 base64 串 ≤128 KiB；解码后按 64 KiB 切块并走背压额度（`services.rs:233-249`）。
- **期望字节就是 OpenAI chat completions SSE**（`methods.rs`：“只把已经是 OpenAI chat SSE 形态的字节吐给网关”）。最小参考实现（`S/wasm/commandcode/src/stream.rs:288-353`）：
  - 首帧先发 `{"id":"chatcmpl-…","object":"chat.completion.chunk","created":…,"model":…,"choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}`；
  - 中间帧 `choices[0].delta` 带 `content` / `tool_calls` / `reasoning_content` 等；
  - 结束帧 `delta: {}`、`finish_reason: "stop"|"length"|"tool_calls"|...`；
  - 再发一帧 `choices: []` 且带 `usage` 对象（`{"prompt_tokens",...,"completion_tokens",...,"total_tokens"}`）；
  - 最后发 `data: [DONE]\n\n`（`stream.rs:350`）。
- 宿主侧对流的处理：
  - `UsageSniffer` 从字节流里解析 `data:` 帧，只关心 `usage` 与 `error` 两个键（`H/plugin_host/stream.rs:45-160`，关键判断 `stream.rs:131-138`），并识别 `[DONE]`。
  - 插件正常结束但漏发 `[DONE]`：宿主补 `data: [DONE]\n\n`（`stream.rs:381-392`）。
  - 流中途失败：宿主补一条 `data: {"error":{"message":…,"type":"proxy_error"}}\n\n` 再补 `[DONE]`（`stream.rs:279-304`）。
  - 插件在已经开始输出后出错，可自己补错误帧（`S/wasm/commandcode/src/chat.rs:55-59` 的 `error_event` 用法）。
  - head 的 status ≥400 时网关会先把 body 收齐再走“上游错误分类”（v3.4.0 `chat.rs` 的 `StreamHead` 注释；宿主 `rpc.rs` 的 `classify` 调用），插件可用 `Error::http(status, msg).with_code(...)` 返回结构化错误（`S/wasm/sdk/src/lib.rs:56-58`）。
- 宿主如何转成对外 API：
  - 流式：插件帧原样转给客户端（按 `capabilities.sse_model_rewrite` / `sse_strip_newline_chunks` 做改写与过滤），同时累计 usage 到 telemetry（`stream.rs:365-373`）。
  - 非流式：网关 `aggregate_frame_stream` 把 SSE 帧聚合成一个完整 JSON（`H/plugin_host/rpc.rs:1009-1018` 注释）。
  - 取消：宿主发 `abort`（参数 `{id}`，v3.4.0 `methods.rs` ABORT 注释）；插件应停止上游请求。

### 2.4 多轮对话要不要插件自己存状态

- 宿主每轮都把**完整客户端请求体**（含 `messages`）放进 `body` 传给插件（`rpc.rs:1021`），所以对话历史本身不需要插件存。
- 只有上游要求“会话/线程 id”时才需要插件保存映射：
  - 会话状态用 `state.get` / `state.compare_exchange`，`scope: "conversation"`；宿主按 `(provider, account, identity 的 sha256, session)` 建命名空间，**进程内内存态**，TTL 86,400,000 ms（24h），每命名空间最多 32 条（`H/plugin_host/wasm/state.rs:96-106`；`state.rs:23` 的 `conversations()` 是内存 `Transient`）。
  - 没有 `session` 标识时，会话状态调用直接报“当前请求缺少会话标识”（`state.rs:100`）；所以要把 `params.session` 当作键，空串时自行退化（例如仅用请求内临时态或不持久化）。
  - 宿主重启即丢（内存表）；跨重启不复用。
  - SDK 封装：`state::conversation_get` / `conversation_compare_exchange`（`S/wasm/sdk/src/state.rs:17-26`），或 `Scope::Conversation` 的 `get` / `compare_exchange`（`state.rs:28-37`）。
- 并发：同一会话的串行化可用 `AccountLock::acquire_conversation()`（`S/wasm/sdk/src/lib.rs:95-98`），宿主按 `provider:account:conversation:<session>` 加锁（`H/plugin_host/wasm/services.rs:109-127`）；需要 `locks.v1`。
- 无状态示例：`commandcode` 的 `conversation` 只转发不存状态（`S/wasm/commandcode/src/chat.rs:5-63`）。

## 3. 模型：`models.list` / `models.refresh`

- `models.list`：参数 `{provider, timeouts, account}`，返回 `ModelList`（`{models: ModelRecord[], meta: {remote: bool, refreshed_at: i64}}`，v3.4.0 `model.rs:64-84`）。
- `models.refresh`：参数 `{provider, timeouts, account, force}`（`H/plugin_host/rpc.rs:922-926`），返回 `RefreshOutcome`（`refreshed`、`count`、可选 `message`，v3.4.0 `model.rs:32-57`）。
  - **wasm 插件特别注意**：宿主 3.4.2 会把同一个返回值再按 `ModelList` 解析，并要求 `meta.remote == true` 且 `count == models.len()`，否则刷新失败“插件刷新缺少同次真实远程模型快照，已保留旧清单”（`rpc.rs:943-947`）。所以刷新成功时要同时返回 `refreshed/count/message` 与 `models/meta`。SDK 的 `catalog::refreshed(models)` 正好给出这个合并形状（`S/wasm/sdk/src/catalog.rs:5-8`）。
- 宿主何时调用：
  - 定时/手动目录刷新：`refresh_models` 在 `providers/catalog_refresh.rs:121-150` 被排期任务调用（`capabilities.model_refresh` 控制是否入列）；手动点“获取模型”时 `force=true`（`rpc.rs:912-926`）。
  - 刷新完成后同一值也会作为模型清单落缓存（`rpc.rs:943-960`）。
  - 模型探测结束后的清单同步：`model_sync::sync` 调 `MODELS_LIST`（`H/plugin_host/model_sync.rs:28-35`）。
  - 按账号权限兜底（仅当声明 `catalog.accounts.v1`）：转发前 `catalog::ensure` 发现该账号没有目录就调 `refresh_models`，仍无则 403 `account_model_unavailable` / 503 `account_model_permissions_unknown`（`H/plugin_host/wasm/catalog.rs:122-135`；按账号的目录存在账号状态键 `host.catalog.v1`，`catalog.rs:10,27-40`）。
  - `catalog.get` 插件→宿主：声明 `catalog.accounts.v1` 时返回当前账号目录，否则返回全局模型目录设置（`H/plugin_host/wasm/services.rs:102-108`）。
- 模型字段：至少 `id`；网关还会读 `name`、`credits`、`maxOutputTokens`、`maxInputTokens`、`supportsImages`、`supportsVideo`、`supportsToolCall`、`supportsReasoning`、`reasoningEffortLevels`（`H/models/shape.rs:53-100`；`H/plugin_host/wasm/catalog.rs:41-106` 的合并键含 `supportsToolCall` / `supportsImages` / `supportsVideo` / `supportsReasoning` / `maxInputTokens` / `maxOutputTokens` / `reasoningEffortLevels`）。

## 4. 积分：`usage.query`

- 参数：`{provider, timeouts, account}`（`H/plugin_host/rpc.rs:988-996` 的 `query_usage` 用 `with_account`；`with_account` 见 `rpc.rs:319-323`）。
- 入口条件：`capabilities.usage` 控制后端 `supports_usage`（`rpc.rs:751-753`）；`account_features.usage` 控制界面是否给入口（v3.4.0 `provider.rs:188-195`）。
- 返回：`UsageReport = serde_json::Value`，可选键集合（v3.4.0 `account.rs:253-262`）：`plan`、`balance`、`credits`、`used`、`limit`、`until`、`windows[]`、`error`。宿主 3.4.2 的适配器文档另列可选展示键：`availableView`（紧凑展示串）、`balanceView`（明细行展示串）、`credits[]`、`windows[]`，以及基础形状里的 `available`、`unit`、`wallets[]`、`subscription`（`H/providers/adapter.rs:1405-1446`；`H/plugin_host/stream.rs` 无关）。
- 宿主在账号页怎么展示（`desktop-tauri/ui-islands/src/islands/accounts-panels.tsx:541-634`）：
  - 有 `availableView`：直接用该串；
  - 有 `windows[]`：显示“分窗口额度”，每格按 `windows[].label` + `windows[].remaining` / `remainingPercent` 等画（`accounts-panels.tsx:563-572`）；
  - 有 `available` 或 `wallets[]`：单位取 `unit`（缺省“积分”），逐钱包显示 `displayName` + `balanceView` 或数值 `balance`（`accounts-panels.tsx:573-581`）；
  - 有 `credits[]` / `subscription`：显示逐份明细与订阅信息（`accounts-panels.tsx:582-634`）；
  - `warnings[]` 会在标题/提示里展示。
- 查询编排：
  - 批量/单账号结果形状 `{results: [...], skipped: [...]}`（`H/usage_query.rs:324-331`）；单账号失败不打断批量。
  - 401 且有 `capabilities.refresh` 且账号未标记需重登时，宿主自动 `token.refresh` 后重试一次；刷新失败会把原错误与刷新错误拼起来（`H/usage_query.rs:231-255`）。
  - 用户可修复的前置缺失（如未配置查询凭证）用 400 + `usage_not_configured` 语义（`H/providers/adapter.rs:1442-1446`）。
  - 401 原样透出（`adapter.rs:1440-1441`）。
- 参考 doubaowork 的额度实现（`S/wasm/doubaowork/src/quota.rs`）：
  - 返回键：`provider`、`unit`（“额度”）、`available`（可为 null）、`availableView`（“分窗口额度”或“额度未知”）、`windows`、`credits`、`quotaSources`、`subscription{planName,gifted,expiresAt,hasPersonalSubscription,hasEnterpriseSubscription,selectedQuotaPool}`、`bonusLeft`、`tokenUsage`、`tokenUsageKnown`、`readOnly`、`partial`、`warnings`（`quota.rs:234-243`）；
  - 之后补 `balanceView`、`activities`（`quota.rs:250-264`）、`partial`、`queriedAt`（`quota.rs:266-267`）；
  - 没读到可确认读数时返回错误（400 `usage_unavailable` 或 502 `protocol`），不把未知记成 0（`quota.rs:228-232`）；
  - `capabilities.usage: true`、`account_features.usage/credit_detail/credit_expiry` 见 `S/wasm/doubaowork/src/lib.rs:34-45`。
- musicbuddy 若站点没有余额/积分接口：`capabilities.usage = false`、`account_features.usage = false`，不实现 `usage.query`（或返回 `unsupported`）。

## 5. 账号与凭据

### 5.1 `account.normalize`

- 输入 `NormalizeInput`：`{provider, source, name?, proxy?}`（v3.4.0 `account.rs:76-89`）。`source` 是带 `kind` 标签的枚举：`manual{payload}` / `file_text{content,file_name?}` / `file_base64{content,file_name?}` / `desktop`（`account.rs:46-74`）。宿主只传这个对象，不带 `timeouts`（`H/plugin_host/rpc.rs:1385-1391`；构造见 `H/api/accounts.rs:187-192`）。
- 输出 `NormalizedAccount`：`{secret, public, identity, desktop?}`（v3.4.0 `account.rs:91-113`）。
- 宿主把 `identity` 直接当账号 id 并做去重/更新（`H/api/accounts.rs:201-218`）；`public.name` 决定显示名（`api/accounts.rs:202-208`）。
- 规则：同一账号 identity 必须恒定、不同账号必须不同；空串退化为按凭证去重（v3.4.0 `account.rs:98-107`）。doubaowork 的做法是 `doubaowork-<user>-<enterprise>`（`S/wasm/doubaowork/src/account.rs:24-27`）。
- 若声明了 `accounts.identity.v1`，宿主会校验返回的 identity 非空、≤512、无 NUL（`H/plugin_host/wasm/host.rs:14-19`）。

### 5.2 `account.view`

- 输入 `{provider, timeouts, secret}`，返回 `AccountView`（`H/plugin_host/rpc.rs:1516-1525`；v3.4.0 `methods.rs` ACCOUNT_VIEW 注释）。
- 公开视图键名约定（v3.4.0 `account.rs:26-37`）：`name`、`uid`、`nickname`、`tokenTail`、`expiresAt`、`edition`、`enterpriseName`、`plan`、`avatar`、`email`、`phone`、`longLived`。
- 宿主校验公开视图（`H/plugin_host/wasm/public_view.rs:6-24`；调用点 `host.rs:171-179` 与 `services.rs:81`）：键名规范化后含 `token` / `password` / `cookie` / `secret` / `authorization` / `apikey` / 等于 `key` 的，只允许安全标量（布尔、`tokenExpiresAt` 等非负整数、`tokenTail` ≤6 字符，`public_view.rs:12-20`）。否则报错。

### 5.3 `account.identity`

- 协议定义：参数 `{secret}`，返回 `{identity}`（v3.4.0 `methods.rs` ACCOUNT_IDENTITY 注释）。
- 宿主 3.4.2 的 wasm 路径**没有找到调用点**（只有脚本宿主实现：`H/plugin_host/script/host/provider.mjs:192`；以及错误文案表）。实际身份以 `account.normalize` 返回的 `identity` 为准；仍按协议实现它（示例：`S/wasm/commandcode/src/lib.rs:51`）。

### 5.4 `token.ensure` / `token.refresh` / `token.expiring`

- 协议文档写参数 `{account}`、返回 `{token}`（v3.4.0 `methods.rs` 注释），但**宿主 3.4.2 的 wasm 适配器实际按 JSON 字符串取 token**：`ensure_access_token` 取 `value.as_str()`，不是字符串就报 502“插件返回的 token 不是字符串”（`H/plugin_host/rpc.rs:867-883`）；`refresh_access_token` 同样（`rpc.rs:885-902`）。示例也返回字符串（`S/wasm/commandcode/src/lib.rs:53` 返回 `json!(account::ensure()?)`，`ensure()` 返回 `String`，`account.rs:262-298`）。
- 调用方：内置/适配器路径的凭证维护与转发重试（`H/providers/adapter.rs:732-852, 956-980`）。`conversation` 路径由插件自己带凭据发上游，不依赖 `token.ensure`。
- `token.expiring`：参数 `{account}`，返回 `bool`；判不出就返回 `false`（v3.4.0 `methods.rs` 注释；`rpc.rs:904-910` 的同步版也返回 false）。
- `expiring_lead` 辅助（SDK）读取 `token.expiring` 入参的 `minLeadMs`（`S/wasm/sdk/src/lib.rs:129-140`）。

### 5.5 secret / state 存在哪里、插件怎么读回

- `secret`：宿主账号记录里插件自己写的 JSON，原样存、原样还；网关不解析（`H/plugin_host/bootstrap.rs:32-38` 注释）。记录形状 `{id, provider, identity, secret, public, maxConcurrentConfigured, proxy}`（`H/account_store/plugin_accounts.rs:146-200`）；插件通过 `account.get`（SDK `sdk::account()`，`S/wasm/sdk/src/lib.rs:77`）拿记录，宿主会在调用前自动 `account.get` 并注入（`runtime.rs:117`）。`account.get` 返回前会移除 `proxy`（`services.rs:70-72`）。
- 写回：`account.update`，参数必须含 `{secret, expect, public}`，`expect` 是旧 secret（CAS），整包 ≤512 KiB，宿主先校验 `public`（`H/plugin_host/wasm/services.rs:74-84`）；示例先比较再更新（`S/wasm/commandcode/src/account.rs:248-260` 的 `unchanged`）。`expect` 不匹配时宿主返回 `{updated:false}`（由存储层 CAS 决定）。
- 状态三种 scope（`state.get` / `state.compare_exchange`，需 `state.v1`，`services.rs:146`、`state.rs:80-127`）：
  - `login`：绑定当前登录 flow，内存态，TTL 900 s，每命名空间 64 条（`state.rs:90-95`）；
  - `conversation`：见 §2.4，内存态，TTL 24h，每命名空间 32 条（`state.rs:96-106`）；
  - `account`：持久化到账号存储的插件状态，键 `plugin:<key>`，按 `(provider, account)` 命名（`state.rs:107-124`）。**跨重启保留**。
- 临时会话 `session.get/put/remove`（需 `sessions.v1`）：插件进程内全局表（不按账号分），TTL 上限 900,000 ms，最多 64 条，单值 ≤64 KiB（`H/plugin_host/wasm/services.rs:129-144`；SDK `S/wasm/sdk/src/lib.rs:108-112`）。
- `ledger.get/put`（需 `accounts.cas.v1`）：按账号的插件台账，单值 ≤64 KiB（`services.rs:85-95`）。
- 设置值存在网关 `config.json` 的 `plugin.<provider>.<field>`（`provider_settings/mod.rs:17,31-36`），不是账号存储。
- 宿主对插件隐藏的东西：`proxy` / `proxy_override` / `plugin_trace` 从入参删除，客户端 `authorization`/`cookie` 等头剔除（`runtime.rs:118-128`）。

### 5.6 多账号怎么标识

- 每条账号记录有唯一 `id`（= normalize 返回的 `identity`，`api/accounts.rs:201`）；所有账号级 RPC（`conversation`、`usage.query`、`models.*`、`token.*`）都带 `account` 字段（`rpc.rs:319-323,1019`）。
- 插件只看到“当前调用绑定的账号”，wasm 服务没有 `store.list`/`accounts.list` 这类全量列举；它在“当前调用绑定的账号”上下文里工作（`runtime.rs:117`；`services.rs:50-58` 的 `account.get` 在无账号上下文时报 forbidden）。
- 多账号隔离靠宿主命名空间：状态按 `(provider, account, …)`（`state.rs:103,107-124`）、锁按 `provider:account`（`services.rs:122`）、模型目录按账号（`catalog.rs:27-40`）、台账按账号（`services.rs:90`）。
- 每个账号的 secret 各自独立；`account.get` 返回当前调用的那条。插件应把账号标识（如站点 uid）写进 `public`（配合 `account_features.identifier`）和 `identity`，便于界面区分（v3.4.0 `provider.rs:228-234`）。

## 6. SDK 可复用模块与示例

### 6.1 SDK 模块（`S/wasm/sdk/src/lib.rs:1-23`）

`abi`、`antigravity_acp`、`aws_oidc`、`catalog`、`client_device`、`desktop_launch`、`desktop_refresh`、`error_rules`、`http`、`images`、`login`、`protocol`、`request`、`refresh_guard`、`settings`、`sse`、`state`、`tasks`、`tool_bridge`、`cookie_login`、`monkeycode_checkin`、`verification`、`websocket`。

- 顶层辅助（`lib.rs:61-140`）：`host(method, params)`、`now()`、`sleep(ms)`、`native_call`、`account()`、`account_disabled(record)`、`AccountLock`（账号锁/会话锁，`91-106`）、`session_get/put/remove`（`108-112`）、`stream_head`、`stream_bytes`、`stream_event`（`114-126`）、`expiring_lead`（`129-140`）、`export_provider!`（`142-157`）。
- `http`（`http.rs`）：`open`、`open_timeout`、`open_account`（按账号上下文拼 URL）、`open_account_timeout`、`open_raw`、`open_raw_timeout`、`open_json_resource`、`open_resource`、`multipart` 等（`http.rs:22-70,195-213`）；`Response { status, headers, header_values(), read() -> Option<Vec<u8>>, bytes(limit), json() }`（`http.rs:6-12,246-277`）。大正文 >1 MiB 自动走 `resources.v1`（`http.rs:14-20`）。
- `sse`：`SseDecoder::push(bytes) -> Vec<String>`，按 SSE 行/`data:` 聚合（`sse.rs:1-40`）。
- `state`：`Scope{Login,Conversation,Account}`、`Snapshot{revision,schema,value,compatible}`、`get` / `compare_exchange` / `conversation_get` / `conversation_compare_exchange`（`state.rs:4-37`）。
- `catalog`：`cached()`（调 `catalog.get`）、`refreshed(models)`、`unchanged(count)`、`failed(msg)`（`catalog.rs:1-12`）。
- `request`：`context()` 读 `request.context`（`request.rs:5-13`）。
- `settings`：`Schema` / `Group` / `Field` / `Choice` 构造 `settings_schema`，`get(key)` 读设置值（`settings.rs:1-86`）。
- `error_rules`：`attach(meta, ...)` 把分类规则挂进 metadata（示例 `S/wasm/commandcode/src/lib.rs:19-38`）。
- `protocol`：协议类型（`protocol.rs`）。

### 6.2 最小可用示例：commandcode 的 chat 转发（无状态）

- 方法分发：`init` 返回 `[metadata()]`、`ping`、`provider.info`、`account.*`、`token.*`、`models.*`、`usage.query`、`conversation` → `chat::forward(&params)` 后返回 `null`（`S/wasm/commandcode/src/lib.rs:40-86`）。
- `chat::forward`：取当前账号 `sdk::account()` → 取 secret 里的 key → 构造上游请求 → `http::open("POST", url, headers, Some(body))` → 非 2xx 转错误 → 逐块 `response.read()` 喂给 `Output::push`，同时每轮做 `account::unchanged` 检测账号变更（`S/wasm/commandcode/src/chat.rs:5-63`）。
- `Output`：把上游 NDJSON 转成 OpenAI chat SSE；首次有内容前不发 head（`stream.rs:35-53`、`start()` 在 `288-295`）；结束时发 finish 帧、usage 帧、`data: [DONE]\n\n`（`stream.rs:308-353`）。
- 元数据：`capabilities` 里 `stateful: false`、`model_refresh: true`、`usage: true`、`account_features.identifier: ["id"]`、`long_lived: true`（`S/wasm/commandcode/src/lib.rs:21-36`）。

### 6.3 最小可用示例：doubaowork 的账号结构（有状态）

- 元数据：`capabilities` 里 `chat: true, stateful: true, usage: true, claims: true, web_login: true, model_refresh: true, refresh: false`；`account_features{usage, credit_detail, credit_expiry, identifier:["userId"], claim:true}`；`login_methods` 为 `token`（粘贴 Cookie/快照）；`default_models: []`（`S/wasm/doubaowork/src/lib.rs:31-48`）。
- `account.identity`：`doubaowork-<userId>-<enterprise>`（`S/wasm/doubaowork/src/account.rs:12-27`）。
- `account.normalize`：解析输入（`login_methods::input`）、构造凭据、在线核对身份、核对已有 `identity`/`userId` 是否一致，产出 `{secret, public, identity, ...}`（`S/wasm/doubaowork/src/account.rs:125-160` 起）。
- `account.view`：按凭据生成公开视图（`S/wasm/doubaowork/src/account.rs` 的 `view`）。
- 账号状态：模型目录存 `state::Scope::Account`（`S/wasm/doubaowork/src/catalog.rs:112,168,284`）。
- 额度：见 §4 的 `quota.rs`。

## 7. 对 musicbuddy 的最小配置（据上文推断）

- `wasm.json.requires`（3.4.2 宿主）：`["http.v1","accounts.cas.v1","chat.stream.v1","catalog.v1","state.v1","clock.v1","locks.v1","errors.v1"]`（按实际用到的增删；省略 `http.timeout.v1`）。
- `wasm.json.origins`：`["https://<musicbuddy 站点 host>"]`（精确 origin，site-api 票定）。
- `ProviderInfo`：`id: "musicbuddy"`（示例，落盘契约）、`label`、`order`、`capabilities{chat:true, stateful:true, refresh:<按站点>, model_refresh:false, usage:<按站点>, ...}`、`login_methods`（登录票定）、`default_models: []`、`account_features{identifier:["uid"]（按公开视图实际键）, ...}`、`settings_schema`（若有设置项）。
- `conversation`：用 `params.body.messages` 转发；若需会话级上游 id，用 `params.session` 作键存 `state::Scope::Conversation`；流式按 §2.3 输出 OpenAI chat SSE，结束补 `usage` 帧（有则发）与 `[DONE]`。
- `models.list`：返回 `{models:[{id,...}], meta:{remote:false, refreshed_at:0}}`；`model_refresh:false` 时不实现 `models.refresh`（或返回 `catalog::failed`）。
- `usage.query`：若站点无余额接口，`capabilities.usage=false` 且 `account_features.usage=false`，不声明。
- `account.normalize` / `account.view` / `account.identity` / `account.get` / `account.update` 按 §5 实现；凭据（cookie/令牌）只放 `secret`，`public` 只放安全字段（`tokenTail` ≤6 字符）。

## 8. 未决点 / 未核实

1. **宿主目标版本**：本票按 `/home/cattle/java/issue/Agent2API` 3.4.2（2026-11-09）取证；SDK/示例克隆是 2026-12-06 的 3.6.x。若实际运行宿主更新，`http.timeout.v1` 等能力才在清单里；若就是 3.4.2，则清单里省略 `http.timeout.v1`。
2. **`account.identity` / `provider.info` / `ping` 在 3.4.2 wasm 路径无调用点**（仅脚本宿主或协议定义）；是否在新版宿主被调用未核实。
3. **`usageQueryCall` / `accountMaintenanceCall` / `public.enabled`**（SDK `account_disabled` 读取）在 3.4.2 宿主找不到写入点；账号“已禁用/维护中”状态如何告知插件未核实。
4. **musicbuddy 站点真实 origin、接口路径、是否存在积分/余额接口**：待 site-api 票；本票只定契约。
5. **`usage.query` 的自动查询调度与重试配置**（`usageQuery` 配置项、批量查询频率）只核到 `usage_query.rs:233-255` 的 401 刷新重试与 `start_queries`/`query_all` 入口（`usage_query.rs:313-331`），细节未逐行读。
6. **`models.list` 在 `/v1/models` 列表路径上的完整调用链**未逐行追（已确认 `model_sync`、刷新完成、`catalog.get` 三处调用点）。
7. 宿主 3.4.2 的 `http.open` 是否消费请求超时参数：全目录 grep `timeout_ms` 无命中，判定为不支持（未读 `http.read` 全部实现）。
