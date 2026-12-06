<!-- T15：指导手写流式工具调用增量事件、多调用交错拼接、中断半截状态保留与截断不可执行判定（ai/chat/event.go、content.go、response.go、request.go 与 ai/api/openaichat/stream.go），逐一说明每个结构体字段、状态语义与函数步骤，不生成 Go 实现。 -->

# T15：拼接工具参数流，区分完整与截断

状态：功能验证已完成（`c6e5392`），理解核对待完成。更新于 2026-12-06。前置任务：[T12：将 Chat Completions 文本流还原成完整结果](T12-openai-chat-stream.md)（`cb2cf5e`）、[T14：完整表达一次工具调用及其结果历史](T14-tool-history.md)（`5fe6add`）。所属阶段：[第二阶段：流式文本与工具历史，T10—T15](02-stream-tools.md)（**本阶段收官任务，已完成**）。

在 [T14](T14-tool-history.md) 中，`openaichat` 已经可以在流结束时汇总完整 `ToolCall` 并完成两轮手动历史闭环，但外部调用方在消费 `Client.StreamChat` 期间**尚看不到实时到达的工具调用开始与参数增量事件**，且当流中途断连只收到半截参数、或因 `finish_reason: "length"`（输出 token 耗尽）被截断时，还缺少供后续第三阶段 `agent` Runtime 直接依赖的**完整度与可执行性硬边界**。本卡补齐流式工具事件契约、交错参数拼接、跨分片转义/Unicode 保真、半截部分结果保留，以及响应级/调用级可执行状态判定，完成第二阶段收官。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

围绕流式工具参数消费与后续 `agent` 执行安全，必须解决四个核心问题：

1. **多个工具调用在流中分多段、交错到达时，增量事件与最终结果都必须精确归位**：
   - 上游或兼容网关在并行发起两个工具调用（如 `index: 0` 查杭州、`index: 1` 查上海）时，既可能先发完 `index: 0` 再发 `index: 1`，也可能交替下发 `index: 0` 的前一半 JSON、`index: 1` 的前一半 JSON、`index: 0` 的后一半 JSON、`index: 1` 的后一半 JSON（甚至部分网关后续分片只带 `id` 或只带 `index`）。
   - 流式事件必须同时提供内容块位置 `ContentIndex`、工具调用序号 `ToolCallIndex`、已知的 `ToolCallID` / `ToolCallName` 以及原始 `ArgumentsDelta`，让 UI / 日志能实时按序展示，同时保证互不串台。
2. **字符串转义（`\"`、`\\`、`\n`、`\uXXXX` 代理对）与多字节 UTF-8 跨分片绝不能在流式阶段被错误解码**：
   - 上游完全可能把 JSON 转义序列拆在两个 SSE 帧中间（例如前一帧 `arguments` 以单个反斜杠 `\` 或高代理项 `\ud83d` 结尾，下一帧以 `n` 或低代理项 `\ude80` 开头），网络层也可能把一个 3 字节中文字符拆在两次 `Read` 之间。
   - **关键准则**：流式增量 `ArgumentsDelta` 只做原始字符串展示与原样拼接，**绝不在流式过程中逐帧尝试半解析或“自动修复” JSON**；只在流结束时对完整拼接结果做唯一一次严格 JSON 对象校验，从而天然保证转义序列、UTF-16 代理对与多字节 Unicode 零损毁。
3. **参数只收到一半（流中途 `EOF` / 取消 / 传输错误）时，保留部分工具结果且明确标记“未完成（`Complete == false`）”**：
   - 在 T14 中，当流中途异常断开（`cause != nil`）时，`build` 仅保留了部分文本块。如果模型已经发出了工具名和半截参数（如 `{"city":"杭`）后断流，排障和运行记录需要看到这个半截调用，但它的完整状态必须明确为 `Complete: false`、`Arguments: nil`、`RawArguments: "{\"city\":\"杭"`，且绝不能被当作完整历史重放或执行。
4. **“参数恰好能解析成 JSON”不等于“该响应允许执行工具”——输出长度截断（`length`）必须整批封锁执行**：
   - 这是最隐蔽的生产事故源：假设模型打算生成 `{"path":"a.txt","overwrite":false}` 或连续发起两个工具调用，结果刚好在写出 `{"path":"a.txt"}`（或第一个工具写完、第二个工具还没开始/刚写一半）时撞上 `max_tokens`，上游返回 `finish_reason: "length"`！
   - 此时单看第一个工具的字符串 `{"path":"a.txt"}`，它居然是 100% 合法的 JSON 对象！如果只检查 `tc.HasValidArguments()` 而不结合整个响应的终止状态（`FinishReason == FinishReasonToolCalls` 且无流错误），第三阶段的 `agent` 就会错误执行被截断的不完整意图！
   - 因此必须在 `ToolCall` 与 `Response` 上同时建立明确的完成度与可执行判定契约（`ToolCall.Complete`、`(*Response).CanExecuteToolCalls()` / `(*ToolCall).IsExecutable(finishReason)`），让后续 Runtime 可以用一行确定性判断证明：凡 `length` 截断或流失败，`handler` 绝不执行。

---

## 先看全局：流式工具事件与完整/截断状态判定链路

```text
SSE 帧到达 chatStreamState.applyToolCallDeltas(raw, emit)              [ai/api/openaichat/stream.go]
  ├── 按 wireIndex（及 ID 一致性核对）定位或创建 streamToolCallAcc
  │     ├── 首次出现该工具调用 ──► 追加 streamBlockToolCall（确定 ContentIndex 与 ToolCallIndex）
  │     │                         emit(Event{Kind: EventContentStart, ContentIndex, ContentType: ContentToolCall,
  │     │                                    ToolCallIndex, ToolCallID, ToolCallName})
  │     └── 收到新增 arguments 分片（或首帧补充元信息）──► 原样写入 acc.argsBuf（不做半截 JSON 解析/修复！）
  │                                                       emit(Event{Kind: EventToolCallDelta, ContentIndex,
  │                                                                  ToolCallIndex, ToolCallID, ToolCallName, ArgumentsDelta})
  │
  └── 流结束汇总 chatStreamState.build(cause)
        ├── 分支 A：正常工具完成（cause == nil && FinishReason != FinishReasonLength）
        │     ├── parseStreamToolArguments(rawArgs) 合法对象 ──► ToolCall{ID, Name, Arguments, Complete: true}
        │     └── parseStreamToolArguments(rawArgs) 失败     ──► ToolCall{ID, Name, Arguments: nil, RawArguments, ArgumentsError, Complete: false}
        │                                                       + Diagnostic{Code: "tool_call.invalid_arguments"}
        │
        ├── 分支 B：输出长度截断（cause == nil && FinishReason == FinishReasonLength）
        │     └── 即使某调用 rawArgs 碰巧语法完整，整轮响应已被截断：
        │           ├── Complete 一律置为 false（绝不标记为完整可执行！）
        │           ├── 语法合法者保留 RawArguments（Arguments 置 nil）并记录 ArgumentsError = "response truncated by output token limit"
        │           └── 追加 Diagnostic{Code: "tool_call.truncated"}；Response.CanExecuteToolCalls() == false
        │
        └── 分支 C：流中途失败/取消/无 finish_reason 断流（cause != nil）
              └── 保留已开始的文本块与半截工具调用块作为部分结果：
                    └── 半截工具调用：Complete: false, Arguments: nil, RawArguments: 已收前缀,
                                      ArgumentsError: "stream interrupted before tool call completion"
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **按索引与 ID 双重定位交错工具块**（`references/pi/packages/ai/src/api/openai-completions.ts:486-540, 639-668`）：
  - 维护 `toolCallBlocksByIndex` 与 `toolCallBlocksById`，首次出现时推入 `output.content` 并发出 `toolcall_start`，后续分片发出携带原始 `delta` 字符串的 `toolcall_delta`。
- **Pi 的流式半解析取舍 vs sion-core 的改进**（`references/pi/packages/ai/src/utils/streaming-json.ts:452-500`、`packages/agent/src/agent-loop.ts:481-513`）：
  - Pi 在流式阶段用 `StreamingJsonParser` 每帧尝试猜测半截对象快照，到了 `agent-loop.ts:482` 不得不专门写 `failToolCallsFromTruncatedMessage` 警告：“由于流式参数用了尽力抢救解析器，被 token 上限截断的消息可能产出看似合法但不完整的参数，绝对不能安全执行”。
  - **sion-core 的明确选择**：不在 SDK 内引入半截 JSON 猜测/抢救器！流式阶段 `EventToolCallDelta.ArgumentsDelta` 只暴露原始字符串分片；且在协议汇总层一旦检测到 `FinishReason == FinishReasonLength` 或流中断，直接在数据结构上将 `ToolCall.Complete` 设为 `false`、`Arguments` 置 `nil`，从源头封死“抢救出半截合法 JSON 误触发 handler”的隐患。

### 2. DeepSeek Harness 的设计与实现
- **流式分片事件形状与单次终态解析**（`references/deepseek-harness/packages/llm/llm/src/types.ts:470-482`、`llm-pi-ai/tests/tool-argument-streaming.spec.ts:73-94`）：
  - `StreamChunk` 定义 `{ type: 'tool-call-delta', index, id, name?, argumentsDelta }`，全程保持原始 JSON 字符串分片，只在块结束时做唯一一次 `JSON.parse` 校验（`parses arguments once, at the end of the call`）。
- **截断与中断安全防线**（`references/deepseek-harness/packages/llm/llm/src/assembler.ts:135-179`）：
  - `BlockAssembler.assembled()` 在 `finish.kind === 'max-tokens'` 时直接剔除不可安全执行的工具调用；`interruptedBlocks()` 在断流时绝不把半截工具调用混入可重放历史。sion-core 借鉴这一安全边界，同时按本卡需求在部分/截断结果的 `Message` 中保留带 `Complete: false` 标记的 `ToolCall` 现场供调用方观测与诊断。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [ai/chat/event.go](../../../sion-core/ai/chat/event.go) | `chat` | 新增 `EventToolCallDelta` 事件种类；为 `Event` 增加 `ToolCallIndex`、`ToolCallID`、`ToolCallName`、`ArgumentsDelta` 四个类型化字段 |
| [ai/chat/content.go](../../../sion-core/ai/chat/content.go) | `chat` | 为 `ToolCall` 增加 `Complete bool` 字段与 `IsExecutable(finish FinishReason) bool` 方法；`NewToolCallBlock` 默认设置 `Complete: true`，更新 `(*ToolCall).Validate()` 保证 `Complete` 与 `Arguments` / `ArgumentsError` 自洽 |
| [ai/chat/response.go](../../../sion-core/ai/chat/response.go) | `chat` | 新增 `(*Response).CanExecuteToolCalls() bool` 辅助判断：仅当 `FinishReason == FinishReasonToolCalls` 且包含至少一个 `Complete && HasValidArguments()` 的工具调用（或供 Runtime 逐个结合 `FinishReason` 检查）时允许进入工具调度 |
| [ai/chat/request.go](../../../sion-core/ai/chat/request.go) | `chat` | 在 `validateToolHistory` 中补充拦截将断流未完成（`!tc.Complete && tc.ArgumentsError == ""`）的半截消息直接塞回下一轮请求的误用 |
| [ai/api/openaichat/stream.go](../../../sion-core/ai/api/openaichat/stream.go) | `openaichat` | 在 `applyToolCallDeltas` 中实时发出 `EventContentStart(ContentToolCall)` 与 `EventToolCallDelta`；支持按 `index` 与 `id` 一致性追踪交错调用；在 `validateCompletedContent` 与 `build` 中区分正常完成、`FinishReasonLength` 截断与 `cause != nil` 中断半截结果 |

---

## 第一部分：数据结构与方法设计

### 1. `ai/chat/event.go`：扩展 `EventKind` 与 `Event`
```go
const (
	EventContentStart  EventKind = "content_start"   // 某个位置的内容块开始生成（ContentText 或 ContentToolCall）
	EventTextDelta     EventKind = "text_delta"      // 文本内容块收到一段新增文字
	EventToolCallDelta EventKind = "tool_call_delta" // 工具调用内容块收到元信息更新或一段原始参数字符串分片
	EventUsage         EventKind = "usage"           // 收到本次请求的最新用量快照（非增量差值）
	EventDone          EventKind = "done"            // 流按协议成功完成（与 error 互斥，必为最后一条事件）
	EventError         EventKind = "error"           // 流在打开后读取、解析或取消失败（与 done 互斥，必为最后一条事件）
)

type Event struct {
	Kind            EventKind    // 事件种类
	ContentIndex    int          // 内容块在最终 Message.Content 中的位置（从 0 开始，content_start / text_delta / tool_call_delta 使用）
	ContentType     ContentType  // 内容块类型（content_start 使用）
	TextDelta       string       // 新增文本片段（text_delta 使用）
	ToolCallIndex   int          // 工具调用在当前响应工具列表中的序号（从 0 开始，工具块的 content_start 与 tool_call_delta 使用）
	ToolCallID      string       // 工具调用唯一标识（工具块的 content_start 与 tool_call_delta 在已知时填充）
	ToolCallName    string       // 目标工具名称（工具块的 content_start 与 tool_call_delta 在已知时填充）
	ArgumentsDelta  string       // 原始参数 JSON 字符串增量（tool_call_delta 使用；仅供流式展示，严禁当作可执行参数）
	Usage           *usage.Usage // 当前请求的最新用量快照（usage 使用）
	FinishReason    FinishReason // 归一化完成原因（done 使用）
	RawFinishReason string       // 上游原始完成原因字符串（done 使用）
	Err             error        // 流中途终止错误（error 使用）
}
```
- **为什么同时保留 `ContentIndex` 与 `ToolCallIndex`**：
  - 当模型先输出一段说明文字再发起两个工具调用时，三个内容块的 `ContentIndex` 依次为 `0`（文本）、`1`（第一个工具）、`2`（第二个工具），而两个工具调用的 `ToolCallIndex` 依次为 `0`、`1`。同时提供这两个坐标，消费者既能直接对齐 `Response.Message.Content[ev.ContentIndex]`，也能独立索引第 `N` 个工具调用，且完全屏蔽了不同协议底层稀疏索引的差异。
- **为什么 `cloneEvent` 无需额外拷贝切片**：`ToolCallID`、`ToolCallName`、`ArgumentsDelta` 均为 Go 不可变 `string`，天然并发/快照只读安全。

### 2. `ai/chat/content.go` 与 `ai/chat/response.go`：`Complete` 与可执行性契约
```go
type ToolCall struct {
	ID             string          `json:"id"`
	Name           string          `json:"name"`
	Arguments      json.RawMessage `json:"arguments,omitempty"`
	RawArguments   string          `json:"raw_arguments,omitempty"`
	ArgumentsError string          `json:"arguments_error,omitempty"`
	Complete       bool            `json:"complete"` // 仅当流正常非截断结束且 ID、Name、完整对象参数全部校验通过时为 true
}

// IsExecutable 结合所属响应的 FinishReason 判断该工具调用是否允许进入本地工具函数调度：
// 必须同时满足响应以 FinishReasonToolCalls 正常结束，且本调用 Complete 为 true、参数为合法 JSON 对象。
func (tc *ToolCall) IsExecutable(finishReason FinishReason) bool

// CanExecuteToolCalls 判断整个 Response 是否处于允许调度执行工具的完整终态：
// 仅当 FinishReason == FinishReasonToolCalls 且 Message 中至少存在一个工具调用时返回 true
// （若 FinishReason 为 FinishReasonLength、空或其它值，即使个别参数字符串看似合法 JSON 也一律返回 false）。
func (r *Response) CanExecuteToolCalls() bool
```
- **状态不变量**：
  1. `Complete == true` **当且仅当** `ID` 合法、`Name` 合法、`ArgumentsError == ""`、`RawArguments == ""` 且 `validateToolCallArgumentsJSON(Arguments) == nil`；
  2. 凡 `Complete == false`（包括流中途 `EOF`/取消断流、`FinishReasonLength` 长度截断、或模型生成了语法损坏的 JSON 参数）：`Arguments` **必须为 `nil`**，已收到的原始文本保存在 `RawArguments`，原因保存在 `ArgumentsError`！
  3. 这样一来，无论后续 `agent` 检查 `resp.CanExecuteToolCalls()`、`tc.IsExecutable(resp.FinishReason)`、`tc.Complete` 还是 `tc.HasValidArguments()`，被截断或中断的工具调用在**每一道门禁上都一致返回 `false`**！

---

## 第二部分：OpenAI Chat Completions 流式拼接与截断处理步骤（`ai/api/openaichat/stream.go`）

### 步骤 1：在 `streamToolCallAcc` 中记录 `contentIndex` 并在 `applyToolCallDeltas` 发射流事件
1. `streamToolCallAcc` 增加 `contentIndex int` 字段（记录其在 `s.blocks` 中的下标，而 `pos` 即为其 `ToolCallIndex`）。
2. 同时支持按 `*tcDelta.Index` 与 `tcDelta.ID` 一致性关联：
   - 标准 Chat Completions 每个 `tool_call` 分片均带非负整数 `index`；
   - 首次见到某个 `wireIdx` 时：分配 `toolPos = len(s.toolCalls)`、`contentIdx = len(s.blocks)`，先提取首帧已携带的 `id` 与 `function.name`，然后立即发出：
     ```go
     emit(chat.Event{
         Kind:          chat.EventContentStart,
         ContentIndex:  contentIdx,
         ContentType:   chat.ContentToolCall,
         ToolCallIndex: toolPos,
         ToolCallID:    acc.id,
         ToolCallName:  acc.name,
     })
     ```
   - 若本帧携带非空 `Arguments` 分片（或在同一已开启工具块后续帧首次补齐了 `id`/`name`）：将 `tcDelta.Function.Arguments` 原样写入 `acc.argsBuf`（**绝不 trim、绝不提前解析**，保留分片内所有前导/尾随空格与半截转义符！），并发出：
     ```go
     emit(chat.Event{
         Kind:           chat.EventToolCallDelta,
         ContentIndex:   acc.contentIndex,
         ToolCallIndex:  pos,
         ToolCallID:     acc.id,
         ToolCallName:   acc.name,
         ArgumentsDelta: argDelta,
     })
     ```

### 步骤 2：`validateCompletedContent` 区分 `FinishReasonLength` 截断与正常完成
- 当 `s.finishReason == chat.FinishReasonLength` 时：
  - 模型可能在刚发出工具块（甚至 `name` 或 `id` 尚未发全，或参数刚写一半）时撞上 token 上限：若 `acc.id` 或 `acc.name` 为空则仅在校验协议结构时区分——注意 OpenAI 首帧即下发 `id` 与 `function.name`，因此保留非空合法 `id`/`name` 校验（若连 `id` 或 `name` 都被截成非法空串则报 `KindDecode`）。

### 步骤 3：`build(cause error)` 三分支精确构造完整、截断与中断半截状态
1. **`cause == nil && s.finishReason != chat.FinishReasonLength`（正常流结束）**：
   - 对每个 `streamBlockToolCall` 调用 `parseStreamToolArguments(rawArgs)`：
     - 解析成功：`ToolCall{ID: acc.id, Name: acc.name, Arguments: validArgs, Complete: true}`；
     - 解析失败：`ToolCall{ID: acc.id, Name: acc.name, Arguments: nil, RawArguments: rawArgs, ArgumentsError: argErr.Error(), Complete: false}` + `Diagnostic{Code: "tool_call.invalid_arguments", ...}`。
2. **`cause == nil && s.finishReason == chat.FinishReasonLength`（输出长度截断！）**：
   - 无论 `rawArgs` 是否碰巧能解析成 JSON 对象，**一律不得标记为完整可执行**：
     - 构造 `ToolCall{ID: acc.id, Name: acc.name, Arguments: nil, RawArguments: rawArgs, ArgumentsError: truncReason, Complete: false}`（若本身语法也未闭合，可在原因中同时说明截断与未闭合）；
     - 向 `diags` 追加 `Diagnostic{Code: "tool_call.truncated", Field: fmt.Sprintf("message.content[%d].tool_call", contentIdx), Reason: "assistant response hit output token limit (finish_reason=length); tool call arguments may be truncated and must not be executed"}`。
3. **`cause != nil`（流中途 `EOF` / 网络错误 / `context` 取消 / 提前 `Close`）**：
   - 按 `s.blocks` 原始顺序构造部分 `Message`（不再像 T14 那样丢弃半截工具调用！）：
     - 非空 `streamBlockText` → `ContentBlock{Type: ContentText, Text: ...}`；
     - 已开始的 `streamBlockToolCall` → 直接构造部分块（若中断过早导致 `acc.id` 或 `acc.name` 尚为空，保留当前已收到的 `acc.id` / `acc.name` 与 `RawArguments: acc.argsBuf.String()`，`Complete: false`，`Arguments: nil`，`ArgumentsError: "stream interrupted before tool call completion"`；注意直接组装部分 `chat.Message` 结构体赋给 `resp.Message`，绕开仅面向完整请求历史的 `NewMessage` 校验，使调用方能从失败返回的 `partialResp` 中完整观察到半截现场，同时若误将该半截消息原样塞回下一轮 `Request.Messages` 会被 `Request.Validate()` 立即拦截！）。
   - 同时检查 `cloneResponse`：确保部分 `Message` 中的 `ToolCall` 也经 `cloneContentBlocks` 完整深拷贝。

---

## 交错工具流回放样例

```text
data: {"id":"cmpl-x1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"role":"assistant","content":"同时查询两地："},"finish_reason":null}]}

data: {"id":"cmpl-x1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"id":"call_0","type":"function","function":{"name":"get_weather","arguments":"{\"city\":\"杭"}}]},"finish_reason":null}]}

data: {"id":"cmpl-x1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"tool_calls":[{"index":1,"id":"call_1","type":"function","function":{"name":"get_weather","arguments":"{\"city\":\"上"}}]},"finish_reason":null}]}

data: {"id":"cmpl-x1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"function":{"arguments":"州\",\"note\":\"line1\\"}}]},"finish_reason":null}]}

data: {"id":"cmpl-x1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"tool_calls":[{"index":1,"function":{"arguments":"海\",\"emoji\":\"\\ud83c"}}]},"finish_reason":null}]}

data: {"id":"cmpl-x1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"function":{"arguments":"nline2\"}"}},{"index":1,"function":{"arguments":"\\udf1e\"}"}}]},"finish_reason":null}]}

data: {"id":"cmpl-x1","model":"gpt-6-astra","choices":[{"index":0,"delta":{},"finish_reason":"tool_calls"}]}

data: [DONE]
```
- **实时流事件序列**：
  1. `content_start` (`ContentIndex: 0, ContentType: "text"`)
  2. `text_delta` (`ContentIndex: 0, TextDelta: "同时查询两地："`)
  3. `content_start` (`ContentIndex: 1, ContentType: "tool_call", ToolCallIndex: 0, ToolCallID: "call_0", ToolCallName: "get_weather"`)
  4. `tool_call_delta` (`ContentIndex: 1, ToolCallIndex: 0, ToolCallID: "call_0", ArgumentsDelta: "{\"city\":\"杭"`)
  5. `content_start` (`ContentIndex: 2, ContentType: "tool_call", ToolCallIndex: 1, ToolCallID: "call_1", ToolCallName: "get_weather"`)
  6. `tool_call_delta` (`ContentIndex: 2, ToolCallIndex: 1, ToolCallID: "call_1", ArgumentsDelta: "{\"city\":\"上"`)
  7. 后续交错 `tool_call_delta` 分别路由到 `(ContentIndex: 1, ToolCallIndex: 0)` 与 `(ContentIndex: 2, ToolCallIndex: 1)`
  8. `done` (`FinishReason: "tool_calls"`)
- **最终 `Result()`**：
  - `resp.CanExecuteToolCalls() == true`
  - `Content[1].ToolCall`: `Complete == true`, `Arguments == {"city":"杭州","note":"line1\nline2"}`（跨帧 `\` + `n` 准确拼合）
  - `Content[2].ToolCall`: `Complete == true`, `Arguments == {"city":"上海","emoji":"\ud83c\udf1e"}`（跨帧 UTF-16 代理对零损毁，解码后为 `"🌞"`）

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 完成 `ai/chat/event.go`、`content.go`、`response.go`、`request.go` 的流事件字段、`Complete` 标志与 `IsExecutable` / `CanExecuteToolCalls` 契约 | 独立验证正常完整调用、`ArgumentsError` 损坏调用、`FinishReasonLength` 截断响应与断流半截调用在 `Complete`、`IsExecutable`、`CanExecuteToolCalls` 及下一轮 `Request.Validate()` 上的判定完全一致 |
| 2 | 完成 `ai/api/openaichat/stream.go` 的实时工具事件发射、交错拼接与截断/断流三分支汇总 | 本地 `httptest` 逐字节 TCP 分片 + 交错 SSE 回放：验证两路交错调用、跨帧转义/Unicode/UTF-16 代理对、半截 `EOF` 保留 `Complete=false` 部分结果、以及 `finish_reason="length"`（含参数碰巧为 `{}`/`{"a":1}`）时阻断模拟调度器执行 |

## 验收场景

1. **两个交错工具调用的参数分别正确拼接**：流中 `index: 0` 与 `index: 1` 多段交替到达时，`StreamChat` 产出的 `content_start` 与 `tool_call_delta` 准确携带各自的 `ContentIndex`、`ToolCallIndex`、`ToolCallID`、`ToolCallName` 与 `ArgumentsDelta`，最终 `Result()` 中两个 `ToolCall` 参数互不串扰且 `Complete == true`。
2. **字符串转义、Unicode 和跨网络分段不会被错误解码**：包含多字节中文、Emoji、跨 SSE 帧拆开的 JSON 转义符（`\"`、`\\`、`\n`）与跨帧 UTF-16 代理对（`\ud83d` + `\ude80`），在 `1, 2, 3, 7` 字节任意 TCP 读取分段下均能无损拼合并解析出完全一致的参数值。
3. **参数只收到一半时保留部分结果，完整状态为否**：流在收到工具名和半截参数（无 `finish_reason` 直接 `EOF` 或中途取消）时，`Result()` 返回非 `nil` 错误，同时返回的 `partialResp.Message` 保留已收到的半截 `ToolCall`（`Complete == false`、`Arguments == nil`、`RawArguments` 保存已收前缀），且该半截消息若直接塞入下一轮 `Request` 会被 `Validate()` 拒绝。
4. **输出长度截断或流失败时，模拟 Runtime 调度器证明 `handler` 不会执行**：当响应 `finish_reason: "length"`（即便其中某个工具参数字符串恰好是语法合法的 `{"city":"杭州"}` 或 `{}`）或流中途失败时，`ToolCall.Complete` 为 `false`、`tc.IsExecutable(resp.FinishReason)` 与 `resp.CanExecuteToolCalls()` 均为 `false`，编写最小执行门禁测试证明工具 `handler` 调用次数严格为 `0`。

## 与后续阶段（第三阶段 Agent Runtime）的衔接

完成本卡后，**第二阶段（T10—T15：流式文本与工具历史）全部收官**！接下来进入 [第三阶段：最小 Agent Runtime（T16—T22）](03-agent-runtime.md)，依次实现 `agent.Agent` 单轮运行入口（T16）、工具注册与 JSON Schema 实参校验（T17）、自动顺序工具循环（T18）及失败/截断/取消/用量/事件闭环（T19—T22）。

## 理解核对（完成后审阅时交流）

1. 为什么在流式消费期间不能对每段 `ArgumentsDelta` 做“尽力修复的半截 JSON 解析”并直接填进 `ToolCall.Arguments`，而必须等流结束再做唯一一次完整对象解析？如果 JSON 字符串里的 `\ud83d\ude80` 或 `\\n` 被拆在两帧中间，逐帧解析会发生什么？
2. 为什么即使某个 `ToolCall` 的参数字符串本身能够通过 `json.Unmarshal` 解析成合法对象 `{"city":"杭州"}`，只要整个响应的 `FinishReason == FinishReasonLength`，就依然绝对不能执行这个工具？请举一个真实会出错的业务例子。
3. 流式事件 `chat.Event` 中的 `ContentIndex` 和 `ToolCallIndex` 分别代表什么下标？什么情况下这两个数字不相等？

完成标准是 `ai/chat`、`ai/api/openaichat` 与 `ai` 端到端通过上述全部验收场景（含 `-race` 检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `c6e5392`（`feat(chat,openaichat): 实现工具参数增量事件、交错拼接与截断不可执行门禁（T15）`）。至此 **第二阶段（T10—T15）代码与验收全部收官**。
- **涉及文件**：`ai/chat/event.go`、`ai/chat/content.go`、`ai/chat/response.go`、`ai/api/openaichat/messages.go`、`ai/api/openaichat/stream.go`（同步更新 `README.md` 与 `AGENTS.md`）。
- **验证证据**：
  1. 使用外部测试包 `package chat_test` 与 `package openaichat_test` 运行 `go test -race -coverpkg=./ai/chat,./ai/api/openaichat ./ai/chat ./ai/api/openaichat`：`(*ToolCall).HasValidArguments`、`(*ToolCall).IsExecutable`、`(*ToolCall).Validate`、`(*Response).CanExecuteToolCalls`、`bindToolCallID`、`applyToolCallDeltas` 语句覆盖率均达 **100.0%**，`build` 达 **88.2%**。
  2. 验证交错多调用与两轮回放：前导文本 + 稀疏原生索引（`index: 0` 与 `index: 2`）+ 分帧补齐函数名 + 仅凭已知 `id` 路由分片 + 纯空格分片 `" "` + 大整数 `9007199254740993` 准确发射 `content_start` 与 `tool_call_delta`，汇总后 `Complete == true` 且可无缝拼入第二轮 `Client.Chat` 请求。
  3. 验证跨帧转义与任意 TCP 分段：跨 SSE 帧拆开的 `\"`、`\\n`、`\t`、UTF-16 代理对 `\ud83d` + `\ude80`（`🚀`）与多字节中文在 `1, 2, 3, 5, 7, 13, 64` 字节分片读取下零损毁还原。
  4. 验证中断半截保留与截断零执行硬门禁：无 `finish_reason` 直接 `EOF` 与底层 TCP 重置均在 `partialResp.Message` 中保留半截 `ToolCall`（`Complete == false`、`Arguments == nil`），误塞回下一轮 `Request.Messages` 会被 `Validate()` 拦截；在模拟 Runtime 调度器下，验证 `finish_reason="length"`（含参数碰巧为 `{}` 或 `{"city":"杭州"}`）、`content_filter`、损坏 JSON 与断流失败时 `handler` 执行次数严格为 `0`。按约定清理临时单测后复跑 `gofmt -l ai agent && go vet ./... && go test ./...` 全部通过。
- **后续衔接**：进入第三阶段首卡 **[T16：先做一个只调用一次模型的 Agent](T16-single-turn-agent.md)**；理解核对问题保留待完成。
