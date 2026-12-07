<!-- T22：指导手写第三阶段收官卡——可选流式模型调用接口 StreamModelCaller、ModelEvent 流增量转发与关闭契约、同步上下文准备函数 PrepareContext 及配对合法性校验（agent/client.go、options.go、event.go、result.go、state.go、loop.go、agent.go），不主动生成 Go 实现。 -->

# T22：接入模型流，并提供简单的上下文准备函数

状态：已完成（`1ed5d4d`），理解核对待完成。更新于 2026-12-07。前置任务：[T11：定义对话流事件、结果汇总和关闭规则](T11-chat-stream-contract.md)（`e8d8907`）、[T15：拼接工具参数流，区分完整与截断](T15-stream-tool-arguments.md)（`c6e5392`）、[T21：让调用方观察运行、回合和工具事件](T21-observe-run-turn-tool-events.md)（`dc5f9d3`）。所属阶段：[第三阶段：逐步实现 Agent Runtime，T16—T22（阶段收官）](03-agent-runtime.md)。

在 [T21](T21-observe-run-turn-tool-events.md) 中，调用方已经可以通过同步 `Observer` 观察运行、回合与工具的开始和结束，但还差第三阶段收官的最后两块拼图：
1. **模型生成过程仍是整块等待**：`Agent.Run` 目前只调非流式 `ModelCaller.Chat`，调用方在长文本或长工具参数生成期间看不到实时的文本增量或工具参数增量；
2. **多轮历史无法按应用策略裁剪后再发给模型**：随着循环轮次增加，应用常需要在每次请求模型前保留最近几轮或压缩早期历史，同时在最终 `RunResult.Messages` 中依然保留未经删减的完整运行轨迹。

本卡作为**第三阶段（Agent Runtime）收官卡**，以最小、正交的普通接口和函数补齐这两项能力：引入可选扩展接口 `StreamModelCaller`（`*ai.Client` 已天然满足）与 `RunOptions.StreamModel *bool`，通过 `EventModel` 转发统一 `chat.Event` 增量并严格把守“完整终止并校验通过前绝不执行工具”的红线；同时引入同步函数 `PrepareContext`（接收只读快照 `ContextView` 返回本轮请求消息），在每次实际模型请求前校验工具配对合法性，把原始完整历史与单次有效输入彻底解耦。本次仅细化设计文档，不主动生成 Go 源码。

---

## 这次要解决什么问题

把模型流和上下文裁剪接入 Agent 循环时，有五个极易出错的边界：

1. **强迫所有模拟调用器都实现流接口，或在不支持流时静默降级**：单元测试里的轻量 `ModelCallerFunc` 往往只需要返回完整 `chat.Response`。流能力应当通过可选扩展接口 `StreamModelCaller` 表达：未开启 `StreamModel` 时继续走 `Chat`；一旦调用方**显式开启 `StreamModel: BoolPtr(true)` 而注入的 `Caller` 未实现 `StreamModelCaller`**，必须在运行开始前立即返回 `*aierr.Error(KindUnsupported)`（`ModelCallCount == 0`、零事件），绝不能偷偷退回非流式路径假装成功。
2. **看到工具参数 JSON 增量已经闭合就提前执行 `Handler`**：流式 `EventToolCallDelta` 只是供 UI 渲染或日志观察的半成品片段！哪怕拼到一半的字符串已经是一个合法 JSON 对象，在整条流正常产出终止证据、经 `stream.Result()` 拿到完整 `Response`、确认 `FinishReason == FinishReasonToolCalls` 并通过 ID 唯一性与 JSON Schema 校验之前，`Handler` 调用次数必须严格为 **`0`**。
3. **流提前退出、报错或取消时忘记 `Close()`，或把流内多次 `EventUsage` 重复累加**：无论正常读完、中途报错、取消超时还是 `Result()` 失败，Runtime 都必须关闭 `chat.Stream` 释放底层 HTTP 连接；流中出现的 `EventUsage` 快照通过 T20 已建好的单槽位 `updateModelCallUsage` 覆盖更新，确保流式路径与非流式路径得到的完整响应、工具历史和逐次/汇总 `Usage` **完全等价**。
4. **为了“省上下文”直接就地删改 `RunState.Messages`，或删出一半孤立工具历史**：`PrepareContext` 返回的消息列表**只供紧接着的这一次模型请求使用**，`RunState.Messages` 与最终 `RunResult.Messages` 必须继续完整保留每一次输入、Assistant 响应与工具结果；并且如果 `PrepareContext` 把某条 `Assistant(tool_call)` 删掉了却留下孤立的 `RoleTool`（或反过来删掉了配对的 `RoleTool`），Runtime 必须在发出请求前通过 `chat.Request.Validate()` 拦截并以 `StopReasonContextPreparationError` 停止，**不发起模型请求、不增加 `ModelCallCount`**。
5. **准备阶段报错或取消时误计入 `ModelCallCount` 或漏发 `RunEnded`**：`PrepareContext` 在每次实际发起模型请求**之前**执行；一旦准备函数报错、返回非法消息或在准备期间被 `ctx` 取消，该次模型请求尚未发生，`ModelCallCount` 不增加、不产生虚构的 `TurnStarted`，而是直接发出准确的 `RunEnded` 停止运行。

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **`transformContext` 与流式事件转发**（`references/pi/packages/agent/src/agent-loop.ts:390-479`、`packages/agent/src/types.ts:225-242, 516-539`、`packages/ai/src/utils/event-stream.ts:26-134`）：
  - 在 `streamAssistantResponse`（`agent-loop.ts:398-405`）中，每次向模型发请求前先读取 `let messages = context.messages`，若配置了 `transformContext` 则调用 `messages = await config.transformContext(messages, signal)` 再经 `convertToLlm(messages)` 转换；外层 `context.messages` 本身不被裁剪覆盖，因此原始完整会话记录得以保留。
  - 在 `for await (const event of response)`（`agent-loop.ts:424-468`）中，流式增量通过 `message_update`（内嵌 `assistantMessageEvent`）实时转发给订阅者；直到流到达 `done` / `error` 并通过 `response.result()`（`event-stream.ts:86-88`）取得 `finalMessage` 返回给外层 `runLoop`（`agent-loop.ts:251-280`）后，才会进入工具批次检查与执行。
- **Pi 行为与 sion-core T22 的明确差异**：
  - **可选流接口 vs 强制单一流函数**：Pi 的模型调用入口只有异步流函数 `StreamFn`，且在流消费期间把可变 `partialMessage` 临时 `push` 进 `context.messages` 末尾再原地替换（`agent-loop.ts:428-460`）；**sion-core 同时保留极简非流式 `ModelCaller` 与可选扩展 `StreamModelCaller`（`*ai.Client.StreamChat` 原生满足），流消费期间绝不把半成品消息塞进 `state.messages`，并按 Go 的资源所有权契约显式 `Close()` 单消费者拉取流 `chat.Stream`**。
  - **上下文准备异常与配对校验**：Pi 在 `types.ts:203-205, 231-233` 中要求 `transformContext`“不得抛错（Throwing interrupts the low-level agent loop without producing a normal event sequence）”，且不在循环内校验裁剪后工具配对是否完整；**sion-core 的 `ContextPreparer` 显式返回 `([]chat.Message, error)`，一旦报错或经 `callReq.Validate()` 检出孤立 `RoleTool` / 悬空 `tool_call`，会在 `modelCallCount++` 与 `TurnStarted` 之前拦截，并正常发出闭合的 `RunEnded(StopReasonContextPreparationError)`**。

### 2. DeepSeek Harness 的设计与实现
- **尝试级流帧转发、单槽组装与表面投影隔离**（`references/deepseek-harness/packages/core/agent-loop/src/assistant-stream.ts:18-140`、`packages/core/agent-loop/src/agent.ts:436-586, 721-735`、`packages/core/session/src/surface.ts:1-46, 455`、`packages/llm/llm/src/index.ts:62-76`）：
  - `AssistantStreamAttempt.push`（`assistant-stream.ts:60-71`）一边把每个 `StreamChunk` 喂给 `BlockAssembler` 组装最终内容块与覆盖式最新 `usage`（`126-128` 行），一边同步向外部发射瞬态 `agent/assistant-stream` 帧；只有整个流正常结算为 `assistant/message` 且非 `max-tokens` 后，`ReactLoopAgent.step`（`agent.ts:577-586`）才提取 `tool-call` 块送入工具执行器。
  - 请求发送前，`ReactLoopAgent.step`（`agent.ts:437-472`）先调用 `prepareRequest(turn, step, selection, signal)` 并多次执行 `signal.throwIfAborted()`，若准备阶段取消或报错则根本不会打开底层 `llm.stream(request)`；而在历史管理上，追加式 `Session` 事件日志始终作为不可变事实源，每次请求通过 `surface.ts` 派生只读冻结的 `boundaryMessages = session.deriveMessages()`（`agent.ts:721-735`），且 `surface.ts:455` 严格校验工具结果改写边界，禁止破坏配对结构。
- **DeepSeek Harness 行为与 sion-core T22 的差异**：
  - DeepSeek Harness 的上下文裁剪耦合在持久化 `Session` 事件日志与 `SessionMessageProjection`（`surfaceOp` / compaction 插件）之上；**sion-core 首版不引入持久化会话或插件投影层，只提供一个无状态的普通同步函数钩子 `ContextPreparer func(ctx context.Context, view ContextView) ([]chat.Message, error)`，策略完全交由应用编写，Runtime 专注于调用时机、输入全深拷贝隔离与输出配对合法性门禁**。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [agent/client.go](../../../sion-core/agent/client.go) | `agent` | 新增可选流式扩展接口 `StreamModelCaller`（包含 `StreamChat(ctx, req) (chat.Stream, error)`，`*ai.Client` 天然隐式满足）及非空接口指针判空辅助 |
| [agent/options.go](../../../sion-core/agent/options.go) | `agent` | 新增 `ContextView`、`ContextPreparer`、`RunOptions.StreamModel *bool`、`RunOptions.PrepareContext ContextPreparer` 与辅助函数 `BoolPtr(v bool) *bool`；扩展选项克隆与覆盖合并 |
| [agent/event.go](../../../sion-core/agent/event.go) | `agent` | 新增 `EventModel EventKind = "model_event"`，并在 `Event` 上新增 `ModelEvent *chat.Event`（含 `cloneEvent` 中对 `ModelEvent` 及其内部 `Usage` 的深拷贝） |
| [agent/result.go](../../../sion-core/agent/result.go) | `agent` | 新增停止原因 `StopReasonContextPreparationError StopReason = "context_preparation_error"` |
| [agent/agent.go](../../../sion-core/agent/agent.go) | `agent` | 在 `(*Agent).Run` 进入运行前检查：若解析后的 `opts.streamModel == true` 而 `a.caller` 未实现非 nil 的 `StreamModelCaller`，立即返回 `*aierr.Error(KindUnsupported)`（零事件、`ModelCallCount == 0`） |
| [agent/state.go](../../../sion-core/agent/state.go) | `agent` | 新增 `buildContextView(nextTurnIdx int) ContextView`，生成原始完整 `Messages`、`Tools` 与当前已知累计 `KnownUsage` 的独立深拷贝只读视图 |
| [agent/loop.go](../../../sion-core/agent/loop.go) | `agent` | 在每次实际模型请求前调用 `PrepareContext` 并校验配对合法性；在模型请求阶段按 `opts.streamModel` 分派流消费路径（实时发射 `EventModel`、更新单槽 `Usage`、确保全路径 `stream.Close()`）或原有 `Chat` 路径，汇入完全一致的响应后处理 |

---

## 第一部分：公开接口与数据结构设计

### 1. 可选流式调用扩展接口：`StreamModelCaller`（`agent/client.go`）
```go
// StreamModelCaller 是可选的模型流式对话扩展接口。
// *ai.Client 同时满足 ModelCaller 与 StreamModelCaller；仅测试非流式逻辑的模拟调用器只需实现 ModelCaller。
type StreamModelCaller interface {
	ModelCaller
	StreamChat(ctx context.Context, req chat.Request) (chat.Stream, error)
}
```
- 判空细节：除了 `caller.(StreamModelCaller)` 类型断言外，若断言成功仍需用 `isNilModelCaller` 检查底层指针/函数值非 `nil`。
- 显式开启检查：当 `opts.streamModel == true` 且 `a.caller` 不满足有效的 `StreamModelCaller` 时，`Agent.Run` 在发出 `EventRunStarted` 之前直接返回：
  ```go
  &aierr.Error{
      Kind:       aierr.KindUnsupported,
      Op:         "agent.Agent.Run",
      ProviderID: input.Request.Provider,
      Model:      input.Request.Model,
      Operation:  "chat",
      Message:    "stream_model is enabled but model caller does not implement StreamModelCaller",
  }
  ```

### 2. `RunOptions.StreamModel`、`ContextView` 与 `ContextPreparer`（`agent/options.go`）
```go
// ContextView 向 PrepareContext 提供本次运行截至当前的只读状态快照。
// 其中所有切片与指针均为独立深拷贝，准备函数对其就地修改不会影响 RunState 的原始完整历史。
type ContextView struct {
	RunID      string         // 本次运行的稳定标识
	TurnIndex  int            // 即将发起的模型请求序号（从 1 开始）
	Provider   string         // 目标入口标识
	Model      string         // 目标模型标识
	Messages   []chat.Message // 截止当前的原始完整对话历史副本
	Tools      []chat.Tool    // 本次运行已派生的工具声明副本（仅供估算长度等只读参考）
	KnownUsage usage.Usage    // 此前已完成轮次的已知累计用量副本
}

// ContextPreparer 在每次实际发起模型请求前同步生成本轮发给模型的有效消息列表。
// 返回的消息列表仅用于紧接着的这一次模型调用，原始完整历史仍保留在 RunResult.Messages 中。
type ContextPreparer func(ctx context.Context, view ContextView) ([]chat.Message, error)
```
在 `RunOptions` 中新增两个可选字段：
- `StreamModel *bool`（配 `BoolPtr(v bool) *bool`）：`nil` 表示沿用默认配置（均未设置时默认 `false`，保持既有非流式行为完全兼容）；非 `nil` 时显式开启或关闭模型流。
- `PrepareContext ContextPreparer`：`nil` 表示直接使用完整历史；`RunInput.Options.PrepareContext` 非 `nil` 时覆盖 `Config.DefaultOptions.PrepareContext`。

### 3. `EventModel` 与 `StopReasonContextPreparationError`（`agent/event.go`、`agent/result.go`）
- 在 `agent/event.go` 中：
  - 新增常量：`EventModel EventKind = "model_event"`（在 `turn_started` 与 `turn_ended` 之间按底层流真实顺序发出，同时携带 `RunID`、`Sequence`、`TurnIndex`、`Provider`、`Model`）；
  - 在 `Event` 上新增字段：`ModelEvent *chat.Event`（`json:"model_event,omitempty"`），并在 `cloneEvent` 中通过 `cloneChatEventPtr` 深拷贝 `ModelEvent` 及其内部的 `Usage`（含 `Usage.Raw` 字节切片）。
- 在 `agent/result.go` 中：
  - 新增常量：`StopReasonContextPreparationError StopReason = "context_preparation_error"`。

---

## 第二部分：核心执行流程与安全门禁

### 门禁 1：`PrepareContext` 的调用时机、取消区分与配对校验（`agent/loop.go`）
在每轮循环顶部通过 `ctx.Err()` 与 `state.modelCallCount >= opts.maxModelCalls` 检查后、**执行 `state.modelCallCount++` 和 `EventTurnStarted` 之前**：
1. 构造默认请求 `callReq := state.nextRequest()`；
2. 若 `opts.prepareContext != nil`：
   - 构造只读快照 `view := state.buildContextView(state.modelCallCount + 1)`；
   - 调用 `preparedMsgs, prepErr := opts.prepareContext(ctx, view)`；
   - 若 `prepErr != nil`：
     - 若 `errors.Is(prepErr, context.Canceled)`、`errors.Is(prepErr, context.DeadlineExceeded)` 或 `ctx.Err() != nil`：按取消/超时分类停止（保留双重错误链），**`ModelCallCount` 不增加，不发 `TurnStarted`，直接发 `RunEnded`**；
     - 否则：包装为 `&aierr.Error{Kind: aierr.KindValidation, Op: op, ProviderID: origReq.Provider, Model: origReq.Model, Operation: "chat", Message: "context preparation failed", Err: prepErr}`，以 `StopReasonContextPreparationError` 发出 `RunEnded` 并返回（`ModelCallCount` 不增加）！
   - 若 `prepErr == nil`，立即复查 `if ctxErr := ctx.Err(); ctxErr != nil`：若准备期间发生了取消/超时，立即按取消/超时发出 `RunEnded` 停止（`ModelCallCount` 不增加）！
   - 将准备结果深拷贝赋给本次请求：`callReq.Messages = cloneMessages(preparedMsgs)`，随即执行 `if err := callReq.Validate(); err != nil`：
     - 一旦准备函数返回了空消息切片、非法消息内容块、孤立的 `RoleTool` 工具结果或悬空未配对的 `Assistant(tool_call)`，`callReq.Validate()` 立即报错，Runtime 以 `StopReasonContextPreparationError` 发出 `RunEnded` 并停止，**绝不向模型发出半残历史请求，且 `ModelCallCount` 保持不增加**；
     - 注意：`state.messages` 全程未被修改！后续模型返回的完整 `Assistant` 消息和工具结果继续追加到原始 `state.messages` 上。

### 门禁 2：`consumeModelStream` 的生命周期、单槽 Usage 更新与零提前执行（`agent/loop.go`）
当 `opts.streamModel == true` 时，在发出 `EventTurnStarted` 后调用内部辅助方法 `consumeModelStream(ctx, streamCaller, state, opts, modelCallIdx, callReq) (chat.Response, error)`：
1. 打开流：`stream, err := streamCaller.StreamChat(ctx, callReq)`：
   - 若 `stream != nil`，**无条件 `defer stream.Close()`** 兜底，确保任何提前退出或 panic 都不会泄漏底层连接；
   - 若 `err != nil`，直接返回 `chat.Response{}, err`；
   - 若 `stream == nil`（防御异常自定义实现），返回 `*aierr.Error(KindTransport)` 错误。
2. 循环消费增量：`for stream.Next()`：
   - 读取 `chatEv := stream.Event()`；
   - 若 `chatEv.Kind == chat.EventUsage && chatEv.Usage != nil`：调用 `state.updateModelCallUsage(modelCallIdx, chatEv.Usage, nil)` 更新当次请求的单槽位用量（与 T20 完全一致，绝不累加同一流内的多次快照）；
   - 通过 `state.emit(ctx, opts.observer, Event{Kind: EventModel, TurnIndex: modelCallIdx, Provider: callReq.Provider, Model: callReq.Model, ModelEvent: &chatEv})` 同步转发给观察方；
   - **在此循环内绝不解析或执行任何工具调用**！
3. 收尾与关闭：
   - 调用 `resp, resErr := stream.Result()` 获取汇总后的完整或部分响应（若流无正常终止证据直接 `EOF` 或中途断连，`openaichat` 与 `pullStream` 已保证返回非 `nil` 错误及已收到的部分 `resp`）；
   - 显式调用 `closeErr := stream.Close()`（若 `resErr == nil && closeErr != nil` 则保留 `closeErr`）；
   - 将 `(resp, err)` 原样交回 `runLoop` 原有的后续分支（`finalizeModelCall`、`ctx.Err()` 复查、`FinishReasonLength`、`FinishReasonStop`、`FinishReasonToolCalls` 与工具执行器）。

---

## 怎样分三步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 在 `agent/client.go`、`options.go`、`event.go`、`result.go`、`agent.go` 定义 `StreamModelCaller`、`StreamModel`、`BoolPtr`、`ContextView`、`ContextPreparer`、`EventModel`、`StopReasonContextPreparationError` 及不支持流的预检 | 验证显式 `StreamModel: BoolPtr(true)` 配仅实现 `ModelCaller` 的调用器时在运行前报 `KindUnsupported`、零事件且 `ModelCallCount == 0` |
| 2 | 在 `agent/state.go` 与 `agent/loop.go` 实现 `buildContextView` 与请求前 `PrepareContext` 调用及 `callReq.Validate()` 配对门禁 | 验证 `PrepareContext` 每轮各调一次、裁剪输入不影响 `RunResult.Messages` 保留完整原始历史、返回孤立工具结果或报错/取消时不发模型请求且不增加 `ModelCallCount` |
| 3 | 在 `agent/loop.go` 实现 `consumeModelStream` 接入 `StreamChat`、转发 `EventModel`、单槽更新 `Usage` 并确保全路径 `stream.Close()` | 逐项跑通下方 5 大验收场景（验证流消费期间 `Handler` 恒为 0 次、流与非流结果及 `Usage` 完全等价、半截断流/取消正确关闭流并保留部分结果、20 并发 `-race` 通过） |

## 验收场景

1. **流式增量实时可见，且完整终止校验前 `Handler` 严格零执行**：开启 `StreamModel` 后，`Observer` 在 `turn_started` 与 `turn_ended` 之间能按序收到包含文本与工具参数分片的 `EventModel`（带匹配的 `RunID`、`Sequence`、`TurnIndex`）；在自定义流每步断言确认：即便工具参数 JSON 分片早已闭合，只要流尚未正常结束并通过终态校验，`Handler` 调用次数始终为 **`0`**。
2. **流式路径与非流式路径结果、历史及 `Usage` 完全等价**：针对同一两轮工具调用场景（含同一请求流内连续发出多次累计 `usage` 快照 `2 → 5 → 7`），开启 `StreamModel` 与关闭 `StreamModel` 得到的最终 `StopReason`、`LastResponse`、`Messages`、`ToolResults`、`CallUsages` 与 `Usage.KnownUsage` 完全一致，累计 `usage` 仍只计最终值一次。
3. **流中断、无终止证据 EOF 与取消均关闭流、保留部分结果并立即停止**：流读取中途报错、无 `[DONE]` / `finish_reason` 的意外 `EOF`、或在消费 `EventModel` 期间触发 `ctx` 取消/超时时，底层 `Stream.Close()` 调用次数均为 **`1`**，`PartialResponse` 与已知部分 `CallUsages` 被保留，且绝不继续执行工具或发起下一轮模型调用。
4. **`PrepareContext` 每轮执行、原始完整历史无损保留、孤立工具历史被拦截**：两轮运行中 `PrepareContext` 恰好在每次模型请求前各执行一次（共 2 次），它可以裁剪早期对话返回较短但配对合法的消息列表发给模型，同时最终 `RunResult.Messages` 仍保留未经裁剪的完整原始历史（且篡改 `ContextView` 不污染内部状态）；若 `PrepareContext` 删掉一半工具交互留下孤立 `RoleTool` 或悬空 `tool_call`，模型请求不会发出，返回 `StopReasonContextPreparationError`。
5. **不支持流、准备函数报错与准备阶段取消均有明确原因且未发请求不计数**：显式开启 `StreamModel` 但调用器不支持 `StreamModelCaller` 时返回 `KindUnsupported`（`ModelCallCount == 0`、零事件）；`PrepareContext` 返回错误时返回 `StopReasonContextPreparationError`（保留原错误链），准备阶段 `ctx` 取消/超时时返回 `StopReasonCanceled` / `StopReasonDeadlineExceeded`——所有未实际发出的模型请求均不计入 `ModelCallCount` 或 `CallUsages`。

## 理解核对（完成后审阅时交流）

1. 为什么我们把 `StreamChat` 拆成可选扩展接口 `StreamModelCaller`，而不是直接把 `StreamChat` 加进必选的 `ModelCaller` 接口里？如果直接改 `ModelCaller` 会对调用方测试和最小依赖造成什么影响？
2. 为什么在流式收到 `EventToolCallDelta` 拼接出 `{"city":"杭州"}` 的那一刻不能立刻异步启动 `get_weather` 工具，必须等整条流 `Result()` 正常结束且确认 `FinishReason == FinishReasonToolCalls` 后才能执行？
3. 为什么 `PrepareContext` 返回裁剪后的消息列表只能赋给当次请求的 `callReq.Messages`，而绝对不能覆盖 `state.messages`？如果直接覆盖 `state.messages`，对审计回放、后续轮次裁剪基准以及 `RunResult.Messages` 会造成什么后果？

完成标准是 `agent` 包在脚本化流调用器与真实 `*ai.Client`（配 `httptest` OpenAI SSE 流）下完整跑通上述 5 项验收场景（含 `Stream.Close()` 计数验证、`-race` 并发检查与包依赖方向检查），圆满完成第三阶段 `T16—T22` 全部目标。理解问题保留为学习核对，不预先标记掌握。

---

## 本次实现与验收记录（2026-12-07）

- **代码提交**：`1ed5d4d`（`feat(agent): 接入可选模型流与请求前上下文准备函数（T22）`），涉及 `agent/client.go`、`options.go`、`event.go`、`result.go`、`agent.go`、`state.go`、`loop.go`。
- **核心设计落地**：
  1. 可选扩展接口 `StreamModelCaller`（`*ai.Client` 天然满足）与 `RunOptions.StreamModel *bool` / `BoolPtr`；显式开启但调用器不支持时在发任何事件前返回 `KindUnsupported`（零事件、`ModelCallCount == 0`）；
  2. `EventModel` 包装深拷贝 `chat.Event`；`consumeModelStream` 在 `turn_started` 与 `turn_ended` 之间转发增量，流内 `EventUsage` 走单槽 `updateModelCallUsage`，`defer` + 显式 `Close()` 保证资源释放，流结束并通过终态校验前 `Handler` 零执行；
  3. `ContextView` / `ContextPreparer` / `StopReasonContextPreparationError`：每次实际模型请求前调用准备函数，输出只赋给当次 `callReq.Messages`，`RunState.Messages` 保留完整原始历史；非法配对或准备失败不增加 `ModelCallCount`。
- **验收覆盖**：
  - 跑通全部 5 大验收场景（流增量可见且工具零提前执行、流/非流结果与 `Usage` 等价、中断/EOF 关闭流并保留部分结果、`PrepareContext` 历史隔离与孤立工具拦截、不支持流/准备报错/取消均明确停止）；
  - 真实 `*ai.Client` + `httptest` OpenAI SSE 两轮联调通过；`consumeModelStream` 语句覆盖率 **84.2%**，`buildContextView` / `BoolPtr` / `cloneChatEventPtr` / `cloneEvent` **100.0%**；20 并发 `-race` 通过；`go list -deps ./agent` 零反向依赖 `ai` 入口包；临时单测按约定在验证后移除并复跑全模块检查通过。
