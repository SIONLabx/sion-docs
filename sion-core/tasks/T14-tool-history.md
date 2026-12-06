<!-- T14：指导手写公共工具调用块、工具结果消息、多轮历史配对校验与 OpenAI Chat Completions 两轮工具历史转换（ai/chat/content.go、message.go、request.go、stream.go 与 ai/api/openaichat/messages.go、response.go、stream.go），逐一说明每个结构体字段、类型取舍与函数步骤，不生成 Go 实现。 -->

# T14：完整表达一次工具调用及其结果历史

状态：功能验证已完成（`5fe6add`），理解核对待完成。更新于 2026-12-06。前置任务：[T12：将 Chat Completions 文本流还原成完整结果](T12-openai-chat-stream.md)（`cb2cf5e`）、[T13：向模型声明一个工具](T13-declare-tool.md)（`3bef208`）。所属阶段：[第二阶段：流式文本与工具历史，T10—T15](02-stream-tools.md)。

在 [T13](T13-declare-tool.md) 中，调用方已经可以向模型声明工具列表与 `ToolChoice`。本卡打通**手动两轮工具调用闭环**：第一轮模型返回单个或多个工具调用（可与前导文本共存），调用方从 `chat.Response` 中读取 `ToolCall`，在本地手动得出工具结果后构造关联原调用 ID 的 `ToolResult` 消息，连同完整的 `Assistant` 消息一起放回第二轮 `chat.Request.Messages` 再次请求模型。本卡只负责单次调用契约与两轮历史表达，不自动执行工具（归属第三阶段 `agent`），也不向 `chat.Event` 暴露流式工具参数增量事件（归属 [T15](02-stream-tools.md#t15拼接工具参数流区分完整与截断)）。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

要让同一套公共消息历史同时支撑 OpenAI Chat Completions（本卡）、后续的 Anthropic Messages（T24）与 OpenAI Responses（T34）以及 `agent` 循环（T16—T19），需要解决五个核心设计问题：

1. **`Assistant` 文本与多个 `ToolCall` 必须按原顺序共存，调用方不能只摘走工具名而丢弃完整 `Assistant` 消息**：
   - 模型在同一轮回答里常常先输出一段说明文字（如 `"我先查询杭州和上海现在的天气。"`），随后发出一个或多个工具调用。
   - 若把工具调用放到 `Message.Content` 之外的独立切片，就会丢失“文字 → 工具 1 → 工具 2”（以及后续 T28/T29 中“思考 → 文字 → 工具”）的相对块顺序；因此 `ToolCall` 必须作为带类型的有序内容块 `ContentToolCall` 保存在 `Assistant` 的 `Message.Content` 中。
2. **工具参数原样保留 `json.RawMessage`，且损坏/非完整参数绝不能伪装成空对象 `{}`**：
   - 若先把模型返回的参数 JSON 反序列化为 `map[string]any`，遇到大于 $2^{53}$ 的 64 位整数 ID 会因 `float64` 丢失精度；
   - 更危险的是：如果上游模型输出了半截或语法错误的 JSON（例如 `{"city": "杭州`）或非对象值（例如 `[]`、`"hangzhou"`、空串 `""`），一旦 SDK 把它兜底替换成 `{}`，对于恰好没有必填项的工具（如 `list_files`），后续执行器就会把损坏输出当成合法的“无参调用”直接执行！
   - 因此：只有当参数是**完整合法的 JSON 对象 `{...}`** 时才填入 `ToolCall.Arguments`（`json.RawMessage`）；若参数语法损坏或不是 JSON 对象，`ToolCall.Arguments` 必须保持 `nil`，同时用 `RawArguments` 与 `ArgumentsError` 保留原始文本和失败原因，并在 `Response.Diagnostics` 中记录明确诊断。
3. **`ToolResult` 通过 `ToolCallID` 精确关联，区分正常输出（含空输出）与业务错误 `IsError`**：
   - 同一次响应可能并行返回两个同名工具调用（例如 `call_hz: get_weather("杭州")` 与 `call_sh: get_weather("上海")`），结果只能靠 `ToolCallID` 绑定，绝不能靠工具名或顺序猜测。
   - 工具正常执行但标准输出为空串 `""`（如删除文件、创建目录成功无输出）在真实业务中非常普遍，因此 `RoleTool` 消息允许包含 `Text == ""` 的 `ContentText` 块；同时保留协议中立的 `IsError bool` 字段（Chat Completions 原生 `role: "tool"` 无独立布尔字段，错误语义由结果内容承载；T24 的 Anthropic Messages 则直接映射为原生 `tool_result.is_error`）。
4. **发请求前在本地显式拦截孤立结果、缺失结果、重复冲突 ID 与非法参数**：
   - 第二轮请求发出前，`Request.Validate()` 必须检查整段对话历史的配对不变量：没有前置 `Assistant` 工具调用的孤立 `RoleTool` 消息、同一或跨回合重复的 `ToolCall.ID`、对同一 `ToolCallID` 重复提交的多个结果、前序 `Assistant` 工具调用尚未全部提供 `RoleTool` 结果就插入下一条 `User`/`Assistant` 消息或直接结束请求，以及手动塞入非法 JSON 的 `ToolCall.Arguments`，均须在本地返回 `aierr.KindValidation`（零网络请求发出）。
5. **在流优先架构下切清 T14 与 T15 的职责边界**：
   - 自 `8ddb2af` 起，`openaichat.Adapter` 已统一收敛为纯 SSE 流式底座（`Client.Chat` 经 `api.Complete` 消费同一条流）。因此本卡在 `openaichat/response.go` 与 `stream.go` 中放开 `finish_reason: "tool_calls"` 并完成 `delta.tool_calls` 到最终 `Response.Message`（`ContentToolCall`）的内部聚合校验，使 `Client.Chat` 两轮手动闭环在本卡即可端到端跑通；**向外部流消费者实时推送 `tool_call_delta` 等增量事件及跨分片交错流事件契约留归 T15**，本卡不改动 `ai/chat/event.go`。

---

## 先看全局：两轮工具调用与历史校验全链路

```text
【第一轮】调用方声明 Tools 调用 Client.Chat
  └── openaichat SSE 流收到可选文本 + 1..N 个 delta.tool_calls + finish_reason="tool_calls"
        └── chatStreamState 内部按原生 index 保序聚合 [stream.go]
              ├── 校验每个调用具备非空 ID、合法 Name、type=="function"
              ├── 校验完整参数是否为合法 JSON 对象 {...}：
              │     ├── 合法对象 ──► 克隆原字节写入 ToolCall.Arguments（保留大整数精度）
              │     └── 非法/半截/非对象 ──► Arguments=nil，保留 RawArguments + ArgumentsError + Response.Diagnostics
              └── 汇总产出 Response{FinishReason: FinishReasonToolCalls, Message: &Message{Role: RoleAssistant, Content: [Text?, ToolCall_0, ToolCall_1]}}

【手动执行】调用方保留完整 *resp1.Message，并按每个 ToolCall.ID 构造 RoleTool 结果消息
  ├── messages = append(messages, *resp1.Message)                    // 保留完整 Assistant 消息（不丢前导文本）
  ├── messages = append(messages, NewToolResultMessage(ToolResult{ToolCallID: call0.ID, Content: ..., IsError: false}))
  └── messages = append(messages, NewToolResultMessage(ToolResult{ToolCallID: call1.ID, Content: ..., IsError: true}))

【第二轮】调用方携带完整历史再次调用 Client.Chat
  ├── 1. (*Request).Validate() 本地历史与配对校验                     [ai/chat/content.go, message.go, request.go]
  │     ├── 角色内容块约束：User/System 仅允许 Text；Assistant 允许 Text + ToolCall；Tool 必须有 ToolCallID 且仅含结果内容块
  │     ├── 全局 ToolCall.ID 唯一性（拦截重复冲突 ID）
  │     └── 严格配对状态机：
  │           - Assistant 声明待响应集合 pendingIDs
  │           - 紧随其后的 RoleTool 逐一核销 pendingIDs（拦截孤立结果、未知 ID、同一 ID 重复结果）
  │           - 遇到非 RoleTool 消息或到达历史末尾时，若 pendingIDs 非空则报错（拦截漏传结果）
  │
  └── 2. openaichat/messages.go 原生编码                              [ai/api/openaichat/messages.go]
        ├── RoleAssistant（含 ToolCall）：
        │     └── {"role": "assistant", "content": <有文本则为字符串/块，无文本则省略>, "tool_calls": [{"id": ..., "type": "function", "function": {"name": ..., "arguments": "<JSON字符串>"}}]}
        └── RoleTool：
              └── {"role": "tool", "tool_call_id": "<ID>", "content": "<结果文本>"}
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **内容块与结果消息建模**（`references/pi/packages/ai/src/types.ts:444-457, 584-600, 640-657`）：
  - `AssistantMessage.content` 是 `(TextContent | ThinkingContent | ToolCall)[]` 有序联合数组，保证文本、思考与工具调用顺序不乱；
  - 工具结果是独立消息角色 `ToolResultMessage`（含 `toolCallId`、`toolName`、`content`、`isError`）。
- **Chat Completions 历史编码细节**（`references/pi/packages/ai/src/api/openai-completions.ts:1280-1425`）：
  - 当 `assistant` 同时含文本与 `tool_calls` 时，将文本发为标准字符串 `"content": "..."` 并附带 `"tool_calls": [{ id, type: "function", function: { name, arguments } }]`；当无文本时省略或不发空数组；
  - 将每条 `toolResult` 映射为 `{ role: "tool", tool_call_id: toolMsg.toolCallId, content: ... }`（OpenAI 原生 `tool` 消息无 `is_error` 字段）。
- **跨模型历史转换参考**（`references/pi/packages/ai/src/api/transform-messages.ts:91-165`）：
  - 扫描历史维护 `toolCallId` 映射与同模型签名保留（跨入口签名重放与 ID 归一化在 sion-core 归属 T30）。
- **Pi 在参数解析上的隐患与 sion-core 的改进**（`references/pi/packages/ai/src/utils/json-parse.ts:106-119`）：
  - Pi 将 `ToolCall.arguments` 解析为 JS `Record<string, JsonValue>`（在 Go 中若对应 `map[string]any` 会把大整数转成 `float64`），且当 JSON 解析失败时 Pi 赋值为 `arguments: {}` 并另设 `argumentsError`——调用方一旦漏判 `argumentsError` 就会把 `{}` 当成合法空参对象！
  - **sion-core 的明确选择**：`ToolCall.Arguments` 使用 `json.RawMessage` 原样保留字节；一旦参数不是合法 JSON 对象，`Arguments` 严格置为 `nil`（绝不填 `{}`），从类型与值上杜绝误执行。

### 2. DeepSeek Harness 的设计与实现
- **原始字符串保存参数与有序块组装**（`references/deepseek-harness/packages/llm/llm/src/types.ts:105-112`、`message.ts:172-180`、`assembler.ts:108-120`）：
  - `ToolCallBlock` 直接保存 `{ type: 'tool-call', id, name, arguments: string }`，不在协议层提前变成失真对象；`ToolResultMessage` 采用 `{ role: 'tool', toolCallId, content: ContentBlock[], isError }`，与其它角色统一复用 `content: ContentBlock[]`。
- **发请求前严格校验工具调用与结果的配对完整性**（`references/deepseek-harness/packages/llm/llm-deepseek/src/serialize.ts:131-146`）：
  - 用 `pending = new Set<string>()` 逐轮追踪 `assistant` 声明的调用 ID：拦截同一轮重复 ID（`duplicate tool call id`）、无匹配调用的孤立/重复结果（`tool result has no matching call`）、未紧跟补齐的结果（`tool calls need immediate results`）以及历史末尾悬空的未决调用（`history ends with unresolved tools`）。sion-core 在 `(*Request).Validate()` 中直接吸收这套严谨的本地配对状态机。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [ai/chat/content.go](../../../sion-core/ai/chat/content.go) | `chat` | 新增 `ContentToolCall`、`ToolCall` 结构体、`NewToolCallBlock`、工具调用 ID 与参数对象 JSON 校验、以及内容块深拷贝辅助函数 `cloneContentBlock` |
| [ai/chat/message.go](../../../sion-core/ai/chat/message.go) | `chat` | 新增 `ToolResult` 结构体；为 `Message` 增加 `ToolCallID` 与 `IsError` 字段；提供 `NewToolResultMessage` 与便捷文本构造 `NewToolResultTextMessage`；按角色细化 `(*Message).Validate()` 内容块与空消息规则，并在 `NewMessage` 中深拷贝内容块 |
| [ai/chat/request.go](../../../sion-core/ai/chat/request.go) | `chat` | 在 `(*Request).Validate()` 中新增对话历史级工具配对校验 `validateToolHistory`（拦截孤立结果、重复冲突 ID、重复结果与悬空未决工具调用） |
| [ai/chat/stream.go](../../../sion-core/ai/chat/stream.go) | `chat` | 更新 `cloneResponse`，对 `Message.Content` 中的每个 `ContentBlock`（含 `*ToolCall` 与 `Arguments` 字节切片）执行深拷贝，保持多次 `Result()` 快照完全隔离 |
| [ai/api/openaichat/messages.go](../../../sion-core/ai/api/openaichat/messages.go) | `openaichat` | 放开 `RoleTool`；为 `wireMessage` 增加 `ToolCalls []wireToolCall` 与 `ToolCallID string`；实现 `Assistant`（文本与 `tool_calls` 共存或纯 `tool_calls`）及 `Tool` 结果消息的原生编码 |
| [ai/api/openaichat/response.go](../../../sion-core/ai/api/openaichat/response.go) | `openaichat` | 在 `mapFinishReason` 中将 `"tool_calls"` 映射为 `chat.FinishReasonToolCalls` |
| [ai/api/openaichat/stream.go](../../../sion-core/ai/api/openaichat/stream.go) | `openaichat` | 在 `chatStreamState` 中按流式出现顺序聚合文本块与 `delta.tool_calls`，在流完成时校验并生成 `ContentToolCall` 块及参数异常 `Diagnostics`（实时流增量事件留归 T15） |

> **关于推理重放（T30）的边界检查**：当前标准 OpenAI Chat Completions 非推理工具调用不要求重放额外思考字段；若后续接入开启思考的 DeepSeek（要求同轮 `assistant` 带回 `reasoning_content`）或 Gemini 兼容网关（`thought_signature`），将在 T28/T30 按实测网关要求补齐对应重放材料，本卡绝不靠静默删除未知推理块来宣称支持。

---

## 第一部分：公共契约结构体与字段设计（`ai/chat/`）

### 1. `ai/chat/content.go`：`ContentToolCall`、`ToolCall` 与 `ContentBlock`
```go
const (
	ContentText     ContentType = "text"      // 文本内容块
	ContentToolCall ContentType = "tool_call" // 模型发起的工具调用块（仅允许出现在 RoleAssistant 消息中）
)

// ToolCall 表示模型请求执行的一次具体工具调用。
type ToolCall struct {
	ID             string          `json:"id"`                        // 上游分配的工具调用唯一标识，用于与 ToolResult.ToolCallID 关联
	Name           string          `json:"name"`                      // 目标工具名称
	Arguments      json.RawMessage `json:"arguments,omitempty"`       // 经校验的完整 JSON 对象参数字节；参数损坏或非对象时必须为 nil（绝不填 {}）
	RawArguments   string          `json:"raw_arguments,omitempty"`   // 当上游参数无法解析为合法 JSON 对象时保留的原始参数字符串
	ArgumentsError string          `json:"arguments_error,omitempty"` // 当上游参数非法或截断时的明确错误原因；合法时为空串
}

// ContentBlock 表示一条消息中的单个有序内容块。
type ContentBlock struct {
	Type     ContentType `json:"type"`
	Text     string      `json:"text,omitempty"`
	ToolCall *ToolCall   `json:"tool_call,omitempty"`
}
```

| 字段 / 设计点 | 为什么这样设计 |
|---|---|
| `ContentBlock.ToolCall` (`*ToolCall`) | 当 `Type == ContentText` 时 `ToolCall` 必须为 `nil`；当 `Type == ContentToolCall` 时 `ToolCall` 必须非 `nil` 且 `Text` 必须为空串，防止一个块同时混装文本与工具调用两种载荷。 |
| `ToolCall.Arguments` (`json.RawMessage`) | 原样持有合法 JSON 对象字节（如 `{"city":"杭州","trace_id":9007199254740993}`），不经 `map[string]any` / `float64` 中转，保留精确数字字面量。 |
| `RawArguments` + `ArgumentsError` | 专门承接模型输出损坏 JSON 或因 `length` 截断产生半截参数的场景：`Arguments` 保持 `nil`（调用方或 `agent` 一眼可知不可执行，不会误当成 `{}`），同时原始半截字符串不丢失，既便于排查诊断，也允许在需要向模型回传报错 `ToolResult` 的多轮场景中按协议原样回放或安全处理。 |

### 2. `ai/chat/message.go`：`ToolResult` 与 `Message` 扩展
```go
// ToolResult 表示调用方针对某次 ToolCall 提供的执行结果。
type ToolResult struct {
	ToolCallID string         `json:"tool_call_id"`       // 对应 Assistant 消息中 ToolCall.ID（必填）
	Content    []ContentBlock `json:"content"`            // 工具输出内容块（当前阶段为 1..N 个 ContentText 块，允许空字符串文本）
	IsError    bool           `json:"is_error,omitempty"` // 标记本次工具执行是否为业务错误或校验失败
}

// Message 表示对话历史中的一条消息。
type Message struct {
	Role       Role           `json:"role"`
	Content    []ContentBlock `json:"content"`
	ToolCallID string         `json:"tool_call_id,omitempty"` // 仅 RoleTool 消息使用：关联的 ToolCall.ID
	IsError    bool           `json:"is_error,omitempty"`     // 仅 RoleTool 消息使用：工具执行是否失败
}
```

| 字段 / 构造帮助 | 语义说明 |
|---|---|
| `NewToolCallBlock(id, name string, arguments json.RawMessage) (ContentBlock, error)` | 供调用方或测试构造合法的完整工具调用块：校验 `id`（非空且无空白/控制字符）、`name`（复用 `validateToolName`）与 `arguments`（必须是合法 JSON 对象 `{...}`），并深拷贝 `arguments` 字节。 |
| `NewToolResultMessage(res ToolResult) (Message, error)` | 构造 `Role == RoleTool` 的消息，克隆 `res.Content` 并执行 `msg.Validate()`。 |
| `NewToolResultTextMessage(toolCallID, text string, isError bool) (Message, error)` | 常用快捷构造：内部创建单个 `ContentBlock{Type: ContentText, Text: text}`（允许 `text == ""`）并委托 `NewToolResultMessage`。 |

---

## 第二部分：OpenAI Chat Completions 原生消息与流聚合设计（`ai/api/openaichat/`）

### 1. `ai/api/openaichat/messages.go`：扩展 `wireMessage` 与 `wireToolCall`
```go
type wireMessage struct {
	Role       string         `json:"role"`
	Content    any            `json:"content,omitempty"`
	ToolCalls  []wireToolCall `json:"tool_calls,omitempty"`
	ToolCallID string         `json:"tool_call_id,omitempty"`
}

type wireToolCall struct {
	ID       string               `json:"id"`
	Type     string               `json:"type"`
	Function wireToolCallFunction `json:"function"`
}

type wireToolCallFunction struct {
	Name      string `json:"name"`
	Arguments string `json:"arguments"`
}
```
- **关键编码细节**：
  1. `wireMessage.Content` 类型为 `any` 并带 `json:"content,omitempty"`：
     - 在 Go `encoding/json` 中，`any` 接口仅在接口值本身为 `nil` 时才被 `omitempty` 省略；当接口持有空字符串 `""`（例如无输出的 `RoleTool` 消息 `Content: ""`）时，依然会准确序列化出 `"content": ""`！
     - 当 `RoleAssistant` **只包含 `ContentToolCall` 而没有任何非空 `ContentText` 块**时，`Content` 设为 `nil`，序列化结果干净省略 `"content"`，只发 `"role": "assistant"` 与 `"tool_calls": [...]`；
     - 当 `RoleAssistant` **同时包含文本与 `ContentToolCall`** 时，保留 `Content`（单文本块为字符串，多文本块合并为单个字符串以遵循 Chat Completions `assistant` 消息标准格式，避免部分兼容模型镜像回显内容块数组）并同时携带 `"tool_calls"`！
  2. `wireToolCallFunction.Arguments` 是字符串：
     - 若 `tc.ArgumentsError == ""`：直接取 `string(bytes.TrimSpace(tc.Arguments))`（零精度损失）；
     - 若该历史 `ToolCall` 来自模型此前的损坏参数输出（`tc.Arguments == nil && tc.ArgumentsError != ""`）：取 `tc.RawArguments` 原样写回。
  3. `RoleTool` 消息编码为 `{"role": "tool", "tool_call_id": msg.ToolCallID, "content": ...}`：
     - Chat Completions 原生 `tool` 角色消息不存在 `is_error` 字段（发送未知字段可能引发严格网关 HTTP 400），错误文本由调用方放入 `Content` 传给模型；`msg.IsError` 在公共层完整保留，供 `agent` 统计及 Anthropic Messages（T24）映射原生 `is_error: true`。

### 2. `ai/api/openaichat/stream.go`：按出现顺序聚合文本与工具调用块
```go
type wireToolCallDelta struct {
	Index    *int                       `json:"index"`
	ID       string                     `json:"id"`
	Type     string                     `json:"type"`
	Function *wireToolCallFunctionDelta `json:"function"`
}

type wireToolCallFunctionDelta struct {
	Name      string `json:"name"`
	Arguments string `json:"arguments"`
}

type streamToolCallAcc struct {
	wireIndex int
	id        string
	name      string
	argsBuf   strings.Builder
}

type streamBlockKind uint8

const (
	streamBlockText streamBlockKind = iota + 1
	streamBlockToolCall
)

type streamBlockRef struct {
	kind    streamBlockKind
	textBuf strings.Builder // kind == streamBlockText 时使用
	toolPos int             // kind == streamBlockToolCall 时指向 s.toolCalls 下标
}
```
- **为什么用 `blocks []streamBlockRef` 维护顺序**：
  - 如果模型先输出文本 `"先查杭州"`，再发 `tool_calls[0]`，甚至交错输出，按块首次出现的顺序追加 `streamBlockRef`（连续文本增量写入当前打开的末尾文本块；新的 `tool_calls[index]` 追加一个 `streamBlockToolCall` 引用，同 `index` 的后续参数分片按 `toolCallByIndex` 路由回原 `streamToolCallAcc`），就能百分百还原内容块的真实顺序！

---

## 第三部分：每个函数与方法的作用、签名与逐步实现

### 函数（1）：工具调用块校验、参数 JSON 对象校验与深拷贝（`ai/chat/content.go`）
- **签名**：
  ```go
  func NewToolCallBlock(id, name string, arguments json.RawMessage) (ContentBlock, error)
  func (tc *ToolCall) Validate() error
  func (tc *ToolCall) HasValidArguments() bool
  func validateToolCallID(id string) error
  func validateToolCallArgumentsJSON(raw json.RawMessage) error
  func cloneContentBlock(b ContentBlock) ContentBlock
  ```
- **逐步实现**：
  1. `validateToolCallID(id string) error`：
     - 若 `id == ""` 返回 `"tool call id is required"`；
     - 若含空白或控制字符（`unicode.IsSpace(r) || unicode.IsControl(r)`），返回 `fmt.Errorf("tool call id %q must not contain whitespace or control characters", id)`。
  2. `validateToolCallArgumentsJSON(raw json.RawMessage) error`：
     - `trimmed := bytes.TrimSpace(raw)`；若 `len(trimmed) == 0` 返回 `"tool call arguments are required"`；
     - 若 `trimmed[0] != '{'` 返回 `"tool call arguments must be a JSON object"`（拦截 `null`、`[]`、字符串、数字、布尔值）；
     - 使用 `dec := json.NewDecoder(bytes.NewReader(trimmed)); dec.UseNumber()` 解码顶层 `map[string]any` 并确认后续无多余尾随 token（第二个 `dec.Token()` 必为 `io.EOF`）：既验证完整对象语法，又完全不改写原 `raw` 字节！
  3. `(*ToolCall).HasValidArguments() bool`：
     - 返回 `tc != nil && tc.ArgumentsError == "" && validateToolCallArgumentsJSON(tc.Arguments) == nil`。
  4. `(*ToolCall).Validate() error`：
     - 若 `tc == nil` 返回 `"tool_call is nil"`；
     - 校验 `validateToolCallID(tc.ID)` 与 `validateToolName(tc.Name)`；
     - 分两种受控状态校验参数（彻底堵死“空/损坏参数伪装成合法状态”）：
       - 当 `tc.ArgumentsError == ""` 时：要求 `tc.RawArguments == ""` 且 `validateToolCallArgumentsJSON(tc.Arguments) == nil`；
       - 当 `tc.ArgumentsError != ""`（记录模型产生的损坏参数供诊断或带错回放）时：要求 `len(tc.Arguments) == 0`（绝不能同时挂着 `{}`！）。
  5. `(*ContentBlock).Validate() error`：
     - `case ContentText`：若 `c.ToolCall != nil` 返回 `"text content block must not carry tool_call"`；
     - `case ContentToolCall`：若 `c.Text != ""` 返回 `"tool_call content block must not carry text"`；调用 `c.ToolCall.Validate()`；
     - 其他 `Type`：返回非法内容类型错误。
  6. `NewToolCallBlock`：校验 `id`、`name` 与 `validateToolCallArgumentsJSON(arguments)`，克隆 `bytes.Clone(bytes.TrimSpace(arguments))` 返回 `ContentBlock{Type: ContentToolCall, ToolCall: &ToolCall{...}}`。
  7. `cloneContentBlock`：若 `b.ToolCall != nil`，复制 `ToolCall` 结构体并 `bytes.Clone(b.ToolCall.Arguments)`。

### 函数（2）：按角色约束更新 `(*Message).Validate` 与 `ToolResult` 构造（`ai/chat/message.go`）
- **签名**：
  ```go
  func NewToolResultMessage(res ToolResult) (Message, error)
  func NewToolResultTextMessage(toolCallID, text string, isError bool) (Message, error)
  ```
- **逐步实现**：
  1. `(*Message).Validate()`：
     - 若 `m == nil` 返回 `"message is nil"`；校验 `isValidRole(m.Role)`。
     - **角色专属头字段检查**：
       - 若 `m.Role == RoleTool`：调用 `validateToolCallID(m.ToolCallID)`；
       - 若 `m.Role != RoleTool`：若 `m.ToolCallID != ""` 返回 `"tool_call_id is only allowed on tool messages"`；若 `m.IsError` 为 `true` 返回 `"is_error is only allowed on tool messages"`。
     - **逐内容块与角色匹配检查**：遍历 `m.Content`：
       - 先调用 `block.Validate()`；
       - 按角色检查允许的 `block.Type`：
         - `RoleSystem`、`RoleUser`、`RoleTool`：当前仅允许 `ContentText`（在 `User`/`System`/`Tool` 中塞入 `ContentToolCall` 直接报角色内容块不匹配错误）；
         - `RoleAssistant`：允许 `ContentText` 与 `ContentToolCall` 共存；
       - 记录非空证据：`RoleTool` 只要 `len(m.Content) > 0` 即视为有结果载荷（允许空字符串输出 `""`）；其余角色（`System`/`User`/`Assistant`）要求至少存在一个 `block.Text != ""` 的文本块或一个 `ContentToolCall` 块。
  2. `NewMessage` 与 `NewToolResultMessage`：均使用 `cloneContentBlock` 深拷贝每个内容块后再调用 `Validate()`。

### 函数（3）：对话历史级工具配对校验 `validateToolHistory`（`ai/chat/request.go`）
- **在 `(*Request).Validate()` 中的步骤**（当单条消息各自合法后执行跨消息配对检查）：
  1. 维护全局已见调用集合 `allCallIDs := make(map[string]int)`（记录首次出现的消息下标），以及当前待核销集合 `var pendingIDs map[string]struct{}`、`var answeredIDs map[string]struct{}`、`pendingTurnIdx := -1`。
  2. 顺序扫描 `for i, msg := range r.Messages`：
     - **若 `msg.Role == RoleTool`**：
       - 若 `pendingIDs == nil`（前面没有紧邻的带工具调用的 `Assistant` 消息）：报错 `fmt.Errorf("messages[%d]: orphan tool result for tool_call_id %q without preceding assistant tool call", i, msg.ToolCallID)`；
       - 若 `_, already := answeredIDs[msg.ToolCallID]; already`：报错 `fmt.Errorf("messages[%d]: duplicate tool result for tool_call_id %q", i, msg.ToolCallID)`；
       - 若 `_, expected := pendingIDs[msg.ToolCallID]; !expected`：报错 `fmt.Errorf("messages[%d]: tool result tool_call_id %q does not match any tool call in messages[%d]", i, msg.ToolCallID, pendingTurnIdx)`；
       - 核销：`delete(pendingIDs, msg.ToolCallID)`，`answeredIDs[msg.ToolCallID] = struct{}{}`。
     - **若 `msg.Role != RoleTool`**：
       - 先检查上一轮是否还有未核销的 `pendingIDs`：若 `len(pendingIDs) > 0`，按确定性顺序报错 `fmt.Errorf("messages[%d]: assistant tool calls from messages[%d] missing tool results before %s message (unresolved: ...)", i, pendingTurnIdx, msg.Role)`，并清空 `pendingIDs`；
       - 若 `msg.Role == RoleAssistant`：扫描其中的 `ContentToolCall` 块：
         - 检查 `allCallIDs`：若 `tc.ID` 已在历史（含本条消息前序块）出现过，报错 `duplicate tool call id`；否则登记 `allCallIDs[tc.ID] = i`；
         - 若本条 `Assistant` 至少含一个 `ContentToolCall`，初始化新的 `pendingIDs` 与 `answeredIDs`，记录 `pendingTurnIdx = i`。
  3. 循环结束后：若 `len(pendingIDs) > 0`（请求历史以未提供结果的 `Assistant` 工具调用结尾，或只提供了部分结果），报错 `fmt.Errorf("messages[%d]: assistant tool calls missing tool results (unresolved: ...)", pendingTurnIdx)`。

### 函数（4）：OpenAI Chat Completions 历史消息编码（`ai/api/openaichat/messages.go`）
- **逐步实现**：
  1. `mapRole`：放开 `chat.RoleTool` 返回 `"tool", "", ""`。
  2. 拆分按角色编码函数：
     - `System` / `User`：保持现有逻辑（单文本块编码为 `string`，多文本块编码为 `[]wireContentPart`）。
     - `Assistant`：
       - 遍历 `msg.Content`：收集文本块与 `wireToolCall` 列表；
       - 若不含任何 `ContentToolCall`：保持 T06 原逻辑（单块 `string`，多块 `[]wireContentPart`）；
       - 若含至少一个 `ContentToolCall`：
         - 每个 `tc := block.ToolCall` 转换为 `wireToolCall{ID: tc.ID, Type: "function", Function: wireToolCallFunction{Name: tc.Name, Arguments: argsStr}}`（当 `tc.ArgumentsError == ""` 时 `argsStr = string(bytes.TrimSpace(tc.Arguments))`，否则 `argsStr = tc.RawArguments`）；
         - 文本块合并：若存在非空文本块，将各 `ContentText.Text` 顺序拼接为普通 `string` 赋给 `wireMsg.Content`；若无非空文本块，`wireMsg.Content` 保持 `nil`（序列化时省略 `"content"` 字段）。
     - `Tool`：
       - 单 `ContentText` 块：`wireMsg.Content = msg.Content[0].Text`（即使为 `""` 也输出 `"content": ""`）；多 `ContentText` 块：编码为 `[]wireContentPart`；
       - 设置 `wireMsg.ToolCallID = msg.ToolCallID`。

### 函数（5）：流式 `tool_calls` 内部聚合与结束校验（`ai/api/openaichat/response.go`、`stream.go`）
- **逐步实现**：
  1. `response.go` 的 `mapFinishReason`：将 `"tool_calls"` 从未支持分支移出，返回 `chat.FinishReasonToolCalls, *raw, "", ""`（废弃的 `"function_call"` 继续保持 `KindUnsupported`）。
  2. `stream.go` 的 `applyDelta`：
     - 保留 `!isNullOrEmptyJSON(delta.FunctionCall)` 报 `KindUnsupported`；
     - 若 `delta.ToolCalls` 非空且不为 `null`：
       - 若 `s.hasFinishReason` 已封口：报 `KindDecode`（`"received tool_calls delta after finish_reason"`）；
       - 反序列化为 `[]wireToolCallDelta`（失败报 `KindDecode`）；遍历每项 `tcDelta`：
         - `tcDelta.Index == nil || *tcDelta.Index < 0` 报 `KindDecode`；
         - `tcDelta.Type != "" && tcDelta.Type != "function"` 报 `KindUnsupported`；
         - 按 `*tcDelta.Index` 查找或新建 `streamToolCallAcc`（新建时向 `s.blocks` 追加 `streamBlockRef{kind: streamBlockToolCall, toolPos: pos}`）；
         - 若 `tcDelta.ID != ""`：首次记录 `acc.id = tcDelta.ID`；若同一 `index` 后续帧出现不同非空 `ID` 则报 `KindDecode`（冲突调用 ID）；
         - 若 `tcDelta.Function != nil`：
           - 若 `tcDelta.Function.Name != ""`：累积或设置 `acc.name`（兼容部分网关首帧给完整函数名，若分片则在结束时校验 `validateToolName`）；
           - 若 `tcDelta.Function.Arguments != ""`：`acc.argsBuf.WriteString(tcDelta.Function.Arguments)`。
     - 文本增量到达时：若 `s.blocks` 末尾已是 `streamBlockText` 则直接写入该末尾块的 `textBuf`，否则新建一个 `streamBlockText`（并按需发 `EventContentStart` + `EventTextDelta`）。
  3. `validateCompletedContent`（流收到 `[DONE]` 或带 `finish_reason` 的 `EOF` 时）：
     - 若 `len(s.blocks) == 0 && s.finishReason != chat.FinishReasonContentFilter`：报 `KindDecode`（空响应）；
     - 若 `s.finishReason == chat.FinishReasonToolCalls && len(s.toolCalls) == 0`：报 `KindDecode`（声称工具结束却无任何工具调用）；
     - 校验每个 `streamToolCallAcc`：必须有合法非空 `id`（`validateToolCallID`）和合法 `name`（`validateToolName`），且同一响应内各 `acc.id` 互不重复，否则报 `KindDecode`！
  4. `build(cause error)`：
     - 当 `cause == nil`（流完整结束）时，按 `s.blocks` 顺序组装 `Message.Content`：
       - `streamBlockText` → `ContentBlock{Type: ContentText, Text: ...}`；
       - `streamBlockToolCall` → 检查 `rawArgs := acc.argsBuf.String()`：
         - 若 `validateToolCallArgumentsJSON(json.RawMessage(rawArgs)) == nil`：构造 `ToolCall{ID: acc.id, Name: acc.name, Arguments: bytes.Clone(bytes.TrimSpace([]byte(rawArgs)))}`；
         - 否则：**绝不填 `{}`**，构造 `ToolCall{ID: acc.id, Name: acc.name, Arguments: nil, RawArguments: rawArgs, ArgumentsError: err.Error()}`，并向 `s.diagnostics` 追加 `chat.Diagnostic{Code: "tool_call.invalid_arguments", Field: fmt.Sprintf("message.content[%d].tool_call.arguments", contentIdx), Reason: err.Error()}`。
     - 当 `cause != nil`（流中途断开/取消）时：保留已收到的非空文本块作为部分结果（不完整流中的半截工具调用块留待 T15 定义部分状态语义）。

---

## 两轮交互完整 JSON 对照样例

### 第一轮响应 SSE（含前导说明文本 + 两个有序工具调用）
```text
data: {"id":"chatcmpl-r1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"role":"assistant","content":"我先帮你查询杭州和上海的天气。"},"finish_reason":null}]}

data: {"id":"chatcmpl-r1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"id":"call_hz_01","type":"function","function":{"name":"get_weather","arguments":"{\"city\":\"杭州\",\"trace_id\":9007199254740993}"}}]},"finish_reason":null}]}

data: {"id":"chatcmpl-r1","model":"gpt-6-astra","choices":[{"index":0,"delta":{"tool_calls":[{"index":1,"id":"call_sh_02","type":"function","function":{"name":"get_weather","arguments":"{\"city\":\"上海\"}"}}]},"finish_reason":null}]}

data: {"id":"chatcmpl-r1","model":"gpt-6-astra","choices":[{"index":0,"delta":{},"finish_reason":"tool_calls"}]}

data: [DONE]
```

### 第二轮发出的原生请求 JSON（保留完整 Assistant 消息及按 ID 关联的两个结果）
```json
{
  "model": "gpt-6-astra",
  "messages": [
    {
      "role": "user",
      "content": "对比一下杭州和上海现在的天气。"
    },
    {
      "role": "assistant",
      "content": "我先帮你查询杭州和上海的天气。",
      "tool_calls": [
        {
          "id": "call_hz_01",
          "type": "function",
          "function": {
            "name": "get_weather",
            "arguments": "{\"city\":\"杭州\",\"trace_id\":9007199254740993}"
          }
        },
        {
          "id": "call_sh_02",
          "type": "function",
          "function": {
            "name": "get_weather",
            "arguments": "{\"city\":\"上海\"}"
          }
        }
      ]
    },
    {
      "role": "tool",
      "content": "{\"temp_c\":22,\"condition\":\"晴\"}",
      "tool_call_id": "call_hz_01"
    },
    {
      "role": "tool",
      "content": "weather upstream timeout",
      "tool_call_id": "call_sh_02"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "查询指定城市当前的天气。",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {"type": "string"},
            "trace_id": {"type": "integer"}
          },
          "required": ["city"],
          "additionalProperties": false
        }
      }
    }
  ],
  "stream": true,
  "stream_options": {"include_usage": true}
}
```

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 完成 `ai/chat/content.go`、`message.go`、`request.go`、`stream.go` 的公共类型、角色校验、配对状态机与深拷贝 | 独立单测覆盖：文本与多工具顺序共存、空输出 `ToolResult`、大整数参数无损克隆、孤立 `RoleTool`、漏传结果、重复 `ToolCall.ID`、重复 `ToolCallID` 结果、非法参数 JSON 拦截，以及 `Stream.Result()` 深拷贝隔离 |
| 2 | 完成 `ai/api/openaichat/messages.go`、`response.go`、`stream.go`，串联 `ai.Client.Chat` 两轮手动闭环 | 本地 `httptest` 跑通两轮真实请求捕获与 SSE 回放：核对单工具、多工具保序、文本+工具混合、损坏/半截参数不伪造 `{}` 且产出 `Diagnostics` |

## 验收场景

1. **单次工具调用 → 手动结果 → 第二次模型请求闭环**：第一轮 `Client.Chat` 收到 `FinishReason == FinishReasonToolCalls` 与完整 `ToolCall`（含超 `float64` 精度的大整数参数）；调用方将完整 `*resp1.Message` 与 `NewToolResultTextMessage` 追加进历史发起第二轮请求，服务端收到的 `assistant.tool_calls` 与 `role: "tool"` 消息通过 `tool_call_id` 精确关联且数字精度零损失。
2. **同一响应多个工具调用保持原顺序且按 ID 准确绑定**：模型一次返回 2 个同名或异名工具调用，响应内顺序与第二轮请求中的 `assistant.tool_calls` 顺序严格保持一致，各自结果按 `ToolCallID` 绑定到对应调用（含正常结果、空字符串结果与 `IsError: true` 结果）。
3. **文本与工具调用混合时不丢失前导文本**：当第一轮模型同时输出说明文本与工具调用时，`resp1.Message.Content` 同时按原顺序保留 `ContentText` 与 `ContentToolCall`；第二轮发出的原生 `assistant` 消息同时包含 `"content"` 文本与 `"tool_calls"` 数组（纯工具调用无文本时则干净省略 `"content"`）。
4. **孤立工具结果、缺失结果、重复冲突 ID 与无效参数被明确发现**：
   - 请求侧：孤立的 `RoleTool` 消息、未补齐全部 `ToolCall` 结果的历史、重复的 `ToolCall.ID`、针对同一 `ToolCallID` 的重复结果、角色错放的 `ContentToolCall` / `ToolCallID` / `IsError`、以及手动构造的非法/非对象 `ToolCall.Arguments` 均在发请求前报 `aierr.KindValidation`（服务端收到 `0` 次请求）；
   - 响应侧：上游返回缺失 `id`/`name` 或冲突 ID 的工具调用报 `aierr.KindDecode`；上游返回非法 JSON 或非对象参数（如半截 JSON `{"city":`、数组 `[]`、空串 `""`）时，`ToolCall.Arguments` 保持 `nil`（绝不替换成 `{}`），保留 `RawArguments`、`ArgumentsError` 与 `Response.Diagnostics`。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T15 | 在 `ai/chat/event.go` 与 `openaichat/stream.go` 暴露实时工具调用流事件（`ToolCallIndex`、`ToolCallID`、`ArgumentsDelta`），验证多调用交错分片、UTF-8 跨块边界、中断流部分状态与截断不可执行判定 |
| T16—T19 | 在 `agent` 包自动调度已注册工具函数、校验参数符合 `Tool.Parameters` Schema、组装 `ToolResult` 并驱动多轮循环 |
| T24 / T34 | 在 Anthropic Messages 与 OpenAI Responses 适配器中复用本卡定义的同一套 `ToolCall` 与 `ToolResult` 公共契约 |
| T28 / T30 | 补充思考内容块与带来源的跨轮签名/推理状态重放（`ReplayData`） |

## 理解核对（完成后审阅时交流）

1. 为什么 `ToolCall` 要作为 `ContentBlock`（`ContentToolCall`）放进 `Assistant` 消息的 `Content` 切片，而不是在 `Message` 结构体旁边单独加一个 `ToolCalls []ToolCall` 字段？
2. 当模型输出的 `function.arguments` 是半截损坏的 JSON（如 `{"city":"杭州`）时，为什么绝不能像部分弱类型 SDK 那样把它兜底解析成空对象 `{}`？这在遇到“所有参数皆可选”的工具时会造成什么事故？
3. 为什么在第二轮请求中，调用方必须把第一轮返回的**完整 `Assistant` 消息**先放进 `Messages`，再追加每条 `RoleTool` 消息，而不能只发用户问题加工具结果？
4. OpenAI Chat Completions 的 `role: "tool"` 消息和 Anthropic Messages 的 `tool_result` 内容块在表达 `ToolResult.IsError` 时有什么协议差异？为什么公共层依然要保留布尔字段 `IsError`？

完成标准是 `ai/chat`、`ai/api/openaichat` 与 `ai` 端到端通过上述全部验收场景（含 `-race` 检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `5fe6add`（`feat(chat,openaichat): 实现工具调用与结果两轮历史表达及配对校验（T14）`）。
- **涉及文件**：`ai/chat/content.go`、`ai/chat/message.go`、`ai/chat/request.go`、`ai/chat/stream.go`、`ai/api/openaichat/messages.go`、`ai/api/openaichat/response.go`、`ai/api/openaichat/stream.go`（同步更新 `README.md` 与 `AGENTS.md`）。
- **验证证据**：
  1. 使用外部测试包 `package chat_test` 与 `package openaichat_test` 运行 `go test -race -coverprofile=... ./ai/chat ./ai/api/openaichat`：`NewToolCallBlock`、`(*ToolCall).Validate`、`(*ToolCall).HasValidArguments`、`validateToolCallID`、`validateToolCallArgumentsJSON`、`cloneContentBlock`、`cloneResponse`、`formatUnresolvedToolCallIDs`、`validateToolHistory`、`isValidWireIdentifier`、`parseStreamToolArguments` 语句覆盖率均为 **100.0%**，`applyToolCallDeltas` 达 **97.6%**。
  2. 端到端跑通 `ai.Client.Chat` 与 `ai.Client.StreamChat` 两轮手动闭环：第一轮流式拆帧接收含大整数 `9007199254740993` 的 `ToolCall`，手动构造 `ToolResult` 后发出第二轮请求，捕获的原生 JSON 中纯工具 `assistant` 消息干净省略 `content`、参数字符串保留完整整数精度、`role: "tool"` 消息通过 `tool_call_id` 准确关联且不发送未知 `is_error` 字段。
  3. 验证前导文本与 3 个并行工具调用（含同名工具、错误结果 `IsError: true`、空标准输出 `""`）混合场景：`Response.Message.Content` 与第二轮 `assistant` 请求均严格保序并完整保留前导文本，空输出工具结果准确序列化为 `"content": ""`。
  4. 验证半截 JSON、尾随多余 token、数组、标量与空串参数均保持 `ToolCall.Arguments == nil`（绝不伪造成 `{}`），完整保留 `RawArguments`、`ArgumentsError` 与 `tool_call.invalid_arguments` 诊断，且支持附带报错 `ToolResult` 在下一轮重放修正；全部 10 类非法历史配对在本地发请求前拦截（服务端请求数为 `0`），流中缺失/冲突 ID 或非法索引均报 `KindDecode` / `KindUnsupported`。按约定清理临时单测后复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：向 `chat.Event` 暴露实时 `tool_call_delta` 流式增量事件、多调用交错分片与中断流部分工具状态及输出长度截断不可执行标记归属 **[T15：拼接工具参数流，区分完整与截断](T15-stream-tool-arguments.md)**；理解核对问题保留待完成。
