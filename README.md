# OShin AI SDK 接入文档（写给 AI 编程助手）

> 读者：正在帮某个 ColorOS / OxygenOS / realme UI 类 Xposed 模块开发者写代码的 AI。
> 目标：在该模块里接入「酸奶 AI」登录与对话能力（流式回答、function calling 调用模块自己的功能）。
> 请完整读完再动手。第 1 节是硬性前提，没完成就无法登录。

---

## 0. 硬性约束（不可协商）

1. **只能用酸奶 AI**。站点地址编译在 SDK 里，不提供、也不要添加任何「自定义供应商 / 自定义 Base URL / 填 API Key」的入口。不要反编译、重打包或绕过 SDK 去连 OpenAI 或其他中转站。
2. **包名不改**。SDK 以编译好的 AAR 发布在 Maven Central（坐标 `io.github.suqi8.oshin:oshin-ai`），代码包名固定为 `com.suqi8.oshin.ai`。SDK 不开源，不要解包、重命名或把类挪进接入方自己的包。接入方自己的代码照常用自己的包名，只是 `import com.suqi8.oshin.ai.*`。使用须遵守 [LICENSE](LICENSE.md)。
3. **client_id 必须向 suqi8 申请**（见第 1 节）。不要自己编一个、不要借用 `oshin` 或别人的 client_id。
4. 只在**模块自己的应用进程**里登录和对话，不要在被 Hook 的宿主进程（SystemUI、桌面、system_server 等）里调用 SDK。
5. 不要在日志、崩溃上报、导出的配置里输出 access token / refresh token。

---

## 1. 第一步：让开发者向 suqi8 申请 client_id

酸奶 AI 的 OAuth 只接受**服务端登记过的 client_id**，未登记的在授权页会显示「不是由已登记的产品发起」，令牌接口回 `invalid_client`。这一步你（AI）做不了，**请直接告诉开发者**：

> 接入 OShin AI SDK 需要先向 suqi8 申请一个 OAuth client_id。请在 OShin 群内或 [issues](https://github.com/suqi8/oshin-ai-sdk/issues) 里找 suqi8，提供以下信息：
>
> - 模块 / 应用名称（会显示在授权页和「已登录设备」列表里）
> - 应用包名
> - 希望使用的 client_id：小写字母、数字、连字符，64 字符以内，例如 `my-module`。**登记后不能更改**（已签发的令牌绑定它）
> - 用 AI 做什么（一两句话）
>
> 拿到 client_id 后告诉我，我再把它填进代码。

在拿到真实 client_id 之前，代码里用一个明显的占位常量（例如 `const val AI_CLIENT_ID = "TODO-向suqi8申请"`），并在开发者回复前不要尝试真机登录。

---

## 2. 放进工程

SDK 在 Maven Central 上，工程里有 `mavenCentral()` 仓库即可（绝大多数工程默认就有）。应用模块加一行：

```kotlin
dependencies {
    implementation("io.github.suqi8.oshin:oshin-ai:1.0.0")
}
```

依赖（OkHttp、kotlinx-coroutines、kotlinx-serialization-json）会随 POM 自动拉取，不用手动加。最新版本见 https://central.sonatype.com/artifact/io.github.suqi8.oshin/oshin-ai 。

兼容性：minSdk 26；Kotlin 2.0 及以上的工程都能用（SDK 按 Kotlin 2.0 语言版本编译）；依赖用的是较低的通用版本，接入方工程里已有更高版本（如 OkHttp 5.x）时 Gradle 自动取高版本，API 兼容。SDK 自带 `INTERNET` 权限，无反射，不需要额外混淆规则；不需要 kotlinx-serialization 插件。

---

## 3. 初始化与回到应用

### 3.1 初始化（Application.onCreate）

```kotlin
import com.suqi8.oshin.ai.AiConfig
import com.suqi8.oshin.ai.OShinAi

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        OShinAi.init(
            this,
            AiConfig(
                clientId = AI_CLIENT_ID,          // 向 suqi8 申请的
                appName = "我的模块",              // 授权完成页上显示
                returnUri = "mymodule://ai"        // 授权完成页「返回」按钮跳的地址
            )
        )
    }
}
```

可以传入接入方已有的 `OkHttpClient` 作为第三个参数复用连接池。

### 3.2 注册返回页（AndroidManifest.xml）

授权在浏览器里完成，回调页会跳 `returnUri` 把用户带回应用。scheme 用接入方自己的、唯一的名字：

```xml
<activity
    android:name="com.suqi8.oshin.ai.AiReturnActivity"
    android:exported="true"
    android:excludeFromRecents="true"
    android:noHistory="true"
    android:theme="@android:style/Theme.Translucent.NoTitleBar">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="mymodule" android:host="ai" />
    </intent-filter>
</activity>
```

模块隐藏了桌面图标时没有启动 Intent，继承 `AiReturnActivity` 覆写 `onNoLauncher()` 启动自己的主界面，并在 manifest 里注册子类。

---

## 4. 登录

```kotlin
val auth = OShinAi.auth

// 观察登录状态：SignedOut / Authorizing / SignedIn
auth.state.collect { state -> /* 更新界面 */ }

// 登录：打开浏览器授权页，挂起到拿到令牌；失败抛 AiAuth.AuthException
scope.launch {
    try {
        auth.signIn()
    } catch (e: AiAuth.AuthException) {
        // e.code: access_denied（用户拒绝）、timeout（10 分钟无回调）、cancelled、invalid_client（client_id 未登记）…
    }
}

auth.cancelSignIn()            // 用户放弃时调用
scope.launch { auth.signOut() } // 退出：清本地凭据并在站点注销本设备
```

原理（排错用）：OAuth 2.0 授权码 + PKCE S256，public client，无 secret。登录时 SDK 在 `127.0.0.1` 随机端口起一次性监听作为 `redirect_uri`（站点只接受 `http://127.0.0.1:<端口>/<路径>`，不接受 localhost 和自定义 scheme）。access token 约 15 分钟，只在内存；refresh token 存在私有 SharedPreferences `oshin_ai_auth`，每次刷新轮换。**不要把这个 prefs 加进模块的配置导出 / 备份。**

ColorOS 可能冻结后台应用并断网。如果用户反映「浏览器里授权成功但应用没反应」，让用户把模块加进后台运行白名单 / 关闭省电限制后重试。

---

## 5. 选分组与模型

酸奶 AI 按**分组**计费，模型属于分组。必须先选分组，再从该分组里选模型。

```kotlin
val api = OShinAi.api
val catalog = api.catalog()
// catalog.groups：可选分组（已去掉站点兜底的 default），含说明 description 与倍率 ratio
// catalog.selectedGroup：这台设备当前选中的分组，可能为空

api.selectGroup(group.name)                 // 分组记在服务端这台设备的会话上
val models = catalog.modelsIn(group.name)   // 该分组可用的模型，含单价
```

- 分组和模型的选择请做成让用户自己选的界面，并把选择持久化（模型名存本地；分组服务端会记住，本地也建议记一份用于显示）。
- 不要替用户默认选择某个高价模型。
- 余额：`api.accountInfo()` 返回 `balance` / `used`（已按站点货币换算）与 `currencySymbol`；`quota < 500000` 即不足 1 美元，可以提醒充值。

---

## 6. 对话

```kotlin
val agent = OShinAi.newAgent(
    systemPrompt = SYSTEM_PROMPT,      // 固定不变的内容
    tools = listOf(GetSettingTool, SetSettingTool),
    approver = { tool, args -> askUserToConfirm(tool.name, args) }  // 非只读工具执行前确认
)

scope.launch {
    val answer = agent.send(
        model = selectedModel,
        text = userInput,
        context = "当前页面：状态栏设置\n时间：${now}",   // 每轮会变的信息放这里，不进历史
        reasoningEffort = null                           // 或 "low" / "medium" / "high"
    ) { event ->
        when (event) {
            is AiEvent.Text -> appendToBubble(event.delta)
            is AiEvent.Reasoning -> appendToThinking(event.delta)
            is AiEvent.ToolStarted -> showToolCard(event.callId, event.name, event.arguments)
            is AiEvent.ToolFinished -> finishToolCard(event.callId, event.result, event.ok)
            is AiEvent.Usage -> updateTokens(event)
            is AiEvent.Retrying -> clearCurrentBubble()   // 网络 / 5xx / 429 自动重试，清掉半截内容
        }
    }
}
```

要点：

- 一个 `AiAgent` 是一段对话，内部持有历史；`agent.reset()` 开新对话。`history()` / `restore()` 可自行持久化（OpenAI 消息格式的 `JsonObject` 列表）。
- 取消协程即停止生成并断开连接。
- **提示词缓存**：`systemPrompt` 和工具表每次请求都相同才能命中缓存、省钱。时间、当前页面、开关状态这类会变的信息放 `context`，不要拼进系统提示。
- 多模态：用 `agent.sendMessage(model, message)` 传完整的 OpenAI user 消息（`content` 为数组，含 `{"type":"image_url","image_url":{"url":"data:image/jpeg;base64,…"}}`），模型须支持图片。
- 单轮工具往返上限 `agent.maxRounds`（默认 25），超出抛 `IOException`；单个工具结果超过 `agent.maxToolResultChars`（默认 16000 字符）会截断头尾。
- 不用 `AiAgent` 也可以直接调 `api.streamChat(model, messages, tools, effort) { delta -> }` 自己管理历史。

### 6.1 写工具（function calling）

把模块的功能做成工具，模型就能替用户查询和修改设置：

```kotlin
object SetSettingTool : AiTool {
    override val name = "set_setting"
    override val description = "Change one setting of this module. Use get_setting first to see valid keys and values."
    override val parameters = buildJsonObject {
        put("type", "object")
        put("properties", buildJsonObject {
            put("key", buildJsonObject { put("type", "string"); put("description", "Setting key") })
            put("value", buildJsonObject { put("type", "string"); put("description", "New value") })
        })
        put("required", buildJsonArray { add("key"); add("value") })
    }
    override val readOnly = false   // 会改东西：执行前走 approver

    override suspend fun run(arguments: JsonObject): String {
        val key = arguments["key"]!!.jsonPrimitive.content
        val value = arguments["value"]!!.jsonPrimitive.content
        // …写入模块配置…
        return "OK: $key = $value. The host app needs a restart to apply it."
    }
}
```

- `name`、`description`、参数说明写给模型看，**用英文**更稳定；返回给用户的文字由模型按用户语言组织。
- 返回值要短而具体（结果 + 下一步需要什么，比如需要重启哪个应用）。抛异常也没关系，SDK 会把错误文字交回模型。
- 只读工具（查询类）保持 `readOnly = true`，不打扰用户；会改动配置、执行命令的工具设为 `false`，并在 `approver` 里弹确认。
- Xposed 模块的设置通常要重启作用域才生效，在工具结果里明确告诉模型，让它提醒用户。

### 6.2 系统提示建议

写清楚：助手是谁（某某模块内置助手）、能做什么（列出工具用途）、回复语言（跟随用户，默认简体中文）、改动前先说明、改完说明需要重启什么。保持固定文本，不放时间和页面状态。

---

## 7. 错误处理

| 异常 | 含义 | 建议处理 |
|---|---|---|
| `AiAuth.AuthException`，`code = signed_out` | 未登录 | 显示登录按钮 |
| `AiAuth.AuthException`，`invalid_grant` / `session_revoked` / `account_disabled` | 登录失效（已在站点注销、令牌被重放、账号停用），SDK 已清本地凭据 | 提示重新登录 |
| `AiAuth.AuthException`，`invalid_client` | client_id 未登记或填错 | 检查第 1 节 |
| `AiHttpException`，`status = 401` | 刷新后仍未授权 | 提示重新登录 |
| `AiHttpException`，消息提到额度 / 余额 / 分组 | 余额不足或分组无权限（状态码以服务端为准，按 `message` 判断） | 提示充值或换分组 |
| `AiHttpException`，`status = 400` 且消息提到 `reasoning` | 模型不支持 `reasoningEffort` | 去掉该参数重发 |
| `AiHttpException`，`status = 400` 且消息提到上下文长度 | 历史太长 | `reset()` 或自行裁剪历史 |
| `AiHttpException`，`status = 0` | 流中途服务端报错 | 显示 `message`，允许重试 |
| 其他 `IOException` | 网络问题（已自动重试 2 次） | 显示重试按钮 |

---

## 8. 协议参考（仅供排错，接入请使用 SDK）

站点：`https://closedai.kylenqaq.com`

| 用途 | 方法与路径 | 鉴权 |
|---|---|---|
| 授权页 | 浏览器打开 `GET /cli-auth?response_type=code&client_id&redirect_uri&code_challenge&code_challenge_method=S256&state&device_name` | 用户在浏览器登录 |
| 换令牌 / 刷新 | `POST /api/cli/oauth/token`（form：`grant_type=authorization_code` 或 `refresh_token`） | 无 |
| 注销设备 | `POST /api/cli/oauth/revoke`（form：`client_id`、`token`、`token_type_hint=refresh_token`） | 无 |
| 模型目录 | `GET /api/cli/oauth/catalog` | Bearer access token |
| 选分组 | `PUT /api/cli/oauth/group`（JSON `{"group":"…"}`） | Bearer |
| 钱包 | `GET /api/cli/oauth/account` | Bearer |
| 对话 | `POST /v1/chat/completions`（OpenAI 兼容，`stream: true`） | Bearer |
| 语音转写 | `POST /v1/audio/transcriptions`（OpenAI 兼容） | Bearer |

---

## 9. 交付前自查（AI 逐条确认）

- [ ] 通过 `io.github.suqi8.oshin:oshin-ai` 依赖 SDK，未解包重命名、未挪包
- [ ] 没有任何可改站点地址 / 自定义供应商 / API Key 输入
- [ ] `clientId` 是 suqi8 发的真实值（或明确标注的占位，并已告诉开发者去申请）
- [ ] `OShinAi.init` 在 Application 里调用；只在模块自己的进程里使用
- [ ] `AiReturnActivity`（或子类）已在 manifest 注册，scheme 与 `returnUri` 一致且是接入方自己的
- [ ] 分组、模型由用户选择并持久化
- [ ] 会改动东西的工具 `readOnly = false` 且有确认
- [ ] 系统提示固定，变化信息走 `context`
- [ ] 令牌不进日志、不进配置导出
- [ ] 编译通过；真机走一遍：登录 → 选分组 → 选模型 → 对话 → 调一次工具 → 退出登录
