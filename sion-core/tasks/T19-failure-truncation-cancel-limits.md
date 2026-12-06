<!-- T19：指导手写失败分类矩阵、RunOptions.Timeout 整体超时收敛、截断与无完整性证据防线及边界验收矩阵（agent/options.go、agent.go、loop.go、executor.go），逐一说明失败分类表、deadline 取早与部分结果语义，不生成 Go 实现。 -->

# T19：让失败、截断、取消和限制都有明确结果

状态：已完成（`a9265b1`），理解核对待完成。更新于 2026-12-06。前置任务：[T15：拼接工具参数流，区分完整与截断](T15-stream-tool-arguments.md)（`c6e5392`）、[T18：完成顺序的模型 → 工具 → 模型循环](T18-sequential-tool-loop.md)（`6d02fa5`）。所属阶段：[第三阶段：逐步实现 Agent Runtime，T16—T22](03-agent-runtime.md)。

在 [T18](T18-sequential-tool-loop.md) 中，顺序的“模型 → 工具 → 模型”循环及 `MaxModelCalls` / `MaxToolCalls` 双预算已经跑通。本卡聚焦生产级 Runtime 最关键的**失败与边界契约完整性**：引入整次运行的 `RunOptions.Timeout *time.Duration`（与外部 `ctx` 截止时间自动取更早者），补齐流/模型返回时的竞争取消兜底、`FinishReasonLength` 空消息防护与 `Executor` 取消原因链保真，并用一张严密的**失败与停止分类矩阵**把工具可恢复错误、模型传输失败、截断/无完整性证据响应、协作式取消与三类限制（模型次数、工具次数、整体超时）彻底钉死。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

在多轮工具循环中，最危险的 bug 不是“直接报错”，而是**在异常边界里偷偷继续执行具有外部副作用的工具，或者把异常终止伪装成 `completed`、把用户取消伪装成普通工具报错继续喂给模型**。本卡要解决五个核心问题：

1. **一张无歧义的失败与停止分类表（工具级错误 vs 运行级终止）**：
   - **进入 `RoleTool(IsError=true)` 并允许模型在剩余预算内自修正**：未知工具名、工具参数不完整/语法损坏（前提是整条响应以合法 `FinishReasonToolCalls` 正常结束）、JSON Schema 校验不通过、`ToolHandler` 返回普通业务 `error` 或 `ToolResult{IsError: true}`。
   - **立即终止循环、绝不执行后续工具或重试**：
     - `context.Canceled` → `StopReasonCanceled` + 可经 `errors.Is(err, context.Canceled)` 识别的错误；
     - `context.DeadlineExceeded`（来自外部 `ctx` 或 `RunOptions.Timeout`）→ `StopReasonDeadlineExceeded` + 可经 `errors.Is(err, context.DeadlineExceeded)` 识别的错误；
     - 模型网络/HTTP/协议流中途失败 → `StopReasonModelError` + 保留原始 `*aierr.Error` 原因链（若有未完成部分响应则存入 `PartialResponse`，绝不混入 `LastResponse` 或下一轮 `Messages`）；
     - 响应因输出长度截断（`FinishReasonLength`）→ `StopReasonOutputLimit`（`err == nil`），即使里面的工具参数恰好能解析成合法 JSON，也**一律不执行**；
     - 无完整性证据或自相矛盾的响应（`content_filter`、`unknown`/空 `FinishReason`、`stop` 夹带工具、`tool_calls` 无工具、空/非法/同轮或跨轮重复的 `ToolCall.ID`）→ `StopReasonInvalidModelOutput` + `*aierr.Error(KindDecode)`，**0 次 `Handler` 执行**；
     - 触碰有限次数预算 → `StopReasonMaxModelCalls` / `StopReasonMaxToolCalls`（`err == nil`，不附加虚假网络错误，也不标为 `completed`）。
2. **`RunOptions.Timeout *time.Duration` 整体超时与外部 `ctx` 截止时间取更早者**：
   - 采用 `*time.Duration` 区分“未配置（`nil`，仅受调用方传入 `ctx` 控制）”与“显式配置”；若显式配置 `*Timeout <= 0`，在发起任何请求前直接返回 `KindValidation` 字段错误（`<prefix>.timeout`，`ModelCallCount == 0`）。
   - 当配置了合法正数超时，在 `Agent.Run` 进入循环前通过标准库 `context.WithTimeout(ctx, *opts.timeout)` 派生运行期上下文并 `defer cancel()`：Go 标准库原生保证若父 `ctx` 已有更早的 `Deadline` 则沿用父截止时间，若 `Timeout` 更早则按 `Timeout` 触发 `context.DeadlineExceeded`，且退出 `Run` 时立即释放定时器，不残留任何后台 goroutine。
3. **协作式取消边界与“调用器忽略取消返回 nil 错误”的竞态防线**：
   - 在 `caller.Chat(runCtx, callReq)` 返回 `err == nil` 后，立即复查 `runCtx.Err()`：若在模型调用期间 `runCtx` 实际上已经取消或超时（例如自定义 `ModelCaller` 忽略了 `ctx` 恰好返回了响应），绝不能把该轮当作正常完成或继续跑工具，而应将该响应记入 `PartialResponse` 并立即以 `Canceled` / `DeadlineExceeded` 停止。
   - 在 `Executor.Execute` 中，当 `Handler` 返回非 `nil` 错误且此时 `ctx.Err() != nil` 时，若 `runErr` 本身未包装 `ctx.Err()`，使用 `fmt.Errorf("%w: %w", runErr, ctxErr)` 同时保留业务底层错误与 `context` 取消/超时原因链。
4. **`FinishReasonLength` 下的历史消息合法性保护**：
   - 当响应为 `FinishReasonLength` 时，如果模型在输出任何有效文本或工具块前就耗尽了 `max_tokens`（例如纯推理阶段耗尽额度导致 `Message` 为空），只将响应保存在 `LastResponse` 中而**不向 `RunResult.Messages` 追加空消息**；仅当 `Message.Validate() == nil` 时才追加进 `Messages`，保证 `RunResult.Messages` 中的每一条消息始终结构合法。
5. **不自动重试、不补偿回滚、保留全部已完成成果**：
   - 模型失败或工具失败时，Runtime 绝不暗中自动重试（防止非幂等工具重复扣款/重复发消息）；批次中途取消时，前面已完成工具的 `ToolResults` 与 `RoleTool` 消息原样保留，未启动或中途取消的工具绝不虚构成功结果。

---

## 先看全局：T19 完整失败、截断、取消与限制决策表

| 触发位置与情形 | 是否调用/继续调用 Handler | `RunResult.StopReason` | 返回 `error` | `LastResponse` / `PartialResponse` / `Messages` 状态 |
|---|---|---|---|---|
| `New` / `Run` 显式传入 `MaxModelCalls<=0`、`MaxToolCalls<=0` 或 `Timeout<=0` | 否（0 次模型、0 次工具） | `""`（零值 `RunResult`） | `*aierr.Error(KindValidation)` | 未进入运行 |
| 模型调用前 `runCtx.Err() != nil` | 否 | `canceled` / `deadline_exceeded` | `context.Canceled` / `DeadlineExceeded` | 保留此前已完成轮次的 `LastResponse`、`Messages` 与 `ToolResults` |
| 模型调用中出错（网络断开、HTTP 4xx/5xx、SSE 半截 EOF） | 否 | 若 `runCtx` 取消/超时则为对应原因；否则 `model_error` | 原始 `*aierr.Error`（含 `ctx.Err()` 链） | 前轮完整响应留在 `LastResponse`；本轮残缺快照（若有）存入 `PartialResponse`，**不进 `Messages`** |
| 模型调用返回 `err == nil`，但返回瞬间 `runCtx.Err() != nil` | 否 | `canceled` / `deadline_exceeded` | `runCtx.Err()` | 当次响应存入 `PartialResponse`，**绝不判为 `completed` 或执行工具** |
| 模型返回 `FinishReasonLength`（含参数看似合法 JSON 的工具块） | **否（本批 0 次）** | `output_limit` | `nil` | `LastResponse` 保存该响应；若 `Message.Validate() == nil` 则追加进 `Messages` |
| 模型返回 `content_filter`、`unknown`/空 `FinishReason`、角色/消息非法、`stop` 夹带工具、`tool_calls` 无工具、重复/空 `ToolCall.ID` | **否（本批 0 次）** | `invalid_model_output` | `*aierr.Error(KindDecode)` | `LastResponse` 保存该异常响应供排障，异常消息不进 `Messages` |
| 收到合法 `tool_calls`，但 `modelCallCount >= maxModelCalls` | **否（本批 0 次）** | `max_model_calls` | `nil` | 待处理 `Assistant` 消息留在 `Messages` 末尾与 `LastResponse` |
| 收到合法 `tool_calls`，但 `toolCallCount + plannedHandlers > maxToolCalls` | **否（整批 0 次）** | `max_tool_calls` | `nil` | 待处理 `Assistant` 消息留在 `Messages` 末尾与 `LastResponse` |
| 单个工具：未知工具名 / 参数不完整 / Schema 校验失败 | **该工具 0 次**（不耗 `MaxToolCalls`） | 继续当前批次与下一轮 | — | 生成关联 `ToolCallID` 的 `IsError=true` 结果写入 `ToolResults`（`Executed=false`）与 `Messages` |
| 单个工具：`Handler` 返回普通业务 `error` 或 `ToolResult{IsError: true}` | 已执行 1 次（耗 1 次 `MaxToolCalls`） | 继续当前批次与下一轮 | — | 生成关联 `ToolCallID` 的 `IsError=true` 结果写入 `ToolResults`（`Executed=true`，保留 `Details`）与 `Messages` |
| 工具批次中途（两工具间隙或 `Handler` 内部）`runCtx` 取消或超时 | 剩余工具 0 次 | `canceled` / `deadline_exceeded` | 含 `Canceled` / `DeadlineExceeded` 原因链 | 前序已完成工具留在 `ToolResults` 与 `Messages`；当前取消及后续工具**不虚构结果** |

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **错误/中止退出、长度截断保护与执行前取消检查**（`references/pi/packages/agent/src/agent-loop.ts:254-286, 488-513, 585-588, 748-773`）：
  - 在 `agent-loop.ts:254` 中，只要 `message.stopReason === "error" || message.stopReason === "aborted"` 便立即终止整个循环；在 `executeToolCallsSequential`（`585` 行）及 `prepareToolCall`（`748, 768` 行）中每一步都检查 `signal?.aborted`，一旦中止立刻 `break` 停止后续工具。
- **Pi 行为与 sion-core T19 的明确差异**：
  - Pi 在 `agent-loop.ts:276-279, 488-513` 遇到 `stopReason === "length"` 时，因为其流式解析器做了 best-effort JSON 修复，选择调用 `failToolCallsFromTruncatedMessage` 为所有工具生成错误结果并继续下一轮模型请求；而 **sion-core 自 T15 起就不对 `length` 截断做 JSON 猜测修复，并在 Runtime 层选择直接返回明确的 `StopReasonOutputLimit` 停止**，把是否重发或调大 `max_tokens` 的决策权明确交还调用方。

### 2. DeepSeek Harness 的设计与实现
- **中断块隔离与批次取消收敛**（`references/deepseek-harness/packages/core/agent-loop/src/agent.ts:492-576`、`packages/core/tools/src/batch.ts:86-94`、`pipeline.ts:46-56`）：
  - `ReactLoopAgent.step` 将流中途中断的内容单独结算为带 `interrupted: true` 标记的记录或 `assistant/attempt`，绝不把未完成尝试当作正常步骤驱动工具执行；当 `finish.kind === "max-tokens"` 时直接结束当前轮返回 `{ kind: "max-tokens" }`。
- **DeepSeek Harness 行为与 sion-core T19 的差异**：
  - DeepSeek Harness 支持通过 `agent/request-error` 插件钩子决定是否重试失败请求，并在持久化会话中为取消跳过的工具写入合成跳过结果；**sion-core 首版坚持零自动重试（避免副作用工具或计费请求被隐式重放），且在内存中诚实保留已完成部分并通过 `PartialResponse` 分离未完成模型输出**。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [agent/options.go](../../../sion-core/agent/options.go) | `agent` | 新增 `RunOptions.Timeout *time.Duration` 与辅助函数 `DurationPtr(d time.Duration) *time.Duration`；扩展克隆、显式 `<= 0` 校验（`<prefix>.timeout`）与选项合并 |
| [agent/agent.go](../../../sion-core/agent/agent.go) | `agent` | 在 `(*Agent).Run` 完成静态校验后，若 `opts.timeout != nil` 则用 `context.WithTimeout(ctx, *opts.timeout)` 派生 `runCtx`（自动与父 `ctx` deadline 取更早者）并 `defer cancel()` 传入 `runLoop` |
| [agent/loop.go](../../../sion-core/agent/loop.go) | `agent` | 补齐 `caller.Chat` 返回 `err == nil` 后的 `ctx.Err()` 竞态复查（若已取消/超时则记入 `PartialResponse` 并停止），以及 `FinishReasonLength` 下仅追加通过 `Message.Validate()` 的非空消息 |
| [agent/executor.go](../../../sion-core/agent/executor.go) | `agent` | 当 `Handler` 返回非取消类 `runErr` 但此时 `ctx.Err() != nil` 时，用 `fmt.Errorf("%w: %w", runErr, ctxErr)` 双重包装以同时保留两个错误链 |

---

## 第一部分：数据结构与公开契约设计

### 1. `agent/options.go`：新增 `Timeout *time.Duration` 与 `DurationPtr`
```go
package agent

import (
	"time"

	"github.com/SIONLabx/sion-core/ai/aierr"
)

type RunOptions struct {
	// MaxModelCalls 限制单次 Run 最多实际发起的模型请求次数（默认 8；显式 <= 0 报错）。
	MaxModelCalls *int

	// MaxToolCalls 限制单次 Run 最多实际调用本地工具 Handler 的次数（默认 32；显式 <= 0 报错）。
	MaxToolCalls *int

	// Timeout 可选限制整次 Agent.Run 的总耗时上限。
	// nil 表示不额外附加超时（仅受传入 ctx 控制）；非 nil 时必须严格大于 0，并与外部 ctx 的 deadline 自动取更早者。
	Timeout *time.Duration
}

// DurationPtr 返回 d 的独立指针副本，方便调用方显式配置 RunOptions.Timeout。
func DurationPtr(d time.Duration) *time.Duration
```
- `cloneDurationPtr` 深拷贝 `*time.Duration`；
- `validateRunOptions` 检查 `opts.Timeout != nil && *opts.Timeout <= 0`，追加 `FieldIssue{Field: fieldPrefix + ".timeout", Code: aierr.CodeInvalidValue, Reason: "must be greater than 0 when explicitly set"}`；
- `resolveRunOptions(defaults, override)`：若 `override.Timeout != nil` 取 `override.Timeout`，否则取 `defaults.Timeout`（均可为 `nil`）。

---

## 第二部分：核心边界加固细节

### 细节 1：`Agent.Run` 中派生统一 `runCtx`（`agent/agent.go`）
```go
opts := resolveRunOptions(a.defaultOptions, input.Options)
runCtx := ctx
if opts.timeout != nil {
	var cancel context.CancelFunc
	runCtx, cancel = context.WithTimeout(ctx, *opts.timeout)
	defer cancel()
}
```
- 为什么放在所有静态校验（`validateRunOptions`、`Request.Tools`、`Request.Validate()`）之后？因为静态输入错误连运行都不该启动，直接零开销返回 `KindValidation`。
- 为什么不需要自己写 `time.NewTimer` 或后台监控协程？因为标准库 `context.WithTimeout` 内部已经比较了父 `ctx.Deadline()` 与 `now.Add(*opts.timeout)`：父 `ctx` 更早到期时直接复用父截止时间，父 `ctx` 主动 `Cancel()` 时立刻级联取消 `runCtx`，且 `defer cancel()` 在 `Run` 返回瞬间清理定时器资源。

### 细节 2：`caller.Chat` 返回后的竞态取消复查与 `FinishReasonLength` 消息校验（`agent/loop.go`）
1. 在 `resp, err := a.caller.Chat(ctx, callReq)` 之后：
   - 若 `err != nil`：保持现有逻辑保存 `PartialResponse` 并调用 `classifyCallError(ctx, err)`；
   - 若 `err == nil`，**紧接着补一道检查**：
     ```go
     if ctxErr := ctx.Err(); ctxErr != nil {
         if hasPartialResponseData(resp) {
             clonedPartial := cloneResponse(resp)
             state.partialResponse = &clonedPartial
         }
         return state.buildResult(classifyContextError(ctxErr)), ctxErr
     }
     ```
     这样即使调用方注入了一个不检查 `ctx` 的模拟 `ModelCaller`，只要调用期间发生了取消或超时，结果也绝不会被误判为 `StopReasonCompleted`！
2. 在 `clonedResp.FinishReason == chat.FinishReasonLength` 分支中：
   ```go
   if clonedResp.FinishReason == chat.FinishReasonLength {
       if clonedResp.Message != nil &&
           clonedResp.Message.Role == chat.RoleAssistant &&
           clonedResp.Message.Validate() == nil {
           state.messages = append(state.messages, cloneMessage(*clonedResp.Message))
       }
       return state.buildResult(StopReasonOutputLimit), nil
   }
   ```
   既保留非空的截断消息（包括 T15 中 `Complete: false` 但带 `ArgumentsError` 的截断工具调用块），又防止空壳 `Assistant` 消息污染 `RunResult.Messages`。

### 细节 3：`Executor.Execute` 双重错误链保留（`agent/executor.go`）
当 `tool.handler` 返回 `runErr != nil` 且命中取消/超时分支时：
- 若 `errors.Is(runErr, context.Canceled)` 或 `errors.Is(runErr, context.DeadlineExceeded)`，直接返回 `executedOutcome, runErr`；
- 否则若 `ctxErr := ctx.Err(); ctxErr != nil`，返回 `executedOutcome, fmt.Errorf("%w: %w", runErr, ctxErr)`，使上层既能用 `errors.Is(err, context.DeadlineExceeded)` / `context.Canceled` 判定停止原因，又能用 `errors.As` / `errors.Is` 检查 `Handler` 返回的底层错误。

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 在 `agent/options.go` 与 `agent/agent.go` 实现 `Timeout *time.Duration`、`DurationPtr`、非正值校验及 `context.WithTimeout` 派生 | 验证 `Timeout <= 0` 在运行前失败（`ModelCallCount == 0`）；验证外部更早 `Deadline` 与 `RunOptions.Timeout` 更早到期都能准确触发 `StopReasonDeadlineExceeded` |
| 2 | 在 `agent/loop.go` 与 `agent/executor.go` 补齐竞态取消复查、`FinishReasonLength` 空消息保护与双重原因链包装 | 逐项跑通下方 5 大边界验收矩阵（含真实 `*ai.Client` SSE 中途断流/超时及 `-race` 并发检查） |

## 验收场景

1. **三类可恢复工具失败产生关联错误结果并受预算约束**：未知工具、参数 Schema 错误、`Handler` 普通业务错误各自生成带原 `ToolCallID` 的 `IsError: true` 结果写入历史与 `ToolResults`；后续模型轮次仍严格受 `MaxModelCalls` / `MaxToolCalls` / `Timeout` 约束。
2. **四个阶段取消/超时全部立即停止且不转为工具错误**：请求前取消、模型流式读取期间取消、两工具批次间隙取消、工具 `Handler` 执行期间取消均立即停止后续工具与后续模型调用；返回的 `error` 可通过 `errors.Is` 检查 `context.Canceled` / `context.DeadlineExceeded`，绝不把取消包装成普通工具错误交回模型继续循环。
3. **截断与无完整性证据响应零执行保护**：响应因 token 上限截断（`FinishReasonLength`）时，即使工具参数恰好是语法与 Schema 全合法的 JSON（如 `{"city":"杭州"}`），`Handler` 调用次数仍严格为 `0` 并返回 `StopReasonOutputLimit`；空消息、`content_filter`、`unknown` 结束原因、同轮或跨轮重复/空 `ToolCall.ID` 一律不触发 `Handler` 并返回 `StopReasonInvalidModelOutput`。
4. **模型传输失败零重试且完整保留已有成果与 `PartialResponse`**：第 2 轮模型请求发生网络断开、HTTP 500 或 SSE 流半截 EOF 时，模型与第 1 轮已执行的工具均**不会被自动重试**；返回原始可检查的 `*aierr.Error`、`StopReasonModelError`、第 1 轮的 `LastResponse` 与 `ToolResults`，以及第 2 轮残缺的 `PartialResponse`（且残缺消息不混入 `Messages`）。
5. **三类限制（`MaxModelCalls` / `MaxToolCalls` / `Timeout`）独立触发语义一致**：模型次数上限、工具次数上限、整体超时（含 `DefaultOptions.Timeout`、`RunInput.Options.Timeout` 覆盖及外部更早 `ctx` deadline 取早）各自单独触发时，`StopReason`（`max_model_calls` / `max_tool_calls` / `deadline_exceeded`）、`ModelCallCount`、`ToolCallCount` 与已完成结果完全一致，没有任何一种被误报为 `StopReasonCompleted`。

## 理解核对（完成后审阅时交流）

1. 为什么模型在 `FinishReasonLength` 截断时，哪怕最后一个工具调用的 JSON 字符串恰好有闭合右花括号 `{...}` 且能通过 JSON Schema 校验，Runtime 也绝对不能执行它？举一个真实参数被截断却恰好构成合法 JSON 的例子。
2. 为什么模型第 2 轮发生网络超时或 HTTP 502 时，`agent` 层不能自动帮调用方从头重跑一次 `Run`？如果第 1 轮已经执行过工具会造成什么后果？
3. 为什么 `PartialResponse` 要在 `RunResult` 上单独放一个字段，而不能直接追加进 `RunResult.Messages` 末尾或者覆盖掉上一轮成功的 `LastResponse`？

完成标准是 `agent` 包完整跑通上述 5 项边界验收矩阵（含真实 `*ai.Client` + `httptest` 流中断联调与 `-race` 检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `a9265b1`（`feat(agent): 完善超时、截断、取消与失败边界判定契约（T19）`）。
- **涉及文件**：`agent/options.go`、`agent/agent.go`、`agent/loop.go`、`agent/executor.go`（同步更新 `README.md` 与 `AGENTS.md`）。
- **验证证据**：
  1. 包依赖红线：`go list -deps ./agent` 保持零导入 `ai` 入口包与任何 `ai/api/*` 协议实现。
  2. 选项契约与核心循环覆盖率：`go test -count=1 -race -coverprofile=... ./agent/` 下 `agent/options.go` 全部 7 个函数（`IntPtr`、`DurationPtr`、`cloneIntPtr`、`cloneDurationPtr`、`cloneRunOptions`、`validateRunOptions`、`resolveRunOptions`）以及 `extractToolCalls`、`checkAndRecordToolCallIDs`、`classifyContextError` 均为 **100.0%**，`runLoop` 语句覆盖率达 **89.2%**，16 个并发 goroutine 混合异常边界复用同一个 `*agent.Agent` 通过 `-race`。
  3. 完整跑通全部 5 项边界验收矩阵：未知工具、半截 JSON 参数、Schema 错误、`Handler` 普通业务错误及显式 `IsError: true` 均生成关联错误结果并受预算约束；请求前、流读取期间（含调用器忽略 `ctx` 竞态返回 `nil`）、两工具间隙、`Handler` 内部四处取消/超时全部立即停止并保留完整错误链（含 `Executor.Execute` 双重 `%w` 原因链）；真实 `*ai.Client` OpenAI SSE 下 `finish_reason: "length"` 携带合法 JSON 参数仍严格 0 次 `Handler` 执行，空壳 `length` 响应不污染 `Messages`，空/空白/重复 `ToolCall.ID` 及 `content_filter` / `unknown` 结束原因全部拦截为 `StopReasonInvalidModelOutput`；第 2 轮 SSE 流半截 `EOF` 零重试且完整保留第 1 轮 `LastResponse`、`ToolResults` 与第 2 轮残缺 `PartialResponse`；`MaxModelCalls`、`MaxToolCalls`、`Timeout`（含外部更早 `ctx` deadline 取早）各自独立触发时停止原因与计数完全一致。按约定清理临时单测后，`gofmt -l ai agent`、`go vet ./...` 与 `go test ./...` 全部通过。
- **后续衔接**：进入 `T20：返回逐次用量，并正确汇总已知部分`；理解核对问题保留待完成。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `a9265b1`（`feat(agent): 完善超时、截断、取消与失败边界判定契约（T19）`）。
- **涉及文件**：`agent/options.go`、`agent/agent.go`、`agent/loop.go`、`agent/executor.go`（同步更新 `README.md` 与 `AGENTS.md`）。
- **验证证据**：
  1. 包依赖红线：`go list -deps ./agent` 保持零导入 `ai` 入口包与任何 `ai/api/*` 协议实现。
  2. 选项契约与核心循环覆盖率：`go test -count=1 -race -coverprofile=... ./agent/` 下 `agent/options.go` 全部 7 个函数（`IntPtr`、`DurationPtr`、`cloneIntPtr`、`cloneDurationPtr`、`cloneRunOptions`、`validateRunOptions`、`resolveRunOptions`）以及 `extractToolCalls`、`checkAndRecordToolCallIDs`、`classifyContextError` 均为 **100.0%**，`runLoop` 语句覆盖率达 **89.2%**，16 个并发 goroutine 混合异常边界复用同一个 `*agent.Agent` 通过 `-race`。
  3. 完整跑通全部 5 项边界验收矩阵：未知工具、半截 JSON 参数、Schema 错误、`Handler` 普通业务错误及显式 `IsError: true` 均生成关联错误结果并受预算约束；请求前、流读取期间（含调用器忽略 `ctx` 竞态返回 `nil`）、两工具间隙、`Handler` 内部四处取消/超时全部立即停止并保留完整错误链（含 `Executor.Execute` 双重 `%w` 原因链）；真实 `*ai.Client` OpenAI SSE 下 `finish_reason: "length"` 携带合法 JSON 参数仍严格 0 次 `Handler` 执行，空壳 `length` 响应不污染 `Messages`，空/空白/重复 `ToolCall.ID` 及 `content_filter` / `unknown` 结束原因全部拦截为 `StopReasonInvalidModelOutput`；第 2 轮 SSE 流半截 `EOF` 零重试且完整保留第 1 轮 `LastResponse`、`ToolResults` 与第 2 轮残缺 `PartialResponse`；`MaxModelCalls`、`MaxToolCalls`、`Timeout`（含外部更早 `ctx` deadline 取早）各自独立触发时停止原因与计数完全一致。按约定清理临时单测后，`gofmt -l ai agent`、`go vet ./...` 与 `go test ./...` 全部通过。
- **后续衔接**：进入 `T20：返回逐次用量，并正确汇总已知部分`；理解核对问题保留待完成。
