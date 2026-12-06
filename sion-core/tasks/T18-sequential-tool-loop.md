<!-- T18：指导手写第三阶段核心循环——顺序模型→工具→模型调度、双预算上限（MaxModelCalls / MaxToolCalls）、工具结果记录与历史重放保真（agent/loop.go、options.go、state.go、result.go、executor.go、agent.go），逐一说明循环顺序、预算预检与防坑细节，不生成 Go 实现。 -->

# T18：完成顺序的模型 → 工具 → 模型循环

状态：功能验证已完成（`6d02fa5`），理解核对待完成。更新于 2026-12-06。前置任务：[T14：完整表达一次工具调用及其结果历史](T14-tool-history.md)（`5fe6add`）、[T15：拼接工具参数流，区分完整与截断](T15-stream-tool-arguments.md)（`c6e5392`）、[T16：先做一个只调用一次模型的 Agent](T16-single-turn-agent.md)（`3e0d654`）、[T17：注册工具，并在执行前验证参数](T17-register-and-validate-tools.md)（`579a6c2`）。所属阶段：[第三阶段：逐步实现 Agent Runtime，T16—T22](03-agent-runtime.md)。

在 [T16](T16-single-turn-agent.md) 与 [T17](T17-register-and-validate-tools.md) 中，`Agent` 已经具备单轮模型请求、状态深拷贝隔离、可执行工具注册与 `google/jsonschema-go` 严格实参校验，但遇到 `FinishReasonToolCalls` 时仍停在 `StopReasonToolCallsPending`。本卡把“单轮模型调用”与“单次工具执行器 `Executor`”在 `agent/loop.go` 中正式串联成**顺序的模型 → 工具 → 模型自动循环**：调用方只需注册好业务工具并调用一次 `Agent.Run`，Runtime 即可按顺序校验并执行工具、把 `RoleTool` 结果写回历史、继续请求模型，直到模型正常给出最终回答或在明确预算/取消/异常边界处停止。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

把单步能力组合成自动多轮循环时，必须把以下五个核心问题一次立稳：

1. **清晰的协议中立循环骨架（零协议耦合、零模型名特判）**：
   - 循环只依赖统一的 `ModelCaller`、`chat.Request`、`chat.Response`、`chat.Message` 与 `Executor`。`agent/loop.go` 中绝不出现 OpenAI、Anthropic、模型名前缀或任何原生 JSON 字段判断。
   - 每轮拿到完整 `chat.Response` 后，严格按“**先判停止/截断/结构合法性与调用 ID 唯一性 → 追加完整 `Assistant` 消息（保留前导文本及未来推理重放块）→ 预检双预算 → 顺序执行本批工具并追加 `RoleTool` 消息 → 进入下一轮**”推进。
2. **双独立有限预算（`MaxModelCalls` 与 `MaxToolCalls`）的确定性边界**：
   - 除了 `MaxModelCalls`（默认 `8`），新增独立的工具执行预算 **`RunOptions.MaxToolCalls *int`（默认 `DefaultMaxToolCalls = 32`）** 与停止原因 **`StopReasonMaxToolCalls`（`"max_tool_calls"`）**。
   - **只有准备实际调用本地 `Handler` 的工具才消耗 `MaxToolCalls`**（未知工具、不完整参数或 JSON Schema 校验失败因为不触发 `Handler`，不消耗 `MaxToolCalls`）。
   - **批次开始前的两条硬性预检策略**（让行为完全确定，不取决于计数器恰好放在哪一行）：
     1. **模型续调预算预检**：执行工具的目的是把结果交回模型继续推理；若当前 `state.modelCallCount >= opts.maxModelCalls`（执行完这批工具后已没有额度再发下一轮模型请求），则**不再执行本批工具**，保留刚刚收到的 `Assistant` 工具调用消息在 `Messages` 与 `LastResponse` 中，直接返回 `StopReasonMaxModelCalls`（`err == nil`）。
     2. **工具批次容量预检**：统计本批工具调用中通过 `Executor.ValidateCall`（即计划实际进入 `Handler`）的数量 `plannedHandlers`；若 `state.toolCallCount + plannedHandlers > opts.maxToolCalls`，则**整批不开始执行**，保留待处理 `Assistant` 消息并返回 `StopReasonMaxToolCalls`（`err == nil`）。
3. **同一响应内多工具保序执行，跨工具与跨回合严格按 `ToolCall.ID` 关联（严禁去重）**：
   - 一个 `Assistant` 响应包含多个 `ContentToolCall` 时，严格按它们在 `resp.Message.Content` 中出现的顺序依次处理，生成的 `RoleTool` 消息也按完全相同的顺序追加进 `state.messages`。
   - 即使同一轮或不同回合出现**工具名相同、参数字节也完全相同**的调用（如两次调用 `get_time({})` 或 `random_int({})`），只要 `ToolCall.ID` 不同就必须分别执行并各自生成对应 `ToolCallID` 的结果，绝不擅自缓存去重；反之，若模型输出了空 ID 或与同轮/历史回合冲突的重复 `ToolCall.ID`，必须在执行任何 `Handler` 之前判为 `StopReasonInvalidModelOutput` 停止。
4. **可恢复工具错误 vs 立即终止错误的明确分界**：
   - **形成关联错误结果并继续循环（在预算内给模型自修正机会）**：未知工具名、模型参数 JSON 语法损坏（`Complete == false` 但 `FinishReason == FinishReasonToolCalls`）、JSON Schema 校验失败、`Handler` 返回普通业务 `error` 或 `ToolResult{IsError: true}`。这些都在 `Executor.Execute` 中产出 `IsError: true` 的 `RoleTool` 消息追加进历史。
   - **立即停止循环且不虚构后续结果**：每次调模型前、每个工具执行前及执行中发生 `context.Canceled` / `context.DeadlineExceeded`，或模型调用返回传输/HTTP/解码错误（`StopReasonModelError`），或响应为 `FinishReasonLength`（`StopReasonOutputLimit`）/ `FinishReasonContentFilter`（`StopReasonInvalidModelOutput`）。批次中途取消时，保留已完成工具的 `ToolResults` 与消息，剩余工具绝不执行。
5. **在 `RunResult` 中完整交付已完成工具记录（`ToolResults`）与实际执行计数（`ToolCallCount`）**：
   - 调用方除了拿到完整对话历史 `Messages`，还需要直接检视本次运行完成了哪些工具调用、属于第几次模型请求、是否失败、是否真正触发了 `Handler` 以及携带了什么私有 `Details`（因为 `Details` 不会进入 `Messages`）。

---

## 先看全局：顺序模型 → 工具 → 模型循环状态图

```text
Agent.Run(ctx, input)
  ├── 前置静态校验：a / caller / ctx 非空，options(MaxModelCalls, MaxToolCalls) 合法，
  │                 input.Request.Tools 与 ToolChoice 为空，input.Request.Validate() 通过
  └── 初始化 runState(messages 快照, 派生 declarations, modelCallCount=0, toolCallCount=0)
        │
        ▼
  ┌───► 循环轮次开始（runLoop）
  │       ├── 1. 检查 ctx.Err() != nil ──► 返回 Canceled / DeadlineExceeded
  │       ├── 2. 检查 state.modelCallCount >= opts.maxModelCalls ──► 返回 MaxModelCalls
  │       ├── 3. 构造并校验 callReq := state.nextRequest()
  │       ├── 4. state.modelCallCount++，调用 caller.Chat(ctx, callReq)
  │       │       └── 若 err != nil：保存可用 PartialResponse，返回 Canceled / DeadlineExceeded / ModelError
  │       ├── 5. 保存 clonedResp 到 state.lastResponse，按结束原因与结构分流：
  │       │       ├── FinishReasonLength ──► 追加有效 Assistant 消息（不跑工具！），返回 OutputLimit
  │       │       ├── FinishReasonContentFilter / 空消息 / 非 Assistant / Message.Validate() 失败
  │       │       │     ──► 返回 InvalidModelOutput + *aierr.Error(KindDecode)
  │       │       ├── FinishReasonStop：
  │       │       │     ├── 若含 ContentToolCall 块（自相矛盾）──► 返回 InvalidModelOutput
  │       │       │     └── 纯正常回答 ──► 追加 Assistant 消息，返回 StopReasonCompleted！
  │       │       └── FinishReasonToolCalls：
  │       │             ├── 提取全部 ToolCall；若数量为 0 或存在同轮/跨轮重复 ToolCall.ID
  │       │             │     ──► 返回 InvalidModelOutput（0 次 Handler 调用！）
  │       │             ├── 追加完整 Assistant 消息到 state.messages（完整保留前导文本等所有块）
  │       │             ├── 预算预检 A：state.modelCallCount >= opts.maxModelCalls
  │       │             │     ──► 不执行本批工具，返回 StopReasonMaxModelCalls, nil
  │       │             ├── 预算预检 B：planned := 统计本批 ValidateCall(tc)==nil 的数量；
  │       │             │     若 state.toolCallCount + planned > opts.maxToolCalls
  │       │             │     ──► 整批不开始，返回 StopReasonMaxToolCalls, nil
  │       │             └── 按原始顺序遍历本批每个 toolCall：
  │       │                   ├── 检查 ctx.Err() != nil ──► 停止剩余工具，返回 Canceled / DeadlineExceeded
  │       │                   ├── outcome, execErr := executor.Execute(ctx, toolCall)
  │       │                   ├── 若 outcome.Executed 为 true：state.toolCallCount++
  │       │                   ├── 若 execErr != nil（如 Handler 内取消/超时）：立即停止并返回对应原因与错误
  │       │                   └── 记录 ToolCallRecord 到 state.toolResults，追加 outcome.Message 到 state.messages
  └───────┴── 本批工具全部处理完毕，进入下一轮模型调用！
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **主循环与顺序工具批次**（`references/pi/packages/agent/src/agent-loop.ts:172-330, 540-594`）：
  - `runLoop` 在每次收到 `AssistantMessage` 后先压入消息历史；若 `stopReason === "error"` 或 `"aborted"` 立即退出；提取 `toolCalls` 后调用 `executeToolCallsSequential` 按模型输出顺序逐个准备、校验、执行，每完成一个就转成 `ToolResultMessage` 并在检测到 `signal?.aborted` 时立即 `break` 停止剩余工具。
- **Pi 行为与 sion-core T18 的明确差异**：
  - Pi 在 `agent-loop.ts:276-278` 遇到 `stopReason === "length"` 且含工具调用时，会调用 `failToolCallsFromTruncatedMessage` 合成错误工具结果并继续下一轮；而 **sion-core 选择在 `FinishReasonLength` 时直接停在 `StopReasonOutputLimit`**，不执行工具也不隐式续调。
  - Pi 默认不内置硬性的 `MaxModelCalls` / `MaxToolCalls` 计数器（交由外部 `finishTurn` 钩子控制），且支持并行工具调度模式；**sion-core 在核心循环内直接内置双有限预算（默认 8 次模型调用 / 32 次工具执行），并在本卡只实现确定性的顺序执行**。

### 2. DeepSeek Harness 的设计与实现
- **Step 驱动与会话历史单一事实源**（`references/deepseek-harness/packages/core/agent-loop/src/agent.ts:428-603`、`packages/core/tools/src/batch.ts:50-95`）：
  - `ReactLoopAgent.step` 在每一步先向 Session 提交完整的 Assistant 消息（连同 `source` / `replayState` 重放信息），若 `finish.kind === "max-tokens"` 直接以 `{ kind: "max-tokens" }` 结束当前轮（与 sion-core 的 `StopReasonOutputLimit` 策略一致！）；否则将 `tool-call` 块交给 `tools.execute` 按模型原始顺序产出与 `callId` 关联的结果，下一步再从完整历史派生新请求。
- **DeepSeek Harness 行为与 sion-core T18 的差异**：
  - DeepSeek Harness 支持独占屏障与有界并发池混合调度，并在批次中途取消时为未启动调用合成跳过记录以维持持久化 Session 日志闭合；**sion-core 的 `Run` 是单次内存调用，仅做顺序执行，中途取消时诚实保留已执行工具结果并直接返回取消错误，不虚构未执行工具的结果**。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [agent/options.go](../../../sion-core/agent/options.go) | `agent` | 新增 `DefaultMaxToolCalls = 32` 与 `RunOptions.MaxToolCalls *int`；扩展克隆、非正值校验与默认值合并逻辑 |
| [agent/result.go](../../../sion-core/agent/result.go) | `agent` | 新增 `StopReasonMaxToolCalls = "max_tool_calls"`、`ToolCallRecord` 结构体，并在 `RunResult` 增加 `ToolResults []ToolCallRecord` 与 `ToolCallCount int` |
| [agent/state.go](../../../sion-core/agent/state.go) | `agent` | 在 `runState` 维护 `toolResults []ToolCallRecord`、`toolCallCount int` 与已见 `seenToolCallIDs map[string]struct{}`，在 `buildResult` 深拷贝 `ToolResults` |
| [agent/executor.go](../../../sion-core/agent/executor.go) | `agent` | 微调 `Execute`：当 `Handler` 已被实际调用但在执行期间因 `ctx` 取消/超时返回错误时，返回的 `ToolCallOutcome.Executed` 置为 `true`，使外层 `toolCallCount` 统计绝对精确 |
| [agent/loop.go](../../../sion-core/agent/loop.go) | `agent` | 实现核心顺序循环 `(*Agent).runLoop(ctx, state, opts, origReq)` 及响应检查、调用 ID 冲突检测、双预算预检与批次顺序执行辅助函数 |
| [agent/agent.go](../../../sion-core/agent/agent.go) | `agent` | 将 `(*Agent).Run` 在完成输入校验与 `runState` 初始化后委托给 `a.runLoop`，清理单轮过渡期的旧收尾函数 |

---

## 第一部分：数据结构与公开契约设计

### 1. `agent/options.go`：新增 `MaxToolCalls` 预算配置
```go
// DefaultMaxModelCalls 是单次 Agent.Run 未显式配置时的默认最大模型调用次数。
const DefaultMaxModelCalls = 8

// DefaultMaxToolCalls 是单次 Agent.Run 未显式配置时的默认最大工具 Handler 执行次数。
const DefaultMaxToolCalls = 32

type RunOptions struct {
	// MaxModelCalls 限制单次 Run 最多实际发起的模型请求次数。
	// nil 表示未显式配置（默认 8）；显式传入 <= 0 在运行开始前即报错。
	MaxModelCalls *int

	// MaxToolCalls 限制单次 Run 最多实际调用工具 Handler 的次数（未知工具与参数校验失败不消耗该次数）。
	// nil 表示未显式配置（默认 32）；显式传入 <= 0 在运行开始前即报错。
	MaxToolCalls *int
}
```
- `validateRunOptions(opts, fieldPrefix)` 同时检查 `MaxModelCalls`（`<prefix>.max_model_calls`）与 `MaxToolCalls`（`<prefix>.max_tool_calls`），将所有问题一次性收集返回。

### 2. `agent/result.go`：新增 `StopReasonMaxToolCalls`、`ToolCallRecord` 与 `RunResult` 字段
```go
const (
	StopReasonCompleted          StopReason = "completed"
	StopReasonToolCallsPending   StopReason = "tool_calls_pending"
	StopReasonOutputLimit        StopReason = "output_limit"
	StopReasonInvalidModelOutput StopReason = "invalid_model_output"
	StopReasonMaxModelCalls      StopReason = "max_model_calls"
	StopReasonMaxToolCalls       StopReason = "max_tool_calls" // 剩余工具执行次数预算不足以执行当前批次的 Handler
	StopReasonCanceled           StopReason = "canceled"
	StopReasonDeadlineExceeded   StopReason = "deadline_exceeded"
	StopReasonModelError         StopReason = "model_error"
)

// ToolCallRecord 记录一次 Run 中已完成处理的单个工具调用结果及其所属模型调用序号。
type ToolCallRecord struct {
	ModelCallIndex int        `json:"model_call_index"` // 触发本次工具调用的模型请求序号（从 1 开始，与当时 ModelCallCount 一致）
	ToolCallID     string     `json:"tool_call_id"`     // 关联的 chat.ToolCall.ID
	ToolName       string     `json:"tool_name"`        // 目标工具名称
	Result         ToolResult `json:"result"`           // 完整工具结果（含 Content、IsError 与调用方私有 Details）
	IsError        bool       `json:"is_error"`         // 是否为错误结果（与 Result.IsError 一致，方便顶层直接读取）
	Executed       bool       `json:"executed"`         // 是否实际调用了本地 Handler（未知工具或参数校验失败时为 false）
}

type RunResult struct {
	StopReason      StopReason       `json:"stop_reason"`
	LastResponse    *chat.Response   `json:"last_response,omitempty"`
	PartialResponse *chat.Response   `json:"partial_response,omitempty"`
	Messages        []chat.Message   `json:"messages,omitempty"`
	ToolResults     []ToolCallRecord `json:"tool_results,omitempty"`
	ModelCallCount  int              `json:"model_call_count"`
	ToolCallCount   int              `json:"tool_call_count"`
}
```

---

## 第二部分：核心实现步骤与防坑细节

### 步骤 1：在 `runState` 中维护已见 `ToolCall.ID` 集合与 `ToolResults` 深拷贝（`agent/state.go`）
1. `newRunState(req, tools)` 初始化时，扫描初始输入 `req.Messages` 中所有 `RoleAssistant` 消息里的 `ContentToolCall`，把它们的 `ToolCall.ID` 记入 `seenToolCallIDs map[string]struct{}`。
2. 提供 `cloneToolCallRecord` / `cloneToolCallRecords`：深拷贝 `Record.Result.Content`（保留 `Details` 原值引用供调用方读取），确保外部修改 `RunResult.ToolResults[i].Result.Content` 不会污染内部切片。

### 步骤 2：精确校验每轮 `Assistant` 响应并提取有序工具批次（`agent/loop.go`）
当 `a.caller.Chat(ctx, callReq)` 成功返回 `resp` 后，先克隆存入 `state.lastResponse`（同时清空旧的 `state.partialResponse`，因为新一轮完整响应已产出；若后续轮次失败再记录新的 `PartialResponse`），然后按以下顺序严格检查：
1. **`FinishReasonLength` 优先拦截**：若 `resp.FinishReason == chat.FinishReasonLength`，当 `resp.Message != nil && resp.Message.Role == chat.RoleAssistant` 时克隆追加进 `state.messages`，立即返回 `state.buildResult(StopReasonOutputLimit), nil`（**绝不执行其中任何工具**）。
2. **`FinishReasonContentFilter` 拦截**：返回 `StopReasonInvalidModelOutput` 与 `invalidModelOutputError`。
3. **消息基础结构自洽性检查**：
   - 检查 `resp.Message == nil || resp.Message.Role != chat.RoleAssistant || len(resp.Message.Content) == 0`，以及 **`resp.Message.Validate() != nil`**！
   - 为什么要显式调一次 `resp.Message.Validate()`？因为单元测试中的脚本化 `ModelCallerFunc` 或自定义适配器可能直接构造一个空 `ToolCall.ID`、空 `ToolName` 或 `Complete: false` 却未填 `ArgumentsError` 的残缺消息；在进入工具执行前拦成 `StopReasonInvalidModelOutput`，能避免半途写进 `state.messages` 后在下一轮 `callReq.Validate()` 时报成莫名其妙的内部请求错误。
4. **提取有序 `[]chat.ToolCall` 并检查 `FinishReason` 一致性与 ID 唯一性**：
   - 遍历 `resp.Message.Content` 收集所有 `block.Type == chat.ContentToolCall` 的 `*block.ToolCall`。
   - 若 `resp.FinishReason == chat.FinishReasonStop`：若 `len(toolCalls) > 0` 报 `StopReasonInvalidModelOutput`；否则追加 `Assistant` 消息并返回 `StopReasonCompleted, nil`！
   - 若 `resp.FinishReason == chat.FinishReasonToolCalls`：
     - 若 `len(toolCalls) == 0`：报 `StopReasonInvalidModelOutput`；
     - 检查本批每个 `tc.ID` 是否已在 `state.seenToolCallIDs` 或本批前序调用中出现过：一旦发现重复 `ToolCall.ID`，**在调用任何 `Handler` 之前**直接返回 `StopReasonInvalidModelOutput` 与明确指出重复 `tool_call id` 的错误！
     - 校验全部通过后，将本批 `tc.ID` 记入 `state.seenToolCallIDs`，并将完整 `cloneMessage(*resp.Message)` 追加到 `state.messages`（这样 `Assistant` 消息中的前导说明文本及未来的推理内容块都会原封不动保存在对应工具结果之前）。
   - 其它未知 `FinishReason`：统一报 `StopReasonInvalidModelOutput`。

### 步骤 3：双预算预检与顺序工具批次执行（`agent/loop.go` & `agent/executor.go`）
1. **模型续调预算预检**：
   ```go
   if state.modelCallCount >= opts.maxModelCalls {
       return state.buildResult(StopReasonMaxModelCalls), nil
   }
   ```
   （注意：此时待处理的 `Assistant` 工具调用消息已经保存在 `state.messages` 与 `state.lastResponse` 中，且还没有执行任何本批 `Handler`！）
2. **工具执行次数预算预检**：
   ```go
   plannedHandlers := a.executor.CountExecutableCalls(toolCalls) // 统计 ValidateCall(tc) == nil 的个数
   if state.toolCallCount+plannedHandlers > opts.maxToolCalls {
       return state.buildResult(StopReasonMaxToolCalls), nil
   }
   ```
   - 在 `Executor` 上增加一个轻量辅助方法（如 `CountExecutableCalls` 或在循环内遍历 `a.executor.ValidateCall(tc) == nil`）：因为未知工具、不完整参数与 Schema 校验失败不会调用 `Handler`，它们计为 `0`；只有真正将要进入 `Handler` 的调用才计入 `plannedHandlers`。若超出剩余额度，**整批不开始**，直接返回 `StopReasonMaxToolCalls, nil`！
3. **按原始顺序逐个执行工具并同步更新状态**：
   - 循环遍历 `tc := range toolCalls`：
     - 每次调用前先检查 `if ctxErr := ctx.Err(); ctxErr != nil`，若已取消/超时，立即返回 `(state.buildResult(classifyContextError(ctxErr)), ctxErr)`（已执行的前序工具结果保留在 `state.toolResults` 和 `state.messages` 中，当前与后续工具不执行）；
     - 调用 `outcome, execErr := a.executor.Execute(ctx, tc)`；
     - 若 `outcome.Executed` 为 `true`：`state.toolCallCount++`（确保在 `Executor.Execute` 中当 `Handler` 实际启动但中途因 `ctx` 取消返回错误时，也返回 `ToolCallOutcome{ToolCallID: call.ID, ToolName: call.Name, Executed: true}, ctxErr`）；
     - 若 `execErr != nil`：通过 `classifyToolExecError(ctx, execErr)` 区分取消/超时与内部异常，立即停止循环返回；
     - 将 `ToolCallRecord{ModelCallIndex: state.modelCallCount, ToolCallID: outcome.ToolCallID, ToolName: outcome.ToolName, Result: outcome.Result, IsError: outcome.Result.IsError, Executed: outcome.Executed}` 追加进 `state.toolResults`，并将 `outcome.Message` 追加进 `state.messages`。
4. 本批全部 `ToolCall` 均已生成配对的 `RoleTool` 消息追加进 `state.messages` 后，外层 `for` 循环自然进入下一轮模型请求！

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 扩展 `agent/options.go`、`result.go`、`state.go`、`executor.go`：补齐 `MaxToolCalls`、`StopReasonMaxToolCalls`、`ToolCallRecord`、`ToolCallCount` 与 `Execute` 中途取消的 `Executed` 标记 | 检查显式 `MaxToolCalls <= 0` 在运行前报错；检查 `buildResult` 对 `ToolResults` 做了深拷贝隔离 |
| 2 | 在 `agent/loop.go` 实现顺序循环并在 `agent/agent.go` 接入 `Run` | 用脚本化 `ModelCallerFunc` 及真实 `*ai.Client`（配 `httptest` OpenAI SSE 流）验证两轮闭环、并行多工具保序、同名同参不同 ID 不去重、双预算停止与中途取消 |

## 验收场景

1. **标准两轮闭环（模型 → 工具 → 模型）**：第一轮模拟模型返回 1 个合法工具调用，第二轮读取工具结果后返回最终文本回答；验证 `ModelCallCount == 2`、`ToolCallCount == 1`、`Handler` 恰好调用 1 次、`StopReason == StopReasonCompleted`，且 `ToolResults[0]` 准确记录 `ModelCallIndex == 1`、调用 ID、工具名与私有 `Details`。
2. **第二轮请求历史完整且配对无损**：捕获第二次传给 `ModelCaller.Chat`（以及经 `*ai.Client` + `openaichat` 发出的原生 HTTP 请求体）的 `Messages`，确认完整保留初始输入、第一轮 `Assistant` 消息的前导文本与 `ToolCall` 块、以及 `ToolCallID` 精确关联的 `RoleTool` 消息（且不泄漏 `Details`）。
3. **单响应多工具严格保序，同名同参按 ID 独立执行**：一个 `Assistant` 响应同时包含 2～3 个工具调用（含两个同名同参但不同 `ID` 的调用）时，`Handler` 触发顺序、`RunResult.ToolResults` 顺序与 `Messages` 中 `RoleTool` 消息顺序完全一致，绝不按名称或参数擅自去重；若出现重复 `ToolCall.ID`，则 `Handler` 零执行并报 `StopReasonInvalidModelOutput`。
4. **双有限预算（`MaxModelCalls` / `MaxToolCalls`）准确停止且保留已有成果**：
   - 模型持续请求工具触发 `MaxModelCalls` 上限时：最后一轮无法续调模型的工具批次**不执行**，返回 `StopReasonMaxModelCalls`（`err == nil`），之前已完成的轮次与工具结果完整保留；
   - 剩余 `MaxToolCalls` 不足以容纳本批计划执行的 `Handler` 时：**整批不开始**，返回 `StopReasonMaxToolCalls`（`err == nil`）；而未知工具或 Schema 校验失败不消耗 `MaxToolCalls`，模型可在预算内收到错误提示并自修正完成回答。
5. **取消、截断与模型错误立即阻断后续调度，替换调用器零改循环**：第 1 个工具执行完后 `ctx` 取消（或在第 2 个工具 `Handler` 内取消）时，第 1 个工具结果保留，后续工具与第二轮模型调用绝不触发，返回 `StopReasonCanceled` / `StopReasonDeadlineExceeded`；遇到 `FinishReasonLength` 或模型传输错误立即停止；同一套循环逻辑无缝对接内存 `ModelCallerFunc` 与真实 `*ai.Client`。

## 理解核对（完成后审阅时交流）

1. 当模型在第 `MaxModelCalls` 次（最后一次允许的模型调用）返回了一个合法工具调用时，为什么我们选择**不执行这个工具**就直接以 `StopReasonMaxModelCalls` 停止，而不是先把工具执行完再停？如果工具有写库/发消息等外部副作用会带来什么影响？
2. 为什么当一批工具里包含 2 个合法工具调用而剩余 `MaxToolCalls` 只有 1 时，选择“**整批不开始**”而不是“只执行第 1 个工具然后停下”？结合 `chat.Request.Validate()` 的工具历史配对规则想想会发生什么。
3. 为什么未知工具名、参数校验失败和普通业务错误要转成 `IsError: true` 的 `RoleTool` 消息继续下一轮，而 `context.Canceled` 却必须立刻中断循环、绝不能转成工具错误喂回给模型？

完成标准是 `agent` 包在脚本化 `ModelCallerFunc` 与真实 `*ai.Client`（配 `httptest`）下通过上述全部 5 项验收场景（含 `-race` 并发检查与包依赖方向检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `6d02fa5`（`feat(agent): 实现顺序模型→工具→模型循环与双预算控制（T18）`）。
- **涉及文件**：`agent/options.go`、`agent/result.go`、`agent/state.go`、`agent/executor.go`、`agent/loop.go`、`agent/agent.go`（同步更新 `README.md` 与 `AGENTS.md`）。
- **验证证据**：
  1. 包依赖红线：`go list -deps ./agent` 保持只依赖标准库、`github.com/google/jsonschema-go/jsonschema` 以及 `ai/aierr`、`ai/chat`、`ai/usage`，零导入 `ai` 入口包与任何 `ai/api/*` 协议实现。
  2. 核心循环覆盖率与并发安全：`go test -race -coverprofile=... ./agent` 下 `runLoop` 语句覆盖率达 **96.7%**，`extractToolCalls`、`checkAndRecordToolCallIDs`、`classifyContextError`、`resolveRunOptions`、`newRunState`、`nextRequest`、`buildResult`、`cloneToolCallRecord`、`cloneToolCallRecords`、`cloneUsage`、`cloneResponse`、`hasPartialResponseData` 均为 **100.0%**；20 个 goroutine 并发复用同一个 `*agent.Agent` 跑多轮工具循环通过 `-race`。
  3. 完整跑通全部 5 项验收场景：两轮闭环及真实 `*ai.Client` + OpenAI SSE 分片流端到端联调（前导文本完整保留、`Details` 绝不泄漏至原生报文）；同一响应内多工具与同名同参不同 `ID` 严格保序且不去重；同轮/跨轮及与初始输入历史冲突的重复 `ToolCall.ID` 在执行任何 `Handler` 前拦截为 `StopReasonInvalidModelOutput`；`MaxModelCalls` 耗尽时不执行尾部待处理批次、`MaxToolCalls` 不足容纳本批计划 `Handler` 时整批不开始、未知工具与 Schema 错误不消耗 `MaxToolCalls` 且支持模型自修正；批次中途取消（第 1 个工具后取消或第 2 个 `Handler` 内取消）、`FinishReasonLength` 截断与第 2 轮传输错误立即阻断后续调度并完整保留已有成果及 `PartialResponse`。按约定清理临时单测后，`gofmt -l ai agent`、`go vet ./...` 与 `go test ./...` 全部通过。
- **后续衔接**：进入 [T19：让失败、截断、取消和限制都有明确结果](T19-failure-truncation-cancel-limits.md)；理解核对问题保留待完成。
