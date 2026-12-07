<!-- T23：指导手写第四阶段首卡——Anthropic Messages 文本协议适配器、前置 System 映射、显式默认输出上限、T02 含缓存输入用量换算与非流式 HTTP 闭环（ai/provider/provider.go、ai/builtins.go、ai/api/anthropic/compat.go、messages.go、request.go、response.go、adapter.go），不主动生成 Go 实现。 -->

# T23：同一套文本请求可以走 Anthropic Messages

状态：已完成（`22eec0d`，理解核对待完成）。更新于 2026-12-07。前置任务：[T02：保留模型返回的用量，区分缺失与零](T02-usage.md)（`21a7df5`）、[T09：通过 ai.Client 完成统一调用](T09-ai-client-chat.md)（`64787dd`）、[T22：接入模型流，并提供简单的上下文准备函数](T22-stream-model-and-prepare-context.md)（`1ed5d4d`）。所属阶段：[第四阶段：尽早用 Anthropic 验证公共契约，T23—T25](04-second-protocol.md)。

前三个阶段（`T01—T22 + E01`）一直在单一协议 `openai-chat` 上演进。如果只接一种协议，很容易把 OpenAI 的原生习惯（比如 `system` 放在 `messages` 数组里、`max_tokens` 可省略、`prompt_tokens` 天然包含缓存命中）误当成“公共契约本来就该长这样”。

本卡正式开启**第四阶段（第二协议检验）**：在不改动调用方 `chat.Request` / `chat.Response` 使用方式、也不向 `agent` 引入任何协议判断的前提下，落地第二个内置协议适配器 `ai/api/anthropic`（协议标识 `provider.ProtocolAnthropicMessages = "anthropic-messages"`），打通纯文本对话请求、显式版本头与鉴权头配置、必填 `max_tokens` 默认上限校验、顶层 `system` 提取、响应标识与错误还原，以及符合 [T02](T02-usage.md) 口径的缓存输入用量换算。工具转换留给 `T24`，SSE 流式事件转换留给 `T25`。本次仅细化设计文档，不主动生成 Go 源码。

---

## 这次要解决什么问题

把同一套 `chat.Request` 映射到 Anthropic Messages（`POST /v1/messages`）时，有六个与 OpenAI Chat Completions 截然不同的协议事实必须正面处理：

1. **System Prompt 不在 `messages` 数组里，且中途 System 不能静默丢弃或乱序上提**：
   - Anthropic Messages 的 `messages` 数组只接受 `"user"` 与 `"assistant"` 两种角色，系统指令必须放到顶层 `"system"` 字段（[protocol-request-examples.md](../protocol-request-examples.md#anthropic-messages)）；
   - 当 `req.Messages` 开头存在一条或多条前置 `RoleSystem` 纯文本消息时，提取为顶层 `system`；一旦进入首条非 `RoleSystem` 消息后又出现**中途 `RoleSystem` 消息**，本卡必须明确返回 `aierr.KindUnsupported`，绝不能静默丢弃或偷偷拼回顶层改变对话时序；
   - 提取完前置 `RoleSystem` 后，剩余对话 `messages` 不能为空，且首条消息角色必须为 `"user"`（同时相邻消息角色需满足 `user` / `assistant` 交替），否则在发请求前直接报 `aierr.KindValidation`。
2. **`max_tokens` 在 Anthropic Messages 中是必填项，但公共 `chat.Request` 到 T26 才加 `MaxOutputTokens`**：
   - OpenAI Chat Completions 可以完全省略输出上限字段，而 Anthropic Messages 缺少 `max_tokens` 会直接被服务端以 HTTP 400 `invalid_request_error` 拒绝；
   - 本卡通过适配器显式兼容配置 `anthropic.Options{DefaultMaxTokens *int}` 提供默认输出上限（T26 引入公共 `Request.MaxOutputTokens` 后再允许单次请求覆盖该默认值）；若调用方使用的 `anthropic.Adapter` 未配置合法正数 `DefaultMaxTokens`，必须在本地构造请求阶段立即返回清晰的 `aierr.KindValidation` 错误，**绝不向网络发出明知无效的请求，也不在 SDK 内硬编码猜测 `4096`**。
3. **版本头 `anthropic-version` 与双鉴权方式（`Bearer` / `x-api-key`）的优先级规则**：
   - Anthropic 官方接口要求携带 `anthropic-version` 请求头（参考文档核对基线 `2026-10-21`），同时既支持推荐的 `Authorization: Bearer <key>`，也支持传统 `x-api-key: <key>`，第三方兼容网关还可能要求自定义版本或禁止版本头；
   - 鉴权继续由 `provider.Provider.Auth` / `Headers`（`T04`）统一解析进 `target.Headers`；版本头遵循**“入口显式 `target.Headers` 优先 → `anthropic.Options.Version` 次之 → 默认 `"2026-10-21"` 兜底（显式空串 `""` 可抑制发送）”**的确定规则。
4. **Anthropic 的 `input_tokens` 不含缓存，必须换算为 T02 的“含缓存总输入”口径，且绝不伪造 `TotalTokens`**：
   - 在 Anthropic 原生响应中，`usage.input_tokens` 仅表示**最后一个缓存断点之后的未缓存输入 token**，`cache_read_input_tokens` 与 `cache_creation_input_tokens` 是另外两项独立输入计数，且官方不返回 `total_tokens`；
   - 按 [T02](T02-usage.md) 冻结的统一契约：`usage.Usage.InputTokens` 定义为**包含缓存读写的总输入 token 数**，`CacheReadTokens` 与 `CacheWriteTokens` 是其子明细（这样 [T20](T20-per-call-and-total-usage.md) 汇总时才不会漏算缓存输入或重复相加）：
     - 当上游报告了合法非负 `input_tokens`（且已出现的缓存字段均合法非负、相加不溢出）时：`InputTokens = input_tokens + valueOrZero(CacheReadTokens) + valueOrZero(CacheWriteTokens)`；
     - 当 `input_tokens` 本身缺失时，`InputTokens` 保持 `nil`（不单凭缓存明细反推父计数）；
     - 未报告的 `cache_read_input_tokens` / `cache_creation_input_tokens` 保持 `nil`（绝不填 `0`）；上游未报告 `total_tokens` 时，`TotalTokens` 严格保持 `nil`（绝不用 `InputTokens + OutputTokens` 伪造）。
5. **结束原因（`end_turn` / `max_tokens` / `refusal` 等）与错误信封结构差异**：
   - Anthropic 使用 `stop_reason`（`"end_turn"`、`"stop_sequence"`、`"pause_turn"`、`"max_tokens"`、`"tool_use"`、`"refusal"`、`"sensitive"`），错误响应体为 `{"type":"error","error":{"type":"invalid_request_error","message":"..."},"request_id":"req_..."}`，响应追踪头通常为 `request-id`；这些都需要精准归一化到统一的 `chat.FinishReason`、`Response.RequestID` 与 `*aierr.Error`。
6. **在 `api.Chat` 流优先契约下，与 T24/T25 保持清晰阶段边界**：
   - `api.Chat` 唯一入口是 `Stream(ctx, target, req) (chat.Stream, error)`。本卡先走 `"stream": false` 一次性 JSON 响应路径，直接复用 T11 已建好的 `chat.NewStream(streamCtx, chat.StreamHooks{Step: nil, Build: ..., Close: ...})` 承载响应读取与 `httpResp.Body.Close()` 生命周期（到 `T25` 再在 `stream.go` 中挂载 SSE `Step` 切换为 `"stream": true`）；
   - 本卡遇到工具声明（`req.Tools` / `req.ToolChoice`）、工具历史（`RoleTool` / `ContentToolCall`）或响应中的 `tool_use` / `thinking` 块时，明确返回 `aierr.KindUnsupported`，不静默忽略。

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **请求构造、前置 System 提取与 `max_tokens` 必填**（`references/pi/packages/ai/src/api/anthropic-messages.ts:1015-1109, 1155-1248, 1400-1495`）：
  - 在 `buildParams`（`1169-1172, 1214-1247` 行）中，Pi 通过 `getInitialSystemMessage(context.messages)` 取出首条系统消息写入顶层 `params.system`，其余 `conversationMessages` 转换进 `params.messages`，并通过 `max_tokens: options?.maxTokens ?? model.maxTokens` 满足协议必填约束。
  - 在 `mapStopReason`（`1665-1690` 行）中，`"end_turn"`、`"stop_sequence"`、`"pause_turn"` 映射为 `"stop"`，`"max_tokens"` 映射为 `"length"`，`"tool_use"` 映射为 `"toolUse"`，`"refusal"` 与 `"sensitive"` 映射为带说明的失败状态。
- **Pi 行为与 sion-core T23 的明确差异**：
  - **Usage 口径差异**（`anthropic-messages.ts:721-728`）：Pi 的 `usage.input` 只存未缓存的 `input_tokens`，缺省字段一律填 `0`，并自行相加算出 `totalTokens = input + output + cacheRead + cacheWrite`；**sion-core 严格执行 T02 契约：`InputTokens` 换算为含缓存总输入（`input_tokens + cacheRead + cacheWrite`），未报告字段一律保持 `nil` 不填 `0`，`TotalTokens` 在上游未报告时保持 `nil` 不自行合成**。
  - **中途 System 与空白消息过滤差异**（`anthropic-messages.ts:1380-1441`）：Pi 为特定兼容模型把中途 system 转成实验性块并静默跳过纯空白文本消息；**sion-core T23 对中途 `RoleSystem` 明确返回 `KindUnsupported`，并原样保留合法文本消息内容不暗中删消息**。
  - **不绑定官方重型 SDK 或 OAuth 伪装头**：Pi 依赖 `@anthropic-ai/sdk` 并在 OAuth 模式下注入 Claude Code CLI 伪装身份头（`1045-1064, 1222-1237` 行）；**sion-core 直接基于标准库 `net/http` 与可注入 `api.HTTPDoer` 构造纯净原生报文，认证与请求头完全遵循调用方显式配置**。

### 2. DeepSeek Harness 的设计与实现
- **多协议路由冻结、非文本 System 拦截与空完成防护**（`references/deepseek-harness/packages/llm/llm-pi-ai/src/provider.ts:23, 50`、`src/context.ts:50-65, 67-97`、`src/stream.ts:24-32, 81-110`、`packages/llm/llm-deepseek/src/adapter.ts:55-166`）：
  - `llm-pi-ai` 通过协议表将 `'anthropic-messages'` 分派到独立适配器，而上层 `ReactLoopAgent` 完全不感知底层是 OpenAI 还是 Anthropic；`context.ts:61-63` 在转换前显式拦截无法表达的 system 内容块（`UNSUPPORTED_CONTENT`），单块纯文本消息序列化为字符串、多块消息保留为块数组（`context.ts:95-96`）。
  - `stream.ts:97-107` 明确拦截 `stop` 状态下 `content.length === 0` 的退化空响应（`EMPTY_RESPONSE_CODE`）；`llm-deepseek/src/adapter.ts:93, 151-165` 在发请求前检查 `signal.throwIfAborted()`，非 2xx 时当场读取错误正文并关闭流，不把错误响应混入正常解析路径。
- **DeepSeek Harness 行为与 sion-core T23 的差异**：
  - DeepSeek Harness 在 `llm-pi-ai/src/stream.ts:35-67` 中不得不通过正则匹配错误文本来猜测 401/429/网络中断（因为底层 `pi-ai` 把原始错误压平了）；**sion-core 直接掌控 HTTP 状态码、响应头 `Request-Id`、原生 `error.type` 与 Go 标准错误链 `Unwrap()`，分类精确且零正则猜测**。

---

## 原生请求与响应 JSON 对照

### 1. 原生请求体（对应 `examples/requests/anthropic-messages-text.json`）
- 请求方法与地址：`POST https://api.anthropic.com/v1/messages`（由 `Provider.BaseURL` + `Route.Path` 解析得到）
- 请求头：
  - `Content-Type: application/json`
  - `Accept: application/json`（当 `target.Headers` 未预设 `Accept` 时补充）
  - `Anthropic-Version: 2026-10-21`（`target.Headers` 未预设时由 `Options.Version` 或默认常量提供）
  - 鉴权头：来自 `Provider.Auth`（如 `Authorization: Bearer <key>` 或 `x-api-key: <key>`）

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 1024,
  "system": "请用简短的中文回答。",
  "messages": [
    {
      "role": "user",
      "content": "用一句话解释什么是 SDK。"
    }
  ],
  "stream": false
}
```
> 注：当前置 `RoleSystem` 共计只有 1 个文本块时，`"system"` 编码为字符串（与协议示例文件一致）；当前置 `RoleSystem` 包含多个文本块或多条连续前置 `RoleSystem` 消息时，`"system"` 编码为有序块数组 `[{"type":"text","text":"..."}]`，避免人为拼接换行符篡改提示词边界。

### 2. 原生非流式成功响应体与错误响应体
成功响应（HTTP 200）：
```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-5-5",
  "content": [
    {
      "type": "text",
      "text": "SDK 是为构建特定平台或服务应用提供统一工具与接口的开发包。"
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 25,
    "cache_creation_input_tokens": 10,
    "cache_read_input_tokens": 80,
    "output_tokens": 32
  }
}
```
上述 `usage` 经 T23 还原后的统一 `usage.Usage`：
- `InputTokens`: `*115`（`25 + 10 + 80`，含缓存总输入）
- `CacheWriteTokens`: `*10`
- `CacheReadTokens`: `*80`
- `OutputTokens`: `*32`
- `TotalTokens`: `nil`（上游未报告，不自动补算 `147`）
- `ReasoningTokens` / `GeneratedImages`: `nil`
- `Raw`: 原生 `usage` JSON 字节副本

错误响应（例如 HTTP 400 / 401 / 429 / 529）：
```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "max_tokens: Field required"
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```
还原为 `*aierr.Error`：`Kind = aierr.KindHTTP`、`StatusCode = 400`、`UpstreamCode = "invalid_request_error"`、`RequestID = "req_018EeWyXxfu5pfWkrYcMdjWG"`（响应头 `Request-Id` / `X-Request-Id` 优先，缺失时回退响应体顶层 `request_id`），`Unwrap()` 保留 `"max_tokens: Field required"`。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [ai/provider/provider.go](../../../sion-core/ai/provider/provider.go) | `provider` | 新增公开协议常量 `ProtocolAnthropicMessages Protocol = "anthropic-messages"` |
| [ai/api/anthropic/compat.go](../../../sion-core/ai/api/anthropic/compat.go) | `anthropic` | 定义 `DefaultAnthropicVersion = "2026-10-21"`、`Options`（`DefaultMaxTokens *int`、`Version *string`）及辅助函数 `IntPtr`、`StringPtr`、深拷贝与配置解析 |
| [ai/api/anthropic/messages.go](../../../sion-core/ai/api/anthropic/messages.go) | `anthropic` | 提取前置 `RoleSystem` 文本（单块字符串 / 多块数组），拦截中途 `RoleSystem`（`KindUnsupported`）、空对话历史或非 `user` 起始/同角色连续消息（`KindValidation`），转换 `user` / `assistant` 文本消息，明确拒绝尚未在 T23 接入的工具块与图片块（`KindUnsupported`） |
| [ai/api/anthropic/request.go](../../../sion-core/ai/api/anthropic/request.go) | `anthropic` | 定义 `wireRequest`，校验 `Target`（`OperationChat` + `ProtocolAnthropicMessages` + 合法 HTTP(S) `Endpoint`）、必填正数 `DefaultMaxTokens` 与暂未接入的 `req.Tools` / `req.ToolChoice`，组装带版本头与鉴权头的 `*http.Request` |
| [ai/api/anthropic/response.go](../../../sion-core/ai/api/anthropic/response.go) | `anthropic` | 解析完整 Messages JSON 响应（校验 `type == "message"` 与 `role == "assistant"`、还原有序文本块、拦截未接入的 `tool_use` / `thinking` 块报 `KindUnsupported`）、映射 `stop_reason`、按 T02 规则换算含缓存 `Usage` 并保留非致命 `Diagnostics`、提取 `Request-Id` 并还原非 2xx / HTTP 200 错误信封 |
| [ai/api/anthropic/adapter.go](../../../sion-core/ai/api/anthropic/adapter.go) | `anthropic` | 定义无状态可并发复用的 `Adapter`、`NewAdapter`、`NewAdapterWithOptions`，实现 `(*Adapter).Stream`（前置取消检查、单次 HTTP 调用、非 2xx 当场读完关闭 `Body`、2xx 交由 `chat.NewStream` 单次响应流管理读取与幂等 `Close`） |
| [ai/builtins.go](../../../sion-core/ai/builtins.go) | `ai` | 在 `builtinChatAdapters` 中注册 `provider.ProtocolAnthropicMessages: anthropic.NewAdapter(httpClient)`（同时支持调用方通过 `ai.Config.ChatAdapters` 注入带 `DefaultMaxTokens` 的 `anthropic.NewAdapterWithOptions`） |

> 本期保持不动的文件：`ai/api/anthropic/tools.go`（归属 `T24`）、`ai/api/anthropic/stream.go`（归属 `T25`）、`ai/api/anthropic/options.go`（归属 `T26/T29` 采样与推理参数）。`agent/` 目录**零改动**。

---

## 核心设计与契约细节

### 1. `anthropic.Options` 配置语义（`compat.go`）
```go
const DefaultAnthropicVersion = "2026-10-21"

type Options struct {
	// DefaultMaxTokens 指定请求未提供单次输出上限（T26 引入前）时发送给 Anthropic 的必填 max_tokens。
	// 未设置（nil）或 <= 0 时，Adapter 在本地构造请求阶段即返回 KindValidation 错误，不发送无效 HTTP 请求。
	DefaultMaxTokens *int

	// Version 可选覆盖默认请求头 anthropic-version（当 target.Headers 未显式指定 Anthropic-Version 时生效）。
	// nil 表示使用 DefaultAnthropicVersion ("2026-10-21")；
	// 显式指向空串 "" 表示不自动附加 anthropic-version 头（兼容禁止该头的自定义网关）；
	// 显式指向纯空白（如 "  "）或含首尾空白的字符串在构造请求时报 KindValidation。
	Version *string
}
```

### 2. `stop_reason` 映射表（`response.go`）

| Anthropic 原生 `stop_reason` | 统一 `chat.FinishReason` | `RawFinishReason` | 备注 |
|---|---|---|---|
| `"end_turn"` | `FinishReasonStop` | `"end_turn"` | 正常回答结束（若无任何内容块则报 `KindDecode`） |
| `"stop_sequence"` | `FinishReasonStop` | `"stop_sequence"` | 命中停止序列结束 |
| `"pause_turn"` | `FinishReasonStop` | `"pause_turn"` | 服务端长回合暂停 |
| `"max_tokens"` | `FinishReasonLength` | `"max_tokens"` | 达到输出上限截断（允许 `content` 为空时 `Message == nil`） |
| `"tool_use"` | `FinishReasonToolCalls` | `"tool_use"` | 工具调用（T23 遇到 `tool_use` 块先报 `KindUnsupported`，T24 完整打通） |
| `"refusal"` / `"sensitive"` | `FinishReasonContentFilter` | 原值 | 模型拒答或安全过滤，与 `agent` 的 `StopReasonInvalidModelOutput` 自然衔接 |
| 缺失 / `null` / `""` | —（返回 `KindDecode`） | — | 非流式完整响应缺少结束原因视为协议解码失败 |
| 其他非空未知字符串 | `FinishReasonUnknown` | 原值 | 向前兼容新增枚举，不崩解已知文本内容 |

---

## 怎样分三步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 在 `ai/provider/provider.go` 增加 `ProtocolAnthropicMessages`，完成 `compat.go`、`messages.go`、`request.go` | 验证前置单条/多条 `System` 正确映射到顶层 `system`、中途 `System` 报 `KindUnsupported`、未配 `DefaultMaxTokens` 或 `<= 0` 在发请求前报 `KindValidation`、版本头与 `Bearer` / `x-api-key` 请求头优先级准确 |
| 2 | 完成 `response.go` 的完整响应解码、`stop_reason` 映射、T02 含缓存 `Usage` 换算与错误信封解析 | 验证 `input_tokens + cache_read + cache_write` 正确换算进 `InputTokens` 且 `TotalTokens` 保持 `nil`、缺失/零值严格区分、负数计数降级为 `Diagnostics` 不毁掉正常回答、HTTP 4xx/5xx 与 HTTP 200 `type:"error"` 均还原出 `UpstreamCode` 与 `RequestID` |
| 3 | 完成 `adapter.go` 与 `ai/builtins.go` 装配，打通 `ai.Client.Chat` 与单轮纯文本 `agent.Agent.Run` 跨协议验证 | 验证同一份 `chat.Request` 仅靠切换 `Provider` 配置即可分别走通 `openai-chat` 与 `anthropic-messages`、取消与 `Body.Close()` 无泄漏、20 并发 `-race` 通过且 `agent` 包零改动 |

## 验收场景

1. **同一套 `System + User` 文本意图产出精确原生报文**：构造完全相同的 `chat.Request`（前置 `RoleSystem` + `RoleUser`），路由到 `anthropic-messages` 时发出的 JSON 顶层包含 `"model"`、`"max_tokens"`、`"system"`、`"messages": [{"role":"user","content":"..."}]` 与 `"stream": false`，`messages` 数组中不再残留 `system` 角色；中途插入 `RoleSystem` 或仅含 `RoleSystem` 无 `User` 消息时在本地直接拒绝，不发起网络请求。
2. **请求头优先级与缺失默认输出上限拦截**：`Provider.Auth` 配置 `Bearer` 或 `x-api-key` 均原样送达；`Provider.Headers` 显式设置的 `Anthropic-Version` 优先于 `Options.Version` 与默认 `"2026-10-21"`（`Options.Version = StringPtr("")` 时不发该头）；当使用未配置 `DefaultMaxTokens` 的默认 `Adapter` 时，在 HTTP 发送前返回 `aierr.KindValidation`（HTTP 服务端收到 `0` 次请求）。
3. **完整响应、T02 含缓存 `Usage` 换算、响应标识与上游错误统一还原**：
   - 返回 `input_tokens: 25, cache_read_input_tokens: 80, cache_creation_input_tokens: 10, output_tokens: 32` 时，`Usage.InputTokens == 115`、`CacheReadTokens == 80`、`CacheWriteTokens == 10`、`OutputTokens == 32`、`TotalTokens == nil`；若上游省略缓存字段则对应指针为 `nil`（明确报告 `0` 则为 `*0`）；若某计数为负数则置 `nil` 并写入 `Diagnostics`，回答文本仍正常可用；
   - `Response.ID`、`Response.Model`、`Response.RequestID`（来自响应头 `Request-Id`）与 `FinishReason`（`end_turn → stop`、`max_tokens → length`、`refusal → content_filter`）准确映射；非 2xx 错误还原为携带 `StatusCode`、`UpstreamCode`（如 `"invalid_request_error"`）与 `RequestID` 的 `KindHTTP` 错误。
4. **零业务类型改动切换双协议（含 `ai.Client` 与单轮 `agent.Agent`）**：在同一个 `ai.Client` 中同时注册 `openai-chat` 与 `anthropic-messages` 两个入口，业务侧与 `agent.Agent` 使用同一套 `chat.Message` / `chat.Request` 结构，仅切换 `Request.Provider` 即可在两个协议上拿到语义一致的 `chat.Response` 与 `agent.RunResult`，`agent` 源码零修改。

## 理解核对（完成后审阅时交流）

1. 为什么 Anthropic 原生响应给的是 `input_tokens: 25`、`cache_read_input_tokens: 80`、`cache_creation_input_tokens: 10`，我们在 `anthropic/response.go` 里必须把 `Usage.InputTokens` 算成 `115`（而不是直接填 `25`），同时却又绝对不能把 `Usage.TotalTokens` 算成 `115 + 32 = 147`？这和 `T02`、`T20` 的哪两条契约直接相关？
2. 为什么在 `T26` 引入公共 `chat.Request.MaxOutputTokens` 之前，我们宁可让未配置 `Options.DefaultMaxTokens` 的 `anthropic.Adapter` 在本地报 `KindValidation`，也不在适配器内部悄悄写死一个 `const defaultMaxTokens = 4096`？
3. 为什么对于对话中途出现的 `RoleSystem` 消息，本卡选择明确返回 `aierr.KindUnsupported`，而不是像提取开头 `RoleSystem` 那样顺手把它拼接到顶层 `"system"` 字符串末尾，或者静默改成 `"user"` 消息发出去？

完成标准是在 `ai/api/anthropic` 与 `ai` 门面下通过本地 `httptest` 跑通上述全部验收场景（含请求体快照核对、`Body.Close()` 验证、`-race` 并发检查及包依赖方向检查）。理解问题保留为学习核对，不预先标记掌握。

---

## 本次实现与验收记录（2026-12-07）

- **代码提交**：`sion-core` 提交 `22eec0d`（`feat(anthropic): 落地 Anthropic Messages 文本协议适配与内置注册（T23）`）。
- **实现文件**：
  - `ai/provider/provider.go`：新增 `ProtocolAnthropicMessages Protocol = "anthropic-messages"`；
  - `ai/api/anthropic/compat.go`：定义 `DefaultAnthropicVersion = "2026-10-21"`、`Options{DefaultMaxTokens, Version}`、`IntPtr` / `StringPtr` 及版本头与输出上限解析辅助函数；
  - `ai/api/anthropic/messages.go`：提取前置一条或多条 `RoleSystem` 纯文本消息为顶层 `system`（单块字符串、多块 `[]wireTextBlock`），拦截中途 `RoleSystem`（`KindUnsupported`），校验会话消息非空、首条为 `user` 且严格 `user`/`assistant` 交替（`KindValidation`），并对本阶段未开放的 `RoleTool` / `ContentToolCall` 返回 `KindUnsupported`；
  - `ai/api/anthropic/request.go`：校验目标操作/协议/Endpoint 与模型一致性，在发请求前强制校验 `DefaultMaxTokens > 0`（缺失或非正数报 `KindValidation`，零网络请求），按 `target.Headers > Options.Version > DefaultAnthropicVersion` 注入 `Anthropic-Version`（空串抑制发送）；
  - `ai/api/anthropic/response.go`：解码完整 JSON 响应与非 2xx / HTTP 200 `type:"error"` 错误信封，提取 `Request-Id` 与 `error.type`，映射 `stop_reason`（`end_turn`/`stop_sequence`/`pause_turn` → `stop`，`max_tokens` → `length`，`refusal`/`sensitive` → `content_filter`），严格按 T02 口径将 `InputTokens` 换算为 `input_tokens + valueOrZero(CacheReadTokens) + valueOrZero(CacheWriteTokens)`（`TotalTokens` 在上游未报告时保持 `nil`，负数计数降级为 `Diagnostics`）；
  - `ai/api/anthropic/adapter.go` 与 `ai/builtins.go`：基于 `chat.NewStream` 单次响应桥接完成 `Stream` 与 `Body.Close()` 幂等生命周期，并在 `builtinChatAdapters` 中注册 `ProtocolAnthropicMessages`。
- **验收与覆盖率结果**：
  - 跑通 4 大核心验收场景、边界矩阵、20 并发 `-race` 及双协议（`openai-chat` + `anthropic-messages`）同一套 `chat.Request` 与 `agent.Agent.Run` 零改动切换验证；
  - `ai/api/anthropic` 整包语句覆盖率 **88.0%**，其中 `compat.go` 全函数、`parseUsagePayload`、`mapStopReason`、`parseHTTPError`、`extractUpstreamCode`、`NewAdapterWithOptions` 均为 **100.0%**，`parseHTTPResponse` **94.7%**，`buildWireRequest` **92.6%**；
  - `go list -deps ./ai/api/anthropic` 确认仅依赖 `ai/aierr`、`ai/api`、`ai/chat`、`ai/provider`、`ai/usage`，`agent` 包零修改、零反向依赖；临时单测已按约定在验证通过后移除并复跑全模块检查通过。
