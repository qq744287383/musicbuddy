# MusicBuddy 站点接口契约（research）

- 研究日期：2026-12-18
- 对应票：#5「musicbuddy 站点接口契约」（wayfinder 地图 #1）
- 一手来源：线上站点 `https://www.musicbuddy.cn/` 实际加载的前端 JS（本地副本 `.scratch/mbjs/all/`，75 个文件，4.1 MB），以及 2026-12-18 对 `https://www.musicbuddy.cn` 的未登录实测。
- 引用约定：`文件:行@字符偏移`。这些 JS 多为压缩后的单行/少行文件，行号按 1 开始；`@` 后是该文件内的字符偏移（可用 `python3 -c "s=open(f).read();print(s[o-200:o+200])"` 复核）。
- 未注明来源的句子都是「实测」或「未知/推断」，已分别标出。

## 0. 结论摘要

- 所有接口都在 `https://www.musicbuddy.cn` 同源下，路径前缀 `/openapi/musicbuddy`。前端代码里的 `/api/...` 会被改写成 `/openapi/musicbuddy/api/...`（`.scratch/mbjs/all/musicbuddy-agent-core-generated-client-DNk3s0Df.js:1@2995-3160`；`.scratch/mbjs/all/musicbuddy-service-generated-client-DCO984zU.js:1@142-215`）。
- 鉴权只用请求头 `tme-header-token`，token 存在 `localStorage["musicBuddyHeaderToken"]`，不依赖 Cookie（`.scratch/mbjs/all/auth-token-storage-Dwg6cYNO.js:1@49-70`；`.scratch/mbjs/all/request-client-9eBseDyL.js:9@47600-47760`）。
- 登录：`POST /openapi/musicbuddy/mobile/login`，请求体 `{phone, identifycode}`，`phone` 形如 `+86*13800138000`；响应 `data` 可能是字符串 token 或 `{token}`（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@103579-103802`；`...@105911`）。没有独立注册接口。
- 验证码：`POST /openapi/musicbuddy/sms/verifycode/sendByPhoneVerify`，`type` 34=登录、35=手机号绑定；`ticket`/`randstr` 来自腾讯 TCaptcha（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@103332-103902`、`@103985`；`.scratch/mbjs/all/tencent-captcha-ClfHJkwU.js:1@1-600`）。
- 模型：`GET /openapi/musicbuddy/api/agui/models`，成功响应顶层是 `{models:[...]}`（不是 `code/data` 包络）（`.scratch/mbjs/all/main-Di1TuQDj.js:92@1033495-1034300`）。
- 积分：`GET /openapi/musicbuddy/api/points/current`，业务包络 `{code:"0", data:{availablePoints, productId, membership}}`（`.scratch/mbjs/all/account-BNv4mByp.js:1@2237`、`@5013-5300`）。
- 对话：`POST /openapi/musicbuddy/api/agui/chat`，AG-UI `RunAgentInput`，响应为 SSE（`data: <json>`）或 protobuf；助手文本读 `TEXT_MESSAGE_CONTENT`（按 `TEXT_MESSAGE_START` 的 role 过滤）；结束看 `RUN_FINISHED` / `RUN_ERROR`（`.scratch/mbjs/all/main-Di1TuQDj.js:92@1028028-1028960`、`@799988`、`@775504`）。
- 没有非流式对话接口；所有对话/续跑/编辑/工具调用都走同一套 AG-UI 事件流。
- 未登录实测：所有受保护接口返回 HTTP 200 + `{"code":"090001", ...}`（见 §6）。没有 token 就没有成功样本。

## 1. 鉴权

### 1.1 token 存哪

- `auth-token-storage` 模块：
  - localStorage key 默认 `musicBuddyHeaderToken`（`.scratch/mbjs/all/auth-token-storage-Dwg6cYNO.js:1@70`）。
  - 账号绑定信息存 `${key}:account`，值是 JSON `{"token": "...", "accountId": 123}`（同文件 `@223`、`@589-911`）。读取时会校验 `accountId` 为正的安全整数且与当前 token 一致（同文件 `@589-911`）。
  - 默认存储是 `window.localStorage`（同文件 `@1200-1400`）；写入前会 `trim()`，空 token 抛错；`clear()` 同时删除 token 和 `:account`（同文件 `@900-1100`）。有 `subscribe()`，通过 `storage` 事件跨标签页同步（同文件 `@1545`）。
  - 没有 Cookie 读写；请求客户端的 axios 实例没有设置 `withCredentials`（`.scratch/mbjs/all/request-client-9eBseDyL.js:9@47300` 附近的 `A.create({baseURL:e,headers:...})`）。
- 登录成功后 `tokenStorage.write(token)`，恢复时 `restoreStoredSession()` 只检查 `tokenStorage.read()` 是否存在，不做过期校验（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@119222-119360`）。

### 1.2 请求头怎么加

请求客户端工厂 `zs({baseURL, onUnauthorized, getToken, getRequestMetadata, includeClientBuildVersion=true, ...})`（`.scratch/mbjs/all/request-client-9eBseDyL.js:9@47300`）：

| 头 | 值 | 何时加 | 来源 |
|---|---|---|---|
| `tme-header-token` | token | 非空才加，已存在则不覆盖 | `.scratch/mbjs/all/request-client-9eBseDyL.js:9@47600-47760`；头名定义在 `.scratch/mbjs/all/auth-token-storage-Dwg6cYNO.js:1@49` |
| `tme-header-trace` | 32 位十六进制随机串（`crypto.randomUUID()` 去横线；无 crypto 时时间戳+随机） | 每次请求 | `.scratch/mbjs/all/request-client-9eBseDyL.js:9@47760`、`@46562` 附近 `function ms()` |
| `tme-header-herf` | `location.href` | 每次请求 | 同上 `@47687` |
| `tme-header-feferer` | `sessionStorage["lastrefer"]`（没有则不加） | 每次请求 | 同上 `@47723` |
| `tme-source-platform` | `1`=微信小程序；`13`=移动端浏览器（Android/iPhone/iPad/iPod/Mobile，或 iPadOS 的 Macintosh+touch）；`10`=其它（桌面） | 每次请求 | 同上 `@46698`、`@46562`；判定见 `.scratch/mbjs/all/web-platform-adapter-tLKovqbg.js:7@14700` |
| `X-MusicBuddy-Client-Version` | 构建版本号，抓取时为 `20261217T134622335Z` | 默认开启（`includeClientBuildVersion` 默认 `true`） | `.scratch/mbjs/all/client-build-version-DXR7tiBV.js:1@9-33`；`.scratch/mbjs/all/request-client-9eBseDyL.js:9@47760` |

- 头名 `tme-header-herf`、`tme-header-feferer` 的拼写就是源码里的拼写（不是笔误）。
- `getToken` 默认读 `auth-token-storage` 的默认实例（`.scratch/mbjs/all/request-client-9eBseDyL.js:9@47300` 的 `getToken:s=()=>gt.read()`）。
- 注意：AG-UI 的 SSE/JSON 请求**只带** `tme-header-token` 和 `X-MusicBuddy-Client-Version`（外加 `Content-Type: application/json`、`Accept: text/event-stream`），不带 `tme-header-trace` / `tme-header-herf` / `tme-header-feferer` / `tme-source-platform`（`.scratch/mbjs/all/main-Di1TuQDj.js:92@1756060`、`@1019100-1019520`、`@799988`；头构造 `T6` 见 `@1755045`）。
- 服务器是否强制要求 `tme-header-trace` 等头：**未知**。未登录实测时只带 `X-MusicBuddy-Client-Version` 也会先返回鉴权错误（§6）。

### 1.3 失效与清理

- 响应拦截器：业务体有 `code` 且 `code !== "0"`（成功集合是字符串 `"0"`）→ 抛业务错误；`code ∈ {100007, 040003, 090001}` 或 HTTP `401` → 调用 `onUnauthorized`（默认 `gt.clear()` 清掉 localStorage token），除非请求配置了 `authSessionPolicy: "preserve"`（`.scratch/mbjs/all/request-client-9eBseDyL.js:9@46562`、`@48000-48430`）。
- 错误对象带 `code`、`httpStatus`、`retryAfterMs`（取自响应头 `retry-after`）（`.scratch/mbjs/all/request-client-9eBseDyL.js:9@46950-47071`）。
- 没有刷新 token 的请求；没有过期时间字段被前端读取。会话失效的唯一信号是 401/上述业务码（前端视角）。
- 实测：不带 token 时所有受保护接口返回 `code=090001`；带一个假 token 返回 `code=100010`（不在清 token 的集合里）——见 §6。

## 2. 登录

登录入口是手机号验证码，另有 QQ、微信快捷、微信扫码三种第三方登录（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@103200-118000`）。所有登录接口返回的业务包络是 `{code, message/msg, data, traceId, success}`，成功 `code === "0"`；`data` 可能是 token 字符串或 `{token}`（代码同时兼容两种）。

### 2.1 手机号登录

| 项 | 值 | 来源 |
|---|---|---|
| 接口 | `POST /openapi/musicbuddy/mobile/login` | `.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@103579-103802` |
| 请求体 | `{"phone": "<countryCode>*<phoneNumber>", "identifycode": "<6 位验证码>"}`（注意 `identifycode` 全小写） | 同上 |
| 响应 | `data` 为字符串 token，或 `data.token`；客户端取到 token 后写入 localStorage | 同上；`@119222` |
| 业务码 `040401` | 该手机号绑定了多个账号（`RepeatedAccount`），UI 提示改用 QQ 登录或去腾讯音乐人选择账号 | `@106348`、`@107944`；文案 `@120000` 附近 |
| 验证码位数 | 6 位纯数字 | `@120868` 附近 `slice(0,6)` |

- `phone` 格式由 `nn(e)` 生成：`` `${countryCode}*${phoneNumber}` ``（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@105911`）。国家码列表 `$n` 含 `+86` 等，输入解析见 `@105911-106348`。

### 2.2 发送验证码与腾讯验证码

- 接口：`POST /openapi/musicbuddy/sms/verifycode/sendByPhoneVerify`
- 请求体：`{phone, type, ticket, randstr}`（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@103332-103460`、`@103985`）。
- `type`：**34 = 登录验证码**（`Al = {sendVerificationCode: Ri(34), login...}`）；**35 = 手机号绑定验证码**（`Rl = Ri(35)`，绑定流程默认用它）（同文件 `@103679`、`@103902`、`@126518`）。
- `ticket` / `randstr`：来自腾讯 TCaptcha（`https://ssl.captcha.qq.com/TCaptcha.js`），回调里 `ret === 0 && ticket && randstr` 时返回 `{ticket, randstr}`（`.scratch/mbjs/all/tencent-captcha-ClfHJkwU.js:1@1-600`）。验证码组件 appId 按域名：`musicbuddy.cn` → `25204103`，`pre.musicbuddy.cn` → `25205111`，`sit.musicbuddy.cn` → `25204654`，其它（含 `www.musicbuddy.cn`）回退 `25204103`（同文件 `@1-200`）。
- 前端在发验证码前总是先弹人机验证（`Ri` 里先 `await zr(n)` 再调 `wl`，`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@103985`）。
- 成功响应体不被解析（只 `await` 请求）；失败按 `code/message` 报错（同文件 `@106820-107400`）。

### 2.3 手机号绑定（check/phone、mobile/loginBind）

这两个接口属于「给当前登录账号绑定手机号」的弹窗流程（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@123467-123900`、`@128250-129050`）：

| 项 | 值 | 来源 |
|---|---|---|
| `POST /openapi/musicbuddy/check/phone` | 请求 `{phone, identifyCode}`（注意这里 `identifyCode` 是驼峰）；响应 `data: {bindable: boolean, conflictPlatform?: "QQ"\|"WECHAT", maskedAccount?: string}` | `@103459-103579`；`@123350-123650` |
| `POST /openapi/musicbuddy/mobile/loginBind` | 请求 `{phone, identifyCode}`；响应 `data: {token}`；用于把手机号绑定到当前账号并换回新 token | `@103579-103690`；`@123650-123900` |
| 流程 | 先 `checkPhoneAccountBinding`；`bindable=false` 时提示「该手机号已被绑定至 QQ/微信/其他账号」（`conflictPlatform` 映射为 `qq/wechat/unknown`）；`bindable=true` 再 `loginAndBindPhone` 取 token → 写入 tokenStorage | `@123350-123900`、`@128250-129050` |

### 2.4 其它登录方式（同源，`/passport` 前缀）

- QQ：`POST /passport/v1/qqunion/login`，body `{code, redirectUri, namespace: "musicbuddy"}`；`data` 为字符串或 `{token}`（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@108710`）。
- 微信快捷：`GET /passport/v1/wx/quickAppLogin?code=&loginType=1&tenant=musician&namespace=musicbuddy`（同文件 `@110722`）。
- 微信扫码：`GET /passport/v1/common/getReqId?businessType=wxlogin` → `POST /passport/v1/wx/createMpQRCode` → `POST /passport/v1/qrCode/login {reqId}`（同文件 `@113484-113900`）。
- 第三方登录返回 `1000019` 时表示该第三方账号需要补充手机号（QQ 文案：去腾讯音乐人完成绑定）（同文件 `@110573`）；扫码 `200001` 表示需要人机验证，重试时带 `tcd-limit-ticket: <ticket>_<randstr>` 头（同文件 `@113600-113900`）。

### 2.5 有没有独立注册接口

- 没找到。全量 JS 里没有注册/`signup` 的站点接口；登录弹窗的输入提示是「请输入注册的手机号」，即手机号登录同时承担新用户入口（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@120000` 附近）。未注册手机号登录是否由后端自动建号：**未知**（无 token 无法实测）。

### 2.6 token 有效期与刷新

- 前端不解析、不保存 token 的过期时间；没有 refresh 接口（`auth-token-storage` 只存原始 token 字符串，`.scratch/mbjs/all/auth-token-storage-Dwg6cYNO.js:1@49-223`）。
- 启动时只要 localStorage 里有 token 就视为已登录并恢复会话（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@119222-119360`）；失效由 401 / 业务码 `100007`、`040003`、`090001` 触发清 token（§1.3）。
- 服务端 TTL：**未知**。

### 2.7 登录后的账号确认

- 登录拿到 token 后调用 `GET /openapi/musicbuddy/user/info`（`.scratch/mbjs/all/account-BNv4mByp.js:1@2052`），读取 `data.accountId` 并调用 `bindAccountId(token, accountId)` 写入 `musicBuddyHeaderToken:account`（`.scratch/mbjs/all/post-login-account-identity-flow-DnP07zlk.js:29@78100-78600`）。
- `user/info` 消费的字段：`accountId, displayName, avatarUrl, featureKeys, userStatus, accountType, hasLogo, phone, phoneBound, blacklisted`（`.scratch/mbjs/all/account-BNv4mByp.js:1@5712-5900`）。`accountType`：1=音乐人、2=机构；`featureKeys` 含 `MUSICBUDDY_ACCESS` 才算有权限（同文件 `@1500-1650`）。

## 3. 模型列表

- `GET /openapi/musicbuddy/api/agui/models`
- 请求头：`tme-header-token`、`X-MusicBuddy-Client-Version`；`cache: "no-store"`；无查询参数（`.scratch/mbjs/all/main-Di1TuQDj.js:92@1033495-1033600`）。
- 成功响应：**顶层** `{"models": [ ... ]}`（代码只校验 `"models" in body && Array.isArray(body.models)`，没有 `code/data` 包络校验）（同位置）。
- 每个模型项被消费的字段（同文件 `@1034300` 附近 `K_e`）：
  - `id`：string，必须非空；为空则丢弃该条
  - `label`：string；缺省用 `id`
  - `category`：string；缺省 `""`
  - `isDefault`：boolean，仅 `=== true` 生效
  - `availability`：可选；值为 `"unavailable"` 时 UI 不可选（`selectModel` 里判断）
  - `description`、`description_detail`（映射为 `descriptionDetail`）、`iconUrl`、`costMultiplier`（number）、`tags`（array）、`metrics`（array）
- 未登录实测：HTTP 200 + `{"code":"090001", ...}`（§6）。成功响应是否带 `code` 字段无法确认（前端只校验顶层 `models`），但 `models` 必须在顶层，不能包在 `data` 里（否则解析报「模型列表响应格式异常」）。
- 选择结果写入 `state.model_selection`（`{category: id}`），编辑消息时 text 分类会额外带 `model_id`（`.scratch/mbjs/all/main-Di1TuQDj.js:92@874352`、`@873526`）。

## 4. 积分

- `GET /openapi/musicbuddy/api/points/current`（无参数）（`.scratch/mbjs/all/account-BNv4mByp.js:1@2237`）。
- 成功响应：业务包络 `{code:"0", data:{...}}`；前端先检查 `data` 非空（同文件 `@5013-5300` 的 `z` 函数）：
  - `data.availablePoints`：number（可用积分；`me()` 直接返回它）
  - `data.productId`：当前套餐 ID（映射为 `currentPlanId`，可为 null）
  - `data.membership`：null 或对象：
    - `productTier` → `tier`
    - `billingMode` → `billingMode`
    - `contractId` → `contractId`
    - `contractStatus`：`"CANCELED"` → `canceled`；`"ACTIVE"` → `active`；其它 → `null`
    - `nextChargeAt`：null 或日期字符串 → `nextChargeAtMs`（`Date.parse`）
    - `validEndTime`：日期字符串 → `validEndTimeMs`（`Date.parse`）
- 其它积分接口（同文件 `@2237` 附近，均经 `/api/` → `/openapi/musicbuddy` 前缀改写）：
  - `GET /openapi/musicbuddy/api/points/upcoming-expirations`
  - `GET /openapi/musicbuddy/api/points/rules`
  - `GET /openapi/musicbuddy/api/points/reward-rules`
  - `GET /openapi/musicbuddy/api/points/tools/price`（params）
  - `GET /openapi/musicbuddy/api/points/consumptions`（params）
  - `POST /openapi/musicbuddy/api/singing-avatar/points/estimate`
  - `POST /openapi/musicbuddy/api/stems/quote`
- 未登录实测返回 `090001`（§6）。成功样本待补。

## 5. AG-UI 对话

### 5.1 传输

- 请求由 `@ag-ui/client` 的 `HttpAgent` 发出（bundle 内类名 `Lhe`，`.scratch/mbjs/all/main-Di1TuQDj.js:92@799988`）：
  - `method: "POST"`，`Content-Type: application/json`，`Accept: text/event-stream`，`body: JSON.stringify(RunAgentInput)`。
  - 头由外层 `v_` 追加：`tme-header-token`、`X-MusicBuddy-Client-Version`（`@1019100-1019520`）。
  - 请求 URL 经 `vs()` 得到：`/openapi/musicbuddy/api/agui/chat`（`@1028028`；前缀规则 `.scratch/mbjs/all/musicbuddy-agent-core-generated-client-DNk3s0Df.js:1@2995-3160`）。
- 响应：
  - `text/event-stream`：按空行分帧，取每行 `data:` 后 JSON 解析（`.scratch/mbjs/all/main-Di1TuQDj.js:89@775504-776900`）。没有用 `event:` 行；事件类型在 JSON 的 `type` 字段。
  - `application/vnd.ag-ui.event+proto`：二进制 protobuf 事件流，也支持（同文件 `@777508`；常量 `z1` 定义在 `@756182`）。
  - 非 2xx：读取响应体（`content-type` 含 `application/json` 就 `JSON.parse`），抛 `Error("HTTP <status>: ...")`，错误对象带 `status`、`payload`（同文件 `@775504-775700`）。
  - 注意：业务错误可能是 **HTTP 200 + `content-type: application/json`** 的业务包络（未登录实测就是如此，§6）；官方 AG-UI 客户端把 200 当 SSE 流解析，遇到 JSON 体不会产生事件。自己实现时要先看 `content-type` 或首字节，识别 `{"code":...}`。

### 5.2 请求体（`/api/agui/chat`）

前端 `tbe()` 构造的 `RunAgentInput`（`.scratch/mbjs/all/main-Di1TuQDj.js:92@871821-873900`；发送点 `@1028028`）：

| 字段 | 值/形状 | 说明 |
|---|---|---|
| `threadId` | 会话 ID（字符串） | 来自 `POST /api/agui/sessions/create` 返回的 `session.id`；不是客户端随便生成的（`@1028306` 的 `M_e`） |
| `runId` | `run_<uuid>`（`No("run")`，uuid 来自 `crypto.randomUUID()`） | 每次运行新生成（`@873820`、`@964611`） |
| `messages` | `[{id, role, content}]`，正常发送时**只含当前这条用户消息**（`id = message_<uuid>`，`role="user"`，`content=用户输入`） | 见 `tbe`：`messages:[{id:t.message.id, role:t.message.role, content:t.message.content}]`（`@871821`）；`prepareRunAgentInput` 直接使用 agent 的 messages（`@794912`） |
| `state` | `{agent_id:"music", ...}`；可能含 `model_selection`、`questionnaire_answer`、`current_song_context`、`manual_lyrics_input`，DAW 场景还有 `daw_context` | 见 `_U`/`wA`/`SA`/`bA`（`@873232`、`@874352`、`@1025620`、`@1025825`） |
| `tools` | 客户端工具定义 `[{name, description, parameters}]` | `iL(...).tools` 映射（`@873232`、`@871821`） |
| `context` | `[]` | 前端固定空数组（`@871821`） |
| `forwardedProps` | `{clientRuntime, clientCapabilities, assets?, metadata?}` | `clientRuntime` 来自运行环境，`clientCapabilities` 数组；`assets` 仅在非空时出现（`@871821`） |
| `resume` | 仅中断续跑时出现（AG-UI 规范字段，见下） | 事件 schema 支持；本应用 music 对话主路径未使用（`@794912`、`@668399`） |

- 客户端还会发送 `parentRunId` 等 AG-UI 规范可选字段（取决于 `RunAgentInput` schema）；抓到的前端主路径没有用到。
- `state` 的 `agent_id` 固定 `"music"`（`c={agentId:"music"}`，`.scratch/mbjs/all/main-Di1TuQDj.js:92@1756000`）；DAW 场景另有 `agentId:"daw"`。
- `state` 里若带 `daw_context`，客户端会补 `client_protocol_version`、`client_tool_names`（`@878028` 附近）。

### 5.3 SSE 事件类型

事件枚举来自 bundle 内的 `@ag-ui/core`（`.scratch/mbjs/all/main-Di1TuQDj.js:74@666891-667400`）：

- 运行：`RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`、`STEP_STARTED`、`STEP_FINISHED`
- 文本：`TEXT_MESSAGE_START`、`TEXT_MESSAGE_CONTENT`、`TEXT_MESSAGE_END`、`TEXT_MESSAGE_CHUNK`
- 工具：`TOOL_CALL_START`、`TOOL_CALL_ARGS`、`TOOL_CALL_END`、`TOOL_CALL_CHUNK`、`TOOL_CALL_RESULT`
- 思考/推理：`THINKING_START`、`THINKING_END`、`THINKING_TEXT_MESSAGE_START`、`THINKING_TEXT_MESSAGE_CONTENT`、`THINKING_TEXT_MESSAGE_END`、`REASONING_START`、`REASONING_MESSAGE_START`、`REASONING_MESSAGE_CONTENT`、`REASONING_MESSAGE_END`、`REASONING_MESSAGE_CHUNK`、`REASONING_END`、`REASONING_ENCRYPTED_VALUE`
- 状态/消息：`STATE_SNAPSHOT`、`STATE_DELTA`、`MESSAGES_SNAPSHOT`
- 活动/杂项：`ACTIVITY_SNAPSHOT`、`ACTIVITY_DELTA`、`RAW`、`CUSTOM`

字段（从 schema 与处理代码，`.scratch/mbjs/all/main-Di1TuQDj.js:74@668399`、`@760476`、`@768434`）：

- `TEXT_MESSAGE_START {type, messageId, role?, name?}`：`role` 缺省为 `"assistant"`（`@760476`）。
- `TEXT_MESSAGE_CONTENT {type, messageId, delta}`：增量文本。
- `TEXT_MESSAGE_END {type, messageId}`。
- `TEXT_MESSAGE_CHUNK {type, messageId?, role?, delta?, name?}`：官方客户端会先把它转换成 START/CONTENT/END 再处理；直接消费时把它当 `delta` 也可以（`@785536`、`@768434`）。
- `RUN_STARTED {type, threadId, runId, parentRunId?, input?}`。
- `RUN_FINISHED {type, threadId, runId, result?, outcome?}`：`outcome` 为 `{type:"success"}` 或 `{type:"interrupt", interrupts:[...]}`；也兼容旧格式 `outcome:"success"|"interrupt"` + `interrupts:[...]`（归一化在 `@755699`）。
- `RUN_ERROR {type, message, code?}`（`@670080` 附近 schema；`@667587` 附近定义）。
- `STATE_SNAPSHOT {type, snapshot}`、`STATE_DELTA {type, delta}`（JSON Patch）、`MESSAGES_SNAPSHOT {type, messages}`。
- `CUSTOM {type, name, value}`：站点自定义事件。抓到的 name 分两类：
  - 渲染/流程：`render.musicbuddy_message_created`、`render.musicbuddy_artifact_created`、`render.musicbuddy_progress`、`render.publish_confirmation_required`、`render.publish_completed`、`render.musicbuddy_card_state`、`music_run_cancelled`、`session_title_generated`、`context_usage_updated`、`heartbeat`、`tool_call_aborted`（枚举见 `@818714`）
  - 业务：`musicbuddy.plan_state`（`@800823`）、`musicbuddy.assistant_notification`（`@824435`）、`musicbuddy.assistant_reply`（`@823094`）、`musicbuddy.run_billing_summary`（`@823538`）、`musicbuddy.song_content_preview`（`@834408`）、`musicbuddy.capability`（`@849583`）、`musicbuddy.confirmation_submission_rejected`（`@859735`）、`musicbuddy.tool_result_committed`、`musicbuddy.render_safety_blocked`（`@818714`）
  - `heartbeat` 事件不触发流超时重置（`@1007882`）。
- 事件校验：`o3.parse` 是 Zod 判别联合，未知 `type` 会解析失败并使流报错（`@777508`）；自己实现建议对未知 `type` 忽略而不是中断。

### 5.4 只取助手文本要读哪些事件

- 读 `TEXT_MESSAGE_START`（拿到 `messageId` 与 `role`，缺省 assistant）→ 把该 `messageId` 记为助手消息 → 累加同 `messageId` 的 `TEXT_MESSAGE_CONTENT.delta` → `TEXT_MESSAGE_END` 收尾（`.scratch/mbjs/all/main-Di1TuQDj.js:92@760476`）。
- 前端自身的 reducer 在 `TEXT_MESSAGE_START` 时记录 `displayRole`（`role` 缺省为 `assistant`），`TEXT_MESSAGE_CONTENT` 按 `messageId` 更新对应消息的 `content`；只有 `role === "assistant"` 的 delta 才会被当作回答正文（`V0e` 标记 `answerStarted`，`.scratch/mbjs/all/main-Di1TuQDj.js:92@843214-843800`）。所以只取助手文本的过滤条件是「该 `messageId` 在 `TEXT_MESSAGE_START` 里的 role 为 assistant（或省略）」。
- 思考/推理文本在 `THINKING_TEXT_MESSAGE_CONTENT`、`REASONING_MESSAGE_CONTENT`，不属于助手正文；`THINKING_TEXT_MESSAGE_*` / `REASONING_*` 有独立生命周期（`@843214` 附近的 timeline 类型 `V.Reasoning`）。
- `MESSAGES_SNAPSHOT` 会给出完整消息数组（含 role），可用于兜底/重连后补全（`@768434` 附近）。
- 若后端发 `TEXT_MESSAGE_CHUNK`，读其 `delta` 等价于 CONTENT（但官方客户端会先转换）。

### 5.5 终止、错误与限流

- 终止：`RUN_FINISHED`（`outcome.type === "success"`）或 `RUN_ERROR`（`.scratch/mbjs/all/main-Di1TuQDj.js:92@1028028` 的 `ag()` 里把这两个当作 run 终止信号）。
- `RUN_ERROR`：`message` + 可选 `code`。前端把 `code` 映射为文案（`@227158` 附近 `jD`）：
  - `unauthorized` → 「登录状态已失效，请重新登录后重试」
  - `insufficient_points` → 「当前积分不足，购买积分后即可继续对话」
  - `model_unavailable` → 「当前模型暂不可用，请切换模型后重试」
  - `upstream_business_error` → 用 `message`，没有则默认「系统繁忙，请稍后重试」
  - `safety_revoke` → 「本次消息未通过安全审核，未继续执行。」
  - 其它未知 code → 用 `message`，没有则默认「系统繁忙，请稍后重试」
- `unknown_session`：编辑/续跑时表示会话不可用（`@958262`、`@1028306` 的 `v_e`），映射为「此对话已不可用，无法继续发送。」
- 编辑消息（`/api/agui/sessions/message/edit`）专用错误码：`invalid_request`、`daw_client_update_required`、`not_last_user_message`、`nothing_to_rewind`、`unknown_session`、`rewind_failed`、`model_unavailable`（`@958428`、`@958694`）。
- 取消限流：`POST /api/agui/sessions/cancel` 返回业务码 `AGENT_CANCEL_RATE_LIMITED` 时前端显示「停止操作过于频繁，请稍后再试」（`@1017524`、`@1019725`）。
- 会话正忙：`AgentSessionBusyError`（「对话正在进行中，请稍后再试」）（`@941425`、`@941501`）。
- 请求层面的限流：HTTP 429 由请求客户端抛错，错误对象带 `httpStatus=429` 和 `retryAfterMs`（读 `retry-after` 头）（`.scratch/mbjs/all/request-client-9eBseDyL.js:9@46950-47071`）。AG-UI 流里没有专门解析 429 的逻辑（推断：服务端要么发 `RUN_ERROR`，要么直接回 429 让传输层抛错；具体 code 未知）。
- 请求业务包络错误（非 AG-UI 接口）：`{code, message/msg, success:false, traceId}`；`code !== "0"` 即错误（`.scratch/mbjs/all/request-client-9eBseDyL.js:9@48000-48430`）。

### 5.6 thread/session 生命周期

全部是 `/openapi/musicbuddy/api/agui/...`，JSON 接口带 `Content-Type: application/json` 和 `tme-header-token`、`X-MusicBuddy-Client-Version`（`.scratch/mbjs/all/main-Di1TuQDj.js:74@538711-539383`；`@1028028` 起）：

1. **新建会话**：`POST /api/agui/sessions/create`，body `{state:{agent_id:"music",...}}`，响应 `{session:{id}}`（代码取 `session.id.trim()`）（`@1028306`、`@1028028` 附近 `M_e`）。发第一条消息前调用（`startSession` → `createSession`，`@1005443`、`@990928`）。
2. **发起对话**：`POST /api/agui/chat`（SSE），body 见 §5.2，`threadId` = 上一步的 `session.id`。
3. **读历史**：`POST /api/agui/history`，body `{threadId, limit:5, state, cursor?}`（`limit` 固定 5，可翻页；回执查询时还会带 `clientToolReceipt:{toolCallId, runId}`）。响应 `{ok:true, session, events:[{runId, event:{...}}], message_feedbacks, hasMore, nextCursor, pendingClientToolCalls?, activeRun?}`（`@1022952`、`@1022273`、`@1024932`、`@1035109`）。`session` 含 `{title, preview, updatedAt, status}`，`status ∈ generating|unread|failed|pending_confirm|read`（`@1037278`、`@805487`）。
4. **重连续跑**：`POST /api/agui/run-stream`，body `{threadId, runId, state}`，返回同一套 AG-UI SSE 事件（`@1028679`；调用点 `@938719`）。
5. **编辑最后一条用户消息/重新生成**：`POST /api/agui/sessions/message/edit`，body `{threadId, runId, messageId, content, state, tools}`（`@873526`、`@1028502`），返回 SSE。
6. **取消**：`POST /api/agui/sessions/cancel`，body `{threadId, runId, state}`，响应 `{cancelling?: boolean, stopped?: boolean}`（`@1028306` 的 `F_e`、`@539383`）。
7. **工具调用续跑**：`POST /api/agui/tool-call`，body `{threadId, runId, tool_name, tool_call_id, args, state, user_message}`，返回 SSE（`@874650`、`@1028306`、`@539383`）。
8. **会话列表/搜索**：`POST /api/agui/sessions`，body `{limit, state, title?, cursor?}`，响应 `{ok:true, sessions:[{id,title,preview,updatedAt,status}], total, hasMore, nextCursor}`（`@1036656`、`@1035430`）。
9. **重命名/删除/已读**：`POST /api/agui/sessions/rename`（`{threadId,title,state}`）、`/delete`（`{threadId,state}`）、`/read`（`{threadId,state,readUntil?}`），响应 `{ok:true}`（`@1035600-1036600`）。
10. **消息反馈**：`POST /api/agui/sessions/message/feedback`，body `{state:{agent_id:"music"}, threadId, message_id, reaction, reason_codes?, feedback_content?}`，`reaction ∈ like|dislike|cancel`；响应 `{ok:true, feedback:{threadId, message_id, reaction}}`；反馈选项 `GET /api/config/options?scene_code=...&group_code=...` → `{ok:true, data:{scene_code, groups:[{group_code, options:[{option_code, option_cn}]}]}}`（`@539257`、`@1030176`、`@224537`）。
11. **模型列表**：`GET /api/agui/models`（§3）。
12. 其它 JSON 接口：`POST /api/agui/generation-status`、`POST /api/agui/daw/stems/claim`（`@538711` 附近）。

- 这些 JSON 接口的成功包络是 `{ok:true, ...}`，**不是** `code/data`；鉴权失败仍走业务包络 `{code:"090001",...}`（未登录实测，§6）。

### 5.7 有没有非流式接口

- 没有。所有对话相关路径（`chat`、`run-stream`、`sessions/message/edit`、`tool-call`）都走 `HttpAgent.runAgent`（SSE/protobuf），`.scratch/mbjs/all/main-Di1TuQDj.js:92@1028028-1028960`。
- 只有 `history`、`sessions/*`、`models`、`config/options` 等是普通 JSON 接口，它们不生成回复。

## 6. 实测样本与待验证点

### 6.1 2026-12-18 未登录实测（可复现）

```bash
curl -sS -m 20 -D - 'https://www.musicbuddy.cn/openapi/musicbuddy/api/points/current' \
  -H 'Accept: application/json' -H 'Origin: https://www.musicbuddy.cn' \
  -H 'Referer: https://www.musicbuddy.cn/' \
  -H 'X-MusicBuddy-Client-Version: 20261217T134622335Z'
```

实际响应（`api/agui/models`、`api/points/current`、`api/agui/chat`、`api/agui/sessions/create` 都一样）：

```
HTTP 200
content-type: application/json
{"code":"090001","message":"数据异常，请稍候重试","traceId":"00000000000000000000000000000000","success":false,"msg":"数据异常，请稍候重试"}
```

- 带假 token（`tme-header-token: bogus-token-123`）访问 `api/points/current`：

```
HTTP 200
{"code":"100010","message":"数据异常，请稍候再试","traceId":"00000000000000000000000000000000","success":false,"msg":"数据异常，请稍候再试"}
```

- 带 `tme-header-trace: 111...`、`tme-header-herf`、`tme-header-feferer`、`tme-source-platform: 10` 仍返回同样的 `090001`，响应里的 `traceId` 始终是全 0（说明 `traceId` 不是回显请求头，或需要有效 token 才填充）。
- `POST /api/agui/chat` 带 `Accept: text/event-stream`、body 为最小 `RunAgentInput` 时，未登录仍返回 **HTTP 200 + `content-type: application/json`** 的 `090001` 包络，而不是 SSE。实现客户端时要按 content-type 识别这种错误。

### 6.2 待验证点（没有 token，无法实测）

1. 成功响应的真实样本：`/api/agui/models`、`/api/points/current`、`/openapi/musicbuddy/user/info`、`/api/agui/chat` 的 SSE 事件序列。
2. `/api/agui/models` 成功时是否带 `code`/`success` 字段（前端只要求顶层 `models` 数组）。
3. `/api/points/current` 的 `membership` 各字段实际类型/取值（如 `contractStatus` 除 ACTIVE/CANCELED 外的值、`validEndTime` 格式）。
4. `mobile/login` 成功时 `data` 是字符串还是 `{token}`（前端两种都接受）；token 的实际 TTL 与是否滑动过期。
5. `sendByPhoneVerify` 的 `type` 是否只接受 34/35（前端只用了这两个值）。
6. 未注册手机号走 `mobile/login` 是否自动建号（无独立注册接口）。
7. `/api/agui/chat` 的 `messages` 是否真的只需当前一条用户消息（前端只发一条；服务端是否依赖 threadId 的历史存储，需实测）。
8. `state` 的必填字段与 `agent_id` 取值（前端固定 `"music"`，DAW 为 `"daw"`）。
9. `RUN_ERROR` 的真实 `code` 集合（尤其限流/429 对应的 code）；`RUN_FINISHED.outcome` 的实际形态（success 对象还是旧字符串）。
10. 服务端是否强制 `tme-header-trace` / `tme-header-herf` / `tme-header-feferer` / `tme-source-platform`（未登录请求在鉴权阶段就被拒，无法判断）。
11. 是否有 protobuf 响应（`application/vnd.ag-ui.event+proto`）真实出现。
12. `sessions/create` 是否接受客户端指定的 `threadId`（前端总是用返回值）。

## 7. 未决问题

- token 有效期/续期策略：前端没有任何过期时间或 refresh 逻辑；只能确定失效时 401 或 `100007/040003/090001` 会清 token。
- 手机号登录是否即注册：前端无注册接口，只有「请输入注册的手机号」文案。
- AG-UI 的限流表达：前端只对取消接口有 `AGENT_CANCEL_RATE_LIMITED` 的专门处理；对话流里的限流码未知。
- 成功响应样本全部待补（需要真实 token；本次按票要求不尝试短信登录）。

## 8. 来源清单

- 站点：`https://www.musicbuddy.cn/`（2026-12-18 抓取的前端 JS 本地副本在 `.scratch/mbjs/all/`，共 75 个文件）
- 关键文件（均位于 `.scratch/mbjs/all/`）：
  - `auth-token-storage-Dwg6cYNO.js`：token 存储、头名、账号绑定
  - `request-client-9eBseDyL.js`：请求头、拦截器、错误码、重试头
  - `client-build-version-DXR7tiBV.js`：`X-MusicBuddy-Client-Version` 值
  - `web-platform-adapter-tLKovqbg.js`：平台判定
  - `post-login-account-identity-flow-DnP07zlk.js`：登录、验证码、绑定、会话恢复
  - `tencent-captcha-ClfHJkwU.js`：TCaptcha appId 与 ticket/randstr
  - `account-BNv4mByp.js`：积分、用户信息
  - `main-Di1TuQDj.js`：AG-UI 客户端、模型、会话、反馈、错误映射
  - `musicbuddy-agent-core-generated-client-DNk3s0Df.js`：`/api/agui/*` → `/openapi/musicbuddy/api/agui/*`
  - `musicbuddy-service-generated-client-DCO984zU.js`：`/api/*` → `/openapi/musicbuddy/api/*`
  - `musician-api-generated-client-D6TG_gQ3.js`：axios 客户端（`/` 基址）
- 协议参考：AG-UI 事件文档 `https://docs.ag-ui.com/concepts/events`（2026-12-18 抓取；确认 `RUN_FINISHED` 的 `outcome: {type:"interrupt", interrupts:[...]}` 与 `RUN_ERROR {message, code?}`）。
