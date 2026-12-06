<!-- T21：指导手写 Agent 运行、回合与工具生命周期事件模型、单调序号与 RunID 关联、同步 Observer 快照隔离及异常边界闭合保证（agent/event.go、options.go、result.go、executor.go、state.go、loop.go、agent.go），不主动生成 Go 实现。 -->

# T21：让调用方观察运行、回合和工具事件

状态：已完成（`dc5f9d3`），理解核对待完成。更新于 2026-12-06。前置任务：[T19：让失败、截断、取消和限制都有明确结果](T19-failure-truncation-cancel-limits.md)（`a9265b1`）、[T20：返回逐次用量，并正确汇总已知部分](T20-per-call-and-total-usage.md)（`3bfac99`）。所属阶段：[第三阶段：逐步实现 Agent Runtime，T16—T22](03-agent-runtime.md)。

在 [T16—T20](03-agent-runtime.md) 中，`Agent.Run` 已经具备完整的顺序工具循环、失败边界分类以及逐次/汇总用量统计，但在 `Run` 返回之前，整个多轮过程对调用方是一个黑盒：UI 或日志既不知道当前正在等待第几轮模型响应、还是正在执行哪个工具，也无法把中途观测到的状态与最终 `RunResult` 用稳定标识关联起来。

本卡在不引入异步队列、广播总线或后台 goroutine 的前提下，定义轻量的同步观察器 `Observer` 与结构化生命周期事件 `Event`：覆盖 `run_started`、`turn_started`、`tool_started`、`tool_ended`、`turn_ended`、`run_ended` 六种核心事件（并为下一卡 [T22](03-agent-runtime.md#t22接入模型流并提供简单的上下文准备函数) 包装 `chat.Event` 预留清晰位置），用 `RunID`、单调递增 `Sequence`、`TurnIndex` 与 `ToolCallID` 完整串联全过程，同时确保任何取消、模型报错或预算截断都能严格闭合已开启的事件对，且观察方修改事件载荷绝不会污染正在运行的状态。本次仅细化设计文档，不主动生成 Go 源码。

---

## 这次要解决什么问题

给 Agent 循环加事件观察时，最容易出现五类契约混乱：

1. **静态校验还没通过就虚构 `RunStarted`**：如果 `ctx == nil`、`MaxModelCalls <= 0` 或 `Request.Messages` 本身非法，运行根本没有启动，绝不能发出孤立的 `RunStarted` 或伪造 `RunEnded`。
2. **把“参数校验失败未执行”伪装成“已启动工具执行”**：如果未知工具或 JSON Schema 校验失败也先发 `ToolStarted`，UI 就会闪烁“正在执行危险工具 XXX”，日志审计也会误以为本地 `Handler` 曾被调用。`ToolStarted` 必须严格代表**查找与 Schema 校验均已通过、即将实际进入本地 `Handler`**；未执行的校验失败只发 `ToolEnded`（显式携带 `Executed = false`）。
3. **异常退出时漏发闭合事件（有 `TurnStarted` 无 `TurnEnded`，或无 `RunEnded`）**：模型网络报错、流读取取消、工具 `Handler` 超时、或触发 `MaxModelCalls` / `MaxToolCalls` 停止时，调用方如果收不到匹配的 `ToolEnded`、`TurnEnded` 和唯一的终止 `RunEnded`，界面加载态就会永久卡死。
4. **每个事件拷贝整份对话历史，或暴露内部可变切片指针**：多轮对话历史越来越长，若每个事件都携带整份 `Messages` 会造成无谓的 $O(N^2)$ 拷贝；而若把内部 `ToolCall.Arguments`、`Response` 或 `ToolResult` 指针直接塞给 `Observer`，调用方一旦就地修改就会破坏后续请求历史与最终 `RunResult`。
5. **事件与最终 `RunResult` 缺乏关联标识**：并发运行多个 `Agent.Run` 共享同一个日志 `Observer` 时，必须有稳定的 `RunID`（同步写入 `RunResult.RunID`）和单次运行内严格单调递增的 `Sequence`（`1, 2, 3, ...`）。

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **生命周期事件分层与回合闭合**（`references/pi/packages/agent/src/types.ts:510-539`、`packages/agent/src/agent-loop.ts:126-134, 216, 254-265, 296-300, 329`）：
  - `AgentEvent` 区分 `agent_start` / `agent_end`、`turn_start` / `turn_end`、`message_start` / `message_update` / `message_end` 以及 `tool_execution_start` / `tool_execution_update` / `tool_execution_end`。
  - 在 `agent-loop.ts:254-265` 中，即使本轮模型返回 `stopReason === "error" || message.stopReason === "aborted"`，循环也会先依次发出 `turn_end` 和 `agent_end` 再 `return`，保证生命周期成对闭合。
- **Pi 行为与 sion-core T21 的明确差异**：
  - 在 Pi 的 `executeToolCallsSequential`（`agent-loop.ts:552-580`）中，`tool_execution_start` 在调用 `prepareToolCall`（查找工具与校验参数）**之前**就已经发出，因此未知工具或参数校验失败也会产生一条 `tool_execution_start`；而 **sion-core T21 明确约定 `ToolStarted` 只在工具存在且参数通过完整 JSON Schema 校验、即将实际调用 `Handler` 时发出**，未知工具与参数校验失败不发 `ToolStarted`，只通过 `ToolEnded`（`ToolExecuted = false`）报告未执行失败结果。
  - Pi 的 `agent_end` 携带整份 `messages: AgentMessage[]`，且通过异步 `EventStream` 推送；**sion-core T21 采用零后台协程的同步 `Observer(ctx, Event)`，事件只携带当前动作相关的轻量深拷贝负载（整份历史由 `RunResult.Messages` 统一返回），并显式提供 `RunID`、`Sequence` 与 `TurnIndex`**。

### 2. DeepSeek Harness 的设计与实现
- **单调事件序号 `seq`、回合/步骤结构化闭合与工具调用关联**（`references/deepseek-harness/packages/core/agent-loop/src/agent.ts:360-418`、`packages/core/tools/src/batch.ts:242-269`、`packages/core/session/tests/sequence-types.spec.ts:39-62`）：
  - DeepSeek Harness 为会话内每条事件分配严格单调递增的 `SessionSeq`，所有模型与工具事件均携带 `{ turn, step }` 坐标，`tool/result` 通过 `callId` 与 `sourceEventSeqs` 精确关联 `tool/call`。
  - 在 `ReactLoopAgent`（`agent.ts:380-418`）中，`step/end` 与 `turn/end` 均放在 `finally` 块中，确保无论正常完成、取消中止（`aborted`）还是底层报错（`error`），已打开的步骤和回合必定发出带明确结束原因的闭合事件。
- **DeepSeek Harness 行为与 sion-core T21 的差异**：
  - DeepSeek Harness 的事件直接写入持久化 `Session` 日志流并参与崩溃恢复；**sion-core 的 `Event` 与 `Observer` 纯属单次内存 `Run` 的实时只读可观测契约，不耦合持久化存储，`RunID` 仅标识当次内存运行而不代表跨进程可恢复会话**。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [agent/event.go](../../../sion-core/agent/event.go) | `agent` | 定义 `EventKind`（六种核心生命周期事件常量）、`Event` 快照结构、`Observer` 同步观察函数类型、`RunID` 生成/校验辅助函数及事件载荷深拷贝构造函数 |
| [agent/options.go](../../../sion-core/agent/options.go) | `agent` | 在 `RunOptions`（及内部 `resolvedRunOptions`）上新增可选 `Observer Observer`，支持 `Config.DefaultOptions.Observer` 默认观察器与 `RunInput.Options.Observer` 单次覆盖 |
| [agent/result.go](../../../sion-core/agent/result.go) | `agent` | 在 `RunResult` 上新增 `RunID string`，使调用方能将最终运行结果与 `Observer` 收到的全序列事件精确关联 |
| [agent/agent.go](../../../sion-core/agent/agent.go) | `agent` | 在 `RunInput` 上新增可选 `RunID string`（留空自动生成 `run_<32hex>`，显式纯空白字符串在静态校验阶段拒绝）；保证静态校验全部通过后才进入运行并发出 `RunStarted` |
| [agent/executor.go](../../../sion-core/agent/executor.go) | `agent` | 提取内部钩子入口 `executeWithHooks(ctx, call, onBeforeHandler)`：仅当工具存在且通过完整参数与 Schema 校验、即将调用 `tool.handler` 前触发 `onBeforeHandler`，公开 `Execute` 保持原有签名与行为不变 |
| [agent/state.go](../../../sion-core/agent/state.go) | `agent` | 在 `runState` 中保存 `runID` 与单调序号计数器 `eventSeq`，提供线程内严格递增的 `emit(ctx, observer, ev)` 方法并在 `buildResult` 中填充 `RunID` |
| [agent/loop.go](../../../sion-core/agent/loop.go) | `agent` | 按严格顺序串联 `RunStarted` →（每轮 `TurnStarted` → 逐工具 `[ToolStarted] + ToolEnded` → `TurnEnded`）→ 唯一终止 `RunEnded`，确保所有正常、截断、取消、超时、预算停止与错误分支均成对闭合 |

---

## 第一部分：事件类型、关联坐标与公开契约

### 1. `EventKind`、`Event` 与 `Observer`（`agent/event.go`）
```go
package agent

import (
	"context"
	"encoding/json"

	"github.com/SIONLabx/sion-core/ai/chat"
	"github.com/SIONLabx/sion-core/ai/usage"
)

// EventKind 表示一次 Agent.Run 生命周期中的可观察事件类别。
type EventKind string

const (
	EventRunStarted  EventKind = "run_started"  // 本次 Run 已通过静态输入校验并正式开始
	EventTurnStarted EventKind = "turn_started" // 即将发起第 TurnIndex 次模型请求
	EventToolStarted EventKind = "tool_started" // 工具已通过查找与 Schema 校验，即将实际调用本地 Handler
	EventToolEnded   EventKind = "tool_ended"   // 单个工具调用处理结束（含未执行的校验失败、业务结果或取消中止）
	EventTurnEnded   EventKind = "turn_ended"   // 第 TurnIndex 回合（含本次模型响应及其后工具批次处理）结束
	EventRunEnded    EventKind = "run_ended"    // 本次 Run 即将返回前的唯一终止事件，携带最终 StopReason 与汇总用量
)

// Observer 是调用方注入的可选同步事件观察函数。
// Runtime 按事件发生的真实顺序在同一 goroutine 内同步调用 Observer；
// event 中的切片、指针与字节数组均为独立深拷贝快照，观察方读取或修改它们不会影响正在运行的状态。
// Observer 应尽快返回并尊重 ctx 取消信号，本卡不允许通过 Observer 篡改请求或控制循环。
type Observer func(ctx context.Context, event Event)

// Event 表示一次运行期间发出的单条不可变快照事件。
// 为避免 O(N^2) 拷贝开销，事件不携带整份对话历史 Messages，仅按事件类别填充对应负载字段。
type Event struct {
	RunID      string    `json:"run_id"`                 // 本次运行的稳定标识（与最终 RunResult.RunID 一致）
	Sequence   int64     `json:"sequence"`               // 本次 Run 内从 1 开始严格单调递增的事件序号（1, 2, 3, ...）
	Kind       EventKind `json:"kind"`                   // 事件类别
	TurnIndex  int       `json:"turn_index,omitempty"`   // 所属回合/模型调用序号（从 1 开始；turn_* 与 tool_* 事件非零）
	ToolCallID string    `json:"tool_call_id,omitempty"` // 关联的模型 ToolCall.ID（tool_* 事件非空）
	ToolName   string    `json:"tool_name,omitempty"`    // 目标工具名（tool_* 事件非空）

	// 模型与入口标识（run_started / turn_started / turn_ended 按需携带）
	Provider string `json:"provider,omitempty"`
	Model    string `json:"model,omitempty"`

	// 工具事件负载：
	// - tool_started 携带通过校验的 ToolArguments 独立拷贝；
	// - tool_ended 携带 ToolExecuted（是否实际调用了 Handler）、ToolIsError、ToolResult（若有）及 Err（仅当因取消/超时或非法结果中止时非 nil）。
	ToolArguments json.RawMessage `json:"tool_arguments,omitempty"`
	ToolResult    *ToolResult     `json:"tool_result,omitempty"`
	ToolExecuted  *bool           `json:"tool_executed,omitempty"`
	ToolIsError   *bool           `json:"tool_is_error,omitempty"`

	// 回合结束负载（turn_ended 携带本轮完整 Response 或中断 PartialResponse、单次用量记录 CallUsage 与本轮已完成工具数 TurnToolCount）
	Response        *chat.Response   `json:"response,omitempty"`
	PartialResponse *chat.Response   `json:"partial_response,omitempty"`
	CallUsage       *CallUsageRecord `json:"call_usage,omitempty"`
	TurnToolCount   int              `json:"turn_tool_count,omitempty"`

	// 运行结束负载（run_ended 携带与最终 RunResult 完全一致的停止原因、计数与汇总用量）
	StopReason     StopReason    `json:"stop_reason,omitempty"`
	Usage          *UsageSummary `json:"usage,omitempty"`
	ToolKnownUsage *usage.Usage  `json:"tool_known_usage,omitempty"`
	ModelCallCount int           `json:"model_call_count,omitempty"`
	ToolCallCount  int           `json:"tool_call_count,omitempty"`

	// 错误原因（当 tool_ended、turn_ended 或 run_ended 因错误/取消终止时保留原始可检查 error）
	Err error `json:"-"`
}
```

### 2. `RunInput.RunID`、`RunOptions.Observer` 与 `RunResult.RunID`
- **`RunInput.RunID string`（`agent/agent.go`）**：
  - 为空字符串 `""` 时，Runtime 在静态校验通过后使用 `crypto/rand` 生成形如 `"run_<32位十六进制>"` 的唯一标识（不引入第三方 UUID 库，也不用于跨进程恢复推断）；
  - 非空时原样保留，但若 `strings.TrimSpace(input.RunID) == ""`（纯空白字符串），在静态输入校验阶段直接追加 `FieldIssue{Field: "run_id", Code: aierr.CodeInvalidValue, Reason: "must not be whitespace-only when explicitly set"}` 拒绝，此时**不发出任何事件**。
- **`RunOptions.Observer Observer`（`agent/options.go`）**：
  - `nil` 表示不观察（零事件克隆开销）；
  - `resolveRunOptions(defaults, override)`：若 `override.Observer != nil` 则采用当次覆盖的 `Observer`，否则沿用 `defaults.Observer`。
- **`RunResult.RunID string`（`agent/result.go`）**：
  - 静态输入校验失败返回零值 `RunResult{}` 时为空；一旦进入运行（即发出 `EventRunStarted`），无论最终正常完成还是中途取消/报错返回，`RunResult.RunID` 均与所有事件上的 `Event.RunID` 完全一致。

---

## 第二部分：生命周期顺序与边界闭合不变量

### 不变量 1：全路径成对闭合状态图
1. **静态输入校验阶段**（`a == nil`、`ctx == nil`、`RunInput.RunID` 纯空白、`RunOptions` 非正值、`Request.Tools` / `ToolChoice` 非空、`Request.Validate()` 失败）：
   - **发出事件数 = `0`**（绝不虚构 `RunStarted` 或 `RunEnded`）。
2. **进入运行后**：
   - 第 1 条事件恒为 `EventRunStarted`（`Sequence == 1`）；
   - 最后 1 条事件恒为**唯一一次** `EventRunEnded`（通过函数级收口辅助逻辑统一根据最终 `(res, err)` 构造并发出，保证 `EventRunEnded` 的 `StopReason`、`ModelCallCount`、`ToolCallCount`、`Usage`、`ToolKnownUsage`、`Err` 与 `Run` 返回值逐字一致）。
3. **单回合（Turn）闭合规则**：
   - 若在进入第 1 轮 `state.modelCallCount++` 之前 `runCtx.Err() != nil`（例如传入已取消的 `ctx`）：尚未开启任何模型调用回合，因此事件序列为 `RunStarted(1) → RunEnded(2)`（无 `TurnStarted`）。
   - 一旦执行了 `state.modelCallCount++` 并发出 `EventTurnStarted(TurnIndex = k)`，则在发出下一轮 `EventTurnStarted(TurnIndex = k+1)` 或最终 `EventRunEnded` 之前，**必定且仅发出一次 `EventTurnEnded(TurnIndex = k)`**：
     - 模型请求报错 / 竞态取消 → `TurnEnded` 携带 `PartialResponse`（若有）、`CallUsage` 与 `Err`，随后立即 `RunEnded`；
     - 模型返回 `FinishReasonLength` / `ContentFilter` / 非法输出 / `Stop` → `TurnEnded` 携带 `Response`、`CallUsage`（及异常时的 `Err`），随后立即 `RunEnded`；
     - 模型返回 `FinishReasonToolCalls`，但命中 `MaxModelCalls` 或 `MaxToolCalls` 预检停止 → 本批工具零执行，先发 `TurnEnded(TurnToolCount = 0)`，再发 `RunEnded(max_model_calls / max_tool_calls)`；
     - 进入工具批次后在两工具间隙取消，或在某个工具 `Handler` 内取消/报错 → 先完成当前已启动工具的 `ToolEnded`（若已发 `ToolStarted`），再发本轮 `TurnEnded`（携带已完成的前序工具计数 `TurnToolCount` 与 `Err`），最后发 `RunEnded`；
     - 本批工具全部处理完毕 → 发 `TurnEnded(TurnToolCount = len(toolCalls))`，然后进入下一轮循环。

### 不变量 2：工具事件的精确配对语义（`ToolStarted` vs `ToolEnded`）
对批次中的每一个 `tc`：
- **未知工具名、参数不完整（`Complete == false`）或 JSON Schema 校验失败**：
  - 本地 `Handler` 不会执行（`Executed == false`），因此**绝对不发 `EventToolStarted`**；
  - 直接发出一条 `EventToolEnded`：`TurnIndex = k`、`ToolCallID = tc.ID`、`ToolName = tc.Name`、`ToolExecuted = ptr(false)`、`ToolIsError = ptr(true)`、`ToolResult = clone(outcome.Result)`、`Err = nil`。
- **工具存在且参数通过完整校验（即将调用 `Handler`）**：
  - 在调用 `tool.handler` 前立即发出 `EventToolStarted`（携带深拷贝 `ToolArguments`）；
  - `tool.handler` 返回后，无论正常返回、业务错误（`IsError = true`）、取消/超时（`execErr != nil`）还是返回非法内容块（`execErr != nil`），**必定发出配对的 `EventToolEnded`**（`ToolExecuted = ptr(true)`，若 `execErr == nil` 则携带深拷贝 `ToolResult` 与 `ToolIsError = ptr(outcome.Result.IsError)`；若 `execErr != nil` 则携带 `ToolIsError = ptr(true)` 与 `Err = execErr`）。

### 不变量 3：快照只读隔离与零背压魔法
- 当 `opts.observer == nil` 时，`emit` 直接短路（仅在需要时递增或根本无需构造深拷贝载荷），零额外内存分配；
- 当 `opts.observer != nil` 时，所有传入 `Event` 的可变字段（`ToolArguments`、`ToolResult`、`Response`、`PartialResponse`、`CallUsage`、`Usage`、`ToolKnownUsage`）均在送入 `opts.observer(ctx, ev)` 前完成深拷贝，观察方对 `ev` 做任何篡改都无法影响 `runState` 与最终 `RunResult`；
- 按本卡边界约定：同步调用 `opts.observer(ctx, ev)`，不捕获或改写用户 `Observer` 自己触发的 `panic`，也不启动后台发送协程。

---

## 怎样分三步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 在 `agent/event.go`、`options.go`、`result.go`、`agent.go` 定义 `EventKind`、`Event`、`Observer`、`RunInput.RunID`、`RunOptions.Observer` 与 `RunResult.RunID` | 验证纯空白 `RunInput.RunID` 及其他静态输入错误在运行前拒绝且发出 `0` 条事件；验证未指定 `RunID` 时自动生成非空唯一标识 |
| 2 | 在 `agent/executor.go` 提取 `executeWithHooks` 并在 `agent/state.go` 实现带单调 `Sequence` 与全载荷深拷贝的 `emit` | 验证未知工具与 Schema 校验失败不触发 `onBeforeHandler`（无 `ToolStarted`），而实际调用 `Handler` 时 `ToolStarted` 与 `ToolEnded` 严格 1:1 配对 |
| 3 | 在 `agent/loop.go` 串联 `RunStarted`、`TurnStarted`、`ToolStarted`、`ToolEnded`、`TurnEnded`、`RunEnded` 全分支闭合 | 逐项跑通下方 5 大验收场景（含真实 `*ai.Client` OpenAI SSE 两轮联调、观察方恶意篡改快照测试与 20 并发 `-race` 检查） |

## 验收场景

1. **单轮普通文本回答的事件顺序与唯一终态**：一轮普通文本回答按 `run_started(1) → turn_started(2) → turn_ended(3) → run_ended(4)` 严格顺序出现，`run_ended` 恰好只出现一次，且 `RunID` 与 `RunResult.RunID` 一致。
2. **两轮含工具调用的全链路坐标关联**：第 1 轮调用 1 个合法工具、第 2 轮返回最终答案时，事件序列为 `run_started(1) → turn_started(2, turn=1) → tool_started(3, turn=1, call_id) → tool_ended(4, turn=1, call_id) → turn_ended(5, turn=1) → turn_started(6, turn=2) → turn_ended(7, turn=2) → run_ended(8)`，可用 `RunID`、`TurnIndex`、`ToolCallID` 完整关联，`Sequence` 严格递增不回退、不重复。
3. **参数校验失败无 `ToolStarted` vs 实际 `Handler` 严格配对**：同一批次同时包含未知工具/Schema 校验失败的工具与合法可执行工具时，前者**不产生 `tool_started`**，仅产生 `ToolExecuted == false`、`ToolIsError == true` 的 `tool_ended`；后者产生的 `tool_started` 与 `tool_ended`（含 `Handler` 内取消或报错情形）严格成对出现。
4. **错误、取消、预算停止均准确闭合，静态校验失败零事件**：模型传输错误、请求前取消、流读取中取消、工具批次中途取消、`FinishReasonLength`、`MaxModelCalls` 与 `MaxToolCalls` 均能闭合已打开的 `tool_started` / `turn_started` 并以携带准确 `StopReason` 与 `Err` 的唯一 `run_ended` 结束；而未通过初始静态校验（如 `MaxModelCalls <= 0`、`Request.Tools` 非空、纯空白 `RunID`）的调用不发出任何事件。
5. **同步 `Observer` 观测结果与 `RunResult` 完全一致，且快照篡改零污染**：`Observer` 在 `run_ended` 看到的 `StopReason`、计数与 `UsageSummary` 和最终 `RunResult` 完全一致；即使 `Observer` 在回调中原地篡改 `ev.ToolArguments`、`ev.ToolResult.Content`、`ev.Response.Message.Content` 或 `ev.CallUsage.Usage` 的底层切片/指针，也不会改变后续发给模型的请求历史与最终 `RunResult`。

## 理解核对（完成后审阅时交流）

1. 为什么在参数 Schema 校验失败或工具名不存在时，我们故意不发 `tool_started` 而只发 `tool_ended(ToolExecuted=false)`，这与 Pi 的 `executeToolCallsSequential` 行为有什么不同？对前端工具卡片渲染和安全审计日志有什么好处？
2. 为什么初始静态输入校验失败（例如 `RunInput.Options.MaxModelCalls = 0` 或 `Request.Messages` 为空）时不能发 `run_started` + `run_ended`，而传入一个已经 `cancel()` 的 `ctx` 却会发出 `run_started(1) → run_ended(2, canceled)`（且没有 `turn_started`）？
3. 为什么首版选择在同一 goroutine 内同步调用 `Observer(ctx, event)`，而不是在 `Run` 内部默认开一个带缓冲 channel 的后台 goroutine 异步投递事件？如果后台异步投递，在 `Run` 返回瞬间会发生什么竞态问题？

完成标准是 `agent` 包在脚本化 `ModelCaller` 与真实 `*ai.Client`（配 `httptest` OpenAI SSE 流）下完整跑通上述 5 项验收场景（含快照防篡改验证、`-race` 并发检查与包依赖方向检查）。理解问题保留为学习核对，不预先标记掌握。

---

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`dc5f9d3`（`feat(agent): 实现运行、回合与工具生命周期事件及同步 Observer（T21）`），涉及 `agent/event.go`、`options.go`、`result.go`、`agent.go`、`executor.go`、`state.go`、`loop.go`。
- **核心设计落地**：
  1. 在 `agent/event.go` 定义 6 种生命周期事件枚举（`run_started`、`turn_started`、`tool_started`、`tool_ended`、`turn_ended`、`run_ended`）、同步观察函数 `Observer func(ctx context.Context, event Event)` 以及覆盖全载荷字段的深拷贝辅助函数 `cloneEvent`；
  2. 在 `RunInput.RunID` 未指定时通过 `crypto/rand` 自动生成唯一非空 `"run_<32hex>"` 标识并回写至 `RunResult.RunID`，对显式传入的纯空白 `RunID` 在初始静态校验阶段直接拒绝且保证零事件发射；
  3. 在 `Executor` 提取内部钩子入口 `executeWithHooks`，确保未知工具与 JSON Schema 参数校验失败时绝不触发 `onBeforeHandler`（不产生 `tool_started`，仅产生 `ToolExecuted = false, ToolIsError = true` 的 `tool_ended`），而实际进入 `Handler` 的调用无论正常返回、业务失败、返回非法内容块还是 `ctx` 取消超时，都严格保证 `tool_started` 与 `tool_ended` 1:1 成对闭合；
  4. 在 `runLoop` 中通过统一的 `emitTurnEnded` 与 `finishRun` 收敛正常结束、截断、模型传输错误、各阶段取消/超时及双预算耗尽全部出口，保证 `Sequence` 从 `1` 严格单调递增且每次通过初始校验的运行必有唯一终态 `run_ended`。
- **验收覆盖**：
  - 跑通全部 5 大验收场景（含单轮普通文本、两轮多工具坐标关联、未知工具/Schema 失败 vs 真实 `Handler` 混合批次、错误/取消/预算闭合及静态校验零事件、观察方原地恶意篡改底层切片/指针防污染测试、真实 `*ai.Client` + `httptest` OpenAI SSE 两轮联调以及 20 并发 `-race` 独立运行校验）；
  - `event.go` 全部 7 个克隆辅助函数覆盖率 **100.0%**，`options.go` 全部函数 **100.0%**，`runLoop` 语句覆盖率 **95.1%**，`go list -deps ./agent` 保持零反向依赖；验收后按约定清理临时单测并复跑全模块检查通过。

