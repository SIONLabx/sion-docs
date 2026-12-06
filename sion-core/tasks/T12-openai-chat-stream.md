<!-- T12：指导手写 OpenAI Chat Completions 文本 SSE 流解析、累计快照更新与完整结果还原（ai/api/openaichat/），逐一说明每个结构体字段、状态位原因与方法步骤，不生成 Go 实现。 -->

# T12：将 Chat Completions 文本流还原成完整结果

状态：功能验证已完成（`cb2cf5e`），理解核对待完成。更新于 2026-12-06。前置任务：[T09：通过 ai.Client 完成统一调用](T09-ai-client-chat.md)（`64787dd`）、[T10：从字节流读出完整 SSE 帧](T10-sse-decoder.md)（`f16eb59`）、[T11：对话流事件与消费契约](T11-chat-stream-contract.md)（`e8d8907`）。所属阶段：[第二阶段：流式文本与工具历史，T10—T15](02-stream-tools.md)。

本卡把 T10 的通用 `sse.Decoder`、T11 的 `chat.NewStream` 生命周期状态机与 T06—T08 的 `openaichat` 请求/响应能力正式合龙：将 `openaichat.Adapter.Stream` 升级为真正的流式请求（`"stream": true` + 可控的 `stream_options.include_usage`），逐帧解析 Chat Completions SSE 块，实时产出 `content_start`、`text_delta`、`usage`、`done` / `error` 事件，并在流结束（或中断）时汇总出完整的 `chat.Response`（或携带部分文本与已知用量的失败结果）。完成后，`Client.StreamChat` 与 `Client.Chat` 将真正共享同一条底层 SSE 流链路。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

在第一阶段（T08），`openaichat.Adapter.Stream` 临时发送 `"stream": false` 并用 `singleResponseStream` 一次性读完 JSON 响应体。切换到真实的 Chat Completions SSE 流后，必须精准处理以下六个核心协议问题：

1. **流式请求头、`stream_options` 显式可控，以及 HTTP 200 非 SSE JSON 错误兜底**：
   - 流式调用需发送 `"stream": true` 及默认 `Accept: text/event-stream`（若调用方已在 `Provider.Headers` 显式指定 `Accept` 则尊重调用方配置）；
   - OpenAI、DeepSeek、火山方舟等主流入口需要 `"stream_options": {"include_usage": true}` 才会在流末尾返回 `usage`，但个别老旧第三方代理会因不认识 `stream_options` 返回 400。因此需要在 `openaichat` 提供明确的配置开关（默认开启，可显式关闭）；
   - 部分兼容网关在鉴权/配额失败时仍返回 HTTP 200，但 `Content-Type` 为 `application/json` 且正文为普通 `{"error":{...}}`（无 `data:` 前缀）。开流前识别 `application/json` 并提取 `UpstreamCode`，避免被 `sse.Decoder` 当成无 `data` 残片吞掉。
2. **两阶段终止证据（`finish_reason` 封口、尾随 `usage` 块与 `[DONE]`）**：
   - 在开启 `include_usage` 时，OpenAI 规范在发出带 `finish_reason: "stop"` 的候选帧**之后**，还会再发一帧 **`choices: []`（空数组）但携带顶层 `"usage": {...}`** 的补发帧，最后才是 `data: [DONE]`！因此收到 `finish_reason` 时**绝对不能立刻停止读流**，否则会漏掉紧随其后的 `usage` 帧！
   - 同时，一旦 `hasFinishReason == true`（终态已封口），后续帧只允许携带 `usage` 或空 `delta`（及幂等重复同一 `finish_reason`）；若在 `finish_reason` 之后又冒出新的非空文本增量或冲突的 `finish_reason`，立即按协议错误 `KindDecode` 拦截；
   - 反过来，如果底层连接在中途断开（`io.EOF`）或收到了 `data: [DONE]`，却**从未收到过合法的非空 `finish_reason`**，绝不能把半截文本当作成功回答返回——必须返回错误并附带已拼出的部分 `Response`。
3. **`usage` 逐字段快照合并，不累加、不以默认零覆盖已知值、统计异常降级为 `Diagnostics`**：
   - 上游在流中可能报告一次或多次累计 `usage`（例如先报 `TotalTokens = 10`，尾帧报 `TotalTokens = 15`）：最终结果必须是 `15` 而非 `25`；
   - 复用 T02/T07 的七项计数映射规则（含 `prompt_tokens_details.cached_tokens`、`prompt_cache_hit_tokens`、`cached_tokens`、`cache_write_tokens`、`completion_tokens_details.reasoning_tokens` 及个别网关放在 `choices[0].usage` 的回退）；
   - 若前一帧已报告某明细字段（如 `CacheReadTokens = 4`），而后一帧省略了该字段（解析为 `nil`），保留已知值 `4`，不覆盖成 `0` 或 `nil`；若某帧 `usage` 数值为负或格式损坏，记录到 `Response.Diagnostics`，保留有效文本与此前合法的用量计数，**不因统计瑕疵中断正常的模型文本流**。
4. **非法事件、陌生协议帧与未接入的原生增量内容绝不静默丢弃**：
   - Go 标准库 `json.Unmarshal([]byte("null"), &chunk)` 或反序列化陌生 JSON（如误配了 Anthropic / Responses 接口发来的 `{"type":"message_start"}`）不会报错，而是产生全零值结构体！必须显式校验 `frame.Event`（仅允许 `""` / `"message"` / `"error"`）、`data` 首字符必为 `'{'`，且利用 Go `Choices == nil`（未出现 `choices` 键）与 `Choices != nil`（显式 `"choices": []`）的差异拦截完全陌生的 JSON 对象；
   - 流中若出现多候选（`len(choices) > 1` 或 `choice.index != 0`）、工具调用增量（`delta.tool_calls` / `function_call`，归属 T15）、思考增量（`delta.reasoning_content` / `reasoning`，归属 T28）、`refusal`、`audio` 或非字符串 `delta.content`，立即返回 `aierr.KindUnsupported`（附已累积部分结果）；流内 `{"error":{...}}` 还原为带 `UpstreamCode` 的 `KindHTTP` 错误。
5. **取消优先级与提前关闭立即切断底层连接**：
   - 在 `Adapter.Stream` 内派生 `streamCtx, cancel := context.WithCancel(ctx)` 绑定 `*http.Request`，并在 `StreamHooks.Close` 中同步调用 `cancel()` + `httpResp.Body.Close()`；
   - 当客户端取消 `ctx` 时，`httptest` 服务端处理函数从 `<-r.Context().Done()` 退出可能先向连接写出干净的 HTTP chunked `EOF`——因此 `step()` 入口与 `dec.Next()` 返回任何错误（含 `io.EOF`）时都**第一优先级检查 `s.ctx.Err()`**，确保取消必归类为 `KindTransport` 且 `errors.Is(err, context.Canceled)` 恒成立。

---

## 先看全局：Chat Completions 流式调用与帧处理全链路

```text
Client.StreamChat / Client.Chat
  └── (*openaichat.Adapter).Stream(ctx, target, req)                    [ai/api/openaichat/adapter.go]
        ├── 1. 派生 streamCtx, cancel := context.WithCancel(ctx)
        ├── 2. newHTTPRequest(streamCtx, target, req, true, includeUsage) [request.go]
        │       └── JSON: {"model":..., "messages":..., "stream":true, "stream_options":{"include_usage":true}}
        │           Header: Content-Type: application/json, Accept: text/event-stream（未预设时补充）
        ├── 3. httpClient.Do(httpReq)
        │       ├── 传输失败 / 非 2xx 状态 ──► 当场 cancel() + 关闭 Body，返回 (nil, *aierr.Error)
        │       ├── 2xx 但 Content-Type 为 application/json ──► 读完关闭 Body + cancel()：含 error 信封报 KindHTTP，否则报 KindDecode
        │       └── 2xx SSE 流 ──► 构造 sse.NewDecoder(httpResp.Body) + chatStreamState
        │                          返回 chat.NewStream(streamCtx, StreamHooks{Step, Build, Close})
        │
        └── 4. chatStreamState 驱动单步解析                              [ai/api/openaichat/stream.go]
              ├── Step(emit)：
              │     ├── 优先检查 s.ctx.Err() != nil ──► 返回 KindTransport（包装 ctx.Err()）
              │     ├── 调用 dec.Next()：
              │     │     ├── 若 err != nil 时先复查 s.ctx.Err() != nil ──► 返回 KindTransport（防服务端退出先触发干净 EOF）
              │     │     ├── err == io.EOF：校验 hasFinishReason 与最终内容非空 -> emit(EventDone) -> 返回 (true, nil)
              │     │     └── ErrFrameTooLarge 报 KindDecode；其他 I/O 错报 KindTransport
              │     ├── 校验 frame.Event 仅允许 "" / "message" / "error"；"[DONE]" 分支同 io.EOF 校验完成证据后收尾
              │     ├── 校验 trimmedData 非空且以 '{' 开头（拦截 data: null / 数组 / 裸字符串）
              │     └── 解析 JSON 帧 wireStreamChunk：
              │           ├── chunk.Error != nil ──► 还原上游流内 KindHTTP 错误（提取 UpstreamCode）
              │           ├── chunk.Choices == nil && isNullOrEmptyJSON(chunk.Usage) ──► 拦截陌生非法事件报 KindDecode
              │           ├── 更新 ID（首个非空）与 Model（最新非空，兼容路由网关动态模型名）
              │           ├── choices 校验：0 个合法（尾随 usage 帧）；>1 个或 index!=0 报 KindUnsupported
              │           ├── delta 校验与文本拼接（若 hasFinishReason 已封口后又来非空文本则报 KindDecode）
              │           ├── finish_reason 非空：校验映射；已封口后若出现冲突值报 KindDecode
              │           └── usage 非空（顶层优先，回退 choices[0].Usage）：mergeStreamUsage + emit(EventUsage)
              │
              ├── Build(cause)：组装完整或部分 chat.Response；cause 非空时保留原 *aierr.Error 或包装为 KindTransport
              └── Close()：cancel() + httpResp.Body.Close()
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **流式请求参数与 `stream_options`**（`references/pi/packages/ai/src/api/openai-completions.ts:808-822`）：
  - 固定发送 `stream: true`；当 `compat.supportsUsageInStreaming !== false` 时发送 `params.stream_options = { include_usage: true }`。
- **逐帧合并、回退 `choice.usage`、路由模型名与终止校验**（`references/pi/packages/ai/src/api/openai-completions.ts:542-692`、`test/openai-completions-response-model.test.ts:61-130`）：
  - `output.responseId ||= chunk.id` 记录首个非空响应 ID，忽略空串 `chunk.model` 并保留实际路由模型名；
  - 第 552 行**先解析顶层 `chunk.usage`**，第 556 行再检查 `choice`（并在第 561 行兼容 `choice.usage` 回退），从而正确接住 OpenAI 在 `finish_reason` 之后补发的 `choices: []` 纯 `usage` 帧；
  - 第 688 行终止门禁：`if ((compat.supportsFinishReason && !hasFinishReason) || output.stopReason === "pending") throw new Error("Stream ended without finish_reason")`，拒绝把无 `finish_reason` 的断流当成正常结束。
- **与 sion-core 的关键差异（用量口径）**：
  - Pi 在 `parseChunkUsage`（1537 行）中执行了 `input = promptTokens - cacheReadTokens - cacheWriteTokens` 并把缺省字段填成 `0`。**sion-core 严格遵守 T02 契约**：`InputTokens` 保持包含缓存的原值不扣减，缺失字段保持 `nil` 不填 `0`，`TotalTokens` 不自行相加补算。

### 2. DeepSeek Harness 的设计与实现
- **流取消传播与连接拆除**（`references/deepseek-harness/packages/llm/llm-deepseek/src/adapter.ts:65-89`）：
  - 每次流调用创建局部 `consumer = new AbortController()` 并与外部 `options.signal` 组合；`finally` 中调用 `consumer.abort()` 确保无论是外部取消还是消费者提前退出，底层 HTTP 连接立即拆除。
- **终态封口与空完成拦截**（`references/deepseek-harness/packages/llm/llm-deepseek/src/translate.ts:123`、`packages/llm/llm/src/assembler.ts:62-92, 169-179`、`llm-pi-ai/src/stream.ts:96-108`）：
  - `translate.ts:123` 在终态原因确定后拒绝再开启新内容块（`block starts after settlement`）；
  - `BlockAssembler.interruptedBlocks()` 在流中断时保留已收到的非空文本前缀；`llm-pi-ai/src/stream.ts:99` 拦截无任何输出内容的退化 `stop` 响应。

### 3. sion-core 在 T12 的落地取舍
- 协议适配器 `openaichat.Adapter` 全面切入真实 SSE 流（移除第一阶段过渡用的 `singleResponseStream`），`Client.Chat` 经 `api.Complete` 消费同一条流即可拿到完整 `chat.Response`。
- 兼容配置采用最小显式结构体 `openaichat.Options{IncludeStreamUsage *bool}` + `NewAdapterWithOptions`（`NewAdapter` 保持零破坏兼容，默认开启 `include_usage`），配置定义放在已预留骨架 `ai/api/openaichat/compat.go`。

---

## 文件清单与职责边界

| 文件路径 | 本卡职责 |
|---|---|
| [ai/api/openaichat/compat.go](../../../sion-core/ai/api/openaichat/compat.go) | 定义 `Options`（`IncludeStreamUsage *bool`）及默认解析函数 `resolveIncludeStreamUsage` |
| [ai/api/openaichat/request.go](../../../sion-core/ai/api/openaichat/request.go) | 为 `wireRequest` 增加可选 `StreamOptions *wireStreamOptions`（`omitempty`）；`buildWireRequest` / `newHTTPRequest` 支持按配置写入 `stream_options` 并在流模式下补充默认 `Accept: text/event-stream` |
| [ai/api/openaichat/response.go](../../../sion-core/ai/api/openaichat/response.go) | 抽离共享 `parseUsagePayload`（区分“非 JSON 对象整体损坏”与“合法对象内单项计数解析”），供非流式 `parseUsage` 与流式逐字段合并 `mergeStreamUsage` 复用同一套 T02 映射规则 |
| [ai/api/openaichat/stream.go](../../../sion-core/ai/api/openaichat/stream.go) | 定义流式 JSON 帧结构（`wireStreamChunk`、`wireStreamChoice`、`wireChunkDelta`）、流解析状态机 `chatStreamState`、用量快照合并 `mergeStreamUsage` 及 `newChatStream` |
| [ai/api/openaichat/adapter.go](../../../sion-core/ai/api/openaichat/adapter.go) | 新增 `NewAdapterWithOptions`；`(*Adapter).Stream` 派生 `streamCtx` 发送流式请求，处理 HTTP 200 `application/json` 错误兜底，正常流响应交由 `newChatStream` 返回，移除过渡的 `singleResponseStream` |
| [ai/chat.go](../../../sion-core/ai/chat.go) | 核对保持现有 `StreamChat` 与 `Chat`（调 `api.Complete`）分派路径无需新增分支即可端到端跑通流式增量与完整汇总 |

---

## 第一部分：各文件的结构体与字段设计（逐字段说明）

### 1. `compat.go`：`Options`（显式协议请求配置）
```go
// Options 配置 OpenAI Chat Completions 适配器的协议兼容选项。
type Options struct {
	// IncludeStreamUsage 控制流式请求是否发送 "stream_options": {"include_usage": true}。
	// nil 表示使用默认值 true；显式指向 false 时省略 stream_options 字段。
	IncludeStreamUsage *bool
}
```
| 字段 | 类型 | 为什么用 `*bool` 而不是 `bool` |
|---|---|---|
| `IncludeStreamUsage` | `*bool` | Go 中 `bool` 零值是 `false`。若用普通 `bool`，调用方写 `Options{}` 会意外关掉 `include_usage`！使用 `*bool` 让零值 `nil` 自然表达“未指定 → 默认开启（`true`）”，同时允许显式传 `&falseVal` 关闭。 |

### 2. `request.go`：扩展 `wireRequest` 与 `wireStreamOptions`
```go
type wireStreamOptions struct {
	IncludeUsage bool `json:"include_usage"`
}

type wireRequest struct {
	Model         string             `json:"model"`
	Messages      []wireMessage      `json:"messages"`
	Stream        bool               `json:"stream"`
	StreamOptions *wireStreamOptions `json:"stream_options,omitempty"`
}
```
- **为什么 `StreamOptions` 用指针加 `omitempty`**：当 `stream == false` 或调用方显式关闭 `IncludeStreamUsage` 时，指针为 `nil`，序列化结果完全不包含 `"stream_options"` 键，不会触发严格网关的未知字段报错；开启时精确输出 `"stream_options":{"include_usage":true}`。

### 3. `stream.go`：原生 SSE JSON 帧结构与流状态机结构体

#### （a）原生帧解码结构 `wireStreamChunk` / `wireStreamChoice` / `wireChunkDelta`
```go
type wireStreamChunk struct {
	ID      string             `json:"id"`
	Model   string             `json:"model"`
	Choices []wireStreamChoice `json:"choices"`
	Usage   json.RawMessage    `json:"usage"`
	Error   *wireErrorBody     `json:"error"`
}

type wireStreamChoice struct {
	Index        int             `json:"index"`
	Delta        *wireChunkDelta `json:"delta"`
	FinishReason *string         `json:"finish_reason"`
	Usage        json.RawMessage `json:"usage"`
}

type wireChunkDelta struct {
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
| 结构体 / 字段 | 类型取舍原因 |
|---|---|
| `wireStreamChunk.Choices` (`[]wireStreamChoice`) | 利用 Go 切片三态：JSON 显式包含 `"choices": []` 时 `Choices != nil && len(Choices) == 0`；而完全陌生的 JSON（如 `{"foo":"bar"}`）反序列化后 `Choices == nil`，配合 `Usage` 与 `Error` 判空即可精准揪出非法陌生事件。 |
| `wireStreamChunk.Error` (`*wireErrorBody`) | 复用 `response.go` 已有的 `wireErrorBody`，捕获部分网关在 HTTP 200 SSE 流中途发出的 `{"error":{...}}` 原生错误帧。 |
| `wireStreamChunk.Usage` 与 `wireStreamChoice.Usage` (`json.RawMessage`) | 与 T07 一样保持延迟独立解码：即便 `usage` 格式损坏，也不影响同一帧内的有效文本增量或 `finish_reason`！当顶层 `Usage` 为空/null 时回退检查 `Choices[0].Usage`。 |
| `wireStreamChoice.Delta` (`*wireChunkDelta`) 与 `FinishReason` (`*string`) | 流中大量帧的 `"finish_reason": null`（指针为 `nil`，表示尚未结束）；尾随 `usage` 帧或纯结束帧的 `delta` 可能为空对象 `{}` 或 `null`。 |
| `wireChunkDelta.Content` (`json.RawMessage`) | 区分缺失/`null`、合法字符串 `""`/`"abc"` 与非字符串数组/对象（后者报 `KindUnsupported`，不静默丢弃）。 |

#### （b）流累积状态机 `chatStreamState`
```go
type chatStreamState struct {
	ctx        context.Context
	cancel     context.CancelFunc
	statusCode int
	requestID  string
	body       io.ReadCloser
	dec        *sse.Decoder
	target     provider.Target
	reqModel   string

	responseID      string
	responseModel   string
	textStarted     bool
	textBuf         strings.Builder
	hasFinishReason bool
	finishReason    chat.FinishReason
	rawFinishReason string
	usage           *usage.Usage
	diagnostics     []chat.Diagnostic
}
```
| 字段 | 类型 | 为什么需要保存该状态 |
|---|---|---|
| `ctx` / `cancel` / `body` | `context.Context` / `CancelFunc` / `io.ReadCloser` | 绑定本次流的派生上下文与响应体；`close()` 中同步调用 `cancel()` + `body.Close()` 立即通知传输层断开连接。 |
| `statusCode` / `requestID` / `target` / `reqModel` | 元信息字段 | 供流中途任何解码/传输/协议错误构造带完整 `StatusCode`、`RequestID`、`ProviderID`、`Model` 的 `*aierr.Error`，以及填入最终 `Response.RequestID`。 |
| `responseID` / `responseModel` | `string` | `responseID` 保留首个非空响应 ID；`responseModel` 更新为最新非空模型名（兼容路由入口首帧回显虚拟路由名、后续帧给出实际落地模型名，同时忽略尾随帧的空串 `""`）。 |
| `textStarted` / `textBuf` | `bool` / `strings.Builder` | `textStarted` 控制首个非空文本增量到达时**先且仅发一次** `EventContentStart{ContentIndex: 0, ContentType: ContentText}`；`textBuf` 零拷贝拼接全部文本片段。 |
| `hasFinishReason` / `finishReason` / `rawFinishReason` | `bool` / `FinishReason` / `string` | 记录上游是否已明确给出合法完成原因——既是到达 `[DONE]` / `io.EOF` 时的成功终止证据，也是拦截终态后违规增量或冲突 `finish_reason` 的封口标志。 |
| `usage` / `diagnostics` | `*usage.Usage` / `[]chat.Diagnostic` | `usage` 维护逐字段合并后的最新已知用量快照（从未报告时保持 `nil`）；`diagnostics` 累积流中遇到的非致命 `usage` 诊断。 |

---

## 第二部分：每个函数与方法的作用、签名与逐步实现

### 函数（1）：`resolveIncludeStreamUsage`（`compat.go`）与 `NewAdapterWithOptions`（`adapter.go`）
- **签名**：
  ```go
  func resolveIncludeStreamUsage(opts Options) bool
  func NewAdapterWithOptions(httpClient api.HTTPDoer, opts Options) *Adapter
  ```
- **步骤**：
  1. `resolveIncludeStreamUsage`：若 `opts.IncludeStreamUsage == nil` 返回 `true`，否则返回 `*opts.IncludeStreamUsage`。
  2. `Adapter` 增加布尔字段 `includeStreamUsage bool`；`NewAdapter(httpClient)` 委托调用 `NewAdapterWithOptions(httpClient, Options{})`。

### 函数（2）：更新 `buildWireRequest` 与 `newHTTPRequest`（`request.go`）
- **签名**：
  ```go
  func buildWireRequest(target provider.Target, req chat.Request, stream bool, includeUsage bool) (wireRequest, error)
  func newHTTPRequest(ctx context.Context, target provider.Target, req chat.Request, stream bool, includeUsage bool) (*http.Request, error)
  ```
- **步骤**：
  1. 当 `stream && includeUsage` 为真时，设置 `wireReq.StreamOptions = &wireStreamOptions{IncludeUsage: true}`。
  2. 在 `newHTTPRequest` 中，当 `stream` 为真且 `httpReq.Header.Get("Accept") == ""` 时，设置 `httpReq.Header.Set("Accept", "text/event-stream")`。

### 函数（3）：`parseUsagePayload`（`response.go`）与 `mergeStreamUsage`（`stream.go`）
- **签名**：
  ```go
  // response.go：返回解析出的 Usage、诊断列表，以及顶层是否为合法 JSON 对象 isObject
  func parseUsagePayload(raw json.RawMessage) (u *usage.Usage, diags []chat.Diagnostic, isObject bool)

  // stream.go：将新帧中的 usage 按字段合并进当前快照，返回是否产生了可派发的有效快照更新
  func (s *chatStreamState) mergeStreamUsage(raw json.RawMessage) bool
  ```
- **逐步实现**：
  1. `parseUsage`（`response.go` 原函数）直接调用 `u, diags, _ := parseUsagePayload(raw); return u, diags`，保持 T07 行为零变化。
  2. `mergeStreamUsage(raw)`：
     - 若 `isNullOrEmptyJSON(raw)` 为真：直接返回 `false`（本帧未报告 `usage`，原 `s.usage` 保持不变——缺失仍为 `nil`，已有值保持已有值）。
     - 调用 `next, diags, isObject := parseUsagePayload(raw)`；若 `len(diags) > 0`，追加 `s.diagnostics = append(s.diagnostics, diags...)`。
     - 若 `!isObject`（例如 `"usage": "invalid"`）：若 `s.usage == nil` 则保留 `s.usage = next`（仅含 `Raw`），返回 `false`（不发错误的 `EventUsage` 覆盖已有合法快照，流继续正常进行！）。
     - 若 `s.usage == nil`：`s.usage = next`，返回 `true`。
     - 若 `s.usage != nil`（逐字段非空覆盖，**绝不相加，也绝不用 `nil` 抹掉已知字段**）：
       - 对 `InputTokens`、`OutputTokens`、`TotalTokens`、`CacheReadTokens`、`CacheWriteTokens`、`ReasoningTokens`、`GeneratedImages` 七个指针：凡 `next.<Field> != nil`，令 `s.usage.<Field> = next.<Field>`（注意：上游显式报 `0` 时 `next.<Field>` 是指向 `0` 的非空指针，会正确更新为 `0`；未报告或单字段报错为负时 `next.<Field> == nil`，保留 `s.usage.<Field>` 原值！）；
       - 更新 `s.usage.Raw = next.Raw`；返回 `true`。

### 方法（4）：`(*chatStreamState).validateCompletedContent` —— 终态内容完整性门禁（`stream.go`）
- **签名**：`func (s *chatStreamState) validateCompletedContent() error`
- **步骤**：
  - 对齐 T07 与 Harness `EMPTY_RESPONSE` 规则：当 `s.textBuf.Len() == 0` 且 `s.finishReason != chat.FinishReasonContentFilter` 时，返回 `responseError(aierr.KindDecode, "openaichat.Stream", s.statusCode, s.requestID, s.target, s.reqModel, "", "assistant stream completed with empty content", nil)`；否则返回 `nil`。

### 方法（5）：`(*chatStreamState).applyDelta` —— 校验并消费单个 `wireChunkDelta`（`stream.go`）
- **签名**：`func (s *chatStreamState) applyDelta(delta *wireChunkDelta, emit func(chat.Event)) error`
- **逐步实现**：
  1. 若 `delta == nil`，直接返回 `nil`。
  2. 角色检查：若 `delta.Role != "" && delta.Role != string(chat.RoleAssistant)`，返回 `KindDecode` 错误。
  3. 未支持能力拦截（复用 `response.go` 的 `hasToolCalls`、`isNullOrEmptyJSON`、`hasReasoningContent`）：
     - 若 `hasToolCalls(delta.ToolCalls) || !isNullOrEmptyJSON(delta.FunctionCall)` → 返回 `KindUnsupported`（`"tool calls in stream are not supported yet"`）；
     - 若 `hasReasoningContent(delta.ReasoningContent) || hasReasoningContent(delta.Reasoning)` → 返回 `KindUnsupported`（`"reasoning content in stream is not supported yet"`）；
     - 若 `(delta.Refusal != nil && *delta.Refusal != "") || !isNullOrEmptyJSON(delta.Audio)` → 返回 `KindUnsupported`。
  4. 文本增量提取：
     - 若 `isNullOrEmptyJSON(delta.Content)`：返回 `nil`；
     - `trimmed := bytes.TrimSpace(delta.Content)`；若 `trimmed[0] != '"'`，返回 `KindUnsupported`（`"non-string assistant delta content is not supported yet"`）；
     - `var text string`；`json.Unmarshal(trimmed, &text)` 失败报 `KindDecode`；
     - 若 `text == ""`：返回 `nil`（不发空 `text_delta`）；
     - **终态封口检查**：若 `s.hasFinishReason` 已为 `true`，返回 `KindDecode`（`"received content delta after finish_reason"`）；
     - 若 `!s.textStarted`：设 `s.textStarted = true`，调用 `emit(chat.Event{Kind: chat.EventContentStart, ContentIndex: 0, ContentType: chat.ContentText})`；
     - `s.textBuf.WriteString(text)`，调用 `emit(chat.Event{Kind: chat.EventTextDelta, ContentIndex: 0, TextDelta: text})`；返回 `nil`。

### 方法（6）：`(*chatStreamState).step` —— 单步推进一帧 SSE（`stream.go`）
- **签名**：`func (s *chatStreamState) step(emit func(chat.Event)) (bool, error)`
- **逐步实现**：
  1. **入口优先检查上下文取消**：若 `ctxErr := s.ctx.Err(); ctxErr != nil`，返回 `false, transportError(op, s.statusCode, s.requestID, s.target, s.reqModel, "stream canceled", ctxErr)`。
  2. 调用 `frame, err := s.dec.Next()`：
     - 若 `err != nil`：
       - **再次第一优先级检查 `s.ctx.Err()`**：若 `ctxErr := s.ctx.Err(); ctxErr != nil`，返回 `false, transportError(..., "stream canceled", ctxErr)`（防止 `httptest` 服务端因 `ctx` 取消退出而先写出干净的 HTTP chunked `EOF` 被误判为 `KindDecode`！）；
       - 若 `errors.Is(err, io.EOF)`：
         - 若 `!s.hasFinishReason`：返回 `false, responseError(aierr.KindDecode, op, s.statusCode, s.requestID, s.target, s.reqModel, "", "stream ended before receiving finish_reason", nil)`；
         - 调用 `if err := s.validateCompletedContent(); err != nil { return false, err }`；
         - `emit(chat.Event{Kind: chat.EventDone, FinishReason: s.finishReason, RawFinishReason: s.rawFinishReason})`；
         - 返回 `true, nil`。
       - 若 `errors.Is(err, sse.ErrFrameTooLarge)`：返回 `false, responseError(aierr.KindDecode, op, s.statusCode, s.requestID, s.target, s.reqModel, "", "sse frame exceeds max size limit", err)`。
       - 其余错误：返回 `false, transportError(op, s.statusCode, s.requestID, s.target, s.reqModel, "failed to read stream body", err)`。
  3. **校验 SSE `event:` 类型**：若 `frame.Event != "" && frame.Event != "message" && frame.Event != "error"`，返回 `KindDecode`（拦截误配 Anthropic / Responses 等异构 SSE 事件流）。
  4. 检查 `[DONE]` 终止标记：`trimmedData := strings.TrimSpace(frame.Data)`；若 `trimmedData == "[DONE]"`：
     - 若 `frame.Event == "error"`：返回 `KindDecode`；
     - 若 `!s.hasFinishReason`：返回 `false, responseError(aierr.KindDecode, op, s.statusCode, s.requestID, s.target, s.reqModel, "", "stream received [DONE] before finish_reason", nil)`；
     - 调用 `if err := s.validateCompletedContent(); err != nil { return false, err }`；
     - `emit(chat.Event{Kind: chat.EventDone, FinishReason: s.finishReason, RawFinishReason: s.rawFinishReason})`；
     - 返回 `true, nil`。
  5. **校验 JSON 对象形态与反序列化**：
     - 若 `len(trimmedData) == 0 || trimmedData[0] != '{'`：返回 `KindDecode`（当场拦截 `data: null`、`data: []`、`data: ""` 等非 JSON 对象载荷）；
     - `var chunk wireStreamChunk`；若 `json.Unmarshal([]byte(trimmedData), &chunk)` 失败，返回 `KindDecode`。
  6. 检查流内错误信封：若 `chunk.Error != nil`，提取 `upstreamCode := extractUpstreamCode(chunk.Error.Code, chunk.Error.Type)` 与 `causeErr`，返回 `responseError(aierr.KindHTTP, op, s.statusCode, s.requestID, s.target, s.reqModel, upstreamCode, "upstream returned error event in stream", causeErr)`。
  7. **拦截无意义的陌生 JSON 对象**：若 `frame.Event == "error"` 或 `(chunk.Choices == nil && isNullOrEmptyJSON(chunk.Usage))`：返回 `KindDecode`（`"unrecognized chat completions stream event payload"`）。
  8. 更新元信息：若 `s.responseID == "" && chunk.ID != ""` 记 `s.responseID = chunk.ID`；若 `chunk.Model != ""` 更新 `s.responseModel = chunk.Model`。
  9. 处理 `chunk.Choices`：
     - 若 `len(chunk.Choices) > 1`：返回 `KindUnsupported`；
     - 若 `len(chunk.Choices) == 1`：
       - `choice := chunk.Choices[0]`；若 `choice.Index != 0`，返回 `KindUnsupported`；
       - 调用 `if err := s.applyDelta(choice.Delta, emit); err != nil { return false, err }`；
       - 若 `choice.FinishReason != nil`：
         - 调用 `finish, rawFinish, kind, reason := mapFinishReason(choice.FinishReason)`；若 `kind != ""` 返回 `responseError(kind, ...)`；
         - 若 `s.hasFinishReason && s.rawFinishReason != rawFinish`：返回 `KindDecode`（冲突的二次 `finish_reason`）；
         - 记录 `s.finishReason = finish`、`s.rawFinishReason = rawFinish`、`s.hasFinishReason = true`。
  10. 处理 `usage`（顶层优先，兼容 `choices[0].usage` 回退）：
      - `rawUsage := chunk.Usage`；若 `isNullOrEmptyJSON(rawUsage) && len(chunk.Choices) == 1` 则取 `rawUsage = chunk.Choices[0].Usage`；
      - 若 `s.mergeStreamUsage(rawUsage)` 为真：调用 `emit(chat.Event{Kind: chat.EventUsage, Usage: s.usage})`。
  11. 返回 `false, nil`。

### 方法（7）：`(*chatStreamState).build` 与 `close`（`stream.go`）及 `(*Adapter).Stream`（`adapter.go`）
- **`build(cause error) (chat.Response, error)`**：
  1. 若 `s.textBuf.Len() > 0`，通过 `chat.NewContentBlock` + `chat.NewMessage` 构造 `msg *chat.Message`（即使 `cause != nil` 中断，只要已有非空文本，照样保留在返回的 `Response.Message` 中作为部分结果！）。
  2. 组装 `resp := chat.Response{ID: s.responseID, RequestID: s.requestID, Model: s.responseModel, Message: msg, FinishReason: s.finishReason, RawFinishReason: s.rawFinishReason, Usage: s.usage, Diagnostics: slices.Clone(s.diagnostics)}`。
  3. 若 `cause == nil`：返回 `resp, nil`。
  4. 若 `cause != nil`：
     - 若 `cause` 已经是 `*aierr.Error`，直接返回 `resp, cause`（绝不套第二层 `*aierr.Error`）；
     - 否则（如 `ctx.Err()` 或 `chat.ErrStreamClosed`），包装为 `transportError("openaichat.Stream", s.statusCode, s.requestID, s.target, s.reqModel, msgText, cause)` 并返回 `resp, wrappedErr`。
- **`close() error`**：先调 `s.cancel()`，再置空并关闭 `s.body.Close()`。
- **`(*Adapter).Stream`**：
  1. 派生 `streamCtx, cancel := context.WithCancel(ctx)`，调用 `newHTTPRequest(streamCtx, target, req, true, a.includeStreamUsage)`；
  2. 请求前错误、传输错误或非 2xx 分支一律先 `cancel()`（并关闭非空 `Body`）再返回 `(nil, err)`；
  3. **2xx 下检查 `Content-Type`**：用 `mime.ParseMediaType` 检查响应头；若媒体类型为 `"application/json"`，读完并关闭 `Body` + `cancel()`：若正文含非空 `"error"` 信封则还原为带 `UpstreamCode` 的 `KindHTTP` 错误，否则报 `KindDecode`（`"expected text/event-stream response, got application/json"`）；
  4. 其余 2xx 响应构造 `newChatStream(...)` 返回。

---

## 三个典型流回放样例与期望结果对照

### 样例 A：标准流式文本 + `finish_reason` 后补发 `choices: []` 用量帧 + `[DONE]`
```text
data: {"id":"chatcmpl-9","model":"openrouter/auto","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-9","model":"deepseek-chat","choices":[{"index":0,"delta":{"content":"你好"},"finish_reason":null}]}

data: {"id":"chatcmpl-9","model":"deepseek-chat","choices":[{"index":0,"delta":{"content":"，Go"},"finish_reason":null}],"usage":{"prompt_tokens":8,"completion_tokens":2,"total_tokens":10,"prompt_tokens_details":{"cached_tokens":4}}}

data: {"id":"chatcmpl-9","model":"deepseek-chat","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: {"id":"chatcmpl-9","model":"","choices":[],"usage":{"prompt_tokens":8,"completion_tokens":7,"total_tokens":15}}

data: [DONE]

```
- **`StreamChat` 事件序列**：
  1. `content_start` (`Index: 0, Type: "text"`)
  2. `text_delta` (`"你好"`)
  3. `text_delta` (`"，Go"`)
  4. `usage` (`Input: 8, Output: 2, Total: 10, CacheRead: 4`)
  5. `usage` (`Input: 8, Output: 7, Total: 15, CacheRead: 4` —— **`Total` 为 `15` 而非 `25`**，且第 2 次省略的 `CacheRead` 保留已知值 `4`！)
  6. `done` (`FinishReason: "stop", RawFinishReason: "stop"`)
- **`Result()` / `Client.Chat` 最终结果**：`ID: "chatcmpl-9"`, `Model: "deepseek-chat"`（更新为实际模型且不被尾帧空串清空）, `Message: "你好，Go"`, `FinishReason: "stop"`, `Usage: {Input: 8, Output: 7, Total: 15, CacheRead: 4}`。

### 样例 B：仅 `usage` 数值异常时保留可用回答并写入 `Diagnostics`
- 若尾随 `usage` 为 `{"prompt_tokens": 8, "completion_tokens": -3, "total_tokens": 15}`：
  - 文本流与 `EventDone` **正常成功完成**（`err == nil`）；
  - `Response.Message` 完整保留，`InputTokens = 8`、`TotalTokens = 15`，损坏项保持此前已知值或 `nil`，`Response.Diagnostics` 包含 `Code: "usage.invalid_count", Field: "usage.OutputTokens"`。

### 样例 C：非法事件、无 `finish_reason` 的提前 `EOF` 与 `context` 取消连接释放
- 流中途收到 `data: null`、`data: {"type":"message_start"}` 或 `finish_reason: "stop"` 之后又收到非空 `delta.content`：立即发出 `EventError` 并返回已累积的部分 `Response` + `KindDecode` 错误。
- 客户端读 1 条增量后调用 `cancel()` 或 `stream.Close()`：`httptest` 处理函数内的 `<-r.Context().Done()` 在毫秒级内立即解除阻塞退出；即使服务端退出写出了干净 `EOF`，客户端调用 `Result()` 仍精确返回 `KindTransport` 且 `errors.Is(err, context.Canceled) == true`。

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 完成 `compat.go`、`request.go` 流式参数与 `response.go` 的 `parseUsagePayload` 抽离 | 验证请求体包含 `"stream": true`、可控 `stream_options`，且非流式 `parseHTTPResponse` 逻辑不受影响 |
| 2 | 完成 `stream.go` 与 `adapter.go` 切换，联调 `ai.Client.StreamChat` 与 `ai.Client.Chat` | 本地 `httptest` 回放覆盖尾随 `usage`、部分异常诊断、非法事件拦截、200 JSON 错误兜底、断流部分结果与取消/提前关闭连接释放 |

## 验收场景

1. **增量事件与完整响应同源一致**：同一份本地 `httptest` SSE 服务，经 `Client.StreamChat` 逐事件消费和经 `Client.Chat` 一次性调用，均正确合并多段文本增量，完整保留 `Response.ID`、`RequestID`、`Model`、`FinishReason` 与 `RawFinishReason`。
2. **`usage` 快照覆盖与尾随补发不漏计**：流中先后收到 `TotalTokens = 10` 与 `TotalTokens = 15` 时最终为 `15`（不是 `25`）；`finish_reason` 之后补发的 `choices: []` 用量帧不漏计；未报告的 `usage` 保持 `nil`；显式关闭 `IncludeStreamUsage` 时请求体不携带 `stream_options`。
3. **缓存/思考明细三态保留与 `Diagnostics` 降级**：已知值、明确 `0` 与缺失（`nil`）分别保留，不扣减父计数也不重算总量；后帧未重复携带的明细不覆盖前帧已知值；仅 `usage` 异常时保留正常文本回答并通过 `Response.Diagnostics` 报告。
4. **未终止 `EOF`、非法事件、终态后违规增量、200 JSON 错误与未支持内容拦截**：无 `finish_reason` 的 `EOF`、`[DONE]` 前缺失 `finish_reason`、`data: null`、异构 `event:` 或陌生 JSON 对象、`finish_reason` 后的新文本增量或冲突结束原因、流内/200 JSON `{"error":...}` 以及尚未接入的 `tool_calls` / `reasoning_content` 等均返回对应分类的 `*aierr.Error` 及已累积的部分 `Response`。
5. **`context` 取消与提前 `Close` 释放连接**：消费者读首条事件后取消 `ctx` 或调用 `stream.Close()`，`httptest` 服务端均能立即观察到 `r.Context().Done()` 关闭，无后台 goroutine 残留，且取消错误稳定归类为 `KindTransport`（`errors.Is(err, context.Canceled) == true`）。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T13 | 在 `ai/chat/tool.go` 与 `openaichat/tools.go` 向模型声明工具名称、描述与 JSON Schema |
| T14 | 在 `ai/chat` 与 `openaichat` 表达完整工具调用与工具结果两轮历史 |
| T15 | 在 `chat.Event` 与 `openaichat/stream.go` 放开并实现多路交错 `delta.tool_calls` 参数流拼接与截断判定 |

## 理解核对（完成后审阅时交流）

1. 为什么在 Chat Completions SSE 中读到 `choice.finish_reason = "stop"` 时不能立刻结束流返回 `(true, nil)`，而必须继续往后读到 `[DONE]` 或 `io.EOF`？同时为什么收到 `finish_reason` 后又要对非空文本增量“封口”？
2. 为什么在 Go 中单靠 `json.Unmarshal([]byte(data), &chunk)` 抓不住 `data: null` 和 `data: {"type":"message_start"}`？我们靠哪三个条件把这类非法事件拦住，同时又放行合法的 `"choices": []` 尾随用量帧？
3. 在流式多次报告 `usage` 时，“整结构直接替换”和“按非 `nil` 字段逐项合并”有什么区别？哪一种情况会让前一种写法丢数据？
4. 当客户端取消 `ctx` 时，为什么 `s.dec.Next()` 有可能返回 `io.EOF` 而不是网络错误？如果不优先检查 `s.ctx.Err()` 会导致什么后果？

完成标准是 `ai/api/openaichat` 与 `ai` 端到端通过上述全部验收场景（含 `-race` 检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `cb2cf5e`（`feat(openaichat): 实现 Chat Completions SSE 文本流解析与结果汇总（T12）`）。
- **涉及文件**：`ai/api/openaichat/compat.go`、`ai/api/openaichat/request.go`、`ai/api/openaichat/response.go`、`ai/api/openaichat/stream.go`、`ai/api/openaichat/adapter.go`。
- **验证证据**：
  1. 使用外部测试包 `package openaichat_test` 与 `package ai_test` 运行 `go test -race -coverprofile=... ./ai ./ai/api/openaichat`：新增核心函数 `NewAdapter`、`NewAdapterWithOptions`、`resolveIncludeStreamUsage`、`isJSONMediaType`、`newChatStream`、`validateCompletedContent`、`streamErrorFromBody`、`build` 语句覆盖率均为 **100.0%**，`applyDelta` **96.7%**，`mergeStreamUsage` **96.4%**，`step` **95.7%**。
  2. 端到端对比验证 `ai.Client.StreamChat` 逐事件消费与 `ai.Client.Chat` 完整调用同源一致：多段文本增量合并、路由模型名动态更新且忽略尾随空串、响应 `ID` / `RequestID` / `FinishReason` / `RawFinishReason` 保留完整，以及 `1, 2, 3, 7, 19, 64` 字节任意 TCP 分片下解码结果完全一致。
  3. 验证 `usage` 逐字段快照覆盖（`10 -> 15` 最终为 `15`）、`finish_reason` 后补发的 `choices: []` 用量帧不漏计、`choices[0].usage` 回退、已知值/明确 `0`/缺失（`nil`）三态保留，以及仅 `usage` 异常时保留正常回答并记入 `Response.Diagnostics`。
  4. 验证 23 组协议错误与未支持增量场景（无 `finish_reason` 的 `EOF`/`[DONE]`、终态后违规新文本或冲突 `finish_reason`、`data: null`、异构 `event:`、陌生 JSON 对象、流内错误信封、`tool_calls` / `reasoning_content` 等）以及 HTTP 200 `application/json` 网关错误陷阱；验证 `context` 取消与提前 `Close()` 立即解除服务端 `r.Context().Done()` 阻塞且稳定归类为 `KindTransport`。按约定清理临时单测后复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：工具声明（T13）、工具历史两轮交互（T14）与流式 `delta.tool_calls` 参数拼接（T15）留待后续任务；理解核对问题保留待完成。下一项开发任务为 **[T13：向模型声明一个工具](T13-declare-tool.md)**。
