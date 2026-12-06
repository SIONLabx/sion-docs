<!-- T20：指导手写 Agent 逐次模型用量记录、流式快照单槽替换、字段级已知小计与覆盖率汇总以及工具内部显式用量隔离（agent/result.go、tool.go、executor.go、state.go、loop.go），不主动生成 Go 实现。 -->

# T20：返回逐次用量，并正确汇总已知部分

状态：已完成（`3bfac99`），理解核对待完成。更新于 2026-12-06。前置任务：[T02：保留模型返回的用量，区分缺失与零](T02-usage.md)（`21a7df5`）、[T12：解析 Chat Completions 的文本流并生成最终结果](T12-openai-chat-stream.md)（`cb2cf5e`）、[T19：让失败、截断、取消和限制都有明确结果](T19-failure-truncation-cancel-limits.md)（`a9265b1`）。所属阶段：[第三阶段：逐步实现 Agent Runtime，T16—T22](03-agent-runtime.md)。

在 [T16—T19](03-agent-runtime.md) 中，`Agent.Run` 已经具备完整的顺序工具循环、双预算控制、整体超时与失败/取消/截断边界保护，但调用方目前只能从 `LastResponse.Usage` 或 `PartialResponse.Usage` 看到**最后一次**请求的用量，既看不到多轮循环里每一次请求的逐次账单，也拿不到跨轮汇总值。

本卡把 [T02](T02-usage.md) 定义的七字段可选指针语义（`nil` 表示未报告、`*0` 表示明确为零、父子明细不重复相加、token 与图片张数分立）延伸到整个多轮 Agent 运行期：为每次实际发起的模型请求建立一条独立的 `CallUsageRecord`（含失败/中断请求），按字段独立计算已知小计 `KnownUsage` 与逐字段覆盖率 `UsageCoverage`，明确区分“模型响应完整”与“用量统计完整”，并将工具显式上报的内部模型用量独立存放在 `ToolUsages` / `ToolKnownUsage` 中，绝不混入或重复计入主循环用量。本次仅细化设计文档，不主动生成 Go 源码。

---

## 这次要解决什么问题

多轮 Agent 循环做用量汇总时，最容易踩五个坑：

1. **把上游未报告（`nil`）偷偷当成 `0` 累加**：如果第 1 轮返回 `Input: 10, Output: 5`，第 2 轮网关省略了 `usage`（或流中途断开没拿到 `usage`），一旦用普通 `int64` 初始化为 `0` 累加，调用方看到“总输入 10、总输出 5”就会误以为这是两轮的精确总消耗。
2. **把同一请求流里的多次累计快照重复相加**：流式协议里同一个请求可能多次发出渐进或最终累计快照（例如输出 token 依次报告 `2`、`5`、`7`），它们描述的是**同一次请求的最新快照**，只能更新该次请求槽位，最终计 `7`，绝不能算成 `2 + 5 + 7 = 14`。
3. **把缓存/思考子明细重复加回父计数或捏造 `TotalTokens`**：按 [T02](T02-usage.md) 统一口径，`InputTokens` 已包含 `CacheReadTokens` / `CacheWriteTokens`，`OutputTokens` 已包含 `ReasoningTokens`，`GeneratedImages` 单位是“张”。跨轮汇总必须严格**同字段对同字段累加**，绝不能把 `ReasoningTokens` 再加进 `OutputTokens`，也不能在 `TotalTokens` 缺失时用 `InputTokens + OutputTokens` 伪造 `TotalTokens`。
4. **把“有一个 `TotalTokens`”或“响应正常结束”等同于“用量完整”**：有些兼容网关只返回 `total_tokens: 150` 而不给输入/输出拆分，或者返回了正常文本但某个计数字段为非法负数被降级为 `Diagnostic`；此时模型响应虽可正常使用，但该次及整次运行的用量绝不能标为 `complete`。
5. **把工具内部的额外模型调用混入主循环账单**：例如某个注册工具内部自己调用了一次子模型做摘要或调用了图片生成接口，如果主循环试图猜测或直接把它加进主循环 `CallUsages`，就会污染主模型上下文窗口估算或导致同一模型实例被重复计费。

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **基础 Usage、可选明细合并与工具独立用量**（`references/pi/packages/ai/src/types.ts:459-487`、`packages/agent/src/types.ts:424-446`、`packages/agent/src/agent-loop.ts:897-955`、`packages/coding-agent/src/core/usage-totals.ts:31-55, 63-99`）：
  - 在 `packages/agent/src/types.ts:434-435` 中，`AgentToolResult` 单独声明了 `usage?: Usage`，注释明确写道：`Usage from the final tool execution itself, if available. Not used for main LLM context accounting.`；`agent-loop.ts:949` 将其挂在 `ToolResultMessage.usage` 上。
  - 在 `packages/coding-agent/src/core/usage-totals.ts:40-42` 中，`combineUsage` 对可选的 `reasoning` 与 `cacheWrite1h` 仅在至少一方非 `undefined` 时才合并为数值，否则保持缺失；而在 `getUsageCostBreakdown`（`63-90` 行）中，主循环 `assistant` 消息按 `${provider}/${model}` 归集，`toolResult.usage` 则单独归入 `"Tools/summaries"` 桶，绝不与主模型混算。
- **Pi 行为与 sion-core T20 的关键差异**：
  - Pi 的 `Usage` 将 `input`（在 Pi 口径中指未缓存输入）、`output`、`cacheRead`、`cacheWrite`、`totalTokens` 全部定为必填 `number`，缺省初始化为 `0`（如 `packages/agent/src/agent.ts:549` 的 `EMPTY_USAGE`）；而 **sion-core 坚持 T02 的七个 `*int64` 可选指针口径（`InputTokens` 含缓存、`OutputTokens` 含思考），严格保留字段级缺失状态与覆盖率，且首版不引入价格表与 `cost` 计算**。

### 2. DeepSeek Harness 的设计与实现
- **单请求单槽位快照替换与跨步骤严格完整性推导**（`references/deepseek-harness/packages/llm/llm/src/assembler.ts:85-88`、`packages/core/agent-loop/src/agent.ts:500-576`、`packages/llm/token-meter/src/usage-projection.ts:34-44, 111-144`、`packages/llm/token-meter/src/turn-usage.ts:13-27, 126-159, 178-274`）：
  - `BlockAssembler.push`（`assembler.ts:85-88`）遇到 `chunk.type === 'usage'` 时直接覆盖 `this._usage = chunk.usage`；`ReactLoopAgent`（`agent.ts:510, 573`）无论流正常结束（`assistant/message`）还是中途中断（`interrupted: true`），都把终止前最后观测到的 `live.usage` 封存到该步骤事件上。
  - `tokenUsageProjectionDefinition`（`usage-projection.ts:34-44, 131-141`）按 `(turn, step)` 记录上一个样本并用 `addReplacing` 替换同一步骤的旧流式样本，保证流式块与终态消息不会双计。
  - `deriveTurnTokenUsage`（`turn-usage.ts:126-159`）在聚合多个 attempt 时，对可选子桶 `cacheReadTokens`、`cacheWriteTokens`、`reasoningTokens` 要求 `attempts.every(...)` 全部报告才给出精确汇总值，且使用 `safeSum` 防止整数溢出。
- **DeepSeek Harness 行为与 sion-core T20 的关键差异**：
  - `deriveTurnTokenUsage` 采用全有或全无策略（只要任一 attempt 缺 usage 或未正常闭环就直接返回 `undefined`）；而 **sion-core 同时提供逐次记录 `CallUsages`、保留所有已知部分小计的 `KnownUsage` 以及逐字段覆盖率 `UsageCoverage` + `UsageStatus`**，既不丢弃中断前拿到的已知消耗，又明确告知调用方统计是否完整。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [agent/tool.go](../../../sion-core/agent/tool.go) | `agent` | 在 `ToolResult` 上新增可选字段 `Usage *usage.Usage`（仅承载工具内部显式上报的模型调用用量；`ToChatMessage` 仍只转换模型可见内容，不把 `Usage` 塞入对话历史） |
| [agent/executor.go](../../../sion-core/agent/executor.go) | `agent` | 在 `ToolCallOutcome` 中透传清洗/深拷贝后的工具 `Usage` 与可能的非致命 `UsageDiagnostics`（仅工具 `Usage` 计数为负时不阻断正常工具结果，将该负数字段置 `nil` 并记录诊断） |
| [agent/result.go](../../../sion-core/agent/result.go) | `agent` | 定义 `UsageStatus`、`CallUsageRecord`、`UsageFieldCoverage`、`UsageCoverage`、`UsageSummary`、`ToolUsageRecord`，并在 `RunResult` 上暴露 `CallUsages`、`Usage`、`ToolUsages` 与 `ToolKnownUsage` |
| [agent/state.go](../../../sion-core/agent/state.go) | `agent` | 在 `runState` 中维护每次实际模型请求的独立记录槽位（支持同一次请求多次更新快照而不新增记录）、工具显式用量列表、深拷贝及汇总折叠逻辑（含 `int64` 溢出保护） |
| [agent/loop.go](../../../sion-core/agent/loop.go) | `agent` | 在每次 `state.modelCallCount++` 时开启对应 `CallUsageRecord`，在请求成功、竞态取消或错误返回时用观测到的 `Response` / `PartialResponse` / 错误请求 ID 封存该条记录；在工具完成后收集显式上报的 `ToolUsageRecord` |

---

## 第一部分：公开数据结构与状态契约

### 1. `UsageStatus`：区分完整、部分与缺失（`agent/result.go`）
```go
// UsageStatus 表示单次模型请求或整次运行主循环用量的完整性状态。
// 注意：模型响应本身是否正常结束（ResponseComplete）与用量是否完整（UsageStatus）是两个独立维度。
type UsageStatus string

const (
	// UsageStatusComplete 表示请求正常返回、无任何 usage 诊断异常，且至少完整报告了基础对话输入与输出计数（InputTokens 与 OutputTokens）。
	UsageStatusComplete UsageStatus = "complete"
	// UsageStatusPartial 表示已获得至少一个非负计数字段，但请求中途失败/取消、存在 usage 诊断降级、缺少基础输入/输出计数，或跨轮汇总中仅有部分请求完整。
	UsageStatusPartial UsageStatus = "partial"
	// UsageStatusMissing 表示未获得任何可用计数字段（如 Usage 为 nil、所有计数字段均为 nil，或尚未实际发起模型请求）。
	UsageStatusMissing UsageStatus = "missing"
)
```

### 2. 逐次模型请求用量记录：`CallUsageRecord`（`agent/result.go`）
```go
// CallUsageRecord 按实际向 ModelCaller 发起请求的顺序，一对一记录每次请求的用量与追溯元信息。
// 无论该次请求最终正常返回、截断、取消还是报错，只要实际发起了请求就会生成一条记录，因此 len(CallUsages) 恒等于 ModelCallCount。
type CallUsageRecord struct {
	ModelCallIndex   int               `json:"model_call_index"`      // 实际模型请求序号（从 1 开始，1..ModelCallCount）
	ResponseID       string            `json:"response_id,omitempty"` // 上游响应 ID（来自完整或部分响应）
	RequestID        string            `json:"request_id,omitempty"`  // 上游请求 ID（来自完整/部分响应，或失败时 *aierr.Error.RequestID）
	Model            string            `json:"model,omitempty"`       // 上游实际返回的模型 ID；未返回时回退为本次请求的 Model
	Usage            *usage.Usage      `json:"usage,omitempty"`       // 本次请求的用量快照（缺失时保持 nil，绝不填零值结构或把 nil 字段改成 0）
	Status           UsageStatus       `json:"status"`                // 本次请求用量的完整性状态：complete / partial / missing
	ResponseComplete bool              `json:"response_complete"`     // 本次模型响应本身是否完整返回（未因网络错误或取消中断）
	Diagnostics      []chat.Diagnostic `json:"diagnostics,omitempty"` // 本次响应携带或 Runtime 校验产生的非致命诊断
}
```

### 3. 逐字段覆盖率与主循环汇总：`UsageFieldCoverage`、`UsageCoverage`、`UsageSummary`（`agent/result.go`）
```go
// UsageFieldCoverage 描述单个统一计数字段在本次运行所有实际模型请求中的覆盖度。
type UsageFieldCoverage struct {
	ReportedCalls int  `json:"reported_calls"` // 明确报告了该字段合法非负值的请求次数
	TotalCalls    int  `json:"total_calls"`    // 本次运行实际发起的模型请求总次数（即 ModelCallCount）
	Complete      bool `json:"complete"`       // 当且仅当 TotalCalls > 0、ReportedCalls == TotalCalls 且无该字段异常诊断时为 true
}

// UsageCoverage 分别展示 T02 七个计数字段的覆盖情况，防止调用方因存在 TotalTokens 就误以为明细完整。
type UsageCoverage struct {
	InputTokens      UsageFieldCoverage `json:"input_tokens"`
	OutputTokens     UsageFieldCoverage `json:"output_tokens"`
	TotalTokens      UsageFieldCoverage `json:"total_tokens"`
	CacheReadTokens  UsageFieldCoverage `json:"cache_read_tokens"`
	CacheWriteTokens UsageFieldCoverage `json:"cache_write_tokens"`
	ReasoningTokens  UsageFieldCoverage `json:"reasoning_tokens"`
	GeneratedImages  UsageFieldCoverage `json:"generated_images"`
}

// UsageSummary 汇总一次 Run 主循环全部模型请求的已知用量与完整性结论。
type UsageSummary struct {
	Status     UsageStatus   `json:"status"`      // 整体状态：TotalCalls==0 或全 missing 为 missing；全 complete 为 complete；其余均为 partial
	Complete   bool          `json:"complete"`    // 当且仅当 TotalCalls > 0 且每一次实际模型请求的 Status 均为 complete 时为 true
	KnownUsage usage.Usage   `json:"known_usage"` // 各字段已知值独立相加的小计；0 次报告的字段保持 nil，明确报告 0 时为 *0，Raw 恒为 nil
	Coverage   UsageCoverage `json:"coverage"`    // 七个计数字段各自的逐字段覆盖详情
}
```

### 4. 工具内部显式用量隔离：`ToolResult.Usage` 与 `ToolUsageRecord`（`agent/tool.go`、`agent/result.go`）
```go
// agent/tool.go 中扩展 ToolResult：
type ToolResult struct {
	Content []chat.ContentBlock
	IsError bool
	Details any
	Usage   *usage.Usage // 可选：工具内部另行发起模型/生图请求时显式上报的用量；不进入对话历史，也不计入主循环 UsageSummary
}

// agent/result.go 中新增独立记录：
type ToolUsageRecord struct {
	ModelCallIndex int               `json:"model_call_index"`      // 触发该工具的所属模型请求序号
	ToolCallID     string            `json:"tool_call_id"`           // 关联的 ToolCall.ID
	ToolName       string            `json:"tool_name"`              // 工具名称
	Usage          usage.Usage       `json:"usage"`                  // 工具显式上报并经非负清洗后的用量快照
	Diagnostics    []chat.Diagnostic `json:"diagnostics,omitempty"`  // 若工具上报了负数计数被置 nil 时保留的诊断
}
```
在 `RunResult` 上新增四个字段：
- `CallUsages []CallUsageRecord`：主循环逐次模型请求记录（长度恒等于 `ModelCallCount`）；
- `Usage UsageSummary`：主循环已知用量小计、整体状态与七字段覆盖率；
- `ToolUsages []ToolUsageRecord`：仅收集显式设置了 `ToolResult.Usage != nil` 的工具内部用量记录（未上报的工具绝不生成空记录或补零）；
- `ToolKnownUsage *usage.Usage`：当 `len(ToolUsages) > 0` 时，按同样字段级规则独立汇总工具内部已知用量；没有任何工具上报有效计数时为 `nil`。

---

## 第二部分：关键不变量与边界规则

### 规则 1：单次模型请求的 `UsageStatus` 判定矩阵
给定一次模型调用清洗后的 `u *usage.Usage`、该次调用与 usage 相关的异常诊断数 `hasUsageDiag bool`、以及模型调用是否正常返回 `responseComplete bool`：
1. 若 `u == nil` 或 `u` 的七个计数字段全部为 `nil` → `UsageStatusMissing`（即使 `u.Raw` 非空但无任何可识别计数，也归为 `missing`，同时保留 `u` 原样供排障检查 `Raw`）；
2. 否则（至少有一个计数字段非 `nil`）：
   - 若 `!responseComplete`（如流读取中途断连/取消，从 `PartialResponse` 拿到了半截 usage）→ `UsageStatusPartial`；
   - 若 `hasUsageDiag`（如上游或自定义 `ModelCaller` 返回了负数计数或 `usage.*` 诊断，说明至少有一项计数损坏被丢弃）→ `UsageStatusPartial`；
   - 若 `u.InputTokens == nil || u.OutputTokens == nil`（例如只给了 `TotalTokens: 150` 而没有输入/输出明细）→ `UsageStatusPartial`；
   - 其余情况（响应正常返回、无 usage 诊断异常、且 `InputTokens` 与 `OutputTokens` 均已提供）→ `UsageStatusComplete`。

### 规则 2：同一请求多次累计快照的“单槽合并更新”不变量
- 在 `runState` 中，每次发起请求前调用 `beginModelCall(modelCallIdx, callReq.Model)` 创建第 `modelCallIdx` 号槽位；
- 提供内部方法 `updateModelCallUsage(modelCallIdx int, next *usage.Usage, diags []chat.Diagnostic)`：当同一请求收到新的累计快照时（无论是当前 `openaichat` 流内部合并后返回，还是后续 T22 直接消费 `chat.EventUsage`），**只按非 `nil` 字段更新第 `modelCallIdx` 号槽位自身的快照**，绝不把 `2`、`5`、`7` 累加或拆成三条记录；
- 请求结束时调用 `finalizeModelCall(modelCallIdx int, resp *chat.Response, responseComplete bool, callErr error)`，写入 `ResponseID`、`RequestID`（若 `resp` 为空则尝试用 `errors.As` 提取 `*aierr.Error` 上的 `RequestID`）、`Model`、`ResponseComplete` 并计算最终 `Status`。

### 规则 3：严格同字段累加、非致命负数清洗与 `int64` 溢出保护
1. **同字段累加，禁止跨字段推导**：
   - 七个字段 `InputTokens`、`OutputTokens`、`TotalTokens`、`CacheReadTokens`、`CacheWriteTokens`、`ReasoningTokens`、`GeneratedImages` 各自独立统计：
     - 没有任何一次请求报告该字段 → `KnownUsage.<Field> == nil`，`ReportedCalls == 0`；
     - 至少一次请求报告了该字段（含报告 `*0`）→ `KnownUsage.<Field>` 指向所有已报告值之和，`ReportedCalls` 等于报告该字段的请求数；
   - **绝不**将 `CacheReadTokens` / `CacheWriteTokens` 加到 `InputTokens` 或 `TotalTokens`；**绝不**将 `ReasoningTokens` 加到 `OutputTokens` 或 `TotalTokens`；**绝不**用 `InputTokens + OutputTokens` 填补缺失的 `TotalTokens`；**绝不**把 `GeneratedImages` 与任何 token 字段相加。
2. **自定义 `ModelCaller` / `ToolHandler` 负数计数的非致命降级**：
   - 虽然内置 `openaichat` 已经在协议层拦截了负数计数，但调用方可能注入自定义 `ModelCaller` 或 `ToolHandler` 直接构造带负数的 `*usage.Usage`。
   - 沿用 T03 约定：Runtime 用统一辅助函数 `sanitizeUsage(u *usage.Usage)` 检查七个字段；遇到 `< 0` 的字段时**不中断循环**，只在拷贝上将该字段置为 `nil` 并追加一条 `Diagnostic{Code: "usage.invalid_count", Field: "usage.<Field>", Reason: ...}`，同时将该字段标记为存在异常诊断（对应字段 `Coverage.<Field>.Complete = false` 且单次 `Status` 降为 `partial` 或 `missing`）。
3. **`int64` 加法溢出保护**：
   - 累加两个非负 `int64` 时检查 `sum > math.MaxInt64 - val`：若极端情况下发生 `int64` 溢出，不产生负数回绕，而是将该字段汇总置为不可用（`nil`）、记录溢出诊断并将 `Summary.Status` 降为 `partial` / `Summary.Complete = false`。

---

## 怎样分三步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 在 `agent/result.go` 与 `agent/tool.go` 定义 `UsageStatus`、`CallUsageRecord`、`UsageCoverage`、`UsageSummary`、`ToolResult.Usage`、`ToolUsageRecord` 及 `RunResult` 新增字段 | 确认 `KnownUsage` 复用 `usage.Usage` 保留 `*int64` 缺失语义；确认 `ToolResult.ToChatMessage` 不把 `Usage` 写进 `chat.Message` |
| 2 | 在 `agent/state.go` 实现单槽位记录生命周期（`beginModelCall` / `updateModelCallUsage` / `finalizeModelCall`）、负数清洗、溢出保护与 `UsageSummary` / `ToolKnownUsage` 折叠及深拷贝 | 验证同一 `modelCallIdx` 连续更新 `2 → 5 → 7` 最终只计 `7`；验证修改返回后的 `RunResult` 切片或指针不会污染内部状态 |
| 3 | 在 `agent/executor.go` 与 `agent/loop.go` 串联成功响应、截断响应、竞态取消、模型错误及工具显式用量的记录收集 | 逐项跑通下方 5 大验收场景（含真实 `*ai.Client` + `httptest` OpenAI SSE 多帧累计 usage、半截断流部分 usage 与并发 `-race` 检查） |

## 验收场景

1. **多轮完整用量逐次记录与已知小计准确**：两次模型请求各自报告 `InputTokens/OutputTokens` 为 `10/5` 与 `20/7` 时，`len(CallUsages) == ModelCallCount == 2`，两条记录状态均为 `UsageStatusComplete`，`Usage.KnownUsage` 的输入/输出分别为 `30/12`（未报告的 `TotalTokens` 等字段保持 `nil`，不自动算成 `42`），`Usage.Complete == true`。
2. **部分轮次缺失时保留已知小计并准确标记不完整**：第 1 次请求完整报告 `10/5`，第 2 次请求未报告 `Usage`（`nil`）时，`CallUsages[1].Usage` 保持 `nil`（绝不被改成 `0`），`Usage.KnownUsage` 仍保留 `10/5`，整体 `Usage.Status == UsageStatusPartial`、`Usage.Complete == false`，且 `Coverage.InputTokens` 为 `{ReportedCalls: 1, TotalCalls: 2, Complete: false}`；若单次请求明确报告 `OutputTokens: 0`，则准确保留已知 `*0`；若仅报告 `TotalTokens: 150` 而缺输入/输出，绝不宣称 `Complete == true`。
3. **同一请求多次累计快照只计最终值，缓存/思考子明细不重复加父计数**：同一请求（无论经单槽多次快照更新还是真实 `*ai.Client` OpenAI SSE 连续发送输出累计值 `2`、`5`、`7`）最终只产生 1 条记录且 `OutputTokens` 只计 `7`；同时携带 `CacheReadTokens`、`CacheWriteTokens`、`ReasoningTokens` 时，子明细各自独立汇总，绝不二次加进 `InputTokens`、`OutputTokens` 或 `TotalTokens`。
4. **中断/失败请求的追溯与部分用量保留，非致命 usage 异常不阻断循环**：流中途断开或取消但已携带部分 `usage`（存于 `PartialResponse.Usage`）时，对应 `CallUsageRecord` 保留该已知部分并标为 `UsageStatusPartial`、`ResponseComplete: false`；尚未拿到任何 `usage` 就失败的请求同样生成 `UsageStatusMissing` 记录（保留可提取的 `RequestID`）；仅 `usage` 字段含非法负数时，循环不中断，负数字段降级为 `nil` 并附带 `Diagnostic`，且不标为 `complete`。
5. **工具内部显式用量与主循环严格隔离**：当某个工具在 `ToolResult.Usage` 中显式报告内部模型或生图用量（如 `InputTokens: 50, OutputTokens: 12` 或 `GeneratedImages: 2`），而另一个工具未报告时，`ToolUsages` 仅包含显式上报的那 1 条记录，`ToolKnownUsage` 独立汇总该工具用量，既不进入发给模型的 `Messages`，也不混入主循环的 `CallUsages` 与 `Usage.KnownUsage`；未报告的工具用量绝不被推断或补零。

## 理解核对（完成后审阅时交流）

1. 为什么在 `UsageSummary` 中，`KnownUsage` 继续使用七个 `*int64` 指针字段，而不是直接用七个普通 `int64` 配一个 `Complete bool`？如果两轮调用都没有报告 `ReasoningTokens`，用普通 `int64` 会丢失什么关键信息？
2. 为什么流式协议里同一个请求发出的多个 `usage` 事件（如 `output_tokens: 2 → 5 → 7`）在状态机里必须设计成“按请求序号覆盖/合并同一槽位”，而不能每收到一个事件就往累加器上 `+=`？
3. 假设你写了一个名为 `summarize_webpage` 的注册工具，它在 `ToolHandler` 内部复用了同一个 `*ai.Client` 去调用小模型生成摘要。为什么它的 token 消耗必须通过 `ToolResult.Usage` 独立记录，而不能直接加进主循环的 `Usage.KnownUsage`？

完成标准是 `agent` 包在脚本化 `ModelCaller` 与真实 `*ai.Client`（配 `httptest` OpenAI SSE 流）下完整跑通上述 5 项验收场景（含 `-race` 并发检查与包依赖方向检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `3bfac99`（`feat(agent): 实现逐次模型用量记录、字段级小计覆盖率与工具内部用量隔离（T20）`）。
- **涉及文件**：`agent/result.go`、`agent/tool.go`、`agent/executor.go`、`agent/state.go`、`agent/loop.go`（同步更新 `README.md` 与 `AGENTS.md`）。
- **验证证据**：
  1. 包依赖红线：`go list -deps ./agent` 保持只依赖标准库、`github.com/google/jsonschema-go/jsonschema` 以及 `ai/aierr`、`ai/chat`、`ai/usage`，零导入 `ai` 入口包与任何 `ai/api/*` 协议实现。
  2. 状态与汇总函数覆盖率：`go test -count=1 -race -coverprofile=... ./agent/` 下 `agent/state.go` 中 `beginModelCall`、`updateModelCallUsage`、`recordToolUsage`、`buildResult`、`sanitizeUsage`、`mergeUsageSnapshot`、`hasAnyUsageCount`、`hasUsageDiagnostic`、`evaluateCallUsageStatus`、`summarizeCallUsages`、`summarizeToolUsages`、`addCheckedInt64`、`appendUniqueDiagnostics` 及全部深拷贝克隆函数共 20 个函数语句覆盖率均达 **100.0%**，`finalizeModelCall` 达 **96.2%**；20 个 goroutine 并发复用同一 `*agent.Agent` 通过 `-race`。
  3. 完整跑通全部 5 项验收场景：两轮 `10/5` 与 `20/7` 准确汇总为 `30/12`、`len(CallUsages) == ModelCallCount == 2`、未报告字段保持 `nil`；一轮完整一轮缺失时保留已知小计并标为 `UsageStatusPartial` / `Complete: false`，缺失记录保持 `nil`、明确报告 `0` 保留 `*0`、仅有 `TotalTokens: 150` 不误判为 `complete`；单槽更新与真实 `*ai.Client` OpenAI SSE 多帧连续输出累计 `2 → 5 → 7` 最终均只计 `7`，缓存读写与思考子明细独立汇总不重复加父计数；SSE 流中途断开保留半截 `usage` 并标为 `UsageStatusPartial`（`ResponseComplete: false`），无 `usage` 的失败请求仍可通过 `*aierr.Error.RequestID` 追溯，负数计数非致命降级为 `Diagnostic` 且含 `int64` 加法溢出保护；工具显式上报的 `ToolResult.Usage`（含业务报错或超时取消返回时携带的用量）独立归入 `ToolUsages` / `ToolKnownUsage`，未上报工具零补齐，原生 HTTP 二轮请求体确认零泄漏。按约定清理临时单测后，`gofmt -l ai agent`、`go vet ./...` 与 `go test ./...` 全部通过。
- **后续衔接**：进入 [T21：让调用方观察运行、回合和工具事件](03-agent-runtime.md#t21让调用方观察运行回合和工具事件)；理解核对问题保留待完成。
