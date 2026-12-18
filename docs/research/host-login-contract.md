# 宿主登录能力：sms、token 与浏览器登录

- 票：#6（wayfinder:research），地图 #1「MusicBuddy WASM 提供商插件」
- 日期：2026-12-18
- 目的：确认 Agent2API 宿主对 WASM 提供商插件开放的登录 / 凭据契约，回答 musicbuddy 的短信登录（含腾讯 TCaptcha）与 token 导入能否落地。

## 0. 结论速览

1. 宿主 v3.6.1 支持插件声明的短信登录：`auth.methods` 返回 `type:"sms"` + `sms` 配置，插件实现 `login.sms.send` / `login.sms.verify` 两个 admin action。短信流程由宿主驱动，插件不通过 `login.start/poll/callback/cancel` 跑短信。
2. 宿主没有腾讯 TCaptcha 能力：短信挑战只有 geetest / alicom4 / external 三种；初始 challenge 只允许 codar 的 alicom4。musicbuddy 发码前的 TCaptcha（ticket/randstr）无法由宿主渲染或采集，因此不能靠宿主短信流程绕开 TCaptcha。
3. 宿主内置浏览器不向插件暴露站点 localStorage。通用 OAuth 流程只把回调 URL/code 交给插件；读 localStorage 的脚本是桌面壳里针对 doubaowork 等少数 provider 的硬编码；`cookieCapture` 只对 wps-lingxi。`browserMode:"plugin"` 的含义是插件自己在网关电脑上开浏览器并读取结果。因此 `musicBuddyHeaderToken` 不能通过宿主内置浏览器拿到；可行路径是 type `api` 的 token 导入，或插件自带 native helper pack（需用户授权）。
4. token 导入用 `type:"api"` + prompts；宿主把表单提交到 `POST /api/accounts`，插件在 `account.normalize` 里自行调用上游校验 token，返回 `NormalizedAccount {secret, public, identity, desktop}`；宿主用 `identity` 去重落库。
5. 凭据存 SQLite `accounts.data`，整列 AES-256-GCM 加密（`enc1:`），密钥在 `{config_dir}/account.key` 或 `AGENT2API_ACCOUNT_KEY`。账号按 provider 隔离，插件通过 `account.get` 读取自己 provider 的 secret。登录流程状态在内存，5 分钟超时；重启后账号保留，进行中的登录流程丢失。
6. 版本关键：票面给的 `/home/cattle/java/issue/Agent2API` 是 v3.4.2，不支持 `login.sms.v1`，`LoginMethodType` 只有 oauth/api；本机另一份 `/home/cattle/java/loomy1（副本）/Agent2API` 是 v3.6.1，与 SDK v3.6.2 的 sms 契约对得上。地图里的验收基线 v3.2.0-beta.2 包没有 WASM 插件宿主（`strings` 无 wasm/wasmtime/login.*），不能用于验收这个插件。

## 1. 来源与版本

引用约定（行号以当前文件为准）：

| 记号 | 路径 | 版本 / 日期 | 用途 |
| --- | --- | --- | --- |
| H361 | `/home/cattle/java/loomy1（副本）/Agent2API` | Cargo `version = "3.6.1"`，commit 52451d36，2026-11-28 | 主依据，含 `login.sms.v1`、`login.interaction.v1`、`login.managed.v1` |
| H342 | `/home/cattle/java/issue/Agent2API` | Cargo `version = "3.4.2"`，commit a61a61ab，2026-11-09 | 票面指定路径；无 `login.sms.v1`，动态登录类型只有 oauth/api |
| SDK | `/home/cattle/java/DSH/musicbuddy/.scratch/Agent2Providers` | `Cargo.toml version = "3.6.2"`，commit 06f39dd，2026-12-06 | WASM 插件 SDK 与参考实现 |
| PROTO | `SDK/crates/provider-protocol` | v3.6.2 | 插件协议结构 |

补充版本事实（非源码行号，来自本机产物）：

- 验收基线包 `/home/cattle/Downloads/Agent2API v3.2.0-beta.2/linux-server-amd64/agent2api-server-linux-amd64.tar.gz` 解包后的 `agent2api-server` 是 14 MB 二进制；`strings -a` 统计 `wasm`、`Wasm`、`wasmtime`、`plugin_host`、`login.sms.v1`、`login.interaction.v1`、`login.forms.v1`、`auth.methods` 均为 0 次，且 UI 没有插件安装页面。这个版本没有 WASM 提供商插件宿主。
- `/home/cattle/Downloads/agent2api-server-windows-amd64/agent2api-server.exe` 是 Agent2API 3.5.0-beta.6（2026-11-21），`strings -a` 含 `login.sms.v1`、`login.sms.send`、`login.sms.verify`、`login.captcha.geetest.v1`、`login.interaction.v1`、`auth.methods`。即 sms 能力在 3.4.2 与 3.5.0-beta.6 之间引入；精确最早版本未知。
- H342 的 AppImage 与 Windows 3.5.0-beta.1 安装包被压缩，直接 `strings` 看不到这些能力名，不能据此判断版本支持。

## 2. login_methods 的 kind / type 与字段

### 2.1 两套声明，别混用

**旧声明 `provider.info.login_methods`（kind）**：`PROTO/crates/provider-protocol/src/account.rs:118-152`。

| kind | 字段 | 语义 |
| --- | --- | --- |
| `token` | `label`、`placeholder`、`extra_fields: LoginField[]`（`key`/`label`/`placeholder`/`optional`/`multiline`，见 `account.rs:154-173`） | 旧版手动粘贴 token 表单 |
| `browser` | `button`、`hint`（可含 HTML 片段） | 旧版网页登录按钮 |
| `sms` | `hint` | 旧版短信登录提示 |
| `desktop` | `button`、`hint` | 从本机客户端导入 |
| `guest` | 无 | 访客 / 免登录 |

宿主仍读 `login_methods` 来置 `sms_login` 标志：H361 `desktop-tauri/src-tauri/server/src/server/core/plugin_host/rpc.rs:200`。但真正决定添加账号页表单和登录流程的是下面的动态声明。

**动态声明 `auth.methods`（type）**：H361 `desktop-tauri/src-tauri/server/src/server/api/session.rs:154-199`（`LoginMethodMetadata`），类型枚举在 `session.rs:210`：

```
LoginMethodType { Oauth, Api, Sms, Desktop }
```

字段（`session.rs:154-199`，camelCase 序列化）：

- `methodIndex`：非负整数，前端用它回传；重复或超过 2^53-1 会被拒（`session.rs:299-301`）。
- `type`：`oauth` / `api` / `sms` / `desktop`。
- `label`、`instructions`、`unavailableReason`（只禁用该方法并展示原因，不授予任何权限）。
- `prompts[]`：`key`、`type`（`text` / `select`）、`label`、`placeholder`、`optional`、`secret`、`default`、`when`、`options[]`（`session.rs:213-251`）；`secret` 字段的 `default` 会被清掉（`session.rs:365`）。
- `file`：文件上传字段（`field`、`accept`、`maxBytes`、`binary`），用于文件导入方式（`session.rs:201-208`）。
- `dynamicPrompts`、`localOnly`、`manualCallback`、`callbackInput`（`url` / `code`）、`validatesCallback`、`embeddedOnly`、`desktopOnly`、`browserMode`（`choice` / `external` / `plugin` / `none`）、`sms`。
- 约束：`desktopOnly` 只能与 `embeddedOnly` + `oauth` 组合；`callbackInput:"code"` 必须 `manualCallback:true`（`session.rs:302-309`）。
- 响应整体形状：`{ methods: [...], instructions?: string }`（`session.rs:146-152`）；由 `GET /api/session/login/methods?provider=...` 提供（`session.rs:411`，路由见 `server/http.rs:558`）。

### 2.2 三种登录方式在动态声明里的对应

- **短信**：`type:"sms"` + `sms` 配置对象。`sms` 配置字段：`phoneLabel`、`phonePlaceholder`、`countryCodes[]`、`phoneMinLength`、`phoneMaxLength`、`codeMinLength`、`codeMaxLength`、`resendAfterSeconds`、`expiresAfterSeconds`、可选 `challenge`（H361 `desktop-tauri/src-tauri/server/src/server/core/login/sms_contract.rs:7-21`）。
  - 限制：`phoneMinLength` 1..32、`codeMinLength` 1..16、`resendAfterSeconds` 1..3600、`expiresAfterSeconds` 30..900（`sms_contract.rs:31-60`）。
  - `type:"sms"` 不能声明 `prompts`、`localOnly`、`manualCallback`、`embeddedOnly`、`desktopOnly`、`dynamicPrompts` 或非 `none` 的 `browserMode`（`session.rs:321-326`）。
  - WASM 插件必须声明能力 `login.sms.v1`（`session.rs:327-331`；`manifest.rs:128` 要求同时声明 `login.forms.v1` 与 `http.v1`）。
  - 初始 `sms.challenge` 只允许 `codar` 的 `alicom4`，并需 `login.sms.alicom4.v1`；其他 provider 的 challenge 直接 502（`session.rs:334-340`；`H361/desktop-tauri/src-tauri/server/src/server/core/login/sms.rs:92-95`）。
  - SDK 辅助：`SDK/wasm/sdk/src/login/sms.rs:47-58` 的 `method()` / `method_with_challenge()`；返回里固定 `browserMode:"none"`、`prompts:[]`。
- **token / 凭据导入**：动态类型没有 `token`，用 `type:"api"` + `prompts`（secret 文本字段）。旧 `login_methods.kind = "token"` 只是旧声明。
  - 宿主不会对 `api` 调 `/api/session/login/start`：`session.rs:596-598` 直接返回 400「凭据和本机导入方式应通过添加账号入口提交」。
  - 实际入口是 `POST /api/accounts`（`H361/desktop-tauri/src-tauri/server/src/server/api/accounts.rs:642`）。
- **浏览器**：动态类型是 `type:"oauth"`；`browserMode` 决定打开方式（`choice` 让用户选，`external` 系统浏览器，`plugin` 由插件自己开浏览器，`none` 不开）；`embeddedOnly` 只对内嵌窗口；`desktopOnly` 仅 oauth。`browserMode:"plugin"` 的 UI 提示是「插件会在网关电脑上启动独立浏览器并读取登录结果，宿主不打开内置窗口」（H361 `desktop-tauri/ui/islands/ui.js:17`）。
  - `provider.info.capabilities.web_login = true` 的插件必须声明 `login.forms.v1`（H361 `core/plugin_host/wasm/host.rs:99-107`）。

### 2.3 版本差异（H342）

- H342 的 `LoginMethodType` 只有 `Oauth, Api`：`H342/desktop-tauri/src-tauri/server/src/server/api/session.rs:180`。
- H342 的 UI 明确拒绝其他类型：`l.type!=="oauth"&&l.type!=="api"` 时提示「插件返回了无效的登录方式」；旧 `login_methods.kind:"sms"` 只显示「插件只声明了短信登录…不会猜测短信接口」：`H342/desktop-tauri/ui/islands/ui.js:22-23`。
- H342 的 `manifest.rs` 能力表没有 `login.sms.v1`：`H342/desktop-tauri/src-tauri/server/src/server/core/plugin_host/wasm/manifest.rs:7-15`。
- 推论：若插件在 `auth.methods` 里返回 `type:"sms"`，在 H342 上整个元数据解析会失败（502「插件返回的登录方式元数据无法解析」），连 token 导入方法也会一起不可用。要兼容 H342 就不能返回 sms 方法；要短信就得宿主 ≥ 3.5.0-beta.6（见 §1 的二进制证据）。

## 3. 短信登录全流程（宿主 v3.6.1）

### 3.1 流程总览

1. `GET /api/session/login/methods?provider=<id>`：宿主调用插件 `auth.methods`（H361 `api/session.rs:286-290`），校验并缓存元数据。
2. `POST /api/session/login/start`：请求体 `{ provider, methodIndex, locale?, proxy? }`。`type:"sms"` 分支不调用插件，而是宿主 `core::login::sms::start` 创建任务（`api/session.rs:599-611`）；`inputs` 必须为空对象或省略（`session.rs:600-603`）。
3. 宿主返回（`core/login/sms.rs:81-128`）：`state`（即 flow，形如 `sms_<nonce>`）、`provider`、`methodIndex`、空 `url/authUrl`、`browserMode:"none"`、`manualCallback:false`、`callbackInput:"url"`、`pollIntervalMs:0`、`interactionType:"sms"`。
4. 前端轮询 `GET /api/session/login/interaction?state=<flow>`。sms 任务返回（`api/plugin_login.rs:37-43`；`core/login/sms.rs:163-174`）：

```
{ interaction: {
    id: <step nonce>, type: "sms", title: "手机验证码登录",
    sms: { config, phone, countryCode, sent, expired,
           retryAfterSeconds, expiresAfterSeconds, message, challenge }
} }
```

5. 用户填手机号点发送：`POST /api/session/login/interaction`，体为 `{ state, interaction: <id>, action: "send", inputs: { phone, countryCode }, captcha: null }`（`api/plugin_login.rs:56` 起；`core/login/sms.rs:176-330`）。
6. 宿主校验 step、手机号长度、冷却时间、challenge 后，调用插件 admin action **`login.sms.send`**，payload 含 `methodIndex`、`phone`、`countryCode`、`captcha`（`core/login/sms.rs:247`）。宿主在调用前注入顶层 `provider`、`account:""`、`flow`、`proxy`、`proxy_override`，并移除 payload 里的 `flow`/`device`（H361 `core/plugin_host/wasm/host.rs:294-318`）。
7. 插件返回两种形态之一（`core/login/sms.rs:38-46`；`SDK/wasm/sdk/src/login/sms.rs:60-72`）：
   - `{ status:"sent", ticket, retryAfterSeconds, expiresAfterSeconds }`
   - `{ status:"captcha", ticket, challenge }`
   宿主保存 ticket 和 challenge，不把 ticket 渲染到前端；`ticket` 是插件与宿主之间的私有值（SDK `login/sms.rs:60` 注释）。
8. 用户填验证码：`POST /api/session/login/interaction`，`action:"verify"`，`inputs:{ code }`。宿主调用插件 **`login.sms.verify`**，payload 含 `methodIndex`、`phone`、`countryCode`、`code`、`ticket`（`core/login/sms.rs:332`）。
9. 插件返回 `NormalizedAccount`（成功）或 `{ status:"captcha", ticket, challenge, message }`（二次验证，`core/login/sms.rs:334-380`）。成功时宿主用 `persist_plugin_login` 落账号（`core/login/sms.rs:387`）。
10. 取消：`POST /api/session/login/cancel`，体 `{ state }`（`api/session.rs:868-894`）；对 sms 任务，`LoginService` 调用 `sms::interrupt`（`core/login.rs:364`）并清理插件登录态（`wasm/host.rs:24-28`、`wasm/host.rs:373`）。不会调用插件的 `login.cancel`。
11. 轮询：sms 的 `pollIntervalMs` 固定为 0；宿主不调用插件 `login.poll`。前端靠 `GET /api/session/login/interaction` 读当前步骤。
12. 回调：sms 不使用 `/api/session/login/callback`；该路由是 OAuth 流程的。

要点：**短信方法不需要插件实现 `login.start` / `login.poll` / `login.callback` / `login.cancel`**；宿主只调 `login.sms.send` 与 `login.sms.verify`。loomy 里这四个方法仍然存在，属于兼容/备用路径（见 §7.1），在 3.6.1 的 sms 流程中不会走到。

### 3.2 校验与状态细节

- 验证码尝试次数上限 5 次；超过返回 429（`core/login/sms.rs:325-328`）。
- 发码冷却与过期：`retryAfterSeconds` 取插件值与宿主 cooldown 的较大值；`expiresAfterSeconds` 不超过配置值且不超过登录任务 deadline（`core/login/sms.rs:286-290`）。
- 短信登录任务总超时 `LOGIN_TIMEOUT_MS = 5 * 60 * 1000`（`core/login.rs:51`）。
- 插件登录态放在 `state::Scope::Login`，按 `provider:flow` 命名空间存，只在当前登录流程内可读（`core/plugin_host/wasm/state.rs:122-139`；SDK `state.rs:6`、`state.rs:28-36`）；宿主清理任务时会一并清掉（`wasm/host.rs:24-28`）。
- 插件必须从顶层 `params.flow` 读取 flow，不要从 `payload.flow` 取（宿主会删掉 payload 的 flow）；loomy 的 `require_flow` 就是这个约束（`SDK/wasm/loomy/src/sms.rs:21`、`core/plugin_host/wasm/host.rs:310-316`）。
- `login.sms.send` / `login.sms.verify` 只有在宿主登录任务的 `Call` 里才能执行，插件不能从任意 admin action 调起（`wasm/host.rs:294-300`；`core/login/sms/context.rs:27-48`）。

### 3.3 挑战 / TCaptcha

宿主支持的 challenge 枚举只有三种（`core/login/sms/challenge.rs:8-13`）：

| type | 字段 | 宿主处理 |
| --- | --- | --- |
| `geetest` | `gt`、`challenge`、`success`、`new_captcha` | 前端渲染极验；提交时校验 `geetest_challenge` / `geetest_validate` / `geetest_seccode`（`wasm/login.rs:159-173`） |
| `alicom4` | `captchaId`（固定值，仅 codar） | 阿里云验证；`captchaId` 必须等于 `bb7f810ecc9f6d21dcf72bcae120c8c5`（`challenge.rs:7`、`challenge.rs:34-35`） |
| `external` | `url`（https，无账号密码） | 只接受用户完成外部验证后回传 `captcha:null` 的再次提交（`challenge.rs:36-40`、`challenge.rs:47-58`） |

- **没有 TCaptcha 类型**。H361 源码中没有 `tcaptcha` / 腾讯验证码相关实现；能力表只有 `login.captcha.geetest.v1`、`login.captcha.alicom4.v1`、`login.captcha.aliyun.v1`（`manifest.rs:15-19`）。
- 初始 challenge 只允许 `alicom4` 且仅 codar（`session.rs:334-340`、`core/login/sms.rs:92-95`）；`external` 作为初始 challenge 会被 `SmsConfig::validate` 拒绝（`challenge.rs:27-45` 与 `sms.rs:92-95`）。
- 发码/验证返回的 challenge 可以是 geetest / alicom4 / external；但 `external` 的语义只是「打开 URL，用户完成后重新提交，captcha 传 null」（`challenge.rs:47-58`）。宿主不会把外部页面里的 ticket/randstr 回传给插件，也没有通用回调通道把浏览器结果带回。
- 结论：musicbuddy 的 `ticket` / `randstr` 来自腾讯 TCaptcha 浏览器弹窗，宿主短信流程既不渲染 TCaptcha，也没有字段接收 ticket/randstr；**无法用宿主的短信能力绕开 TCaptcha**。

## 4. 浏览器登录与站点 localStorage

### 4.1 通用 OAuth 流程（WASM 插件）

- 插件 `auth.methods` 返回 `type:"oauth"`；`login.start` 由插件实现，返回 `LoginStart`：`flow`、`url`、`instructions`、`poll_interval_ms`、`external_browser`、`allowed_hosts`（`PROTO/crates/provider-protocol/src/account.rs:181-213`）。
- 宿主把 `flow` 当 `state`、`url` 当 `authUrl` 返回给前端（`api/session.rs:521-539`）；`poll_interval_ms > 0` 时宿主后台轮询插件 `login.poll`（`api/session.rs:744-756`；`rpc.rs:1713-1725`），`== 0` 时等回调（`api/session.rs:759` 起）。`login.poll` 返回 `LoginPoll { state: pending|done|failed, hint?, account?, message? }`（`PROTO/crates/provider-protocol/src/account.rs:216-232`）。
- 回调型：桌面壳登录窗口把导航到的回调 URL POST 给 `/api/session/login/callback`（`api/session.rs:918-939`，短信任务会被拒「短信登录请在当前步骤提交验证码，不接受网页回调」）；远程面板用免鉴权的 `/api/session/login/remote-callback`（`api/session.rs:1034-1068`）。宿主从 URL 取 `code`/`authorization_code`（没有则把整条 URL 当 code），连同 `flow`、`url` 交给插件 `login.callback`（`core/login.rs:757-811`；输入结构 `LoginCallback` 见 `PROTO/crates/provider-protocol/src/account.rs:234-243`）。
- `LoginStart` 的 `external_browser` 决定是否用系统浏览器；`allowed_hosts` 是壳的导航白名单（`PROTO/crates/provider-protocol/src/account.rs:190-213`）。`browserMode` 在 metadata 上（`session.rs:154-199`）。
- 这条链路只拿到 URL/code，**不会把页面 JS 上下文或 localStorage 交给插件**。

### 4.2 宿主壳的浏览器脚本是 provider 专用的

- 桌面壳 `login.rs` 里针对 provider 硬编码了注入脚本：例如 `doubaowork` 的 capture 脚本读取 `https://www.doubao.com` 的 `localStorage` 键 `samantha_web_web_id`（H361 `desktop-tauri/src-tauri/src/doubaowork_login.rs:16`；脚本挂载见 `desktop-tauri/src-tauri/src/login.rs:1572`、`login.rs:1627-1628`）。
- 这些脚本只对写死的 provider 生效；WASM 插件无法提供自己的注入脚本，也没有「在登录页执行 JS」的插件 API。
- `cookieCapture`（脚本提供商路径）只允许 `wps-lingxi`（H361 `core/plugin_host/script/login_ui.rs:36`），不是通用能力；WASM 插件走不到这条路径。
- `browserMode:"plugin"` 明确表示插件自己在网关电脑上启动独立浏览器并读取登录结果，宿主不打开内置窗口（H361 `ui/islands/ui.js:17`）。因此 musicbuddy 若要用浏览器拿 localStorage，必须自带浏览器自动化，不能依赖宿主内置浏览器。

### 4.3 插件自带的浏览器自动化只有 native helper 一条路

- 宿主提供 `native.helpers.v1`；插件 manifest 的 `helpers` 列出 helper id，用户需在插件设置里授权对应的 native helper pack（`core/plugin_host/wasm/native.rs:145-166`、`native.rs:203-250`）。执行时宿主校验 provider、helper 声明、caller pack 与授权记录（`native.rs:209-225`）。
- 宿主内置的 helper 是固定白名单（如 `desktop.credentials.loomy.v1`，见 `core/plugin_host/wasm/desktop_credentials.rs:90`），没有通用的浏览器自动化 helper。
- 因此 musicbuddy 要自动读 `musicBuddyHeaderToken`，需要额外产出一个 native helper pack（并在宿主设置里授权），或者让用户手动复制 token 走 `type:"api"` 导入。仅靠 WASM 插件 + 宿主内置能力做不到。

## 5. token 导入与校验

### 5.1 表单与入口

- 方法：`auth.methods` 返回 `type:"api"`，`prompts` 里放 token 字段（`secret:true` 让前端按密文输入、不回显；`session.rs:154-199`、`session.rs:365`）。
- 宿主不把 `api` 方法当登录流程：`POST /api/session/login/start` 对 `api`/`desktop` 直接 400（`session.rs:596-598`）。
- 实际入口是 `POST /api/accounts`（`H361/desktop-tauri/src-tauri/server/src/server/api/accounts.rs:642`）。宿主把 `methodIndex` 和 `inputs` 包进 `NormalizeSource::Manual { payload }`（`api/accounts.rs:175-182`），再调用插件 `account.normalize`（`api/accounts.rs:200`）。
- 注意宿主会从 manual payload 里移除 `provider`、`name`、`proxy`（`api/accounts.rs:175-179`）；`name` 与 `proxy` 通过 `NormalizeInput.name` / `NormalizeInput.proxy` 传入（`PROTO/crates/provider-protocol/src/account.rs:78-90`）。插件应读 `payload.methodIndex` 与 `payload.inputs`。

### 5.2 校验与 identity

- 宿主不校验 token 是否有效；校验由插件在 `account.normalize` 里完成（调上游 API，失败返回错误，账号不落库）。参考 loomy：`account.normalize` 读 `methodIndex`；只在 `userId` 与 `phone` 都缺失时才调 `auth::user_info` 补身份（`SDK/wasm/loomy/src/account.rs:355-368`；`SDK/wasm/loomy/src/auth.rs:24`），有身份字段时直接接受输入落库；desktop 路径会比对 `user_info` 的 userId，不一致返回 409（`account.rs:272-290`）。因此 musicbuddy 应在 `account.normalize` 明确调上游接口校验 token，而不是照抄 loomy 的宽松逻辑。
- 产出 `NormalizedAccount { secret, public, identity, desktop }`（`PROTO/crates/provider-protocol/src/account.rs:93-110`）：
  - `secret`：凭据本体，宿主原样存进 `accounts.data` 的 `pluginSecret`；
  - `public`：给前端的公开字段，插件自行脱敏；
  - `identity`：稳定身份，宿主用于去重（同 identity 更新、不同 identity 新增）；
  - `desktop`：是否本机实时读取型。
- `accounts.identity.v1` 插件要求 `identity` 非空（H361 `core/plugin_host/wasm/host.rs:17` 一带）。loomy 的 identity 规则是 `loomy-<uid>`，无 uid 时用手机号或 session 尾 4 位（`SDK/wasm/loomy/src/account.rs:120-135`）。
- 协议里还有 `account.identity` admin action（`PROTO/crates/provider-protocol/src/methods.rs:147`），loomy 实现了它（`SDK/wasm/loomy/src/lib.rs:101`）；但在 H361 的添加账号 / 登录路径中没有找到宿主调用点（除协议常量与 `core/plugin_host/errors.rs:76` 的错误标签外无引用）。添加与登录的去重使用的是 `NormalizedAccount.identity`。
- 运行时宿主通过 `token.ensure` 拿 token（`core/plugin_host/wasm/context.rs:65`）；插件从 `account.get` 读当前账号的 secret（`core/plugin_host/wasm/services.rs:186-191`）。如果 token 过期，插件可在 `token.ensure` 里刷新；无 refresh 的提供商（如 loomy）只能提示重新登录。

### 5.3 示例：loomy 的 token 导入

- 方法 1：`type:"api"`，prompts 为 `session`（secret）、`phone`（optional）、`userId`（optional）；方法 2：`type:"api"`，prompts 为 `credentialText`（secret，文件/文本导入）；方法 4：`loginId` + `password`（`SDK/wasm/loomy/src/sms_methods.rs:35-50`）。
- `account.normalize` 处理 manual 的 methodIndex 1/2/4，解析后返回 `normalized(session, uid, phone, name)`；只有缺 `userId`/`phone` 时才调 `user_info` 验证并补身份（`SDK/wasm/loomy/src/account.rs:265-368`、`account.rs:165-190`）。
- 这是 musicbuddy 首版最稳的登录路径：用户从浏览器复制 `musicBuddyHeaderToken` 粘贴到 secret 字段，插件在 `account.normalize` 调 `/api/agui/models` 或 `/api/points/current` 验证后落库。

## 6. 凭据保存、隔离与重启恢复

### 6.1 存储

- 账号表（H361 `desktop-tauri/src-tauri/server/src/server/db/schema.rs:416-424`）：

```
accounts(id TEXT PRIMARY KEY, provider TEXT, priority INTEGER,
         enabled INTEGER, added_at INTEGER, data TEXT)
```

- `data` 是整条账号记录的 JSON，且整列加密：`core/account_store/sql.rs:27-33` 说明落库的是 `enc1:` 信封（AES-256-GCM，随机 nonce，base64），写走 `sql.rs:238`，读侧 `sql.rs:134` 兼容历史明文；信封与算法见 `core/crypto.rs:1-4`、`core/crypto.rs:64`、`core/crypto.rs:461`。
- 密钥在 `{config_dir}/account.key`（`core/crypto.rs:127`），可用环境变量 `AGENT2API_ACCOUNT_KEY` 兜底（`core/crypto.rs:88`、`core/crypto.rs:262-273`）。
- 账号记录里的 `pluginSecret` 是不透明 JSON，只有插件解释；`pluginPublic` 是公开视图（`core/account_store/plugin_accounts.rs:1-20`，`SECRET_KEY = "pluginSecret"` 约在 `plugin_accounts.rs:16`）。
- 账号写入走 `plugin_upsert_account*`，按 identity 分配/复用主键，并在事务里避免覆盖运营属性（`core/account_store/plugin_accounts.rs:598-670`）。

### 6.2 隔离

- 插件只能拿自己 provider 的账号：`account.get` 校验 `provider` 与账号归属，不匹配返回 forbidden（`core/plugin_host/wasm/services.rs:16-27`、`services.rs:186-191`）。
- `account.get` 需要 `accounts.cas.v1` 能力（`services.rs:187`）。
- 登录任务与插件调用都带 `provider`、`flow`、`account` 上下文；插件不能跨 provider 读账号。

### 6.3 重启恢复

- 账号是持久化的：重启后宿主从 SQLite 读回，插件在 `token.ensure` / `account.get` 时拿到 `pluginSecret`。**登录流程本身不持久化**：任务在内存，超时 5 分钟（`core/login.rs:51`）；插件登录态 `state::Scope::Login` 也在内存（`core/plugin_host/wasm/state.rs:122-139`），任务清理时删除（`wasm/host.rs:24-28`）。
- 结论：重启后已添加的账号还在（前提是 secret 里存了可复用的 token / refresh 材料）；正在进行的短信登录会丢失，需要重新发起。musicbuddy 的 `musicBuddyHeaderToken` 如果会过期且无 refresh，需要用户重新导入或重新短信登录。
- 账号级插件状态 `state::Scope::Account` 存进账号存储（`core/plugin_host/wasm/state.rs:143-160`），可放非敏感辅助状态；凭证本体应放 secret。

## 7. 参考实现

### 7.1 loomy 的 sms

- 方法声明：`SDK/wasm/loomy/src/sms_methods.rs:35-50`（methodIndex 0 为 `type:"sms"` + `sms` 配置；1/2/4 为 `type:"api"`；3 为 desktop）。`provider.info.login_methods` 里还保留 `{"kind":"sms","hint":...}`（`SDK/wasm/loomy/src/lib.rs:43`）。
- 宿主能力：`SDK/wasm/loomy/wasm.json:8` 声明 `login.sms.v1`、`login.interaction.v1` 等；`SDK/wasm/loomy/src/lib.rs:80-95` 处理 `auth.methods`、`login.sms.send`、`login.sms.verify`（同时兼容旧的 `login.sms-send` / `login.sms-verify` 名称）。
- 发码 / 验证：`sms.rs:243`（`/login/phone/sendMsgCode`）、`sms.rs:287-365`（verify，`/login/phone/checkCode`）；`require_flow` 强制从顶层 `params.flow` 取 flow（`sms.rs:21`）。
- 插件登录态：`state::Scope::Login`，`EXPIRES_MS = 300_000`，`ticket` 与 `msgid` 绑定本次 flow（`sms.rs:12-21`、`sms.rs:287-330`）。
- loomy 还实现了 `login.start` / `login.poll` / `login.callback` / `login.cancel`（`sms.rs:366-425`；`lib.rs:121-124`）：`login.start` 直接调用 send，`login.callback` 用回调 code 调 verify。它们是旧式/备用路径；在 H361 的 `type:"sms"` 流程中宿主不会调用（§3.1）。
- loomy 的注释明确「原生没有验证码挑战协议，不凭错误文案猜外部验证网址」（`sms.rs:3`）；它的 sms 配置不带 challenge。

### 7.2 doubaowork 与 login.interaction.v1

- 票面说「doubaowork 的 login.interaction.v1」与快照不符：`SDK/wasm/doubaowork/wasm.json` 没有声明 `login.interaction.v1`，`SDK/wasm/doubaowork/src/login_methods.rs:26-28` 用的是 `type:"oauth"` + `browserMode:"plugin"` + `embeddedOnly:true` + `manualCallback:true` + `callbackInput:"code"` + `validatesCallback:true`。
- 它的网页登录走 `cookie_login`（`SDK/wasm/doubaowork/src/lib.rs:42` 调用 `sdk::cookie_login::start`；`SDK/wasm/sdk/src/cookie_login.rs:6-16`）：插件生成 flow，宿主打开窗口，桌面壳的 `doubaowork_login.rs` 专用脚本抓 cookie/localStorage，最后以手动 code 回调交给插件。这是「宿主为单个 provider 写死浏览器脚本」的案例，不是通用插件能力。
- 真正使用 `login.interaction.v1` 的例子是 codar：`SDK/wasm/codar/src/login_phone.rs:5-60` 返回 `{id, title, message, fields, captcha}`，其中 `captcha` 为 `{engine:"alicom4", captchaId}` 或 `qr`（`login_phone.rs:53`、`login_phone.rs:18-20`）；`SDK/wasm/codar/src/lib.rs:60` 处理 `auth.methods`，`lib.rs:123` 处理 `login.submit`。
- `login.interaction.v1` 宿主契约（H361 `core/plugin_host/wasm/login.rs:27-130`、`145-177`）：
  - `Interaction { id, title, message, fields[], captcha?, qr? }`；字段只能是 `text` / `select`（`login.rs:81-100`）；`captcha` 只支持 `Geetest` 或 `Alicom4`（`login.rs:41-49`、`login.rs:103-126`）；`qr` 只允许 codar 的固定域名（`login.rs:117-126`）。
  - 宿主 `GET /api/session/login/interaction` 调插件 `login.interaction` 取当前交互（`api/plugin_login.rs:25-53`）；`POST` 提交时校验 `interaction` id、字段白名单、必填、select 选项、captcha 形状（`wasm/login.rs:145-180`），再调插件 `login.submit`（`wasm/host.rs:361`）。
  - 同样**没有 TCaptcha**：`captcha` 只有 Geetest / Alicom4。因此 codar 的 alicom4 模式也不适用于 musicbuddy 的腾讯 TCaptcha。

### 7.3 其他能力

- `login.managed.v1`（H361 `manifest.rs:19`、`133-135`）提供托管步骤：`login.step.publish` 只支持 aliyun 验证码或 external 浏览器 + loopback 回调（`SDK/wasm/sdk/src/login/managed.rs:42-50`；H361 `core/login/managed/step.rs:93-115`），同样没有 localStorage 读取或 TCaptcha。
- `login.captcha.geetest.v1` / `login.captcha.alicom4.v1` / `login.captcha.aliyun.v1` 是宿主全部验证码能力（`manifest.rs:15-19`）。

## 8. 对 musicbuddy 的直接含义

1. **短信登录**：契约上可以按 `type:"sms"` 实现，但 TCaptcha 是硬缺口。宿主不会渲染 TCaptcha，也没有 ticket/randstr 字段；`external` 只开 URL、不回传结果。除非：
   - musicbuddy 上游存在不要求 TCaptcha 的发码路径（未知，需接口确认）；或
   - 插件自带 native helper / 浏览器自动化，在浏览器里完成 TCaptcha 并把 ticket/randstr 交给插件，再由插件调 `login.sms.send`；但这需要额外的 native helper pack 和用户授权（§4.3），且 musicbuddy 的 `sendByPhoneVerify` 参数（ticket/randstr）如何进入 `login.sms.send` 的 payload 需要自定义字段（宿主 `Request` 里只有 `captcha`，形状必须是 geetest/alicom4/external，装不下任意 `{ticket, randstr}`）。所以宿主短信流程本身装不下 TCaptcha 结果。
2. **token 导入兜底**：可用 `type:"api"` + `prompts`（secret 的 `musicBuddyHeaderToken`），`account.normalize` 调模型/积分接口验证，返回 identity（建议用手机号或账号 uid，若上游返回）与 secret。重启后 token 保留在加密账号库，过期需重新导入。这是首版最确定的路径。
3. **浏览器登录**：不要指望宿主内置浏览器给 `musicBuddyHeaderToken`。`browserMode:"plugin"` 需要插件自己开浏览器；宿主没有通用 localStorage 读取。除非宿主为 musicbuddy 增加专用壳脚本（像 doubaowork 那样），否则只能 token 导入或 native helper。
4. **宿主版本**：要短信登录需宿主 ≥ 3.5.0-beta.6（3.4.2 无 `login.sms.v1`）；只做 token 导入也至少需要支持 WASM 插件宿主的版本（3.4.x）。地图验收基线的 v3.2.0-beta.2 没有 WASM 插件宿主，验收环境需换成新版本（Linux 构建在本机未找到 ≥3.5.0 的版本；Windows 3.5.0-beta.6 二进制有 sms 能力）。

## 9. 未决点与未知

1. **TCaptcha 能否由 musicbuddy 上游绕过或提供独立验证 URL**：未验证。宿主没有任何 TCaptcha 类型；若上游可提供独立页面（`external` 挑战），还需确认插件如何取得 ticket/randstr（宿主不回传）。这决定短信登录是否只能放弃宿主 sms 流程。
2. **宿主最早支持 `login.sms.v1` 的版本**：3.4.2 无，3.5.0-beta.6 有；精确版本未知。另需 Linux 可运行的 ≥3.5.0 服务端包用于验收。
3. **验收基线 v3.2.0-beta.2 不支持 WASM 插件**：需要 lead 更新地图的验收环境；本机 `~/Downloads` 里没有找到 ≥3.5.0 的 Linux server 包。
4. **`account.identity` 的实际调用时机**：H361 的添加/登录路径未调用该 admin action；插件仍应实现它（协议要求 + loomy 已实现），但去重以 `NormalizedAccount.identity` 为准。
5. **native helper pack 的产出/授权流程**：宿主的 helper 授权与 pack 打包细节只读了 `native.rs:145-250`，未做端到端验证；若选择浏览器自动化路线，需要另开票研究 helper pack 的格式与授权步骤。
6. **musicbuddy 上游的 token 过期/刷新行为**：未验证。`musicBuddyHeaderToken` 是否可长期复用、是否有 refresh 接口，决定重启后的可用性。
7. **`login.interaction.v1` 的 `qr` 仅 codar 可用**（`wasm/login.rs:117-126`），musicbuddy 不能用二维码登录；确认站点没有微信扫码需求即可忽略。

## 10. 证据索引（关键文件）

- H361 `desktop-tauri/src-tauri/server/src/server/api/session.rs:154-210`、`:280-348`、`:521-539`、`:548-640`、`:868-894`
- H361 `desktop-tauri/src-tauri/server/src/server/core/login/sms.rs:38-46`、`:81-128`、`:163-174`、`:176-395`
- H361 `desktop-tauri/src-tauri/server/src/server/core/login/sms_contract.rs:7-60`
- H361 `desktop-tauri/src-tauri/server/src/server/core/login/sms/challenge.rs:8-58`
- H361 `desktop-tauri/src-tauri/server/src/server/core/plugin_host/wasm/host.rs:24-28`、`:294-320`、`:361-373`
- H361 `desktop-tauri/src-tauri/server/src/server/core/plugin_host/wasm/login.rs:27-180`
- H361 `desktop-tauri/src-tauri/server/src/server/core/plugin_host/wasm/manifest.rs:13-19`、`:127-135`
- H361 `desktop-tauri/src-tauri/server/src/server/api/plugin_login.rs:25-56`
- H361 `desktop-tauri/src-tauri/server/src/server/api/accounts.rs:160-210`
- H361 `desktop-tauri/src-tauri/server/src/server/core/account_store/sql.rs:1-20`、`db/schema.rs:416-424`
- H361 `desktop-tauri/src-tauri/src/doubaowork_login.rs:7-22`、`login.rs:1572`、`login.rs:1627-1628`
- H361 `desktop-tauri/ui/islands/ui.js:17`
- H342 `desktop-tauri/src-tauri/server/src/server/api/session.rs:180`、`core/plugin_host/wasm/manifest.rs:7-15`、`ui/islands/ui.js:22-23`
- SDK `wasm/sdk/src/login/sms.rs:4-72`、`wasm/sdk/src/login.rs:27-54`、`wasm/sdk/src/login/methods.rs:3-31`、`wasm/sdk/src/cookie_login.rs:6-40`、`wasm/sdk/src/login/managed.rs:17-50`
- PROTO `crates/provider-protocol/src/account.rs:54-173`、`:181-260`、`methods.rs:140-161`
- SDK `wasm/loomy/src/sms.rs:1-425`、`sms_methods.rs:35-50`、`account.rs:120-360`、`lib.rs:43-124`
- SDK `wasm/doubaowork/src/login_methods.rs:7-30`、`lib.rs:42`、`wasm.json`
- SDK `wasm/codar/src/login_phone.rs:5-60`、`lib.rs:60-123`
