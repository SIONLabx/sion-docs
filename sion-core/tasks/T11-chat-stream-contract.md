<!-- T11：指导手写对话流事件结构与单消费者拉取流生命周期实现（ai/chat/event.go、ai/chat/stream.go、ai/api/chat.go），逐一说明每个结构体字段、状态位原因与方法步骤，不生成 Go 实现。 -->

# T11：约定调用方如何消费、结束和关闭对话流

状态：功能验证已完成（`e8d8907`），理解核对待完成。更新于 2026-12-06。前置任务：[T03：请求与完整结果](T03-request-response.md)（`5fae0a6`）、[T05：协议接口与 HTTP 契约](T05-protocol-http.md)（`04ddcb1`）、[T10：从字节流读出完整 SSE 帧](T10-sse-decoder.md)（`f16eb59`）。所属阶段：[第二阶段：流式文本与工具历史，T10—T15](02-stream-tools.md)。

T05 已经固定了协议接口 `api.Chat.Stream(ctx, target, req) (chat.Stream, error)` 以及 `chat.Stream` 的四个方法签名（`Next`、`Event`、`Result`、`Close`）。本卡在不改动这组公开方法签名的前提下，补齐两块核心能力：
1. 在 `ai/chat/event.go` 定义类型化的统一流事件 `chat.Event` 与 `chat.EventKind`（覆盖内容块开始、文本增量、用量快照更新、正常完成与失败）；
2. 在 `ai/chat/stream.go` 提供纯同步、无后台 goroutine 的单消费者拉取流驱动器 `chat.NewStream(ctx, hooks)` 与哨兵错误 `chat.ErrStreamClosed`（同时在 `ai/api/chat.go` 补齐空接口/空流防御保护），把“逐事件消费、`Result` 自动排空与幂等缓存、提前 `Close` 停止产事件与释放资源、`context` 传递取消、以及 `Usage`/`Response` 快照隔离”一次性固化成可独立测试的公共契约。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

有了 T10 的 `sse.Decoder`，协议适配器（如 T12 的 `openaichat`、T24 的 `anthropic`、T36 的 `openairesponses`）已经能逐帧拿到原始 SSE 文本。但在把原生流暴露给应用或 Agent Runtime 之前，必须先定死 **调用方与 `chat.Stream` 之间的生命周期契约**：

1. **同一条流同时服务两种消费方式，且行为与网络分片无关**：
   - 关注实时交互的调用方循环 `for stream.Next() { ev := stream.Event() ... }` 逐条拿增量，循环结束后调 `stream.Result()` 取汇总结果；
   - 只想要完整结果的调用方（包括 `api.Complete` / `Client.Chat`）**根本不调 `Next()`**，直接调 `stream.Result()`——此时 `Result()` 必须自己在当前调用内把剩余流读到结束并返回最终 `Response`；无论底层是一次 `Step` 吐出全部事件还是分十次 `Step` 到达，消费侧观察到的终态与提前关闭行为必须完全一致，且调完 `Result()` 后再调 `Next()` 恒为 `false`。
2. **四种结束状态必须严格可区分，且 `EventDone` 与 `EventError` 严格互斥**：
   - **无事件的一次性响应流**（如 T08 非流式 JSON）：首次 `Next()` 直接返回 `false`，`Result()` 返回完整 `(resp, nil)`；
   - **正常完成的增量流**：依次产出内容与用量事件，以唯一终态事件 `EventDone` 收尾，随后 `Next()` 返回 `false`，`Result()` 返回 `(resp, nil)`（即使调用方读到 `EventDone` 立即 `break` 并先调 `Close()` 再调 `Result()`，也照样拿到该成功结果）；
   - **中途读取/解析失败的流**：已读到的增量正常产出，失败点产出唯一终态事件 `EventError`（绝不与 `EventDone` 共存）后 `Next()` 返回 `false`，`Result()` 返回 `(partialResp, err)`；
   - **调用方在消费完终点前主动提前 `Close()`**：底层资源同步释放，待发队列立即清空，此后 `Next()` 立即返回 `false`（**绝不再产出任何排队中或新的事件**）；随后调 `Result()` 返回已累积的部分结果与包含 `ErrStreamClosed` 的错误。
3. **用量事件是“当前请求最新快照”，绝不能重复记账或共享可变指针**：
   - `Event.Usage` 表示上游截至目前报告的**该次请求最新用量快照**（不是本次新增差值）；
   - 重复调用 `Result()` 必须幂等返回已冻结的结果拷贝，绝不能再次触发读取或把用量翻倍；调用方修改某次 `Event().Usage` 或 `Result()` 返回值中的指针/切片，也不能污染流内部缓存。
4. **纯单线程同步拉取，无后台 goroutine 竞态，通过创建流时的 `context` 与 `Close` 释放资源**：
   - 不起后台推送 goroutine，也不用 `context.AfterFunc` 在异步 goroutine 中并发调 `Close`（避免与正在执行的 `Step` 发生数据竞争，或把 `Body.Read` 的 `context.Canceled` 掩盖成 `"read on closed body"`）；
   - 创建流时通过派生 `streamCtx, cancel := context.WithCancel(ctx)` 绑定底层请求/读取器：父 `ctx` 取消会同步关闭 `streamCtx.Done()` 中断底层传输，显式调用 `stream.Close()` 则同步执行 `cancel()` 与底层关闭钩子，且重复调用 `stream.Close()` 不报二次关闭错误。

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
     }                                                         ├── 清空未读队列 queue 与 curr
     resp, err := stream.Result()                              ├── 若尚未 finalized：循环执行 Step(discard)
     defer stream.Close()                                      │   直到底层完成 / 报错 / ctx 取消 / 已提前 Close
                                                               └── 调用一次 finalize(cause) -> Build(cause) 冻结结果，
                                                                   后续重复调 Result() 直接返回深拷贝快照（Next() 恒为 false）

Next() 单消费者拉取与延迟终态冻结（严格保证分片无关性）：
  1. 若 closed == true ──► curr = Event{}, 返回 false
  2. 当 queue 为空且 !stepDone 时循环拉取：
       ├── ctx.Err() != nil ──► stepDone=true, stepErr=ctx.Err(), 推入占位 EventError 后跳出
       └── 调用 Step(emit)：
             ├── Step 返回 err != nil（或发出了 EventError）──► stepDone=true, stepErr=err, 剔除误发的 EventDone, 推入占位 EventError
             ├── Step 返回 (done=true, nil) ──► stepDone=true（注意：若 queue 非空，暂不 finalize，等最后一条事件弹出时再 finalize！）
             └── Step 返回 (done=false, nil) ──► 若 queue 仍为空（如心跳/纯元数据帧），继续循环拉下一帧
  3. 若 queue 为空（此时必有 stepDone == true）：
       ├── 若 Step != nil 且 !finalized（如尾帧 0 事件结束）：执行 finalize(stepErr)；若 Build 报错则吐出一条 EventError，否则返回 false
       └── 否则（已 finalized 或 Step == nil 的无事件流）：curr = Event{}, 返回 false
  4. 弹出队首 ev := queue[0]；若弹出后 len(queue) == 0 && stepDone && !finalized（消费者正式抵达流最后一条事件！）：
       └── 立即执行 finalize(stepErr)：
             ├── 若 s.err != nil：若 ev.Kind == EventDone 则原地替换为 EventError{Err: s.err}；若 ev.Kind == EventError 则回填 ev.Err = s.err；
             │                   若 ev 是普通增量（Build(nil) 报错），保留本次增量并向 queue 追补一条 EventError{Err: s.err}
             └── 若 s.err == nil：finalized 已锁定为 true（调用方看到 EventDone 后立刻 break + Close() + Result() 也能拿到完整成功结果！）
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **统一事件类型 `AssistantMessageEvent`**（`references/pi/packages/ai/src/types.ts:806-838`）：
  - 使用判别联合区分 `start`、`text_start`（带 `contentIndex`）、`text_delta`（带 `contentIndex`、`delta`）、`text_end`、`thinking_*`、`toolcall_*`、`done`（带 `reason` 与完整 `message`）、`error`（带 `reason` 与含错误信息的 `error: AssistantMessage`），并明确约束 `done` 与 `error` 互斥收尾。
  - 注意第 814 行的注释警告：Pi 在每个事件上挂了一个 `partial: AssistantMessage`，**它是整个流共享的同一个可变对象引用，而不是事件时刻的不可变快照**（`"partial is the shared live response-so-far helper, not an event-time snapshot"`）。
- **异步推流队列 `EventStream` / `AssistantMessageEventStream`**（`references/pi/packages/ai/src/utils/event-stream.ts:25-135`）：
  - 采用后台异步任务 `push(event)` + 消费者 `for await (const ev of stream)` + `result(): Promise<AssistantMessage>`（`finalResultPromise`）。

### 2. DeepSeek Harness 的设计与实现
- **原子流分片 `StreamChunk` 与快照式 `usage`**（`references/deepseek-harness/packages/llm/llm/src/types.ts:465-483`）：
  - 分片联合为 `block-start`（`index`, `blockType`）、`text-delta`（`index`, `text`）、`reasoning-delta`、`tool-call-delta`、`block-end`、`usage`（`usage: TokenUsage`）与 `finish`（`reason`）。
  - 与 Pi 不同，Harness **不在每个分片上挂可变 `partial` 引用**，而是单独发出不可变的 `{ type: 'usage', usage }` 快照分片；在 `references/deepseek-harness/packages/llm/llm/src/assembler.ts:85-87` 中，`case 'usage': this._usage = chunk.usage` 直接覆盖最新快照，绝不把多次 usage 事件相加。
- **消费者提前退出的取消传播与错误收口**（`references/deepseek-harness/packages/llm/llm-deepseek/src/adapter.ts:65-89`、`packages/llm/llm/src/index.ts:1126-1152, 1183-1192`）：
  - 在 `adapter.ts:65-66` 中，适配器派生 `consumer = new AbortController()` 并与调用方传入的 `options.signal` 合成为统一的 `signal = AbortSignal.any([consumer.signal, options.signal])`：调用方取消 `options.signal` 会直接中断底层 `fetch`，消费者提前退出迭代时 `finally { consumer.abort() }` 也会立即中断底层连接；
  - 若底层迭代抛错或 `AbortSignal` 取消，通过 `adapterFailureChunk`（`index.ts:1183-1192`）归一化为单条失败终止分片后结束迭代。

### 3. sion-core 在 T11 的落地取舍
- **纯同步单消费者拉取模型（对齐 Go `sql.Rows` / `bufio.Scanner` 习惯）**：不在 `chat.Stream` 内起任何后台 goroutine（也不使用异步 `context.AfterFunc` 并发关流），所有状态字段在单消费者调用链上确定性演进，零锁零竞态。取消传递与 Harness `AbortSignal.any` 同构：由流创建方用 `streamCtx, cancel := context.WithCancel(ctx)` 绑定底层请求/读取器，并在 `StreamHooks.Close` 中调用 `cancel()` + 关闭底层连接。
- **不暴露共享可变 `partial` 指针**：借鉴 Harness 的值分片思路，`Event` 只携带本类事件自己的字段；`Usage` 快照与 `Result()` 返回的 `Response` 均做深拷贝隔离。
- **解耦 `stepDone` 与 `finalized` 保证严格分片无关性**：只有消费者真正读到流终点（或调用 `Result()`）时才锁定 `finalized`，确保“未读完提前 `Close()`”无论底层分几帧都一致报 `ErrStreamClosed`。

---

## 文件清单与依赖边界

| 文件路径 | 包名 | 本卡职责 |
|---|---|---|
| [ai/chat/event.go](../../../sion-core/ai/chat/event.go) | `chat` | 定义 `EventKind` 枚举常量（5 种）与类型化结构体 `Event` |
| [ai/chat/stream.go](../../../sion-core/ai/chat/stream.go) | `chat` | 保持 `Stream` 四方法接口签名不变；新增 `ErrStreamClosed`、`StreamHooks`、`NewStream` 及内部单消费者驱动实现 `pullStream` 与快照深拷贝辅助函数 |
| [ai/api/chat.go](../../../sion-core/ai/api/chat.go) | `api` | 保持 `Chat` 与 `Complete` 签名不变，`Complete` 继续只调 `Result` + `defer Close`（不循环 `Next`），补齐 `c == nil` 与 `stream == nil` 防御保护 |

依赖边界：
- `ai/chat` **仅依赖标准库**（`bytes`、`context`、`errors`、`slices`）与 `github.com/SIONLabx/sion-core/ai/usage`，不导入 `ai/aierr`、`ai/provider` 或 `ai/api`。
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
	EventDone         EventKind = "done"          // 流按协议成功完成（与 error 互斥，必为最后一条事件）
	EventError        EventKind = "error"         // 流在打开后读取、解析或取消失败（与 done 互斥，必为最后一条事件）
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
| `Kind` | `EventKind` | 全部有效事件 | 判别当前事件类别；流尚未 `Next()`、已读完、已调过 `Result()` 或已 `Close()` 时，`Event()` 返回零值 `Event{}`（`Kind == ""`）。 |
| `ContentIndex` | `int` | `content_start`、`text_delta` | 标识当前增量对应最终 `Message.Content` 中的第几个内容块（从 `0` 开始），为后续文本与工具调用/推理块交错按序组装打好索引基础。 |
| `ContentType` | `ContentType` | `content_start` | 在块开始时指明块类型（当前为 `ContentText`，T14/T15/T28 扩展工具与思考块时无需改签名）。 |
| `TextDelta` | `string` | `text_delta` | 本次新增的原始文本片段（保留模型输出的首尾空格与换行；是否过滤空串由具体协议 adapter 根据协议语义决定，驱动器原样转发）。 |
| `Usage` | `*usage.Usage` | `usage` | 指针类型：仅在 `Kind == EventUsage` 时非 `nil`，承载截至目前该次请求的**最新完整已知快照**（内部计数字段继续沿用 T02 的 `*int64` 缺失语义）；驱动器对外返回深拷贝，防止调用方修改污染内部状态。 |
| `FinishReason` | `FinishReason` | `done` | 协议成功结束时的归一化完成原因（如 `FinishReasonStop`、`FinishReasonLength`）。 |
| `RawFinishReason` | `string` | `done` | 上游返回的原始完成原因字符串（如 `"stop"`、`"end_turn"`）。 |
| `Err` | `error` | `error` | 流中途终止时的具体错误（与随后调用 `Stream.Result()` 返回的 `error` 完全一致，方便事件循环直接感知失败原因）。 |

> 注：T15 将在本结构体上按同一模式平滑扩展工具增量字段（`ToolCallIndex`、`ToolCallID`、`ToolName`、`ArgumentsDelta`），不会破坏 T11 已有的任何字段。

---

## 第二部分：`ai/chat/stream.go` 的接口、钩子与内部状态设计

### 1. 公开接口 `Stream`（保持 T05 签名一字不改）与哨兵错误 `ErrStreamClosed`
```go
// ErrStreamClosed 表示调用方在流尚未被消费到终点前主动调用了 Close。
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

	// Build 在消费者抵达流终点、遇到错误、直接调用 Result 排空、或在完成前提前调用 Close 时至多调用一次，
	// 用于生成最终或部分 Response。
	// cause 为 nil 表示正常完成；非 nil 表示终止原因（底层错误、ctx.Err() 或提前关闭时的 ErrStreamClosed）。
	// Build 可对 cause 做协议层错误包装（如包装为 *aierr.Error）；当 cause != nil 且 Build 返回 nil 错误时，驱动器兜底保留 cause。
	Build func(cause error) (Response, error)

	// Close 同步释放底层传输资源（如调用子 context 的 cancel 并关闭 http.Response.Body），至多在首次 stream.Close() 时执行一次。
	Close func() error
}
```

### 3. 内部实现结构体 `pullStream`（逐字段说明）
```go
type pullStream struct {
	ctx       context.Context
	hooks     StreamHooks
	queue     []Event
	curr      Event
	stepDone  bool
	stepErr   error
	finalized bool
	closed    bool
	resp      Response
	err       error
}
```
| 字段 | 类型 | 为什么需要该字段 |
|---|---|---|
| `ctx` | `context.Context` | 保存创建流时的上下文（`nil` 归一化为 `context.Background()`），每次调用 `Step` 前检查 `ctx.Err()`，确保即使底层内存假 Reader 未感知 `ctx`，取消也能在拉取时立即生效。 |
| `hooks` | `StreamHooks` | 保存适配器提供的 `Step`、`Build`、`Close` 回调。 |
| `queue` | `[]Event` | 暂存单次 `Step` 产出的多条待消费事件（例如同一帧同时发出 `content_start`、`text_delta`、`usage`、`done`）。 |
| `curr` | `Event` | 最近一次 `Next() == true` 弹出的当前事件；未开始、已耗尽、已调过 `Result()` 或已 `Close()` 时为零值 `Event{}`。 |
| `stepDone` | `bool` | 标记底层 `Step` 已不再需要推进（已正常到达终点、已报错、或 `Step == nil`），但 `queue` 里可能还有尚未被消费者 `Next()` 读完的事件。 |
| `stepErr` | `error` | 暂存 `Step` 或 `ctx.Err()` 产生的底层失败原因，等队列最后一条事件（`EventError`）被弹出或 `Result()` 被调用时交给 `finalize(stepErr)` 统一包装。 |
| `finalized` | `bool` | 标记**消费者侧**已真正抵达流终点并执行了唯一一次 `hooks.Build` 冻结 `(resp, err)`。与 `stepDone` 解耦后，哪怕单次 `Step` 吐出了整条流的全部事件，只要消费者还没读到最后一条事件就提前调 `Close()`，`finalized` 仍为 `false`，`Result()` 严格一致返回 `ErrStreamClosed`。 |
| `closed` | `bool` | 标记调用方是否已调用过 `stream.Close()`：首次调用同步执行一次 `hooks.Close()` 并返回其错误，二次及以后调用直接返回 `nil`；同时令后续 `Next()` 立即返回 `false`。 |
| `resp` / `err` | `Response` / `error` | 缓存唯一一次 `Build` 生成的最终或部分结果及错误，供 `Result()` 多次幂等读取。 |

---

## 第三部分：每个函数与方法的作用、签名与逐步实现

### 函数（1）：快照深拷贝与队列清理辅助（`ai/chat/stream.go`）
- **签名**：
  ```go
  func cloneInt64Ptr(p *int64) *int64
  func cloneUsage(u *usage.Usage) *usage.Usage
  func cloneEvent(ev Event) Event
  func cloneResponse(r Response) Response
  func stripDoneEvents(q []Event) []Event
  ```
- **作用与步骤**：
  1. `cloneInt64Ptr`：若 `p == nil` 返回 `nil`，否则分配新 `int64` 拷贝 `*p` 返回。
  2. `cloneUsage`：若 `u == nil` 返回 `nil`；拷贝全部 7 个 `*int64` 字段与 `bytes.Clone(u.Raw)`。
  3. `cloneEvent`：若 `ev.Usage != nil`，将 `ev.Usage` 替换为 `cloneUsage(ev.Usage)` 后返回。
  4. `cloneResponse`：深拷贝 `r.Message`（含 `slices.Clone(r.Message.Content)`）、`cloneUsage(r.Usage)` 与 `slices.Clone(r.Diagnostics)`，确保多次 `Result()` 返回值互不共享底层指针或切片。
  5. `stripDoneEvents`：原地过滤掉切片中 `Kind == EventDone` 的元素，确保错误路径上绝不残留 `EventDone`。

### 函数（2）：`NewStream` —— 构造纯同步单消费者流（`ai/chat/stream.go`）
- **签名**：`func NewStream(ctx context.Context, hooks StreamHooks) Stream`
- **实现步骤**：
  1. 若 `ctx == nil`，令 `ctx = context.Background()`。
  2. 返回 `&pullStream{ctx: ctx, hooks: hooks, stepDone: hooks.Step == nil}`。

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

### 方法（4）：`(*pullStream).recordFailure` —— 统一登记底层失败并排队 `EventError`（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) recordFailure(err error)`
- **实现步骤**：
  1. `s.stepDone = true`，`s.stepErr = err`。
  2. 调用 `s.queue = stripDoneEvents(s.queue)` 剔除任何误发的 `EventDone`。
  3. 若 `len(s.queue) == 0 || s.queue[len(s.queue)-1].Kind != EventError`，追加占位 `Event{Kind: EventError, Err: err}`（最终弹出时会将 `Err` 同步为 `Build` 包装后的 `s.err`）。

### 方法（5）：`(*pullStream).Next` —— 推进读取、弹出事件并在终点精确冻结（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) Next() bool`
- **逐步实现**：
  1. 若 `s == nil || s.closed`：若 `s != nil` 清空 `s.curr = Event{}`；返回 `false`。
  2. 当 `len(s.queue) == 0 && !s.stepDone` 时循环拉取：
     - 若 `ctxErr := s.ctx.Err(); ctxErr != nil`：调用 `s.recordFailure(ctxErr)`，跳出循环；
     - 调用 `done, stepErr := s.hooks.Step(func(ev Event) { s.queue = append(s.queue, cloneEvent(ev)) })`；
     - 若 `s.closed`（防御 `Step` 内重入关闭）：`s.queue = nil; s.curr = Event{}; return false`；
     - 若 `stepErr == nil` 但本次 `s.queue` 中出现了 `Kind == EventError` 且 `ev.Err != nil`：将 `stepErr` 设为该 `ev.Err`；
     - 若 `stepErr != nil`：调用 `s.recordFailure(stepErr)`；
     - 否则若 `done`：设 `s.stepDone = true`。
  3. 若 `len(s.queue) == 0`（此时必有 `s.stepDone == true`）：
     - 若 `s.hooks.Step != nil && !s.finalized`（例如最后一轮 `Step` 返回 `(true, nil)` 且未产出事件）：
       - 调用 `s.finalize(s.stepErr)`；
       - 若 `s.err != nil`（`Build(nil)` 校验终态失败）：`s.curr = Event{Kind: EventError, Err: s.err}`，返回 `true`；
     - 清空 `s.curr = Event{}`，返回 `false`。
  4. 弹出队首事件：`ev := s.queue[0]`，`s.queue = s.queue[1:]`。
  5. **终点事件冻结检查**：若弹出后 `(len(s.queue) == 0 && s.stepDone) || ev.Kind == EventDone || ev.Kind == EventError`：
     - 若 `ev.Kind == EventDone || ev.Kind == EventError`：强制截断后续多余事件 `s.queue = nil; s.stepDone = true`（严守终态事件必为流最后一条事件）；
     - 若 `!s.finalized`：调用 `s.finalize(s.stepErr)`；
     - 若 `s.err != nil`：
       - 若 `ev.Kind == EventDone`：原地替换为 `ev = Event{Kind: EventError, Err: s.err}`（绝不发出假 `EventDone`）；
       - 否则若 `ev.Kind == EventError`：令 `ev.Err = s.err`（确保与 `Result()` 返回的错误对象完全一致）；
       - 否则（`ev` 是普通增量，但 `Build(nil)` 终态校验报错）：保留本次 `ev` 正常返回，同时向 `s.queue` 追补一条 `Event{Kind: EventError, Err: s.err}` 供下一次 `Next()` 吐出！
  6. `s.curr = ev`，返回 `true`。

### 方法（6）：`(*pullStream).Event` —— 返回当前事件快照（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) Event() Event`
- **实现步骤**：若 `s == nil || s.closed` 返回 `Event{}`；否则返回 `cloneEvent(s.curr)`。

### 方法（7）：`(*pullStream).Result` —— 自动排空剩余流、清空游标并幂等返回结果（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) Result() (Response, error)`
- **逐步实现**：
  1. 若 `s == nil`：返回 `Response{}, ErrStreamClosed`。
  2. 一律清空未消费的队列与当前事件游标：`s.queue = nil; s.curr = Event{}`（确保 `Result()` 返回后调 `Next()` 恒为 `false`、`Event()` 恒为零值）。
  3. 若 `s.finalized`：直接返回 `cloneResponse(s.resp), s.err`（幂等，零二次读取）。
  4. 若 `s.closed`（流尚未到达终点就被调用方提前 `Close()`）：
     - 调用 `s.finalize(ErrStreamClosed)`；
     - 返回 `cloneResponse(s.resp), s.err`。
  5. 当 `!s.stepDone` 时循环推进底层直至结束：
     - 若 `ctxErr := s.ctx.Err(); ctxErr != nil`：`s.stepDone = true; s.stepErr = ctxErr; break`；
     - 调用 `done, stepErr := s.hooks.Step(func(Event) {})`（丢弃事件载荷，零队列分配）；
     - 若 `s.closed`：`s.stepDone = true; s.finalize(ErrStreamClosed); return cloneResponse(s.resp), s.err`；
     - 若 `stepErr != nil`：`s.stepDone = true; s.stepErr = stepErr; break`；
     - 若 `done`：`s.stepDone = true; break`。
  6. 若仍 `!s.finalized`：
     - `cause := s.stepErr`；若 `cause == nil` 令 `cause = s.ctx.Err()`（覆盖 `hooks.Step == nil` 且 `ctx` 已取消的场景）；
     - 调用 `s.finalize(cause)`。
  7. 返回 `cloneResponse(s.resp), s.err`。

### 方法（8）：`(*pullStream).Close` —— 停止后续事件并幂等释放底层资源（`ai/chat/stream.go`）
- **签名**：`func (s *pullStream) Close() error`
- **逐步实现**：
  1. 若 `s == nil || s.closed`：返回 `nil`（**重复 `Close` 不报二次关闭错误**）。
  2. 设 `s.closed = true`，清空 `s.queue = nil`、`s.curr = Event{}`（确保 `Close` 后 `Next()` 立即返回 `false`，`Event()` 返回空事件）。
  3. 若 `s.hooks.Close != nil`：返回 `s.hooks.Close()`；否则返回 `nil`。

### 函数（9）：`api.Complete` 防御补强（`ai/api/chat.go`）
- 保持签名 `func Complete(ctx context.Context, c Chat, target provider.Target, req chat.Request) (resp chat.Response, err error)` 与主体逻辑完全不变（`c.Stream` → `defer stream.Close()` → `stream.Result()`，绝不调 `Next`）；
- 计算操作名辅助 `opName := string(target.Operation); if opName == "" { opName = string(provider.OperationChat) }`，补齐两条空指针保护：
  1. 若 `c == nil`：返回 `*aierr.Error{Kind: aierr.KindValidation, Op: "api.Complete", ProviderID: target.ProviderID, Model: req.Model, Operation: opName, Message: "chat adapter must not be nil"}`；
  2. 若 `c.Stream` 返回 `err == nil && stream == nil`：返回 `*aierr.Error{Kind: aierr.KindTransport, Op: "api.Complete", ProviderID: target.ProviderID, Model: req.Model, Operation: opName, Message: "chat adapter returned nil stream"}`。

---

## 四个典型调用时序与期望行为对照

### 时序 A：分片无关的终点冻结与提前 `Close`
- 设底层只有 **1 次 `Step`** 就同时发出了 `[content_start, text_delta("你好"), done(stop)]` 并返回 `(true, nil)`：
  - **分支 A1（未读完提前 `Close`）**：调用方只调了 1 次 `Next()`（拿到 `content_start`），立刻调 `stream.Close()`，再调 `stream.Result()` → 因尚未读到 `done`，`finalized` 仍为 `false`，返回部分结果与 `ErrStreamClosed`（与分 3 次 `Step` 到达时的行为 100% 一致！）；
  - **分支 A2（读到 `EventDone` 立即 `break`）**：调用方 `Next()` 读到第 3 条 `EventDone` 时，`finalize(nil)` 当场完成；调用方直接 `break`、调 `stream.Close()`、再调 `stream.Result()` → 拿到完整 `Response{Message: "你好", FinishReason: "stop"}, nil`！

### 时序 B：无人调用 `Next()` 或读半截后调用 `Result()`
1. 直接调 `r1, err1 := stream.Result()`：自动循环跑完 `Step`，`Build` 只执行 **1 次**；`Usage` 先收到快照 `10` 后收到快照 `15`，最终 `r1.Usage` 为 `15`（不是 `25`）；
2. 调完 `Result()` 后再调 `stream.Next()` 恒返回 `false`、`stream.Event()` 恒为空；
3. 再次调用 `r2, err2 := stream.Result()`：`Step` 与 `Build` 均不再执行，返回相等但指针独立的 `r2`（修改 `*r1.Usage.TotalTokens = 999` 不影响 `r2`）。

### 时序 C：流中途失败，或 `Build(nil)` 终态校验失败
- 中途连接断开：`Next()` 在吐完已有增量后吐出唯一终态 `Event{Kind: EventError, Err: wrappedErr}`，下一次 `Next()` 返回 `false`，`Result()` 返回部分 `Response` 与同一个 `wrappedErr`。
- `Step` 发出了 `EventDone` 但 `Build(nil)` 发现协议终态不合法返回 `decodeErr`：待弹出的 `EventDone` 被原地替换为 `Event{Kind: EventError, Err: decodeErr}`，绝不先后发出 `EventDone` 和 `EventError`。

### 时序 D：消费者中途不继续读取时通过 `Close` 或 `context` 释放资源
- 创建流时用 `streamCtx, cancel := context.WithCancel(ctx)` 绑定底层连接/读取器，并将 `cancel()` 与连接关闭放入 `hooks.Close`：
  - 消费者停止调用 `Next()` 并调用 `stream.Close()` → `hooks.Close` 同步执行一次关闭连接并取消 `streamCtx`，重复 `Close()` 返回 `nil`；
  - 消费者停止调用 `Next()` 并取消父 `ctx`（`parentCancel()`） → `streamCtx.Done()` 在 `parentCancel()` 内同步关闭，底层关联请求/监听立即收到取消信号释放资源，全过程无后台 goroutine 数据竞争。

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 完成 `ai/chat/event.go` 的 `EventKind` / `Event`，以及 `ai/chat/stream.go` 的深拷贝辅助与 `NewStream` 同步状态机 | 单次 `Step` 多事件与多次 `Step` 单事件在提前 `Close`、读到 `EventDone` 退出、中途调 `Result` 时行为完全一致 |
| 2 | 完成 `ai/api/chat.go` 的空指针防御，并用内存帧与受 `context` 控制的假读取器跑全量验收 | 开启 `-race` 验证全部终态互斥、幂等缓存、快照深拷贝隔离与 `Close` / `context` 资源释放 |

## 验收场景

1. **四种终态明确区分且分片无关**：无事件一次性响应流、正常完成增量流、中途读取失败流（产出唯一终态 `EventError` 并返回部分 `Response` + 错误）、以及完成前提前 `Close` 流（无论单步还是多步返回，均返回部分 `Response` + `ErrStreamClosed`）均可清晰区分。
2. **`Result` 自动排空、游标归零与幂等不重复记账**：从未调用 `Next()` 或只调了部分 `Next()` 时，`Result()` 自行读到流结束并返回最终或部分结果，此后 `Next()` 恒为 `false`；`Usage` 按最新快照覆盖而非累加；重复调用 `Result()` 不重复触发读取或记账，且返回快照深拷贝隔离。
3. **`Close` 幂等与停止产事件**：`Close()` 后 `Next()` 立即返回 `false`、`Event()` 返回零值，不再吐出任何排队中或新增事件；首次 `Close()` 返回底层关闭错误，重复 `Close()` 恒返回 `nil`；流到达终点后执行 `Close()` 不影响 `Result()` 结果。
4. **消费者停止读取时的 `Close` / `context` 资源释放**：消费者中途不再继续调用 `Next()` 时，通过 `Close()` 或取消创建流时的 `context` 都能释放底层资源且无后台 goroutine 竞态；`api.Complete` 继续只调 `Result()` + `Close()`，不调用 `Next()`。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T12 | 在 `ai/api/openaichat/stream.go` 组合 T10 的 `sse.Decoder` 与本卡的 `chat.NewStream`，将 Chat Completions 的真实 SSE 流还原为增量事件、最终文本与 `Usage` 快照 |
| T15 | 在 `chat.Event` 上扩展工具参数增量字段，并在 `openaichat/stream.go` 中拼接多路工具调用参数 |

## 理解核对（完成后审阅时交流）

1. 为什么 `Event.Usage` 规定为“截至当前已知的整次请求快照”而不是“本次事件新增的 token 差值”？如果当成差值累加，在 OpenAI / Anthropic / 方舟流式响应下会出什么错？
2. 为什么要把 `stepDone`（底层读取结束）和 `finalized`（消费者读到最后一条事件或主动调 `Result`）拆成两个布尔位？如果合二为一，在单次 `Step` 吐出多条事件时会破坏什么性质？
3. 为什么不在 `NewStream` 里用 `context.AfterFunc` 异步调 `hooks.Close()`，而是保持纯单线程同步并由 `context.WithCancel` 派生子上下文向下传递取消？
4. 为什么 `api.Complete` 只调用 `stream.Result()` 而不去写 `for stream.Next() {}` 循环？

完成标准是 `ai/chat` 与 `ai/api` 通过上述全部验收场景（含 `-race` 检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `e8d8907`（`feat(chat,api): 实现统一流事件结构与单消费者拉取流生命周期契约（T11）`）。
- **涉及文件**：`ai/chat/event.go`、`ai/chat/stream.go`、`ai/api/chat.go`。
- **验证证据**：
  1. 使用外部测试包 `package chat_test` 与 `package api_test` 运行 `go test -v -race -coverprofile=... ./ai/chat ./ai/api`，`ai/api` 语句覆盖率 **100.0%**，`ai/chat/stream.go` 语句覆盖率 **99.1%**。
  2. 验证四种终态（`Step == nil` 一次性流、正常完成流、中途报错流、完成前提前 `Close` 流）明确可区分；单次 `Step` 多事件与多次 `Step` 单事件在读到 `EventDone` 立即 `break` 和未读完提前 `Close` 场景下行为完全一致。
  3. 结合 `sse.Decoder` 与模拟连接读取器，验证不调 `Next()` 时 `Result()` 自动排空、`Usage` 快照覆盖（`10 -> 15` 最终为 `15`）、重复 `Result()` 不重复记账、返回结构深拷贝隔离、重复 `Close()` 不报二次关闭错误，以及中途停止读取时通过 `Close()` 或取消父 `context` 同步释放底层资源。
  4. 验证 `api.Complete` 只调用 `Result()` + `defer Close()`（`Next()` 调用次数为 `0`），并覆盖空 `Adapter` / 空 `Stream` 防御分支；按约定移除两份临时单测后复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：本卡未编写具体模型协议的原生 SSE JSON 转换；理解核对问题保留待完成。下一项开发任务为 **[T12：将 Chat Completions 文本流还原成完整结果](T12-openai-chat-stream.md)**。
