<!-- T07：指导手写 OpenAI Chat Completions 响应解码、usage 降级诊断与非 2xx 错误还原，逐一说明每个结构体字段与函数的作用和实现步骤，不生成 Go 实现。 -->

# T07：还原完整回答、usage 与错误

状态：功能验证已完成（`9c09a75`），理解核对待完成。更新于 2026-12-06。前置任务：[T02：统一用量](T02-usage.md)、[T03：请求与完整结果](T03-request-response.md)、[E01：统一错误契约](E01-unified-errors.md)、[T05：协议接口与 HTTP 契约](T05-protocol-http.md)（`04ddcb1`）、[T06：转换原生文本请求](T06-openai-chat-request.md)（`bdc8769`）。所属阶段：[第一条文本调用，T01—T09](01-first-chat.md)。

本卡在 `ai/api/openaichat/response.go` 内实现“从一次 HTTP 响应数据还原 `chat.Response` 或 `*aierr.Error`”的纯内存解析逻辑。网络发送、`io.ReadAll` 读取失败与 `resp.Body.Close()` 归属下一张卡 T08；本卡输入已经读出的 `statusCode`、`headers` 和 `body []byte`，因此可以在完全离线的情况下覆盖全部正常、边界和故障样本。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

HTTP 请求发出去拿到响应后，并不能直接认为 `statusCode == 200` 就是成功，也不能因为某个统计字段格式不对就把模型辛辛苦苦生成的回答扔掉。`openaichat/response.go` 需要解决四件事：

1. **非 2xx 错误还原**：提取 HTTP 状态码、响应头里的请求追踪 ID（`RequestID`）以及错误 JSON 里的原生错误码（`UpstreamCode`）；即使网关返回的是 HTML 乱码，也要保住 `StatusCode` 和 `RequestID`，且默认 `Error()` 摘要安全可控。
2. **2xx 结构与能力边界校验**：拦截非法 JSON、空 `choices`、多候选 `choices`（`len > 1`）、缺失 `finish_reason`，以及当前阶段尚未实现的工具调用（`tool_calls`）、推理字段（`reasoning_content`）或非纯文本内容块，绝不静默丢内容后伪装成普通文本成功返回。
3. **结束原因双轨保留**：把原生 `finish_reason` 原样存入 `RawFinishReason`，同时映射规范化的 `FinishReason`；`"length"` 和未知原因绝不能当成 `"stop"`。
4. **回答与 `usage` 隔离解码（非致命诊断）**：按 T02 口径保留“整体缺失（`nil`）”、“单项缺失（`nil`）”与“明确为 `0`”的区别；当回答正常但 `usage` 出现负数、类型错误或整数溢出时，保留回答、合法计数与 `Raw`，把异常字段置为 `nil` 并写入 `Response.Diagnostics`，不让整次调用失败。

---

## 先看全局：`response.go` 内部的函数调用关系

T08 读取完 HTTP 响应字节后，只需要调用本文件的唯一入口 `parseHTTPResponse`：

```text
response.go: parseHTTPResponse(statusCode, headers, body, target, reqModel) -> (chat.Response, error)
  │
  ├── 1. extractRequestID(headers) -> 提取 x-request-id / request-id
  │
  ├── 2. 若 statusCode < 200 || statusCode >= 300:
  │        └── 调用 parseHTTPError(statusCode, requestID, body, target, reqModel) -> 返回 KindHTTP 的 *aierr.Error
  │
  └── 3. 若 200 <= statusCode < 300:
           └── 调用 parseSuccessBody(requestID, body, target, reqModel) -> (chat.Response, error)
                 │
                 ├── json.Unmarshal 到 wireChatResponse（注意 Usage 保持为 json.RawMessage 延迟解析！）
                 ├── 校验 choices 数量（0 个报 KindDecode，>1 个报 KindUnsupported）
                 ├── mapFinishReason(choice.FinishReason)        -> 校验并映射 FinishReason + RawFinishReason
                 ├── parseAssistantMessage(choice.Message, ...)  -> 拦截工具/推理/未知块，构造 *chat.Message
                 └── parseUsage(rawUsage)                        -> 逐字段按 T02 口径解析 *usage.Usage + []chat.Diagnostic
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **结束原因映射**（`references/pi/packages/ai/src/api/openai-completions.ts:687-689, 1556-1580`）：
  - 严格要求收到 `finish_reason`，缺失时报错 `"Stream ended without finish_reason"`（688 行）。
  - `mapStopReason`（1556 行）区分 `"stop"`、`"length"`、`"tool_calls"` / `"function_call"`、`"content_filter"` 与未知值，同时在 `output.rawStopReason` 保留上游原始字符串（565 行）。
- **用量字段来源与口径差异**（`openai-completions.ts:1508-1554` `parseChunkUsage`）：
  - Pi 汇总了各兼容网关的缓存字段位置：OpenAI 标准放在 `prompt_tokens_details.cached_tokens`（缓存读）与 `prompt_tokens_details.cache_write_tokens`（缓存写），DeepSeek 官方放在 `prompt_cache_hit_tokens`，部分网关放在顶层 `cached_tokens`；思考 token 放在 `completion_tokens_details.reasoning_tokens`。
  - **关键口径差异**：Pi 的 `usage.input` 减去了缓存读写 token，并用公式重算了 `totalTokens`（1537-1546 行），缺失字段默认填 `0`。而 **sion-core 在 T02 已明确相反约定**：`InputTokens` 包含缓存（直接取 `prompt_tokens`）、`OutputTokens` 包含推理（直接取 `completion_tokens`）、`TotalTokens` 只保留上游报告值不重算、缺失字段保持 `nil` 不填 `0`。
- **上游错误体提取**（`references/pi/packages/ai/src/utils/error-body.ts:40-92`）：非 2xx 响应体可能不是标准 JSON，解析时做容错提取并限制长度，保住 HTTP 状态码。

### 2. DeepSeek Harness 的设计与实现
- **非 2xx 错误与请求追踪 ID 提取**（`references/deepseek-harness/packages/llm/llm-deepseek/src/transport.ts:22-44` `providerError`）：
  - 尝试把错误响应体当 JSON 解析读取 `error.code`、`error.type`、`error.message`；若网关返回非 JSON（如 Nginx 502 HTML），吞掉 JSON 解析异常，以 HTTP 状态码为准（`adapter.ts:153-156` 注释：`HTTP status is authoritative when a gateway does not return JSON`）。
  - 按优先级从响应头读取请求标识：`request-id`、`x-request-id`、`x-deepseek-request-id`（`transport.ts:38`）。
- **严格拦截未知响应内容**（`references/deepseek-harness/packages/llm/llm-deepseek/src/translate.ts:60`）：遇到当前未支持的响应内容块时，立即抛出 `UNSUPPORTED_CONTENT`，绝不静默丢弃后返回残缺文本。

### 3. sion-core 在 T07 的落地取舍
- **采纳的做法**：
  1. 采纳 Harness 对非 2xx 响应的处理：即使错误体不是合法 JSON，也保留 `StatusCode` 与响应头里的 `RequestID`；从 `error.code`（缺失时退回 `error.type`）提取 `UpstreamCode`。
  2. 采纳 Pi 的 `rawStopReason` 双字段思路由 `RawFinishReason` + `FinishReason` 承载，以及缓存/思考明细字段的查找路径。
  3. 采纳 Harness 的严格能力边界：2xx 响应里出现多候选、工具调用、推理内容或非字符串 `content` 时明确报 `aierr.KindUnsupported`。
- **sion-core 特有的增强（T02 + T03 契约）**：
  - 顶层 `wireChatResponse.Usage` 使用 `json.RawMessage` 与回答解耦；单项计数异常只置该项为 `nil` 并写入 `Response.Diagnostics`，不毁掉已经生成的正常文本回答。

---

## 文件清单与边界

| 文件路径 | 包名 | 本卡要定义的全部内容 |
|---|---|---|
| [ai/api/openaichat/response.go](../../../sion-core/ai/api/openaichat/response.go) | `openaichat` | 非导出结构体：`wireChatResponse`、`wireChoice`、`wireResponseMessage`、`wireErrorEnvelope`、`wireErrorBody`<br>非导出函数：`parseHTTPResponse`、`extractRequestID`、`parseHTTPError`、`parseSuccessBody`、`mapFinishReason`、`parseAssistantMessage`、`parseUsage`、`readOptionalCount` |
| [ai/api/openaichat/testdata/responses/](../../../sion-core/ai/api/openaichat/testdata/responses/README.md) | — | 测试时可按需放置响应回放 JSON 样本 |

依赖约束：只使用 Go 标准库（`bytes`、`encoding/json`、`fmt`、`net/http`、`slices`、`strings`）与 `ai/aierr`、`ai/chat`、`ai/provider`、`ai/usage`。所有 `wire*` 类型与解析函数保持包内非导出（供同包的 T08 `adapter.go` 直接调用）。

---

## 第一部分：`response.go` 需要定义的结构体与每个字段的目的

### 1. `wireChatResponse`（顶层 2xx 响应结构）
```go
type wireChatResponse struct {
	ID      string          `json:"id"`
	Model   string          `json:"model"`
	Choices []wireChoice    `json:"choices"`
	Usage   json.RawMessage `json:"usage"`
}
```
| 字段 | 类型与 Tag | 目的与设计原因 |
|---|---|---|
| `ID` | `string` `` `json:"id"` `` | 上游返回的响应对象 ID（如 `"chatcmpl-123"`），映射到 `chat.Response.ID`；缺失时为空串，不编造。 |
| `Model` | `string` `` `json:"model"` `` | 上游实际报告的模型名，原样映射到 `chat.Response.Model`；上游未返回时保持 `""`，**不要**用请求里的 `reqModel` 冒充。 |
| `Choices` | `[]wireChoice` `` `json:"choices"` `` | 候选生成结果列表。本期只支持单候选（`len == 1`）。 |
| `Usage` | `json.RawMessage` `` `json:"usage"` `` | **核心设计点**：这里故意不用 `*wireUsage` 结构体，而是保留原始 JSON 字节切片！这样即使上游返回的 `usage` 字段类型错误或整数溢出，也不会导致整份 `wireChatResponse` 的 `json.Unmarshal` 失败而丢掉 `Choices` 里的正常回答。 |

### 2. `wireChoice`（单个候选项结构）
```go
type wireChoice struct {
	Index        int                  `json:"index"`
	Message      *wireResponseMessage `json:"message"`
	FinishReason *string              `json:"finish_reason"`
}
```
| 字段 | 类型与 Tag | 目的与为什么这样选类型（值类型 vs 指针） |
|---|---|---|
| `Index` | `int` `` `json:"index"` `` | 候选下标。不关心上游是省略了 `"index"` 还是传了 `0`，直接用值类型 `int`。 |
| `Message` | `*wireResponseMessage` `` `json:"message"` `` | **强必要用指针**：Go 的 `encoding/json` 遇到字段缺失或 JSON `null` 解码到值类型 `struct` 时**不会报错，而是静默保留零值**，且值类型 `struct` 无法判 `nil`。若不用指针，以下两种截然不同的 JSON（尤其当第三方兼容网关省略 `"role"` 时）解出来都是同一个零值 `{Role: "", Content: nil}`：<br>① **坏响应（应报 `KindDecode`）**：`{"choices":[{"index":0,"finish_reason":"content_filter"}]}`（漏了 `message`、`"message": null`，或网关误回了只有 `"delta"` 的流式分片）；<br>② **合法内容过滤（不应报错，返回 `Response.Message = nil`）**：`{"choices":[{"index":0,"message":{"content":null},"finish_reason":"content_filter"}]}`。<br>用 `*wireResponseMessage` 后：① 得到 `nil` 直接拦下报 `KindDecode`；② 得到非 `nil` 指针再进去检查 `Content`，两者不会混淆。 |
| `FinishReason` | `*string` `` `json:"finish_reason"` `` | **贴合原生协议与精确诊断（弱必要）**：OpenAI Chat Completions 原生协议定义 `finish_reason` 为 `string \| null`（未完成或 T12 流式中间分片均为 `"finish_reason": null`，见 Pi `references/pi/packages/ai/src/api/openai-completions.ts:564`）。用 `*string` 可精确区分“字段缺失 / 为 `null`（`ptr == nil`）”与“空字符串 `""`（`ptr != nil && *ptr == ""`）”，报错原因更清晰，也与 T12 流式分片保持同一心智。（注：单在 T07 非流式场景下，因缺失、`null`、`""` 都要报 `KindDecode`，且 `encoding/json` 把 `null` 解入普通 `string` 也是静默保留 `""`，用 `string` 在拦截结果上等效，只是无法在错误文案里区分 `null` 与空串。） |

### 3. `wireResponseMessage`（候选消息与未支持特性探测结构）
```go
type wireResponseMessage struct {
	Role             string          `json:"role"`
	Content          json.RawMessage `json:"content"`
	Refusal          *string         `json:"refusal"`
	ToolCalls        json.RawMessage `json:"tool_calls"`
	FunctionCall     json.RawMessage `json:"function_call"`
	ReasoningContent json.RawMessage `json:"reasoning_content"`
	Reasoning        json.RawMessage `json:"reasoning"`
	Audio            json.RawMessage `json:"audio"`
}
```
| 字段 | 类型与 Tag | 目的与设计原因 |
|---|---|---|
| `Role` | `string` `` `json:"role"` `` | 上游消息角色（通常为 `"assistant"`，部分兼容网关可能省略为空串；若非空且不是 `"assistant"` 则报 `KindDecode`）。 |
| `Content` | `json.RawMessage` `` `json:"content"` `` | **为什么用 `json.RawMessage` 而不是 `*string`**：正常文本响应是 JSON 字符串（`"你好"`），过滤场景可能是 `null`，而多模态或扩展网关可能返回内容块数组 `[...]`。若用 `*string`，遇到数组 `[...]` 会在顶层 `json.Unmarshal` 直接报笼统的 JSON 解码错（`KindDecode`）；用 `json.RawMessage` 先把原始片段接住，就能精准区分 `null`、合法 `string` 与尚未支持的数组/对象（明确报 `KindUnsupported`）。 |
| `Refusal` | `*string` `` `json:"refusal"` `` | OpenAI 结构化输出的安全拒绝文本字段（正常响应常返回 `"refusal": null`）。若非 `nil` 且非空串，说明模型返回了拒绝文本而非正常 `content`，本期未建模该语义，明确报 `KindUnsupported`。 |
| `ToolCalls` | `json.RawMessage` `` `json:"tool_calls"` `` | OpenAI 标准工具调用列表字段（归属 T17/T18）。本期无需定义完整的 `wireToolCall` 子结构，用 `json.RawMessage` 探测：只要不是缺失、`null` 或空数组 `[]`，立即报 `KindUnsupported`，防止丢掉工具调用后假装成空文本或残缺文本返回。 |
| `FunctionCall` | `json.RawMessage` `` `json:"function_call"` `` | OpenAI 旧版单函数调用字段（部分兼容网关仍会返回）。只要非缺失且非 `null`，报 `KindUnsupported`。 |
| `ReasoningContent` | `json.RawMessage` `` `json:"reasoning_content"` `` | DeepSeek（如 `deepseek-reasoner`）与 llama.cpp 等网关返回的思考链字段（见 Pi `openai-completions.ts:582`；归属阶段 5 的 T26–T30）。若存在非空内容，本期明确报 `KindUnsupported`，不静默丢弃思考内容。 |
| `Reasoning` | `json.RawMessage` `` `json:"reasoning"` `` | OpenRouter / vLLM 等部分 OpenAI 兼容网关使用的思考链字段名（见 Pi `openai-completions.ts:582`）。探测规则同 `ReasoningContent`。 |
| `Audio` | `json.RawMessage` `` `json:"audio"` `` | OpenAI 音频输出字段（不在首版范围）。只要非缺失且非 `null`，报 `KindUnsupported`。 |

### 4. `wireErrorEnvelope` 与 `wireErrorBody`（非 2xx 错误体结构）
```go
type wireErrorEnvelope struct {
	Error *wireErrorBody `json:"error"`
}

type wireErrorBody struct {
	Message string          `json:"message"`
	Type    string          `json:"type"`
	Code    json.RawMessage `json:"code"`
}
```
| 结构体与字段 | 类型与 Tag | 目的与设计原因 |
|---|---|---|
| `wireErrorEnvelope.Error` | `*wireErrorBody` `` `json:"error"` `` | **为什么用指针**：有些非 OpenAI 网关返回 `{"detail": "Not Found"}` 或 `{}`。用 `*wireErrorBody` 能通过 `envelope.Error == nil` 准确判断响应体到底是不是标准 `{"error": {...}}` 信封，避免把零值空结构体误当成已解析出标准错误。 |
| `wireErrorBody.Message` | `string` `` `json:"message"` `` | 上游人类可读错误描述，放入 `*aierr.Error.Err`（底层原因），不直接拼入外层默认 `Error.Message`，防止上游回显敏感头或请求内容。 |
| `wireErrorBody.Type` | `string` `` `json:"type"` `` | 错误大类（如 `"invalid_request_error"`）；当 `Code` 缺失或为 `null` 时，退回用 `Type` 填充 `UpstreamCode`（参考 Harness `transport.ts:28-36`）。 |
| `wireErrorBody.Code` | `json.RawMessage` `` `json:"code"` `` | **为什么用 `json.RawMessage`**：OpenAI 官方通常返回字符串（如 `"invalid_api_key"`）或 `null`，但不少国内兼容网关（如部分代理或云厂商）会返回数字错误码（如 `40001`）。若写死 `string`，遇到数字会导致整份错误 JSON 反序列化失败，连同级的 `Type` 和 `Message` 也一起丢掉！用 `json.RawMessage` 可兼容字符串、数字与 `null`。 |

---

## 第二部分：`response.go` 的函数：作用、签名与逐步实现

可以复用 T06 `request.go` 中同包的 `requestError(kind, op, target, reqModel, message, err)` 辅助函数（或为 HTTP 场景补充状态码、上游错误码、请求 ID 字段）。

### 函数（1）：`extractRequestID` —— 从 HTTP 响应头提取请求追踪标识
- **作用**：按常见网关约定提取请求 ID，缺失时返回 `""`，绝不自己生成随机 ID。
- **签名**：
  ```go
  func extractRequestID(headers http.Header) string
  ```
- **实现步骤**：
  若 `headers == nil` 返回 `""`。依次检查 `headers.Get("X-Request-Id")`、`headers.Get("Request-Id")`、`headers.Get("X-Deepseek-Request-Id")`（`http.Header.Get` 本身大小写不敏感），返回第一个 `strings.TrimSpace(v) != ""` 的值；都没有则返回 `""`。

### 函数（2）：`parseHTTPError` —— 将非 2xx 响应还原为 `KindHTTP` 的 `*aierr.Error`
- **作用**：对照 Harness `transport.ts:22` 的 `providerError`，在非 2xx 状态时保住 `StatusCode`、`RequestID` 和可提取的 `UpstreamCode`，同时保证默认 `Error()` 摘要安全。
- **签名**：
  ```go
  func parseHTTPError(statusCode int, requestID string, body []byte, target provider.Target, reqModel string) error
  ```
- **实现步骤**：
  1. 准备 `upstreamCode := ""` 和底层 `causeErr error`。
  2. 若 `len(bytes.TrimSpace(body)) > 0`：
     - 尝试 `json.Unmarshal(body, &envelope)`；
     - 若解析成功且 `envelope.Error != nil`：
       - 先从 `envelope.Error.Code` 提取字符串（去掉空白后若非 `"null"`：先试 `json.Unmarshal` 成 `string`；若不是字符串但为合法数字字面量，则用原字面量）；若仍为空，退回取 `strings.TrimSpace(envelope.Error.Type)` 作为 `upstreamCode`。
       - 若 `envelope.Error.Message != ""`，用 `errors.New(envelope.Error.Message)` 作为 `causeErr`（保存在 `Err` 供调用方 `Unwrap` 查看，不直接拼进外层默认 `Message`，避免上游在报错信息里回显请求头或密钥）。
     - 若 JSON 解析失败（例如网关返回了 `502 Bad Gateway` HTML）：不丢弃已知状态码，把截断后的简短原因或说明放入 `causeErr`。
  3. 返回 `&aierr.Error`：
     - `Kind: aierr.KindHTTP`
     - `Op: "openaichat.parseHTTPResponse"`
     - `ProviderID: target.ProviderID`
     - `Model: reqModel`（为空则退回 `target.Model`）
     - `Operation: string(target.Operation)`
     - `Message: fmt.Sprintf("upstream returned HTTP %d", statusCode)`
     - `StatusCode: statusCode`
     - `UpstreamCode: upstreamCode`
     - `RequestID: requestID`
     - `Err: causeErr`

### 函数（3）：`mapFinishReason` —— 校验并映射结束原因
- **作用**：同时产出 `RawFinishReason`（上游原值）和规范化 `chat.FinishReason`，拦截缺失值与本阶段未实现的工具结束原因。
- **签名**：
  ```go
  func mapFinishReason(raw *string) (chat.FinishReason, string, aierr.Kind, string)
  ```
- **实现步骤**：
  1. 若 `raw == nil` 或 `strings.TrimSpace(*raw) == ""`：返回 `"", "", aierr.KindDecode, "response choice is missing finish_reason"`。
  2. `rawVal := *raw`，按 `switch rawVal` 映射：
     - `"stop"` → 返回 `chat.FinishReasonStop, rawVal, "", ""`
     - `"length"` → 返回 `chat.FinishReasonLength, rawVal, "", ""`
     - `"content_filter"` → 返回 `chat.FinishReasonContentFilter, rawVal, "", ""`
     - `"tool_calls"`, `"function_call"` → 本期尚未实现工具调用（归 T17/T18），返回 `"", rawVal, aierr.KindUnsupported, fmt.Sprintf("finish_reason %q is not supported yet", rawVal)`
     - `default` → 未知结束原因**不能**当成 `stop`！返回 `chat.FinishReasonUnknown, rawVal, "", ""`。

### 函数（4）：`parseAssistantMessage` —— 校验候选消息并构造 `*chat.Message`
- **作用**：拦截未支持字段（工具调用、推理内容、拒绝消息、音频、数组型 `content`），并在文本合法时构造统一的 `*chat.Message`。
- **签名**：
  ```go
  func parseAssistantMessage(msg *wireResponseMessage, finish chat.FinishReason) (*chat.Message, aierr.Kind, string)
  ```
- **实现步骤**：
  1. 若 `msg == nil`：返回 `nil, aierr.KindDecode, "response choice is missing message"`。
  2. 若 `msg.Role != "" && msg.Role != string(chat.RoleAssistant)`：返回 `nil, aierr.KindDecode, fmt.Sprintf("unexpected response message role %q", msg.Role)`。
  3. **检查未支持字段**（任一存在有效非空内容即返回 `aierr.KindUnsupported`，不静默丢弃）：
     - `hasNonEmptyJSONArrayOrObject(msg.ToolCalls)` 或 `hasNonNullJSON(msg.FunctionCall)` → `"tool calls in response are not supported yet"`
     - `hasNonEmptyJSONString(msg.ReasoningContent)` 或 `hasNonEmptyJSONString(msg.Reasoning)` → `"reasoning content in response is not supported yet"`
     - `msg.Refusal != nil && *msg.Refusal != ""` → `"refusal content in response is not supported yet"`
     - `hasNonNullJSON(msg.Audio)` → `"audio content in response is not supported yet"`
  4. **解析 `msg.Content`**：
     - 去掉首尾 JSON 空白 `trimmed := bytes.TrimSpace(msg.Content)`；
     - 若 `len(trimmed) == 0` 或 `string(trimmed) == "null"`：
       - 若 `finish == chat.FinishReasonContentFilter`：上游因内容过滤未返回文本是合法状态，返回 `nil, "", ""`（即 `Response.Message = nil`，不伪造空消息）；
       - 其他结束原因下缺少内容：返回 `nil, aierr.KindDecode, "assistant message content is null"`。
     - 若 `trimmed[0] != '"'`（例如返回了数组 `[...]` 或对象 `{...}`）：返回 `nil, aierr.KindUnsupported, "non-string assistant message content is not supported yet"`。
     - 用 `var text string; json.Unmarshal(trimmed, &text)` 解出字符串（失败则报 `KindDecode`）：
       - 若 `text == ""`：当 `finish == chat.FinishReasonContentFilter` 时返回 `nil, "", ""`；否则返回 `nil, aierr.KindDecode, "assistant message content is empty"`（不能把空字符串当正常文本回答成功返回）。
       - 调用 `chat.NewContentBlock(chat.ContentText, text)` 与 `chat.NewMessage(chat.RoleAssistant, block)` 得到 `assistantMsg`，返回 `&assistantMsg, "", ""`。

### 函数（5）：`parseUsage` 与 `readOptionalCount` —— 按 T02 口径解析用量并生成非致命诊断
- **作用**：严格区分“整体未报告”、“单项未报告”与“明确为 `0`”；遇到负数、非整数或溢出时只将该字段置为 `nil` 并记录 `chat.Diagnostic`，绝不让正常回答失败。
- **签名**：
  ```go
  func parseUsage(raw json.RawMessage) (*usage.Usage, []chat.Diagnostic)
  func readOptionalCount(fields map[string]json.RawMessage, wireKey, unifiedField string, diags *[]chat.Diagnostic) *int64
  ```
- **具体实现步骤**：
  1. `trimmed := bytes.TrimSpace(raw)`；若 `len(trimmed) == 0` 或 `string(trimmed) == "null"`，直接返回 `nil, nil`（整个 `Usage` 未报告）。
  2. 克隆原始字节 `rawCopy := slices.Clone(trimmed)`，准备 `u := &usage.Usage{Raw: rawCopy}` 和 `var diags []chat.Diagnostic`。
  3. 尝试把 `trimmed` 反序列化到 `var fields map[string]json.RawMessage`：
     - 如果失败（例如 `"usage": "bad"` 或 `"usage": 123`）：追加一条 `chat.Diagnostic{Code: "usage.invalid_payload", Field: "usage", Reason: "usage must be a JSON object"}`，直接返回 `u, diags`（保留 `Raw` 与七个 `nil` 计数，调用不报错！）。
  4. **`readOptionalCount` 解析单个计数的规则**：
     - 在 `fields` 中查找 `wireKey`；若不存在，或去掉空白后为 `"null"`，直接返回 `nil`（正常缺失，不记诊断）。
     - 使用 `dec := json.NewDecoder(bytes.NewReader(val)); dec.UseNumber()` 或直接 `var n int64; err := json.Unmarshal(val, &n)`：
       - 若 `json.Unmarshal(val, &n)` 报错（说明是字符串、浮点数或超出 `int64` 范围溢出）：追加 `chat.Diagnostic{Code: "usage.invalid_count", Field: unifiedField, Reason: fmt.Sprintf("%s is not a valid int64", wireKey)}`，返回 `nil`。
       - 若 `n < 0`：追加 `chat.Diagnostic{Code: "usage.invalid_count", Field: unifiedField, Reason: fmt.Sprintf("%s must be >= 0, got %d", wireKey, n)}`，返回 `nil`。
       - 若 `n >= 0`（含 `0`）：返回 `&n`。
  5. **按 T02 口径映射各字段（不互减、不自动补 `TotalTokens`）**：
     - `u.InputTokens = readOptionalCount(fields, "prompt_tokens", "usage.InputTokens", &diags)`
     - `u.OutputTokens = readOptionalCount(fields, "completion_tokens", "usage.OutputTokens", &diags)`
     - `u.TotalTokens = readOptionalCount(fields, "total_tokens", "usage.TotalTokens", &diags)`
     - **嵌套明细对象 `prompt_tokens_details`**：若存在且不为 `null`，解为 `map[string]json.RawMessage`（若不是对象则记一条 `usage.prompt_tokens_details` 诊断）：
       - `u.CacheReadTokens`：优先从 `prompt_tokens_details["cached_tokens"]` 读取；若该键未出现，再回退检查顶层的 `"prompt_cache_hit_tokens"`（DeepSeek 官方字段）与顶层 `"cached_tokens"`。
       - `u.CacheWriteTokens`：从 `prompt_tokens_details["cache_write_tokens"]` 读取。
     - **嵌套明细对象 `completion_tokens_details`**：若存在且不为 `null`，解为 `map[string]json.RawMessage`（若不是对象则记一条 `usage.completion_tokens_details` 诊断）：
       - `u.ReasoningTokens`：从 `completion_tokens_details["reasoning_tokens"]` 读取。
     - `u.GeneratedImages` 保持 `nil`（对话接口不产生图片张数）。
  6. 返回 `u, diags`。

### 函数（6）：`parseSuccessBody` 与入口函数 `parseHTTPResponse`
- **签名**：
  ```go
  func parseSuccessBody(requestID string, body []byte, target provider.Target, reqModel string) (chat.Response, error)
  func parseHTTPResponse(statusCode int, headers http.Header, body []byte, target provider.Target, reqModel string) (chat.Response, error)
  ```
- **`parseSuccessBody` 步骤（`op = "openaichat.parseHTTPResponse"`）**：
  1. `var wire wireChatResponse`；若 `json.Unmarshal(body, &wire) != nil`，返回 `aierr.KindDecode`（`"failed to decode response JSON"`，保留底层 `err`）。
  2. 检查 `len(wire.Choices)`：
     - `== 0` → 返回 `aierr.KindDecode`（`"response contains no choices"`）；
     - `> 1` → 返回 `aierr.KindUnsupported`（`fmt.Sprintf("response with %d choices is not supported yet", len(wire.Choices))`）。
  3. 调 `finish, rawFinish, kind, reason := mapFinishReason(wire.Choices[0].FinishReason)`；若 `kind != ""` 返回对应 `*aierr.Error`。
  4. 调 `msg, kind, reason := parseAssistantMessage(wire.Choices[0].Message, finish)`；若 `kind != ""` 返回对应 `*aierr.Error`。
  5. 调 `u, diags := parseUsage(wire.Usage)`。
  6. 组装并返回 `chat.Response{ID: wire.ID, RequestID: requestID, Model: wire.Model, Message: msg, FinishReason: finish, RawFinishReason: rawFinish, Usage: u, Diagnostics: diags}, nil`。
- **`parseHTTPResponse` 步骤**：
  1. `requestID := extractRequestID(headers)`。
  2. 若 `statusCode < 200 || statusCode >= 300`，返回 `chat.Response{}, parseHTTPError(statusCode, requestID, body, target, reqModel)`。
  3. 否则返回 `parseSuccessBody(requestID, body, target, reqModel)`。

---

## 一个完整的输入与输出样例

### 样例 A：正常响应（含缓存/思考明细，且 `total_tokens` 未报告）
- **输入**：`statusCode = 200`，`headers = {"X-Request-Id": ["req_abc"]}`，Body：
  ```json
  {
    "id": "chatcmpl-001",
    "model": "deepseek-chat",
    "choices": [
      {
        "index": 0,
        "message": { "role": "assistant", "content": "SDK 是软件开发工具包。" },
        "finish_reason": "stop"
      }
    ],
    "usage": {
      "prompt_tokens": 120,
      "completion_tokens": 30,
      "prompt_tokens_details": { "cached_tokens": 80 },
      "completion_tokens_details": { "reasoning_tokens": 0 }
    }
  }
  ```
- **期望输出 `chat.Response`（`err == nil`）**：
  - `ID`: `"chatcmpl-001"`，`RequestID`: `"req_abc"`，`Model`: `"deepseek-chat"`
  - `Message`: `&Message{Role: "assistant", Content: [{Type: "text", Text: "SDK 是软件开发工具包。"}]}`
  - `FinishReason`: `"stop"`，`RawFinishReason`: `"stop"`
  - `Usage`: `InputTokens = 120`（未减去 80）、`OutputTokens = 30`、`TotalTokens = nil`（未补成 150）、`CacheReadTokens = 80`、`ReasoningTokens = 0`（非 `nil` 的指针 `0`）、`CacheWriteTokens = nil`、`Raw` 保留原始 `usage` JSON
  - `Diagnostics`: `nil`

### 样例 B：回答正常，但 `usage` 含负数与类型错误（降级不失败）
- 若上面 Body 的 `usage` 变成 `{"prompt_tokens": 120, "completion_tokens": -1, "total_tokens": "oops"}`：
  - `parseHTTPResponse` **依然返回 `err == nil`**！
  - `Message` 完整保留 `"SDK 是软件开发工具包。"`；
  - `Usage.InputTokens = 120`，`Usage.OutputTokens = nil`，`Usage.TotalTokens = nil`，`Usage.Raw` 保留原片段；
  - `Diagnostics` 包含 2 条 `usage.invalid_count` 记录（分别指向 `usage.OutputTokens` 和 `usage.TotalTokens`）。

---

## 怎样分三步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 写出 `wire*` 结构体、`extractRequestID` 和 `parseHTTPError` | 非 2xx 的合法 JSON 错误与 HTML 乱码都能保住 `StatusCode` 和 `RequestID`；默认 `Error()` 摘要不泄露敏感内容 |
| 2 | 写出 `mapFinishReason`、`parseAssistantMessage` 和 `parseSuccessBody` 主干 | `"stop"` / `"length"` / `"content_filter"` / 未知原因区分清楚；空候选、多候选、`tool_calls`、推理块均准确返回 `KindDecode` 或 `KindUnsupported` |
| 3 | 写出 `readOptionalCount` 和 `parseUsage` 并接入 `parseSuccessBody` | 整体缺失、单项缺失、明确为 `0` 三者可区分；负数/溢出/错类型只进 `Diagnostics` 不令调用报错 |

## 验收场景

1. **正常文本响应**：保留文本、`FinishReason`、`RawFinishReason`、`ID`、`RequestID`、上游 `Model` 和已知 `Usage`。
2. **三态缺失区分**：`usage` 整体缺失（`Response.Usage == nil`）、某项缺失（对应 `*int64 == nil`）、明确为 `0`（`*ptr == 0`）准确区分；`TotalTokens` 缺失时不自动相加补齐。
3. **结束原因保真**：`"length"` 映射为 `FinishReasonLength`；未知字符串（如 `"stop_sequence"`）映射为 `FinishReasonUnknown` 且 `RawFinishReason` 保留原值，均不被归为 `"stop"`；`"content_filter"` 无文本时允许 `Message == nil`。
4. **严格拒绝损坏或未支持内容**：2xx 非法 JSON、空 `choices`、缺失 `finish_reason`、非过滤下的空消息报 `aierr.KindDecode`；多候选（`len(choices) > 1`）、`tool_calls`、推理字段、数组 `content` 报 `aierr.KindUnsupported`。
5. **非 2xx 错误还原**：401/429/502（含合法 JSON 错误体与非 JSON 文本）均返回 `aierr.KindHTTP`，保留 `StatusCode`、`RequestID` 和可提取的 `UpstreamCode`，默认 `Error()` 摘要安全。
6. **`usage` 异常不毁掉可用回答**：`usage` 中出现负数、字符串/浮点数或 `int64` 溢出时，回答与合法计数正常返回，异常计数为 `nil`，`Raw` 与 `Diagnostics` 可检查。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T08 | 在 `openaichat/adapter.go` 实现 `Adapter` 与 `Stream`：调 T06 `newHTTPRequest` → 调 `HTTPDoer.Do` → 读取并关闭 `resp.Body` → 调本卡 `parseHTTPResponse` → 装入单次响应 `chat.Stream` 供 `api.Complete` 消费 |
| T09 | 在 `ai/client.go` 串联 `Resolve` 与内置 `openaichat` adapter，跑通第一条端到端本地调用 |
| T12 | 在流式 SSE 中复用相同的结束原因与 `usage` 快照更新口径 |

## 理解核对（完成后审阅时交流）

1. 为什么 `wireChatResponse.Usage` 定义成 `json.RawMessage`，而不是直接定义成 `*wireUsage` 结构体？
2. Pi 的 `parseChunkUsage` 会从 `prompt_tokens` 里减去 `cached_tokens` 并自己重算 `totalTokens`，为什么 sion-core 在 `parseUsage` 里不能照抄这两步？
3. 收到 HTTP 200 但 `choices` 有 2 条，或者 `message.tool_calls` 非空时，为什么本卡必须报错而不是只取 `choices[0]` 的普通文本？
4. 非 2xx 时上游返回的 `error.message` 放在了 `*aierr.Error` 的哪个字段？为什么不直接把它当成外层 `Error.Message`？

完成标准是 `openaichat/response.go` 通过上述全部验收场景。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `9c09a75`（`feat(openaichat): 还原完整文本响应、usage 降级诊断与非 2xx 错误`）。
- **涉及文件**：`ai/api/openaichat/response.go`。
- **验证证据**：
  1. 执行 `go test -v -race -coverprofile=... ./ai/api/openaichat`，共 29 个验收子用例全部通过；`response.go` 14 个函数中 13 个语句覆盖率 100.0%，单文件语句覆盖率约 **97.8%**。
  2. 验证正常文本响应保留首尾空白/换行、`ID`、响应头请求追踪标识（`X-Request-Id` → `Request-Id` → `X-Deepseek-Request-Id`）与上游实际 `Model`（缺失时为空串，不拿 `reqModel` 冒充）。
  3. 验证 `usage` 整体缺失（`Usage == nil`）、单项缺失（对应 `*int64 == nil`，不自动补算 `TotalTokens`）、明确为 `0`（`*ptr == 0`）严格区分，`InputTokens` 不减缓存，并支持 `prompt_tokens_details.cached_tokens` → `prompt_cache_hit_tokens` → 顶层 `cached_tokens` 回退。
  4. 验证 `"length"` 与未知 `"stop_sequence"` 分别映射为 `FinishReasonLength` 和 `FinishReasonUnknown` 且保留 `RawFinishReason`；`"content_filter"` 配合 `null`/空文本保留 `Message == nil` 与已有 `Usage`。
  5. 验证 2xx 非法 JSON、空候选、缺 `finish_reason`、缺 `message`（即使在 `content_filter` 下）、非 `assistant` 角色、`stop` 下空文本均报 `aierr.KindDecode`；多候选、`tool_calls`、`function_call`、`reasoning_content` / `reasoning`、`refusal`、`audio`、数组 `content` 均明确报 `aierr.KindUnsupported`，并保留 `StatusCode: 200` 与 `RequestID`。
  6. 验证 401 字符串 `code`、429 数字 `code`、400 回退 `type`、502 HTML 乱码均返回 `aierr.KindHTTP` 并保留状态码与 `RequestID`，默认 `Error()` 摘要不泄露模拟回显密钥；`usage` 负数、错类型、`int64` 溢出与非对象载荷均降级写入 `Diagnostics` 而不丢失可用回答。
  7. 按用户要求删除临时单测 `ai/api/openaichat/response_test.go` 后，复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：本卡只处理已读入内存的 HTTP 响应字节，未执行 `HTTPDoer.Do`、未管理 `resp.Body.Close()` 与流式包装（T08）；理解核对问题保留待完成。下一项开发任务为 **T08：adapter 完成一次 HTTP 调用**。
