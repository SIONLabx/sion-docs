<!-- T16：指导手写第三阶段 Agent Runtime 首卡——最小模型调用接口、无状态可复用 Agent、单次 Run 独立状态与停止原因判定（agent/client.go、agent.go、options.go、state.go、result.go），逐一说明每个结构体字段、深拷贝边界与函数步骤，不生成 Go 实现。 -->

# T16：先做一个只调用一次模型的 Agent

状态：功能验证已完成（`3e0d654`），理解核对待完成。更新于 2026-12-06。前置任务：[T09：通过 ai.Client 完成统一调用](T09-ai-client-chat.md)（`64787dd`）、[T14：完整表达一次工具调用及其结果历史](T14-tool-history.md)（`5fe6add`）、[T15：拼接工具参数流，区分完整与截断](T15-stream-tool-arguments.md)（`c6e5392`）。所属阶段：[第三阶段：逐步实现 Agent Runtime，T16—T22](03-agent-runtime.md)（**本阶段首卡**）。

前两个阶段已经把单次模型调用层 `ai` 打通：调用方可以通过 `ai.Client` 发出对话请求、消费 SSE 流、表达工具声明与两轮历史，并能依靠 `ToolCall.Complete`、`(*ToolCall).IsExecutable` 与 `(*Response).CanExecuteToolCalls` 区分正常工具调用与被截断/损坏的输出。从本卡开始进入 `agent` 包——**先不注册和执行工具，也不写自动多轮循环**，只把 `agent.Agent` 的依赖注入接口、运行配置校验、单次 `Run` 内存隔离快照、context 取消边界以及明确的 `StopReason` 结果契约立稳。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

在把多轮工具调度塞进循环之前，必须先把 Runtime 的外层骨架边界定死，解决五个核心问题：

1. **`agent` 如何调用模型，同时严守单向包依赖（不导入 `ai` 入口包或任何协议实现）**：
   - Go 中接口归使用者定义：`agent/client.go` 声明最小接口 `ModelCaller`，方法签名 `Chat(ctx context.Context, req chat.Request) (chat.Response, error)` 与 `*ai.Client` 已有的 `Chat` 方法完全一致。
   - 应用侧把 `*ai.Client` 直接传给 `agent.New(...)` 即可隐式满足接口；单元测试只需提供一个几行的脚本化函数 `ModelCallerFunc`，零网络、零外部依赖就能验证全部运行边界。
2. **`Agent` 实例本身与单次 `Run` 的状态所有权隔离**：
   - 同一个 `*agent.Agent` 可以被并发或连续调用多次 `Run`。因此 `Agent` 只保存不可变的 `ModelCaller` 与默认 `RunOptions`（绝不在 `Agent` 字段里挂消息切片或计数器！）。
   - 每次 `Run` 在入口处深拷贝调用方传入的 `Request.Messages`，在内部创建本次专属的 `runState`；结束返回 `RunResult` 时同样保证返回的消息、内容块、`ToolCall.Arguments` 与 `Usage` 与调用方原始切片彻底隔离，互不篡改。
3. **工具声明来源唯一性前置防线（`RunInput.Request.Tools` 必须为空）**：
   - 在 `agent` 中，可执行工具将在 T17 通过 `agent.Tool`（声明 + `Handler`）统一注册，再由 Runtime 生成发给模型的 `chat.Tool` 列表。如果允许调用方在 `RunInput.Request.Tools` 或 `Request.ToolChoice` 里私塞一份没有 `Handler` 的声明，就会出现两套冲突来源。因此从 T16 起就在 `Run` 执行前明确校验并拒绝非空的 `Request.Tools` 或非零的 `Request.ToolChoice`。
4. **未配置默认值 vs 显式非法上限值的区分（`MaxModelCalls`）**：
   - 未配置最大模型调用次数时采用合理默认值 `DefaultMaxModelCalls = 8`；但如果调用方显式传入了 `0` 或负数（例如 `IntPtr(0)` / `IntPtr(-2)`），属于明确的配置错误，必须在发出任何模型请求前拒绝，绝不能静默改成 `8` 掩盖 bug。
5. **诚实且细粒度的 `StopReason`（绝不用一个布尔值代替停止原因，也绝不把待执行工具或截断伪装成 `completed`）**：
   - 普通完整文本回答（`FinishReasonStop` 且无工具块）→ `StopReasonCompleted`；
   - 模型提出工具调用（本卡尚不自动执行工具）→ `StopReasonToolCallsPending`（明确告知仍有待处理工具）；
   - 输出撞上 token 上限（`FinishReasonLength`）→ `StopReasonOutputLimit`（即使里面包含语法看似合法的工具参数，也绝不标为 `completed` 或 `tool_calls_pending`）；
   - 内容过滤、空消息、角色异常或未知非正常结束 → `StopReasonInvalidModelOutput`；
   - 请求前或请求中取消 / 超时 → `StopReasonCanceled` / `StopReasonDeadlineExceeded`；
   - 模型调用器返回其它传输/协议错误 → `StopReasonModelError`（同时保留调用器可能带回的 `PartialResponse` 与可经 `errors.Is` / `errors.As` 检查的原始错误链）。

---

## 先看全局：单次 `Agent.Run` 的调用与状态流转

```text
agent.New(Config{Caller, DefaultOptions}) ──► 校验 Caller 非 nil、显式 MaxModelCalls > 0，冻结默认配置
                                                      │
Agent.Run(ctx, RunInput{Request, Options}) ◄──────────┘
  ├── 1. 前置校验（不消耗 ModelCallCount，不发请求）：
  │     ├── a == nil || a.caller == nil / ctx == nil ──► 返回配置校验错误
  │     ├── 合并 Options（RunInput.Options 覆盖 Agent.DefaultOptions，缺省 MaxModelCalls = 8；显式 <= 0 报错）
  │     ├── Request.Tools 非空 或 !Request.ToolChoice.IsZero() ──► 返回配置校验错误（工具须经 Agent 注册）
  │     └── Request.Validate() 失败 ──► 返回输入校验错误
  │
  ├── 2. 初始化独立 runState：深拷贝 Request（含 Messages、ContentBlock、Arguments）
  │
  ├── 3. 发起模型请求前检查 ctx.Err()：
  │     ├── context.Canceled         ──► RunResult{StopReason: StopReasonCanceled, Messages, ModelCallCount: 0}, ctx.Err()
  │     └── context.DeadlineExceeded ──► RunResult{StopReason: StopReasonDeadlineExceeded, Messages, ModelCallCount: 0}, ctx.Err()
  │
  ├── 4. state.modelCallCount++，调用 caller.Chat(ctx, callReq)
  │     ├── err != nil：
  │     │     ├── 若 resp 含部分 Message 或 Usage ──► 深拷贝存入 PartialResponse
  │     │     ├── errors.Is(err, context.Canceled)（或 ctx.Err() 为 Canceled）        ──► StopReasonCanceled, err
  │     │     ├── errors.Is(err, context.DeadlineExceeded)（或 ctx.Err() 为 Deadline）──► StopReasonDeadlineExceeded, err
  │     │     └── 其它错误                                                            ──► StopReasonModelError, err
  │     │
  │     └── err == nil：深拷贝 resp 为 LastResponse，若 resp.Message 合法则追加进 state.messages，按结束状态分类：
  │           ├── resp.FinishReason == FinishReasonLength        ──► StopReasonOutputLimit, nil
  │           ├── resp.FinishReason == FinishReasonContentFilter
  │           │   或 resp.Message == nil / Role != RoleAssistant ──► StopReasonInvalidModelOutput, errInvalidOutput
  │           ├── resp.FinishReason == FinishReasonToolCalls
  │           │   （或含 ContentToolCall 内容块）                 ──► StopReasonToolCallsPending, nil
  │           ├── resp.FinishReason == FinishReasonStop          ──► StopReasonCompleted, nil
  │           └── 其它未知 FinishReason                          ──► StopReasonInvalidModelOutput, errInvalidOutput
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **注入模型调用函数与协议解耦**（`references/pi/packages/agent/src/agent.ts:114-146`、`src/agent-loop.ts:250-286, 390-445`）：
  - `packages/agent` 只依赖 `@earendil-works/pi-ai` 的公共类型，通过 `AgentOptions.streamFn` 注入底层模型调用函数，循环内部完全不感知 OpenAI 或 Anthropic 原生报文。
  - 在 `agent-loop.ts:254-280` 中，收到单轮响应后先判断 `stopReason === "error" || "aborted"` 立即终止，再判断 `"length"` 截断阻止工具执行，正常无工具时结束回合。
- **Pi 行为与 sion-core T16 的明确取舍差异**：
  1. Pi 的 `Agent` 实例直接持有可变会话状态 `MutableAgentState`（`src/agent.ts:71-112`），每次 `prompt()` 原地修改实例内的 `messages`；而 **sion-core 采用 Go 服务端更安全的无状态 `Agent` + 每次 `Run` 独立 `runState` 设计**，同一个 `*Agent` 可安全复用于任意多个独立请求。
  2. Pi 从首卡起就要求注入流函数 `StreamFn`；**sion-core 在 T16—T21 先定义同步完整响应接口 `ModelCaller`** 以最清晰的控制流打磨循环、预算、错误和用量边界，到 T22 再以可选扩展接口平滑接入 `chat.Stream`。

### 2. DeepSeek Harness 的设计与实现
- **单步结果显式区分 `completed`、`max-tokens` 与工具待续**（`references/deepseek-harness/packages/core/agent-loop/src/agent.ts:55-56, 428-602`）：
  - `ReactLoopAgent.step()` 在模型响应落地后，若 `finish.kind === 'max-tokens'` 直接返回 `{ kind: 'max-tokens' }` 终止，绝不标为 `'completed'`，也绝不进入后续 `this.loopCtx.tools.execute(...)`（第 577—580 行）；无工具调用时才返回 `{ kind: 'completed' }`。
- **配置上限显式校验与信号传播**（`references/deepseek-harness/packages/core/agent-loop/src/index.ts:112-157`）：
  - `assertAgentOptions` 在入口严格拒绝非正整数上限；`raceAbort` / `signal.throwIfAborted()` 在发起调用前和返回后一致检查取消信号。sion-core 在 Go 中用标准 `context.Context` 配合显式 `*int` 指针选项实现同等严谨的前置校验与取消传播。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [agent/client.go](../../../sion-core/agent/client.go) | `agent` | 定义最小模型调用接口 `ModelCaller`（与 `*ai.Client.Chat` 隐式对齐）及测试便利适配器 `ModelCallerFunc` |
| [agent/options.go](../../../sion-core/agent/options.go) | `agent` | 定义 `DefaultMaxModelCalls = 8`、`RunOptions`（使用 `*int` 区分未设置与显式非法值 `<= 0`）、`IntPtr` 辅助函数及选项合并/校验逻辑 |
| [agent/result.go](../../../sion-core/agent/result.go) | `agent` | 定义 `StopReason` 枚举与 `RunResult`（含 `StopReason`、`LastResponse`、`PartialResponse`、`Messages`、`ModelCallCount`） |
| [agent/state.go](../../../sion-core/agent/state.go) | `agent` | 定义单次运行私有的 `runState` 以及 `chat.Request` / `chat.Message` / `chat.Response` / `usage.Usage` 深拷贝隔离函数 |
| [agent/agent.go](../../../sion-core/agent/agent.go) | `agent` | 定义 `Config`、`RunInput`、`Agent`、`New` 与单轮 `(*Agent).Run(ctx, input)` 完整边界控制 |

> **严格包依赖红线**：`agent` 包在本卡仅允许导入标准库以及 `github.com/SIONLabx/sion-core/ai/chat`、`github.com/SIONLabx/sion-core/ai/usage`（如需深拷贝 `Usage`）或 `ai/aierr`；**严禁导入 `github.com/SIONLabx/sion-core/ai`、`ai/api` 或任何具体协议子包**！

---

## 第一部分：数据结构与接口设计

### 1. `agent/client.go`：最小模型调用接口
```go
package agent

import (
	"context"

	"github.com/SIONLabx/sion-core/ai/chat"
)

// ModelCaller 定义 Agent Runtime 发起单次对话模型请求所需的最小接口。
// *ai.Client 天然隐式满足该接口，无需导入 ai 入口包。
type ModelCaller interface {
	Chat(ctx context.Context, req chat.Request) (chat.Response, error)
}

// ModelCallerFunc 允许将普通函数直接适配为 ModelCaller，便于单元测试编写脚本化模拟模型。
type ModelCallerFunc func(ctx context.Context, req chat.Request) (chat.Response, error)

func (f ModelCallerFunc) Chat(ctx context.Context, req chat.Request) (chat.Response, error) {
	return f(ctx, req)
}
```
- **注意接口判空陷阱**：在 `New(cfg Config)` 中检查 `cfg.Caller == nil` 时，除了直接比较 `== nil`，还需用 `reflect`（与 `openaichat.isNilHTTPClient` 相同手法）防范调用方传入带类型的 nil 指针或 nil `ModelCallerFunc`（例如 `var fn ModelCallerFunc = nil` 赋给 `ModelCaller` 接口），确保在构造阶段即拦截！

### 2. `agent/options.go`：运行预算选项与显式非法值区分
```go
const DefaultMaxModelCalls = 8

// RunOptions 控制单次 Agent.Run 的执行预算与运行策略。
type RunOptions struct {
	// MaxModelCalls 限制单次 Run 最多实际发起的模型请求次数。
	// nil 表示未显式配置（沿用 Agent 默认值或 DefaultMaxModelCalls = 8）；
	// 非 nil 时必须严格大于 0，显式传入 0 或负数在运行开始前即报错。
	MaxModelCalls *int
}

// IntPtr 返回 v 的新分配指针副本，方便调用方显式配置整型预算选项。
func IntPtr(v int) *int
```
- 提供内部 `validateRunOptions(opts RunOptions) error` 与 `resolveRunOptions(base, override RunOptions) (resolvedRunOptions, error)`：
  - `New(cfg)` 时校验 `cfg.DefaultOptions`；
  - `Run(ctx, input)` 时先校验 `input.Options`，再用 `input.Options` 中非 `nil` 的项覆盖 `a.defaultOptions`，缺省落到 `DefaultMaxModelCalls`（`8`）。

### 3. `agent/result.go`：`StopReason` 与 `RunResult`
```go
type StopReason string

const (
	StopReasonCompleted          StopReason = "completed"            // 模型正常返回最终回答，无待执行工具
	StopReasonToolCallsPending   StopReason = "tool_calls_pending"   // 模型提出了工具调用，尚未自动执行（T16 单轮或预算耗尽待执行）
	StopReasonOutputLimit        StopReason = "output_limit"         // 模型输出因长度上限（FinishReasonLength）被截断
	StopReasonInvalidModelOutput StopReason = "invalid_model_output" // 模型返回内容过滤、缺失消息或无法识别的异常终止状态
	StopReasonMaxModelCalls      StopReason = "max_model_calls"      // 达到最大模型调用次数限制（供预检与 T18 循环使用）
	StopReasonCanceled           StopReason = "canceled"             // 运行因 context.Canceled 取消
	StopReasonDeadlineExceeded   StopReason = "deadline_exceeded"    // 运行因 context.DeadlineExceeded 超时
	StopReasonModelError         StopReason = "model_error"          // 模型调用发生传输、鉴权、上游 HTTP 或解码错误
)

// RunResult 表示一次 Agent.Run 结束时的完整或部分运行结果快照。
// 当运行中途因取消、超时、模型错误或异常输出终止时，Run 仍会返回已产生的 RunResult（如输入历史拷贝、调用计数与 PartialResponse）以及非 nil error。
type RunResult struct {
	StopReason      StopReason     `json:"stop_reason"`                // 本次运行停止的确切原因
	LastResponse    *chat.Response `json:"last_response,omitempty"`    // 最近一次完整返回的模型响应（不代表已是最终答案）
	PartialResponse *chat.Response `json:"partial_response,omitempty"` // 模型调用失败或中断时附带的部分响应快照（若存在）
	Messages        []chat.Message `json:"messages,omitempty"`         // 本次运行截止停止时的独立有序消息历史（含初始输入及已落地完整 Assistant 消息）
	ModelCallCount  int            `json:"model_call_count"`           // 实际已向 ModelCaller 发起的调用次数
}
```

### 4. `agent/state.go`：单次运行私有状态与深拷贝所有权隔离
- 定义 `runState`：保存独立拷贝的 `baseRequest chat.Request`、`messages []chat.Message`、`lastResponse *chat.Response`、`partialResponse *chat.Response`、`modelCallCount int`。
- 编写完整的深拷贝辅助函数（`cloneMessages`、`cloneMessage`、`cloneContentBlock`、`cloneUsage`、`cloneResponse`、`cloneRequest`）：
  - 拷贝 `Message.Content` 底层数组；
  - 拷贝 `ContentBlock.ToolCall` 指针及 `ToolCall.Arguments` 字节切片；
  - 拷贝 `Response.Usage` 各 `*int64` 指针与 `Raw` 字节切片，以及 `Response.Diagnostics` 切片。
- **为什么必须在入口和出口都做深拷贝**：确保调用方在 `Run` 返回后修改自己手里的 `input.Request.Messages[0].Content[0].Text` 或 `res.Messages[...]`，都不会污染下一次运行或共享数据！

### 5. `agent/agent.go`：`Config`、`RunInput`、`New` 与 `(*Agent).Run`
```go
type Config struct {
	Caller         ModelCaller
	DefaultOptions RunOptions
}

type RunInput struct {
	Request chat.Request
	Options RunOptions
}

type Agent struct {
	caller         ModelCaller
	defaultOptions RunOptions
}

func New(cfg Config) (*Agent, error)
func (a *Agent) Run(ctx context.Context, input RunInput) (RunResult, error)
```

---

## 第二部分：`(*Agent).Run` 核心边界细节核对

1. **前置配置与输入校验失败时返回什么**：
   - 当 `a == nil || a.caller == nil`、`ctx == nil`、`input.Options` 显式传入 `MaxModelCalls <= 0`、`len(input.Request.Tools) > 0`、`!input.Request.ToolChoice.IsZero()` 或 `input.Request.Validate() != nil` 时：
   - **还没有真正开始运行**，因此 `ModelCallCount == 0`，不调用 `caller.Chat`，返回零值 `RunResult{}` 与非 `nil` 校验错误（可使用清晰描述或 `*aierr.ValidationError` / 标准错误）。
2. **模型调用前取消 vs 模型调用期间取消**：
   - 调用前检查 `ctx.Err()`：若非 `nil`，**不调用 `caller.Chat`**，`ModelCallCount` 保持 `0`，但 `RunResult.Messages` 保留本次输入消息的独立拷贝，`StopReason` 按 `errors.Is(ctxErr, context.DeadlineExceeded)` 区分 `StopReasonDeadlineExceeded` 与 `StopReasonCanceled`，返回 `(result, ctxErr)`。
   - 调用 `caller.Chat(ctx, req)` 期间取消：`ModelCallCount` 为 `1`（因为调用已经发出！）。判别取消原因时，优先检查 `errors.Is(err, context.DeadlineExceeded)` / `errors.Is(err, context.Canceled)`，若底层包装器未直接暴露但此时 `ctx.Err()` 非 `nil`，同样兜底归类为 `StopReasonDeadlineExceeded` / `StopReasonCanceled`（绝不误标为 `completed`！）；若 `resp` 带有部分 `Message` 或 `Usage`，存入 `PartialResponse`（注意：部分中断消息不混入 `Result.Messages` 完整历史，与 T19 `PartialResponse` 契约提前对齐！）。
3. **单次完整响应的 `StopReason` 精确判定顺序**：
   - 先检查 `resp.FinishReason == chat.FinishReasonLength`：即便 `resp.Message` 中含有看似合法的工具调用或文本，也立即返回 `StopReasonOutputLimit`（`err == nil`，因为这是一次确定的业务停止状态；`LastResponse` 保存该完整响应，`Messages` 追加该 `Assistant` 消息供调用方检视）。
   - 再检查响应结构与异常结束原因：若 `resp.Message == nil`、`resp.Message.Role != chat.RoleAssistant`、`len(resp.Message.Content) == 0`（如空 `content_filter`），或 `resp.FinishReason == chat.FinishReasonContentFilter`、`resp.FinishReason == chat.FinishReasonUnknown`、`resp.FinishReason == ""`，返回 `StopReasonInvalidModelOutput`（附带非 `nil` 描述错误，`LastResponse` 保留响应以便排障）。
   - 再检查是否存在工具调用（`resp.FinishReason == chat.FinishReasonToolCalls` 或 `resp.Message` 含 `ContentToolCall` 块）：
     - 若 `resp.FinishReason == chat.FinishReasonStop` 却夹带了 `ContentToolCall` 块，或 `resp.FinishReason == chat.FinishReasonToolCalls` 却没有任何 `ContentToolCall` 块，属于矛盾的模型输出，返回 `StopReasonInvalidModelOutput`；
     - 正常的 `FinishReasonToolCalls`（含至少一个 `ContentToolCall`）：将 `Assistant` 消息追加进 `Messages`，返回 `StopReasonToolCallsPending, nil`！
   - 最后 `resp.FinishReason == chat.FinishReasonStop`（纯文本正常回答）：将 `Assistant` 消息追加进 `Messages`，返回 `StopReasonCompleted, nil`！

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 完成 `agent/client.go`、`options.go`、`result.go`、`state.go`：接口、选项校验、结果枚举与深拷贝函数 | 确认 `go list -deps ./agent` 中绝不包含 `github.com/SIONLabx/sion-core/ai` 或任何 `ai/api/*` 包；验证深拷贝后修改原切片不影响副本 |
| 2 | 完成 `agent/agent.go`：`New` 构造校验与单轮 `(*Agent).Run` 控制流 | 用 `ModelCallerFunc` + 真实 `*ai.Client`（配 `httptest`）验证全部 5 项验收场景及 `-race` 并发安全 |

## 验收场景

1. **普通文本回答恰好请求一次**：模型返回 `FinishReasonStop` 文本与 `Usage` 时，`caller` 调用次数严格为 `1`，返回 `StopReasonCompleted`、`LastResponse` 保留完整回答与原始 `Usage`（缺失项仍为 `nil`），`Messages` 包含初始输入与新增的 `Assistant` 消息。
2. **返回工具调用时诚实报告待处理**：模型返回 `FinishReasonToolCalls` 与工具调用块时，无任何工具执行，`StopReason` 为 `StopReasonToolCallsPending`、`err == nil`，`LastResponse` 与 `Messages` 保留完整 `Assistant` 工具调用消息。
3. **取消与超时全链路诚实传播**：已取消/已超时的 `ctx` 在发请求前即停止（`ModelCallCount == 0`）；请求进行中取消时取消信号直达 `ModelCaller`（`ModelCallCount == 1`），准确区分 `StopReasonCanceled` 与 `StopReasonDeadlineExceeded`，若底层返回部分结果则保存在 `PartialResponse`，绝不标记 `completed`。
4. **多次/并发运行状态完全隔离**：同一个 `*Agent` 连续及并发（`-race`）执行多次 `Run`，各自输入历史、`Messages`、`LastResponse` 与 `ModelCallCount` 互不串扰；运行前后修改调用方传入的 `Request.Messages` 切片或结果切片均互不影响。
5. **配置错误前置拦截与长度截断明确辨认**：缺少 `Caller`（含 typed-nil 函数）、显式传入 `MaxModelCalls <= 0`、传入非空 `Request.Tools` / `Request.ToolChoice` 或非法 `Request` 在执行前直接失败（`ModelCallCount == 0`）；当模型返回 `FinishReasonLength`（含文本截断或工具参数截断）时，返回 `StopReasonOutputLimit`，绝不混同于 `completed` 或 `tool_calls_pending`。

## 理解核对（完成后审阅时交流）

1. 为什么 `ModelCaller` 接口定义在 `agent` 包而不是 `ai` 包？这样安排对包依赖方向和单元测试分别有什么直接好处？
2. 为什么在 T16 中遇到模型返回工具调用时要返回 `StopReasonToolCallsPending` 而不是 `StopReasonCompleted` 或报错？为什么遇到 `FinishReasonLength` 时又必须返回 `StopReasonOutputLimit`？
3. 为什么 `RunOptions.MaxModelCalls` 使用 `*int` 而不是普通的 `int`？如果直接用 `int` 并约定“`<= 0` 都当成默认值 8”，会掩盖什么真实工程 bug？

完成标准是 `agent` 包独立单测及与 `*ai.Client` 组合的本地端到端验收场景全部通过（含 `-race` 与包依赖方向检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `3e0d654`（`feat(agent): 实现单轮运行入口、配置预算校验与停止原因判定（T16）`）。
- **涉及文件**：`agent/client.go`、`agent/options.go`、`agent/result.go`、`agent/state.go`、`agent/agent.go`（同步更新 `README.md` 与 `AGENTS.md`）。
- **验证证据**：
  1. 包依赖红线检查：`go list -deps ./agent` 确认 `agent` 仅依赖标准库及 `ai/aierr`、`ai/chat`、`ai/usage`，零导入 `ai` 入口包与任何 `ai/api/*` 协议子包；外部测试包静态断言 `var _ agent.ModelCaller = (*ai.Client)(nil)` 成立。
  2. 语句覆盖率与并发安全：`go test -race -coverprofile=... ./agent` 整包语句覆盖率达 **98.0%**，24 个函数中 `New`、`classifyContextError`、`classifyCallError`、`finalizeSingleTurnResponse`、`invalidModelOutputError`、`isNilModelCaller`、`validateRunOptions`、`resolveRunOptions`、`newRunState`、`buildResult`、`cloneUsage`、`cloneResponse`、`hasPartialResponseData` 等 **21 个函数达 100.0%**，`Run` 达 **96.9%**。
  3. 完整跑通全部 5 项验收场景：真实 `*ai.Client` + `httptest` 单轮文本完成（稀疏 `Usage` 缺失子项保持 `nil`）；工具调用返回 `StopReasonToolCallsPending`；请求前与请求中取消/超时传播及 `PartialResponse` 保留（含底层错误未直接 wrap `ctx.Err()` 时的原因链兜底）；20 个 goroutine 并发复用同一 `*Agent` 及输入/输出切片篡改隔离；前置拒绝 nil / typed-nil `Caller`、非正 `MaxModelCalls`、非空 `Request.Tools` / `Request.ToolChoice` 以及准确区分 `StopReasonOutputLimit`（含携带语法合法工具参数的 `length` 截断）与 `StopReasonInvalidModelOutput`。按约定清理临时单测后复跑全模块检查通过。
- **后续衔接**：进入 **[T17：注册工具，并在执行前验证参数](03-agent-runtime.md#t17注册工具并在执行前验证参数)**；理解核对问题保留待完成。
