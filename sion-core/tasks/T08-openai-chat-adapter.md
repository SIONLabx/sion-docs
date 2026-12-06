<!-- T08：指导手写 OpenAI Chat Completions 的 Adapter 与单次响应 Stream 实现，逐一说明每个结构体字段、类型取舍与方法步骤，不生成 Go 实现。 -->

# T08：adapter 完成一次 HTTP 调用

状态：功能验证已完成（`b62ac32`），理解核对待完成。更新于 2026-12-06。前置任务：[T05：协议接口与 HTTP 契约](T05-protocol-http.md)（`04ddcb1`）、[T06：转换原生文本请求](T06-openai-chat-request.md)（`bdc8769`）、[T07：还原完整回答、usage 与错误](T07-openai-chat-response.md)（`9c09a75`）。所属阶段：[第一条文本调用，T01—T09](01-first-chat.md)。

本卡把 T05 的 `api.Chat` / `api.HTTPDoer` 契约、T06 的请求编码（`newHTTPRequest`）与 T07 的响应解析（`parseHTTPResponse`）真正组装起来，在 `ai/api/openaichat/adapter.go` 中打通第一条完整的 HTTP 调用闭环：支持注入自定义 `HTTPDoer`、传递 `context` 取消/超时、管理 `http.Response.Body` 关闭所有权，并保证单次请求不隐式重试、同一 `Adapter` 实例可安全复用。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

T06 已经能造出 `*http.Request`，T07 已经能从 `(statusCode, headers, body)` 还原 `chat.Response` 或 `*aierr.Error`。中间还差最关键的“传输执行与生命周期”一层：

1. **流优先契约下的非流式桥接**：按 T05 约定，`Adapter` **只实现 `Stream(ctx, target, req) (chat.Stream, error)`**，不额外发明第二个 `Complete` 方法。本阶段上游报文发的是 `"stream": false` 的一次性 JSON 响应，因此需要一个轻量的单次响应流 `singleResponseStream` 实现 `chat.Stream`，让 `api.Complete` 通过 `Stream` → `Result` → `Close` 拿到完整 `chat.Response`。
2. **`http.Response.Body` 的精确所有权**：Go 的 `net/http` 如果不关闭 `resp.Body`，底层 TCP 连接无法归还连接池甚至会泄漏：
   - 当 `Adapter.Stream` 打开失败返回 `(nil, err)` 时（例如上游返回 401/429/502 非 2xx），调用方拿不到 `Stream` 也不会调 `Close()`，因此 **`Adapter.Stream` 必须在返回错误前自己读完并关闭 `resp.Body`**；
   - 当 `Adapter.Stream` 打开成功（2xx）返回 `(stream, nil)` 时，按 T05 约定 **不要在 `Result()` 被取走前提前关闭 `Body`**，而是把 `resp.Body` 交给 `singleResponseStream.Close()` 统一释放（且多次 `Close()` 幂等安全）。
3. **`context` 取消与超时贯穿全程**：请求前已取消时**绝不发出 HTTP 请求**；等待响应头或读取响应体期间取消时，立即中止并返回可通过 `errors.Is` 识别出 `context.Canceled` / `context.DeadlineExceeded` 的 `aierr.KindTransport` 错误。
4. **无状态复用与无隐式重试**：`Adapter` 只保存不可变的 `api.HTTPDoer`，不缓存任何单次请求的 `target`、`model`、`headers` 或 `ctx`；一次调用最多执行一次 `Do`，失败直接上报，绝不暗中重试或切换协议。

---

## 先看全局：`adapter.go` 内部与 T05/T06/T07 的调用树

当上层调用 `api.Complete(ctx, adapter, target, req)` 时，完整执行路径如下：

```text
api.Complete(ctx, adapter, target, req)                              [T05: ai/api/chat.go]
  │
  ├── 1. stream, err := adapter.Stream(ctx, target, req)             [本卡: openaichat/adapter.go]
  │        ├── 校验 a != nil && a.httpClient != nil                  -> 失败报 KindValidation
  │        ├── 校验 ctx != nil，并检查 ctx.Err()                      -> 已取消则不发请求，直接报 KindTransport
  │        ├── httpReq, err := newHTTPRequest(ctx, target, req, false) [T06: openaichat/request.go]
  │        ├── a.httpClient.Do(httpReq)                              -> 传输/取消失败：防御性关 Body，报 KindTransport
  │        ├── 若 httpResp.StatusCode 非 2xx (如 401/429/502):
  │        │     ├── io.ReadAll(httpResp.Body) + httpResp.Body.Close()  (Stream 打开失败，当场关 Body！)
  │        │     └── parseHTTPResponse(...)                          [T07] -> 返回 (nil, KindHTTP 错误)
  │        └── 若 200 <= StatusCode < 300:
  │              └── 返回 (&singleResponseStream{body: httpResp.Body, ...}, nil)  (Body 暂不关，移交 Stream！)
  │
  ├── 2. defer stream.Close()                                        [T05 -> 本卡 singleResponseStream.Close]
  │        └── 幂等关闭 s.body.Close()（若 Result 成功而 Close 报错，Complete 会上浮该错误）
  │
  └── 3. return stream.Result()                                      [T05 -> 本卡 singleResponseStream.Result]
           ├── io.ReadAll(s.body)                                    -> 读取中断/取消报 KindTransport
           └── parseHTTPResponse(statusCode, headers, rawBody, ...)  [T07: openaichat/response.go]
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **流优先入口与取消信号传递**（`references/pi/packages/ai/src/api/openai-completions.ts:355-390`、`compat.ts:269`）：
  - 协议模块只导出 `stream` / `streamSimple`，完整响应由 `complete` 等待 `stream.result()` 获得。
  - 通过 `options.fetch` 支持替换底层 HTTP 实现（361 行），通过 `options.signal`（`AbortSignal`）向下传递取消控制（378 行）。
- **Pi 与 sion-core T08 的两处关键差异**：
  1. **重试位置不同**：Pi 在 adapter 内部包了一层 `retryProviderRequest`（`openai-completions.ts:382-389`）；而 sion-core 明确规定 adapter **单次调用只发一次请求、不内置自动重试**（重试策略与单次协议转换解耦）。
  2. **错误出口不同**：Pi 把异常捕获后推入流事件 `{ type: "error" }`（700-711 行）；sion-core 按 Go 习惯在打开流失败时直接从 `Stream(...)` 返回 `(nil, error)`，读取/解析失败从 `Result()` 返回 `(Response{}, error)`，并用 `*aierr.Error` 保留 `Unwrap()` 原因链。

### 2. DeepSeek Harness 的设计与实现
- **前置取消拦截与单次请求生命周期**（`references/deepseek-harness/packages/llm/llm-deepseek/src/adapter.ts:55-166`）：
  - `DeepSeekAdapter` 同样只实现 `stream(options)`（55 行），且**不在 adapter 内做通用重试**（重试策略独立在 `llm-retry`，`adapter.ts:35`）。
  - 在真正发起 `fetch` 之前显式调用 `signal.throwIfAborted()`（93、131 行），保证已取消的调用绝不触碰网络。
  - **非 2xx 与 2xx 的分流处理**（151-165 行）：`if (!response.ok)` 时当场读完错误响应文本并抛出 `providerError`（对应我们的 `KindHTTP`），不会把失败响应送入流读取器；只有 `response.ok` 且 `response.body !== null` 时，才把 `response.body` 交给流消费。
- **Go 语言特有的资源责任**：JS `fetch` 靠 `response.text()` 读尽或 `finally` 中的 `consumer.abort()`（`adapter.ts:81-88`）回收连接；Go 则必须由代码显式调用 `http.Response.Body.Close()`，因此本卡通过 `singleResponseStream.Close()` 明确承载 2xx 响应体的关闭责任。

---

## 文件清单与边界

| 文件路径 | 包名 | 本卡要定义的全部内容 |
|---|---|---|
| [ai/api/openaichat/adapter.go](../../../sion-core/ai/api/openaichat/adapter.go) | `openaichat` | 导出结构体与构造函数：`Adapter`、`NewAdapter`<br>导出方法：`(*Adapter).Stream`（实现 `api.Chat`）<br>非导出单次流结构体与方法：`singleResponseStream` 及其 `Next`、`Event`、`Result`、`Close` 方法<br>非导出辅助函数：`transportError`、`isNilHTTPClient` |
| [ai/api/openaichat/stream.go](../../../sion-core/ai/api/openaichat/stream.go) | `openaichat` | **本期保持不动**（留给 T12 实现真正的 SSE 增量事件流） |
| `ai/internal/httpx/` | `httpx` | **本期保持不动**（目前只有 `openaichat` 一个协议，不提前抽空泛辅助包；等 T23 接入第二协议确有重复代码再提取） |

依赖约束：`openaichat` 只依赖标准库（`context`、`errors`、`fmt`、`io`、`net/http`）以及 `ai/aierr`、`ai/api`、`ai/chat`、`ai/provider`（加上同包 T06/T07 已有的非导出函数），绝不反向导入顶层 `ai` 包。

---

## 第一部分：`adapter.go` 需要定义的结构体与每个字段的原因

### 1. `Adapter`（导出的 Chat Completions 协议适配器）
```go
// 编译期静态断言：确保 *Adapter 完整实现 api.Chat 接口，零运行时开销。
var _ api.Chat = (*Adapter)(nil)

type Adapter struct {
	httpClient api.HTTPDoer
}
```
| 字段 | 类型与可见性 | 目的与设计原因 |
|---|---|---|
| `httpClient` | `api.HTTPDoer`（非导出） | **为什么非导出**：构造后外部无法在并发调用期间篡改底层客户端，保证同一个 `*Adapter` 可在多次请求、多个 goroutine 间安全复用。<br>**为什么 `Adapter` 上没有 `target`、`headers`、`ctx` 等字段**：`Adapter` 是无状态的协议转换与发送策略，所有单次请求数据全部通过 `Stream(ctx, target, req)` 参数传入，从根源上杜绝跨请求串扰模型名、消息或认证头。 |

### 2. `singleResponseStream`（非导出的单次非流式 `chat.Stream` 实现）
```go
var _ chat.Stream = (*singleResponseStream)(nil)

type singleResponseStream struct {
	statusCode int
	headers    http.Header
	body       io.ReadCloser
	target     provider.Target
	reqModel   string

	done   bool
	closed bool
	resp   chat.Response
	err    error
}
```
| 字段 | 类型 | 目的与设计原因 |
|---|---|---|
| `statusCode` | `int` | 保存已收到的 2xx HTTP 状态码（如 `200` 或 `201`），传给 T07 `parseHTTPResponse`，并在读取 `body` 中途失败时填入 `aierr.Error.StatusCode`。 |
| `headers` | `http.Header` | 保存 HTTP 响应头，用于在读取失败或正常解析时提取 `RequestID`。 |
| `body` | `io.ReadCloser` | 持有 `httpResp.Body` 的关闭所有权。按 T05 约定不在 `Adapter.Stream` 或 `Result()` 中提前关闭，统一交给 `Close()` 关闭，使 `Close()` 的错误能被 `api.Complete` 感知。 |
| `target` | `provider.Target` | 保存本次调用的入口与操作元信息，供错误包装与 T07 解析使用。 |
| `reqModel` | `string` | 保存本次请求的原始 `req.Model`，用于构造 `*aierr.Error.Model`。 |
| `done` | `bool` | **为什么需要**：`io.ReadAll(s.body)` 是一次性消费流。如果没有 `done` 标记，调用方第二次调 `Result()` 时会读到空字节 `""` 并误报 JSON 解码错误！用 `done` 缓存首次结果，保证 `Result()` 多次调用幂等。 |
| `closed` | `bool` | **为什么需要**：① 保证 `Close()` 幂等（首次调用执行 `s.body.Close()`，后续重复调用直接返回 `nil`，不重复关闭底层资源）；② 若调用方在调 `Result()` 之前就先调了 `Close()`，能明确返回 `"stream closed before reading response"`（`KindTransport`），而不是去读已关闭的 `body`。 |
| `resp` / `err` | `chat.Response` / `error` | 缓存首次 `Result()` 得到的最终响应或错误。 |
| *(为什么不存 `ctx`)* | — | Go 规范不建议在结构体中保存 `context.Context`：因为 `newHTTPRequest` 已经通过 `http.NewRequestWithContext(ctx, ...)` 把 `ctx` 绑定到了连接与 `httpResp.Body` 上，读取 `s.body` 期间一旦 `ctx` 取消，底层 `Read` 会自动中断并返回 `context.Canceled` / `DeadlineExceeded`。 |

---

## 第二部分：`adapter.go` 的每个函数与方法：作用、签名与逐步实现

### 函数（1）：`NewAdapter` 与 `isNilHTTPClient` —— 构造适配器并处理默认客户端
- **作用**：注入自定义 `api.HTTPDoer`（如配置了超时的 `*http.Client` 或测试桩）；当传入 `nil`（含类型化空指针 `(*http.Client)(nil)`）时，在构造阶段**一次性**创建一个独立的 `&http.Client{}`，既不在每次请求时重建客户端（保留连接池复用），也不共享可能被外部污染的全局 `http.DefaultClient`。
- **签名**：
  ```go
  func NewAdapter(httpClient api.HTTPDoer) *Adapter
  func isNilHTTPClient(httpClient api.HTTPDoer) bool
  ```
- **实现步骤**：
  1. `isNilHTTPClient`：若 `httpClient == nil` 返回 `true`；再用类型断言检查常见的 `c, ok := httpClient.(*http.Client)`，若 `ok && c == nil` 也返回 `true`（防范 Go 中“接口非 `nil` 但内部 `*http.Client` 指针为 `nil`”导致的运行期 panic）。
  2. `NewAdapter`：若 `isNilHTTPClient(httpClient)` 为 `true`，令 `httpClient = &http.Client{}`（默认客户端不设硬编码超时，超时由调用方每次传入的 `ctx` 控制）；返回 `&Adapter{httpClient: httpClient}`。

### 函数（2）：`transportError` —— 构造传输层 `*aierr.Error`
- **作用**：统一构造 `aierr.KindTransport` 错误，保留底层 `err`（使 `errors.Is(err, context.Canceled)` / `context.DeadlineExceeded` 始终穿透生效）；未取得 HTTP 响应时 `statusCode` 传 `0`、`requestID` 传 `""`。
- **签名**：
  ```go
  func transportError(op string, statusCode int, requestID string, target provider.Target, model, message string, err error) error
  ```
- **实现步骤**：直接复用同包 `response.go` 已有的 `responseError(aierr.KindTransport, op, statusCode, requestID, target, model, "", message, err)`。

### 方法（3）：`(*Adapter).Stream` —— 发起单次 HTTP 请求并返回 `chat.Stream`
- **作用**：实现 `api.Chat` 接口。完成前置校验、请求编码、单次 HTTP 发送、非 2xx 错误即刻收敛与 2xx 流封装。
- **签名**：
  ```go
  func (a *Adapter) Stream(ctx context.Context, target provider.Target, req chat.Request) (chat.Stream, error)
  ```
- **逐步实现（`const op = "openaichat.Adapter.Stream"`）**：
  1. **实例有效性检查**：若 `a == nil || isNilHTTPClient(a.httpClient)`（防范调用方未走 `NewAdapter` 直接用零值 `&Adapter{}`），返回 `nil, requestError(aierr.KindValidation, op, target, req.Model, "adapter http client is not initialized", nil)`。
  2. **`ctx` 非空与前置取消检查**：
     - 若 `ctx == nil`，返回 `nil, requestError(aierr.KindValidation, op, target, req.Model, "context must not be nil", nil)`；
     - 若 `err := ctx.Err(); err != nil`（请求开始前已取消或超时），**不构造/不发送请求**，直接返回 `nil, transportError(op, 0, "", target, req.Model, "request canceled before send", err)`。
  3. **构造原生 HTTP 请求**：调用同包 T06 的 `httpReq, err := newHTTPRequest(ctx, target, req, false)`；若 `err != nil`，直接返回 `nil, err`（保留 T06 的 `KindValidation` 或 `KindUnsupported`）。
  4. **执行单次 HTTP 调用（不重试）**：
     - 调用 `httpResp, err := a.httpClient.Do(httpReq)`；
     - 若 `err != nil`：
       - 防御性清理：若自定义 `HTTPDoer` 违规同时返回了 `httpResp != nil && httpResp.Body != nil`，顺手 `_ = httpResp.Body.Close()`；
       - 返回 `nil, transportError(op, 0, "", target, req.Model, "http request failed", err)`。
     - 若 `httpResp == nil || httpResp.Body == nil`：
       - 返回 `nil, transportError(op, 0, "", target, req.Model, "http client returned nil response or body", nil)`。
     - 补充检查：若自定义测试桩 `HTTPDoer` 忽略了 `Do` 期间发生的取消，检查 `if err := ctx.Err(); err != nil`：立即 `_ = httpResp.Body.Close()` 并返回 `nil, transportError(op, 0, "", target, req.Model, "request canceled during send", err)`。
  5. **非 2xx 分支（流未能打开，当场读完并关闭 `Body`）**：
     - 若 `httpResp.StatusCode < http.StatusOK || httpResp.StatusCode >= http.StatusMultipleChoices`：
       - `rawBody, readErr := io.ReadAll(httpResp.Body)`
       - `_ = httpResp.Body.Close()`（**关键**：此时返回 `nil` Stream，外层不会调 `Stream.Close()`，必须在这里关闭 `Body`！）
       - 若 `readErr != nil`：
         - 若 `errors.Is(readErr, context.Canceled)` 或 `errors.Is(readErr, context.DeadlineExceeded)`，返回 `nil, transportError(op, httpResp.StatusCode, extractRequestID(httpResp.Header), target, req.Model, "request canceled while reading error body", readErr)`；
         - 若 `len(rawBody) == 0`，返回 `nil, responseError(aierr.KindHTTP, op, httpResp.StatusCode, extractRequestID(httpResp.Header), target, req.Model, "", fmt.Sprintf("upstream returned HTTP %d", httpResp.StatusCode), readErr)`；
       - 调用 T07 `_, httpErr := parseHTTPResponse(httpResp.StatusCode, httpResp.Header, rawBody, target, req.Model)`，返回 `nil, httpErr`。
  6. **2xx 分支（返回可关闭的 `singleResponseStream`）**：
     - 返回 `&singleResponseStream{statusCode: httpResp.StatusCode, headers: httpResp.Header, body: httpResp.Body, target: target, reqModel: req.Model}, nil`。

### 方法（4）：`singleResponseStream` 的四个 `chat.Stream` 方法
- **签名与实现规则**：
  1. `func (s *singleResponseStream) Next() bool`：
     - 本阶段为非流式完整 JSON 响应，尚无增量事件（事件结构留给 T11/T12），直接返回 `false`。
  2. `func (s *singleResponseStream) Event() chat.Event`：
     - 返回零值 `chat.Event{}`。
  3. `func (s *singleResponseStream) Result() (chat.Response, error)`（`const op = "openaichat.Stream.Result"`）：
     - 若 `s.done` 为 `true`：直接返回已缓存的 `s.resp, s.err`（支持重复读取结果，即使之后已调用 `Close()` 也能拿到之前算好的结果）。
     - 若 `s.closed` 为 `true`（未读 `Result` 就先关了流）：标记 `s.done = true`，设置 `s.err = transportError(op, s.statusCode, extractRequestID(s.headers), s.target, s.reqModel, "stream closed before reading response", nil)`，返回 `chat.Response{}, s.err`。
     - 标记 `s.done = true`，读取 `rawBody, err := io.ReadAll(s.body)`：
       - 若 `err != nil`：设置 `s.err = transportError(op, s.statusCode, extractRequestID(s.headers), s.target, s.reqModel, "failed to read response body", err)`，返回 `chat.Response{}, s.err`；
     - 调用 T07 `s.resp, s.err = parseHTTPResponse(s.statusCode, s.headers, rawBody, s.target, s.reqModel)`，返回 `s.resp, s.err`。
  4. `func (s *singleResponseStream) Close() error`：
     - 若 `s.closed` 为 `true` 或 `s.body == nil`：返回 `nil`（保证幂等关闭）。
     - 标记 `s.closed = true`，保存 `body := s.body; s.body = nil`，返回 `body.Close()`。

---

## 两个典型调用轨迹对照

### 轨迹 A：正常 200 调用（经 `api.Complete`）
1. `adapter := openaichat.NewAdapter(httpClient)`
2. `api.Complete(ctx, adapter, target, req)`：
   - `adapter.Stream` 发送一次 `POST /v1/chat/completions`（Body 含 `"stream": false`），收到 `200 OK`，返回 `&singleResponseStream`（此时 `httpResp.Body` 仍打开）；
   - `Complete` 执行 `stream.Result()` → `io.ReadAll` 读出 JSON → `parseHTTPResponse` 还原 `chat.Response`；
   - `Complete` 的 `defer` 执行 `stream.Close()` → 调用 `httpResp.Body.Close()` 释放连接；若 `Body.Close()` 报错且 `Result()` 成功，`Complete` 会把关闭错误返回给调用方。

### 轨迹 B：上游 429 限流或等待期间 `ctx` 取消
- **上游 429**：`adapter.Stream` 收到 `429`，立即读完错误 JSON、调 `httpResp.Body.Close()`，返回 `(nil, *aierr.Error{Kind: KindHTTP, StatusCode: 429, UpstreamCode: ..., RequestID: ...})`；`Complete` 看到 `err != nil` 直接返回该错误，**不会触发第二次 HTTP 重试**。
- **等待期间 `ctx` 取消**：`httpClient.Do` 因 `httpReq.Context()` 取消立即中断返回错，`adapter.Stream` 包装为 `KindTransport` 返回；调用方执行 `errors.Is(err, context.Canceled)` 为 `true`。

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 写出 `Adapter`、`NewAdapter`、`isNilHTTPClient`、`transportError` 与 `singleResponseStream` 的四个方法 | `var _ api.Chat = (*Adapter)(nil)` 与 `var _ chat.Stream = (*singleResponseStream)(nil)` 编译通过；`Result` 与 `Close` 均幂等 |
| 2 | 写出 `(*Adapter).Stream` 串联 `ctx` 检查、`newHTTPRequest`、`Do`、非 2xx 立即关 `Body` 与 2xx 返回 `singleResponseStream` | 非 2xx 与 2xx 路径下 `Body` 都 100% 被关闭且只关闭一次；已取消 `ctx` 零网络请求 |

## 验收场景

1. **端到端本地 HTTP 闭环**：配合 `httptest.NewServer`（或可控 `HTTPDoer`），服务端验证收到了预期方法、路径、请求头与 `"stream": false` 的请求 JSON，返回固定 JSON 后经 `api.Complete` 拿到 T07 约定的完整 `chat.Response`（含 `Message`、`Usage`、`FinishReason`、`RequestID`）。
2. **两阶段取消可识别**：① 请求开始前 `ctx` 已取消时不发出任何 HTTP 请求；② 等待响应头或读取慢响应 `Body` 期间取消 `ctx` 能中止等待；两类情况均返回 `aierr.KindTransport` 且 `errors.Is(err, context.Canceled)` / `DeadlineExceeded` 为 `true`，不会误判为成功。
3. **三类失败与 `Body` 关闭所有权**：① 非 2xx（如 401/502）返回 `KindHTTP`；② 2xx 非法 JSON 或未支持块返回 `KindDecode` / `KindUnsupported`；③ 2xx 读取 `Body` 失败返回 `KindTransport`；在所有成功与失败路径（含 `Body.Close()` 返回错误的场景）中，已取得的 `http.Response.Body` 均被关闭且不重复关闭。
4. **单次发送无隐式重试**：无论是网络错、500 还是 429，一次 `Stream` / `Complete` 调用只触发一次 `HTTPDoer.Do`。
5. **实例安全复用无串扰**：同一个 `*Adapter` 连续（及并发）执行不同模型、不同消息、不同 `target.Headers` 的请求，各次请求互不污染。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T09 | 在 `ai/config.go`、`ai/client.go`、`ai/builtins.go`、`ai/chat.go` 中装配默认与自定义协议 adapter，对外提供 `Client.Chat` / `Client.Stream`，跑通第一阶段里程碑 |
| T11 / T12 | 充实 `chat.Event` 字段，并在 `openaichat/stream.go` 增加 `stream: true` 的 SSE 增量流实现 |

## 理解核对（完成后审阅时交流）

1. 为什么收到 `401` / `502` 非 2xx 时要在 `Adapter.Stream` 里当场关闭 `httpResp.Body`，而收到 `200` 时却不能在 `Adapter.Stream` 里关，必须留给 `singleResponseStream.Close()`？
2. `NewAdapter(nil)` 为什么要创建 `&http.Client{}` 保存在 `Adapter` 字段里，而不是在每次 `Stream` 里临时 `new(http.Client)`，也不是直接用 `http.DefaultClient`？
3. 为什么 `singleResponseStream` 需要 `done` 和 `closed` 两个布尔状态？如果没有 `done`，连续调两次 `Result()` 会发生什么？
4. 为什么 `Adapter` 结构体里不能保存 `target`、`headers` 或 `ctx`？

完成标准是 `openaichat/adapter.go` 通过上述全部验收场景。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `b62ac32`（`feat(openaichat): 实现协议 Adapter 单次 HTTP 调用、取消传递与 Body 关闭生命周期`）。
- **涉及文件**：`ai/api/openaichat/adapter.go`。
- **验证证据**：
  1. 使用外部测试包 `package openaichat_test` 执行 `go test -v -race -coverprofile=... ./ai/api/openaichat`，`adapter.go` 全部 8 个函数/方法语句覆盖率均为 **100.0%**。
  2. 串联 `provider.Resolve`、`api.Complete`、`openaichat.NewAdapter` 与 `httptest.NewServer`，验证服务端收到 `POST /v1/chat/completions`、预期请求头与 `"stream": false` 原生 JSON，客户端完整还原 `ID`、`RequestID`、上游 `Model`、`Message` 与 `Usage`。
  3. 验证请求前取消零网络调用、等待响应头超时、读取错误体中断、以及测试桩忽略 `Do` 期间取消均返回 `aierr.KindTransport`，且 `errors.Is` 可识别 `context.Canceled` / `DeadlineExceeded`。
  4. 验证非 2xx 在 `Adapter.Stream` 内关闭 `Body` 1 次并返回 `KindHTTP`；2xx 在 `Stream` 与 `Result()` 期间保持 `Body` 打开（遵守 T05 契约），由 `Stream.Close()` 幂等关闭 1 次，且当 `Result()` 成功而 `Body.Close()` 失败时经 `api.Complete` 上浮关闭错误；2xx 非法 JSON、读取 `Body` 失败、空响应及先 `Close` 后 `Result` 均准确返回对应 `aierr.Kind`。
  5. 验证 429/502/传输错误不触发隐式重试，以及 12 个并发 goroutine 共用同一 `*Adapter` 在 `-race` 下零竞争、零串扰。
  6. 按用户要求删除临时单测 `ai/api/openaichat/adapter_test.go` 后，复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：本卡未装配顶层 `ai.Client`（T09），也未实现 `stream: true` 的 SSE 增量流（T11/T12）；理解核对问题保留待完成。下一项开发任务为 **T09：通过 ai.Client 完成统一调用**。
