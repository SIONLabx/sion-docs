<!-- T11：指导手写对话流事件结构与单消费者拉取流生命周期实现（ai/chat/event.go、ai/chat/stream.go、ai/api/chat.go），逐一说明每个结构体字段、状态位原因与方法步骤，不生成 Go 实现。 -->

# T11：约定调用方如何消费、结束和关闭对话流

状态：待开始。更新于 2026-12-06。前置任务：[T03：请求与完整结果](T03-request-response.md)（`5fae0a6`）、[T05：协议接口与 HTTP 契约](T05-protocol-http.md)（`04ddcb1`）、[T10：从字节流读出完整 SSE 帧](T10-sse-decoder.md)（`f16eb59`）。所属阶段：[第二阶段：流式文本与工具历史，T10—T15](02-stream-tools.md)。

T05 已经固定了协议接口 `api.Chat.Stream(ctx, target, req) (chat.Stream, error)` 以及 `chat.Stream` 的四个方法签名（`Next`、`Event`、`Result`、`Close`）。本卡在不改动这组公开方法签名的前提下，补齐两块核心能力：
1. 在 `ai/chat/event.go` 定义类型化的统一流事件 `chat.Event` 与 `chat.EventKind`（覆盖内容块开始、文本增量、用量快照更新、正常完成与失败）；
2. 在 `ai/chat/stream.go` 提供可复用的单消费者拉取流驱动器 `chat.NewStream(ctx, hooks)` 与哨兵错误 `chat.ErrStreamClosed`（同时在 `ai/api/chat.go` 补齐空接口/空流防御保护），把“逐事件消费、`Result` 自动排空与幂等缓存、提前 `Close` 停止产事件与释放资源、`context` 取消联动释放、以及 `Usage`/`Response` 快照隔离”一次性固化成可独立测试的公共契约。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

有了 T10 的 `sse.Decoder`，协议适配器（如 T12 的 `openaichat`、T24 的 `anthropic`、T36 的 `openairesponses`）已经能逐帧拿到原始 SSE 文本。但在把原生流暴露给应用或 Agent Runtime 之前，必须先定死 **调用方与 `chat.Stream` 之间的生命周期契约**：

1. **同一条流同时服务两种消费方式**：
   - 关注实时交互的调用方循环 `for stream.Next() { ev := stream.Event() ... }` 逐条拿增量，循环结束后调 `stream.Result()` 取汇总结果；
   - 只想要完整结果的调用方（包括 `api.Complete` / `Client.Chat`）**根本不调 `Next()`**，直接调 `stream.Result()`——此时 `Result()` 必须自己在当前调用内把剩余流读到结束并返回最终 `Response`；或者调用方读了一半 `Next()`（例如看到 `EventDone` 就 `break`）直接调 `Result()`，也必须拿到完整结果。
2. **四种结束状态必须严格可区分**：
   - **无事件的一次性响应流**（如 T08 非流式 JSON）：首次 `Next()` 直接返回 `false`，`Result()` 返回完整 `(resp, nil)`；
   - **正常完成的增量流**：依次产出内容与用量事件，以 `EventDone` 收尾，随后 `Next()` 返回 `false`，`Result()` 返回 `(resp, nil)`；
   - **中途读取/解析失败的流**：已读到的增量正常产出，失败点产出最后一条 `EventError` 后 `Next()` 返回 `false`，`Result()` 返回 `(partialResp, err)`（保留已拼出的部分回答与已知用量）；
   - **调用方在完成前主动提前 `Close()`**：底层资源立即释放，此后 `Next()` 立即返回 `false`（**绝不再产出任何排队中或新的事件**），随后调 `Result()` 返回部分结果与包含 `ErrStreamClosed` 的错误；而若流在 `Close()` 之前**已经结束**，常规的 `defer stream.Close()` **绝不能破坏** `Result()` 已缓存的成功或失败结果！
3. **用量事件是“当前请求最新快照”，绝不能重复记账或共享可变指针**：
   - `Event.Usage` 表示上游截至目前报告的**该次请求最新用量快照**（不是本次新增差值）；
   - 重复调用 `Result()` 必须幂等返回已冻结的结果拷贝，绝不能再次触发读取或把用量翻倍；调用方修改某次 `Event().Usage` 或 `Result()` 返回值中的指针/切片，也不能污染流内部缓存。
4. **单消费者同步拉取，无后台 goroutine 泄漏，且 `Close` 与 `context` 取消都能释放资源**：
   - 不起后台推送 goroutine，读取动作只在调用 `Next()` 或 `Result()` 时同步发生；
   - 消费者中途停止读取时，无论主动调用 `stream.Close()` 还是取消传入的 `ctx`，底层关闭钩子都通过 `sync.Once` 至多执行一次释放连接，且重复调用 `stream.Close()` 不报二次关闭错误。

---

## 先看全局：流生命周期状态机与调用树

```text
                        NewStream(ctx, StreamHooks{Step, Build, Close})
                                              │
                     ┌────────────────────────┴────────────────────────┐
                     ▼                                                 ▼
     方式 A：逐事件消费 (StreamChat)                     方式 B：直接取完整结果 (api.Complete)
     for stream.Next() {                                 resp, err := stream.Result()
         ev := stream.Event()                                  │
     }                                                         ├── 若尚未 finalized：循环执行 Step(discard)
     resp, err := stream.Result()                              │   直到底层完成 / 报错 / ctx 取消 / 已提前 Close
     defer stream.Close()                                      └── 调用一次 Build(cause) 冻结 (resp, err)，
                                                                   后续重复调 Result() 直接返回深拷贝快照！

状态流转（单消费者主路径 + sync.Once 资源释放）：
  [Active 未结束]
     ├── Next() ──► 待发队列 queue 非空？直接弹出队首到 curr 返回 true
     │              queue 为空？检查 ctx.Err() 后调用 Step(emit)：
     │                ├── Step 产出 0..N 条事件且 (done=false, err=nil) ──► 若 0 条则继续拉下一帧；非空则弹出队首返回 true
     │                ├── Step 返回 (done=true, nil) ──► 立即调一次 Build(nil) 冻结成功结果！继续把 queue 中剩余事件（含 EventDone）吐完后返回 false
     │                └── ctx.Err()!=nil 或 Step 返回 err!=nil ──► 立即调一次 Build(err) 冻结部分结果与最终 err，
     │                                                             自动补一条 Event{Kind: EventError, Err: s.err}（若 Step 未发），吐完后返回 false
     │
     ├── 完成前提前调 Close() ──► closed=true, 清空 queue 与 curr, 注销 ctx.AfterFunc, 执行一次 hooks.Close()
     │                            此后 Next() 立即返回 false；若再调 Result() 则调一次 Build(ErrStreamClosed) 返回部分结果与关闭错误
     │
     └── 完成后再调 Close()（如 defer stream.Close()）──► 已 finalized 的 (resp, err) 原封不动保留！首次 Close 返回底层关闭错，二次 Close 返回 nil
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **统一事件类型 `AssistantMessageEvent`**（`references/pi/packages/ai/src/types.ts:806-838`）：
  - 使用判别联合区分 `start`、`text_start`（带 `contentIndex`）、`text_delta`（带 `contentIndex`、`delta`）、`text_end`、`thinking_*`、`toolcall_*`、`done`（带 `reason` 与完整 `message`）、`error`（带 `reason` 与含错误信息的 `error: AssistantMessage`）。
  - 注意第 814 行的注释警告：Pi 在每个事件上挂了一个 `partial: AssistantMessage`，**它是整个流共享的同一个可变对象引用，而不是事件时刻的不可变快照**（`"partial is the shared live response-so-far helper, not an event-time snapshot"`）。
- **异步推流队列 `EventStream` / `AssistantMessageEventStream`**（`references/pi/packages/ai/src/utils/event-stream.ts:25-135`）：
  - 采用后台异步任务 `push(event)` + 消费者 `for await (const ev of stream)` + `result(): Promise<AssistantMessage>`（`finalResultPromise`）。
  - 当推入 `done` 或 `error` 事件时，`isComplete(event)` 为真，立即 `resolveFinalResult` 兑现 `finalResultPromise`，后续多次调用 `stream.result()` 天然拿到同一个已决议的结果，不会二次消费流。

### 2. DeepSeek Harness 的设计与实现
- **原子流分片 `StreamChunk` 与快照式 `usage`**（`references/deepseek-harness/packages/llm/llm/src/types.ts:465-483`）：
  - 分片联合为 `block-start`（`index`, `blockType`）、`text-delta`（`index`, `text`）、`reasoning-delta`、`tool-call-delta`、`block-end`、`usage`（`usage: TokenUsage`）与 `finish`（`reason`）。
  - 与 Pi 不同，Harness **不在每个分片上挂可变 `partial` 引用**，而是单独发出不可变的 `{ type: 'usage', usage }` 快照分片；在 `references/deepseek-harness/packages/llm/llm/src/assembler.ts:85-87` 中，`case 'usage': this._usage = chunk.usage` 直接覆盖最新快照，绝不把多次 usage 事件相加。
- **提前退出的资源释放与错误收口**（`references/deepseek-harness/packages/llm/llm/src/index.ts:1126-1152, 1183-1192`）：
  - 在 `adapterStream` 的 `try ... finally` 中（1147-1151 行），若消费者提前 `break` 退出迭代（`!completed`），`finally` 主动调用底层异步迭代器的 `iterator.return()` 关闭连接；
  - 若底层迭代抛错或 `AbortSignal` 取消，通过 `adapterFailureChunk`（1183-1192 行）归一化为最后一条失败终止分片后结束迭代；中断时的安全部分文本由 `BlockAssembler.interruptedBlocks()`（`assembler.ts:169-179`）组装。

### 3. sion-core 在 T11 的落地取舍
- **拉取式单消费者模型（对齐 Go `sql.Rows` / `bufio.Scanner` 习惯）**：不在 `chat.Stream` 内部强起后台 goroutine + channel，避免消费者提前退出时后台 goroutine 阻塞泄漏；同时利用单步待发队列 `queue []Event` 支持“单个原生帧触发多条统一事件”（例如首个 OpenAI chunk 同时产出 `content_start` + `text_delta`，或尾帧同时产出 `text_delta` + `usage`）。
- **不暴露共享可变 `partial` 指针**：借鉴 Harness 的值分片思路，`Event` 只携带本类事件自己的字段；`Usage` 快照与 `Result()` 返回的 `Response` 均做深拷贝隔离。
- **公共 `chat.NewStream` 驱动器复用**：把拉取推进、提前 `Close`、幂等 `Result` 与 `context.AfterFunc` 取消释放集中在 `ai/chat/stream.go`，让内置三大对话协议（`openaichat`、`anthropic`、`openairesponses`）和第三方自定义 `api.Chat` 适配器都能直接复用，无需各自重复手写易错的状态机。

---

## 文件清单与依赖边界

| 文件路径 | 包名 | 本卡职责 |
|---|---|---|
| [ai/chat/event.go](../../../sion-core/ai/chat/event.go) | `chat` | 定义 `EventKind` 枚举常量（5 种）与类型化结构体 `Event` |
| [ai/chat/stream.go](../../../sion-core/ai/chat/stream.go) | `chat` | 保持 `Stream` 四方法接口签名不变；新增 `ErrStreamClosed`、`StreamHooks`、`NewStream` 及内部单消费者驱动实现 `pullStream` 与快照深拷贝辅助函数 |
| [ai/api/chat.go](../../../sion-core/ai/api/chat.go) | `api` | 保持 `Chat` 与 `Complete` 签名不变，`Complete` 继续只调 `Result` + `defer Close`（不循环 `Next`），补齐 `c == nil` 与 `stream == nil` 防御保护 |

依赖边界：
- `ai/chat` **仅依赖标准库**（`context`、`errors`、`sync` 等）与 `github.com/SIONLabx/sion-core/ai/usage`，不导入 `ai/aierr`、`ai/provider` 或 `ai/api`。
- `ai/api` 依赖标准库、`ai/aierr`、`ai/chat` 与 `ai/provider`。

---

## 第一部分：`ai/chat/event.go` 的结构体与字段设计

### 1. `EventKind`（导出的事件种类枚举）
```go
// EventKind 表示对话流事件的具体种类。
type EventKind string

const (
	EventContentStart EventKind = "content_start" // 某个位置的内容块开始生成
	EventTextDelta    EventKind = "text_delta"    // 文本内容块收到一段新增文字
	EventUsage        EventKind = "usage"         // 收到本次请求的最新用量快照（非增量差值）
	EventDone         EventKind = "done"          // 流按协议成功完成
	EventError        EventKind = "error"         // 流在打开后读取、解析或取消失败
)
```

### 2. `Event`（导出的统一流事件结构体）
```go
type Event struct {
	Kind            EventKind
	ContentIndex    int
	ContentType     ContentType
	TextDelta       string
	Usage           *usage.Usage
	FinishReason    FinishReason
	RawFinishReason string
	Err             error
}
```
| 字段 | 类型 | 适用事件 | 为什么需要该字段与类型取舍 |
|---|---|---|---|
| `Kind` | `EventKind` | 全部有效事件 | 判别当前事件类别；流尚未 `Next()`、已读完或已 `Close()` 时，`Event()` 返回零值 `Event{}`（`Kind == ""`）。 |
| `ContentIndex` | `int` | `content_start`、`text_delta` | 标识当前增量对应最终 `Message.Content` 中的第几个内容块（从 `0` 开始），为后续文本与工具调用/推理块交错按序组装打好索引基础。 |
| `ContentType` | `ContentType` | `content_start` | 在块开始时指明块类型（当前为 `ContentText`，T14/T15/T28 扩展工具与思考块时无需改签名）。 |
| `TextDelta` | `string` | `text_delta` | 本次新增的原始文本片段（保留模型输出的首尾空格与换行，空串与非空串按值表达）。 |
| `Usage` | `*usage.Usage` | `usage` | 指针类型：仅在 `Kind == EventUsage` 时非 `nil`，承载截至目前该次请求的**最新完整已知快照**（内部计数字段继续沿用 T02 的 `*int64` 缺失语义）；驱动器对外返回深拷贝，防止调用方修改污染内部状态。 |
| `FinishReason` | `FinishReason` | `done` | 协议成功结束时的归一化完成原因（如 `FinishReasonStop`、`FinishReasonLength`）。 |
| `RawFinishReason` | `string` | `done` | 上游返回的原始完成原因字符串（如 `"stop"`、`"end_turn"`）。 |
| `Err` | `error` | `error` | 流中途终止时的具体错误（与随后调用 `Stream.Result()` 返回的 `error` 一致，方便事件循环直接感知失败原因）。 |

> 注：T15 将在本结构体上按同一模式平滑扩展工具增量字段（`ToolCallIndex`、`ToolCallID`、`ToolName`、`ArgumentsDelta`），不会破坏 T11 已有的任何字段。

---

## 第二部分：`ai/chat/stream.go` 的接口、钩子与内部状态设计

### 1. 公开接口 `Stream`（保持 T05 签名一字不改）与哨兵错误 `ErrStreamClosed`
```go
// ErrStreamClosed 表示调用方在流尚未自然结束前主动调用了 Close。
var ErrStreamClosed = errors.New("chat: stream closed before completion")

type Stream interface {
	Next() bool
	Event() Event
	Result() (Response, error)
	Close() error
}
```

### 2. 公开驱动配置 `StreamHooks`
```go
// StreamHooks 定义构造单消费者拉取式 Stream 所需的底层协议回调。
type StreamHooks struct {
	// Step 在待发事件队列为空且流尚未结束时被调用，用于推进一次底层读取（例如读一帧 SSE）。
	// Step 可通过 emit 推入 0、1 或多条 Event。
	// 返回 (false, nil) 表示流仍在进行；返回 (true, nil) 表示流已按协议正常到达终点；
	// 返回非 nil err 表示流中途失败。Step 为 nil 时表示无增量事件流（Next 直接返回 false，由 Result 直接调用 Build）。
	Step func(emit func(Event)) (done bool, err error)

	// Build 在流到达终点、中途失败或完成前被提前关闭时至多调用一次，用于生成最终或部分 Response。
	// cause 为 nil 表示正常完成；非 nil 表示终止原因（底层错误、ctx.Err() 或提前关闭时的 ErrStreamClosed）。
	// Build 可对 cause 做协议层错误包装（如包装为 *aierr.Error）；当 cause != nil 且 Build 返回 nil 错误时，驱动器兜底保留 cause。
	Build func(cause error) (Response, error)

	// Close 释放底层传输资源（如关闭 http.Response.Body），由驱动器通过 sync.Once 保证至多调用一次。
	Close func() error
}
```

### 3. 内部实现结构体 `pullStream`（逐字段说明）
```go
type pullStream struct {
	ctx        context.Context
	hooks      StreamHooks
	stopCancel func() bool
	closeOnce  func() error

	queue     []Event
	curr      Event
	stepDone  bool
	finalized bool
	closed    bool
	resp      Response
	err       error
}
```
| 字段 | 类型 | 为什么需要该字段 |
|---|---|---|
| `ctx` | `context.Context` | 保存创建流时的上下文（`nil` 归一化为 `context.Background()`），每次调用 `Step` 前检查 `ctx.Err()`，确保即使底层假 Reader 未感知 `ctx`，取消也能立即生效。 |
| `hooks` | `StreamHooks` | 保存适配器提供的 `Step`、`Build`、`Close` 回调。 |
| `stopCancel` | `func() bool` | 由 `context.AfterFunc(ctx, ...)` 返回的注销函数：当流在空闲未读期间遇到 `ctx` 取消时自动触发 `closeOnce()` 释放底层连接；而在 `Close()` 时立即调用 `stopCancel()` 解除挂载，避免长生命周期父 `ctx` 泄漏回调引用。 |
| `closeOnce` | `func() error` | 由 `sync.OnceValue` 包装 `hooks.Close`，**并发安全**地保证无论 `stream.Close()` 与 `ctx` 取消谁先发生（甚至并发发生），底层 `hooks.Close` 全局只执行一次，且其余流状态字段完全留在单消费者主线程无竞争访问。 |
| `queue` | `[]Event` | 暂存单次 `Step` 产出的多条待消费事件（例如同一帧同时发出 `content_start` 和 `text_delta`）。 |
| `curr` | `Event` | 最近一次 `Next() == true` 弹出的当前事件；未开始、已耗尽或已 `Close()` 时为零值 `Event{}`。 |
| `stepDone` | `bool` | 标记底层 `Step` 已经不再需要推进（正常到达终点、报错、或 `Step == nil`），但 `queue` 里可能还有最后几条待吐出的事件（如 `EventDone` 或 `EventError`）。 |
| `finalized` | `bool` | 标记 `hooks.Build` 已经执行并冻结了 `(resp, err)`；一旦为 `true`，后续任何 `Result()` 或 `defer stream.Close()` 都不会篡改或重算结果。 |
| `closed` | `bool` | 标记调用方是否已显式调用过 `stream.Close()`：首次调用返回 `closeOnce()` 的错误，二次及以后调用直接返回 `nil`；同时令后续 `Next()` 立即返回 `false`。 |
| `resp` / `err` | `Response` / `error` | 缓存唯一一次 `Build` 生成的最终或部分结果及错误，供 `Result()` 多次幂等读取。 |

---

## 第三部分：每个函数与方法的作用、签名与逐步实现

### 函数（1）：快照深拷贝辅助 `cloneUsage` 与 `cloneResponse`（`ai/chat/stream.go`）
- **签名**：
  ```go
  func cloneInt64Ptr(p *int64) *int64
  func cloneUsage(u *usage.Usage) *usage.Usage
  func cloneEvent(ev Event) Event
  func cloneResponse(r Response) Response
  ```
- **作用与步骤**：
  1. `cloneInt64Ptr`：若 `p == nil` 返回 `nil`，否则分配新 `int64` 拷贝 `*p` 返回。
  2. `cloneUsage`：若 `u == nil` 返回 `nil`；拷贝全部 7 个 `*int64` 字段与 `bytes.Clone(u.Raw)`。
  3. `cloneEvent`：若 `ev.Usage != nil`，将 `ev.Usage` 替换为 `cloneUsage(ev.Usage)` 后返回。
  4. `cloneResponse`：深拷贝 `r.Message`（含 `slices.Clone(r.Message.Content)`）、`cloneUsage(r.Usage)` 与 `slices.Clone(r.Diagnostics)`，确保多次 `Result()` 返回值互不共享底层指针或切片。

### 函数（2）：`NewStream` —— 构造单消费者流并挂载取消释放保护（`ai/chat/stream.go`）
- **签名**：`func NewStream(ctx context.Context, hooks StreamHooks) Stream`
- **逐步实现**：
  1. 若 `ctx == nil`，令 `ctx = context.Background()`。
  2. 用 `sync.OnceValue` 包装 `closeOnce`：若 `hooks.Close == nil` 返回 `nil`，否则执行一次 `hooks.Close()` 并缓存返回值。
  3. 若 `hooks.Close != nil`，注册 `stopCancel := context.AfterFunc(ctx, func() { _ = closeOnce() })`（当消费者停止读取且 `ctx` 被取消时，自动释放底层资源）。
  4. 返回 `&pullStream{ctx: ctx, hooks: hooks, stopCancel: stopCancel, closeOnce: closeOnce, stepDone: hooks.Step == nil}`。

### 方法（3）：`(*pullStream).finalize` —— 至多执行一次 `Build` 冻结结果（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) finalize(cause error)`
- **逐步实现**：
  1. 若 `s.finalized` 为 `true`，直接返回（严守“至多记账/构建一次”不变量）。
  2. `s.finalized = true`。
  3. 若 `s.hooks.Build != nil`：
     - 调用 `resp, err := s.hooks.Build(cause)`；
     - 若 `cause != nil && err == nil`，令 `err = cause`（防止错误丢失）；
     - 保存 `s.resp = cloneResponse(resp)`、`s.err = err`。
  4. 否则（`s.hooks.Build == nil`）：保存 `s.resp = Response{}`、`s.err = cause`。

### 方法（4）：`(*pullStream).Next` —— 推进读取并弹出下一条事件（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) Next() bool`
- **逐步实现**：
  1. 若 `s == nil || s.closed`：若 `s != nil` 清空 `s.curr = Event{}`；返回 `false`。
  2. 循环直到 `len(s.queue) > 0`：
     - 若 `s.stepDone` 为 `true`（底层已结束且队列已排空）：
       - 若 `!s.finalized`（例如 `Step == nil` 的无事件流首次调 `Next()`）：注意此时**不提前调 `finalize`**，留给 `Result()` 执行一次性读取（如 T08 场景下 `Next()` 返回 `false` 后调 `Close()` 仍能区分“尚未读 `Result()` 就提前关闭” vs 若 `Step != nil` 已跑完则在结束当下已 `finalize`）；
       - 清空 `s.curr = Event{}`，返回 `false`。
     - 检查 `if ctxErr := s.ctx.Err(); ctxErr != nil`：
       - `s.stepDone = true`；调用 `s.finalize(ctxErr)`；
       - 向 `s.queue` 追加 `Event{Kind: EventError, Err: s.err}`，跳出循环去吐出该错误事件！
     - 调用 `done, stepErr := s.hooks.Step(func(ev Event) { s.queue = append(s.queue, cloneEvent(ev)) })`：
       - 若 `s.closed`（防御 `Step` 内部重入关闭）：`s.queue = nil; s.curr = Event{}; return false`；
       - 若 `stepErr != nil`：
         - `s.stepDone = true`；调用 `s.finalize(stepErr)`；
         - 若 `len(s.queue) == 0 || s.queue[len(s.queue)-1].Kind != EventError`，向 `s.queue` 追加 `Event{Kind: EventError, Err: s.err}`（若最后一条已是 `EventError` 且 `Err == nil` 则补上 `s.err`）；
       - 否则若 `done` 为 `true`：
         - `s.stepDone = true`；立即调用 `s.finalize(nil)`（保证调用方收到 `EventDone` 后就算直接 `break` 并先调 `Close()` 再调 `Result()`，也能拿到完整成功结果！）；
         - 若 `s.err != nil`（`Build(nil)` 发现协议终态不合法）：补发一条 `Event{Kind: EventError, Err: s.err}`。
  3. 从 `s.queue` 弹出队首：`s.curr = s.queue[0]`，`s.queue = s.queue[1:]`，返回 `true`。

### 方法（5）：`(*pullStream).Event` —— 返回当前事件快照（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) Event() Event`
- **实现步骤**：若 `s == nil || s.closed` 返回 `Event{}`；否则返回 `cloneEvent(s.curr)`。

### 方法（6）：`(*pullStream).Result` —— 自动排空剩余流并幂等返回结果（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) Result() (Response, error)`
- **逐步实现**：
  1. 若 `s == nil`：返回 `Response{}, ErrStreamClosed`。
  2. 若 `s.finalized`：直接返回 `cloneResponse(s.resp), s.err`（幂等，零二次读取）。
  3. 若 `s.closed`（流尚未完成就被调用方提前 `Close()`）：
     - 调用 `s.finalize(ErrStreamClosed)`；
     - 返回 `cloneResponse(s.resp), s.err`。
  4. 清空未消费的待发事件：`s.queue = nil; s.curr = Event{}`。
  5. 当 `!s.stepDone` 时循环推进底层直至结束：
     - 若 `ctxErr := s.ctx.Err(); ctxErr != nil`：`s.stepDone = true; s.finalize(ctxErr); break`；
     - 调用 `done, stepErr := s.hooks.Step(func(Event) {})`（丢弃事件载荷，零队列分配）；
     - 若 `s.closed`：`s.stepDone = true; s.finalize(ErrStreamClosed); break`；
     - 若 `stepErr != nil`：`s.stepDone = true; s.finalize(stepErr); break`；
     - 若 `done`：`s.stepDone = true; s.finalize(nil); break`。
  6. 若循环后仍 `!s.finalized`（对应 `hooks.Step == nil` 的一次性无事件流）：调用 `s.finalize(s.ctx.Err())`。
  7. 返回 `cloneResponse(s.resp), s.err`。

### 方法（7）：`(*pullStream).Close` —— 停止后续事件并幂等释放底层资源（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) Close() error`
- **逐步实现**：
  1. 若 `s == nil`：返回 `nil`。
  2. 若 `s.stopCancel != nil`：调用 `s.stopCancel()` 并置 `s.stopCancel = nil`（立即从父 `ctx` 卸载 `AfterFunc`）。
  3. 若 `s.closed` 为 `true`：直接返回 `nil`（**重复 `Close` 不报二次关闭错误**）。
  4. 设 `s.closed = true`，清空 `s.queue = nil`、`s.curr = Event{}`（确保 `Close` 后 `Next()` 绝不再产生新事件，`Event()` 返回空事件）。
  5. 返回 `s.closeOnce()`（首次显式 `Close` 返回底层资源关闭结果）。

### 函数（8）：`api.Complete` 防御补强（`ai/api/chat.go`）
- 保持签名 `func Complete(ctx context.Context, c Chat, target provider.Target, req chat.Request) (resp chat.Response, err error)` 与主体逻辑完全不变（`c.Stream` → `defer stream.Close()` → `stream.Result()`，绝不调 `Next`）；
- 增加两条零侵入空指针保护：
  1. 若 `c == nil`：返回 `*aierr.Error{Kind: aierr.KindValidation, Op: "api.Complete", ProviderID: target.ProviderID, Model: req.Model, Operation: string(target.Operation), Message: "chat adapter must not be nil"}`；
  2. 若 `c.Stream` 返回 `err == nil && stream == nil`：返回 `*aierr.Error{Kind: aierr.KindTransport, Op: "api.Complete", ProviderID: target.ProviderID, Model: req.Model, Operation: string(target.Operation), Message: "chat adapter returned nil stream"}`。

---

## 四个典型调用时序与期望行为对照

### 时序 A：逐事件消费正常完成 + 看到 `EventDone` 提前 `break` + `defer Close`
1. `Step` 第 1 次发出 `content_start(0, text)` + `text_delta(0, "你好")`，返回 `(false, nil)`；
2. `Step` 第 2 次发出 `usage(Input=5, Output=2)` + `done(stop)`，返回 `(true, nil)`（此时内部立即执行 `Build(nil)` 冻结 `resp`）；
3. 调用方 `for stream.Next()` 读到 `EventDone` 后直接 `break`，先执行 `stream.Close()`，再调 `stream.Result()`：
   - 依然拿到完整的 `Response{Message: "你好", Usage: {5, 2}, FinishReason: "stop"}, nil`！

### 时序 B：无人调用 `Next()`，直接调用两次 `Result()`（如 `api.Complete`）
1. 打开流后直接调 `r1, err1 := stream.Result()`：自动循环跑完 `Step`，`Build` 只被调用 **1 次**；`Usage` 先收到快照 `10` 后收到快照 `15`，最终 `r1.Usage` 为 `15`（不是 `25`）；
2. 再次调用 `r2, err2 := stream.Result()`：`Step` 与 `Build` 均不再执行，返回相等但指针独立的 `r2`（修改 `*r1.Usage.TotalTokens = 999` 不影响 `r2`）。

### 时序 C：流读到一半失败，保留部分结果与错误
1. `Step` 第 1 次发出 `text_delta(0, "半截回答")`；
2. `Step` 第 2 次遇到连接断开返回 `errReset`；
3. `Next()` 产出 `Event{Kind: EventError, Err: wrappedErr}` 后下一次 `Next()` 返回 `false`；
4. `Result()` 返回 `Response{Message: "半截回答"}, wrappedErr`（`errors.Is(err, errReset) == true`）。

### 时序 D：消费者读了 1 条事件就停止读取（提前 `Close` 或 `ctx` 取消）
- **主动 `stream.Close()`**：队列里剩余未读事件立即清空，后续 `Next()` 返回 `false`；`Result()` 返回已累积的部分结果与 `errors.Is(err, chat.ErrStreamClosed) == true`；再调第 2 次 `stream.Close()` 返回 `nil`（即使首次底层关闭曾返回错误，二次关闭也不再报错）。
- **取消 `ctx`（`cancel()`）且暂未调 `Close()`**：`context.AfterFunc` 立即触发 `hooks.Close`（底层连接马上释放，阻塞在管道上的读取立即唤醒），随后再调 `stream.Close()` 不会二次执行底层关闭。

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 完成 `ai/chat/event.go` 的 `EventKind` / `Event`，以及 `ai/chat/stream.go` 的深拷贝辅助与 `NewStream` 状态机 | 用内存假 `Step` 验证四种结束状态、单步多事件排队、重复 `Result` 幂等与提前 `Close` 清队列 |
| 2 | 补齐 `context.AfterFunc` + `sync.OnceValue` 资源释放与 `ai/api/chat.go` 防御检查 | 开启 `-race` 验证并发 `cancel()` 与 `Close()` 无数据竞争且底层 `Close` 只执行 1 次 |

## 验收场景

1. **四种终态明确区分**：无事件一次性响应流、正常完成增量流、中途读取失败流（产出 `EventError` 并返回部分 `Response` + 错误）、以及完成前提前 `Close` 流（返回部分 `Response` + `ErrStreamClosed`）均可清晰区分。
2. **`Result` 自动排空与幂等不重复记账**：从未调用 `Next()` 或只调了一次 `Next()` 时，`Result()` 自行读到流结束并返回最终或部分结果；`Usage` 按最新快照覆盖而非累加；重复调用 `Result()` 不重复触发读取或记账，且返回快照深拷贝隔离。
3. **`Close` 幂等与停止产事件**：`Close()` 后 `Next()` 立即返回 `false`、`Event()` 返回零值，不再吐出任何剩余或新增事件；首次 `Close()` 返回底层关闭错误，重复 `Close()` 恒返回 `nil`；流正常完成后执行 `Close()` 不影响 `Result()` 结果。
4. **消费者停止读取时的 `Close` / `context` 资源释放**：消费者中途不再继续调用 `Next()` 时，无论调用 `Close()` 还是取消 `ctx`，底层资源关闭钩子都能被触发且在 `-race` 下至多执行一次；`api.Complete` 继续只调 `Result()` + `Close()`，不调用 `Next()`。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T12 | 在 `ai/api/openaichat/stream.go` 组合 T10 的 `sse.Decoder` 与本卡的 `chat.NewStream`，将 Chat Completions 的真实 SSE 流还原为增量事件、最终文本与 `Usage` 快照 |
| T15 | 在 `chat.Event` 上扩展工具参数增量字段，并在 `openaichat/stream.go` 中拼接多路工具调用参数 |

## 理解核对（完成后审阅时交流）

1. 为什么 `Event.Usage` 规定为“截至当前已知的整次请求快照”而不是“本次事件新增的 token 差值”？如果当成差值累加，在 OpenAI / Anthropic / 方舟流式响应下会出什么错？
2. 为什么当 `Step` 返回 `(true, nil)` 的那一刻就要立即执行 `finalize(nil)`，而不能等到下一次调用 `Next()` 返回 `false` 时才 `finalize`？
3. 为什么 `context.AfterFunc` 里只允许调用 `sync.Once` 包装的 `closeOnce()`，而绝不能在回调里直接写 `s.closed = true` 或修改 `s.queue`？
4. 为什么 `api.Complete` 只调用 `stream.Result()` 而不去写 `for stream.Next() {}` 循环？

完成标准是 `ai/chat` 与 `ai/api` 通过上述全部验收场景（含 `-race` 检查）。理解问题保留为学习核对，不预先标记掌握。
