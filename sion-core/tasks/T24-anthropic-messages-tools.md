<!-- T24：指导手写第四阶段第二卡——Anthropic Messages 工具定义与选择映射、Assistant tool_use / User tool_result 连续分组编码、完整响应 tool_use 解析与截断门禁，以及零 agent 改动的双协议工具循环验证（ai/api/anthropic/compat.go、tools.go、messages.go、request.go、response.go），不主动生成 Go 实现。 -->

# T24：同一工具与 Agent 循环可以走 Messages

状态：待开始。更新于 2026-12-07。前置任务：[T14：完整表达一次工具调用及其结果历史](T14-tool-history.md)（`5fe6add`）、[T18：顺序执行工具并继续下一轮模型调用](T18-sequential-tool-loop.md)（`6d02fa5`）、[T23：同一套文本请求可以走 Anthropic Messages](T23-anthropic-messages-text.md)（`22eec0d`）。所属阶段：[第四阶段：尽早用 Anthropic 验证公共契约，T23—T25](04-second-protocol.md)。

在 [T23](T23-anthropic-messages-text.md) 中，同一份纯文本 `chat.Request` 已经可以在 `openai-chat` 与 `anthropic-messages` 之间无缝切换。本卡继续检验第二项核心抽象——**统一工具声明、工具调用历史与 `agent.Agent` 自动循环是否真正协议无关**：

调用方已注册的 `agent.Tool`（或手动传入的 `chat.Tool` / `chat.ToolChoice` / `RoleTool` 历史）**一行不改**，`agent` 包源码**一行不改**，仅靠补齐 `ai/api/anthropic` 内部的 `tools.go`、`messages.go`、`request.go`、`response.go`（及 `compat.go` 的 `SupportsStrictTools` 兼容项），即可让完整的“模型 → 本地工具 → 模型”多轮循环跑通 Anthropic Messages。原生 SSE 流式增量（`input_json_delta` 等）留给下一卡 `T25`。本次仅细化设计文档，不主动生成 Go 源码。

---

## 这次要解决什么问题

对比 OpenAI Chat Completions（`T13—T14`）与 Anthropic Messages（[protocol-request-examples.md 场景三](../protocol-request-examples.md#场景三声明一个函数工具)），工具全链路在原生 JSON 结构上有五处本质差异，必须全部收拢在 `ai/api/anthropic` 内部消化：

1. **工具声明没有 `function` 外层包装，参数 Schema 字段名为 `input_schema`，`tool_choice` 是对象而非裸字符串**：
   - Chat Completions 发送 `{"type":"function","function":{"name":...,"parameters":...}}` 与 `"tool_choice": "auto"` / `"required"`；
   - Anthropic Messages 直接平铺 `{"name":...,"description":...,"input_schema":...}`，且 `tool_choice` 必须是带 `type` 的对象：
     - `ToolChoice{}`（零值未指定）→ 省略 `"tool_choice"` 字段；
     - `ToolChoiceAuto` → `{"type": "auto"}`；
     - `ToolChoiceNone` → `{"type": "none"}`；
     - `ToolChoiceRequired` → `{"type": "any"}`（注意 Anthropic 用 `"any"` 表达“必须调用至少一个工具”）；
     - `ToolChoiceNamed("get_weather")` → `{"type": "tool", "name": "get_weather"}`；
   - 对于 `Tool.Strict`，与 `openaichat.Options.SupportsStrictTools` 保持对称的 6 格矩阵语义：`Strict == nil` 时省略 `"strict"` 字段，不改动调用方传入的 `Parameters` 原始字节；当网关显式配置 `SupportsStrictTools: BoolPtr(false)` 而调用方请求 `Strict: true` 时，在本地发请求前直接报 `aierr.KindUnsupported`。
2. **Assistant 的工具调用不是旁路 `tool_calls` 数组，而是 `content` 内有序的 `tool_use` 块，且 `input` 是原生 JSON 对象（非二次转义字符串）**：
   - 在 Chat Completions 中，`tool_calls` 独立于 `content`，且 `function.arguments` 是编码后的 JSON 字符串（`"{\"city\":\"杭州\"}"`）；
   - 在 Anthropic Messages 中，模型回答的前导文本与一个或多个工具调用按原始顺序共同位于 `assistant` 消息的 `content` 数组中：
     ```json
     {
       "role": "assistant",
       "content": [
         {"type": "text", "text": "我先并行查询杭州和上海的天气。"},
         {"type": "tool_use", "id": "toolu_01Hz", "name": "get_weather", "input": {"city": "杭州"}},
         {"type": "tool_use", "id": "toolu_01Sh", "name": "get_weather", "input": {"city": "上海"}}
       ]
     }
     ```
   - `ToolCall.Arguments`（`json.RawMessage`）经过校验本身就是完整 JSON 对象字节，在序列化 `wireToolUseBlock.Input` 时直接原样嵌入，既避免二次转义成字符串，也保证超过 $2^{53}$ 的 64 位大整数不经 `float64` 失真。若调用方试图把 `Complete == false`（半截或损坏参数）的历史 `ToolCall` 重放进 `anthropic-messages` 请求，本地直接报 `aierr.KindValidation`，绝不伪造空对象 `{}`。
3. **Anthropic 没有 `"role": "tool"`，连续多条 `RoleTool` 结果必须合并进紧随其后的同一条 `"role": "user"` 消息，并保留 `is_error`**：
   - 统一契约中，若上一轮模型并行发起了 2 个工具调用（`toolu_01Hz`、`toolu_01Sh`），历史消息序列是：`[User, Assistant(toolu_01Hz, toolu_01Sh), Tool(toolu_01Hz), Tool(toolu_01Sh)]`；
   - Anthropic Messages 规定：
     1. 工具结果只能作为 `"type": "tool_result"` 内容块放在 `"role": "user"` 消息中，通过 `"tool_use_id"` 关联对应的 `tool_use.id`，并通过布尔字段 `"is_error": true` 原生标记工具失败；
     2. **同一轮的所有 `tool_result` 块必须合并在同一条紧随 `assistant` 之后的 `"user"` 消息里**（若拆成两条连续 `"role": "user"` 消息，既违反角色交替规则，也会因首条 `user` 消息未覆盖全部 `tool_use_id` 被上游 HTTP 400 拒绝）；
     3. 若统一历史中紧跟在这组 `RoleTool` 消息之后还有一条 `RoleUser` 追问文本消息（`[Assistant(tool_use), Tool(res), User("请结合结果总结")]`，该序列在 `Request.Validate()` 与 `openaichat` 中均合法），Anthropic 要求同一 `"user"` 回合中**所有 `tool_result` 块排在最前，`text` 块紧随其后**，合并为同一条 `"role": "user"` 原生消息即可同时满足角色严格交替与块顺序约束（而连续两条普通 `RoleUser -> RoleUser` 依然报 `KindValidation`）。
4. **响应解析必须严守 `T14` / `T15` / `T19` 的参数完整性与截断零执行门禁**：
   - 当响应 `stop_reason == "tool_use"`（`FinishReasonToolCalls`）时：按 `content` 原始顺序还原 `ContentText` 与 `ContentToolCall` 块；若 `stop_reason == "tool_use"` 但 `content` 中没有任何 `tool_use` 块，或存在缺失/空白 `id`/`name`、重复 `tool_use.id`，返回 `aierr.KindDecode`；
   - 若某个 `tool_use.input` 缺失、`null`、为数组/字符串或语法损坏：**绝不能兜底填 `{}`**，而必须置 `Complete: false, Arguments: nil`，保留 `RawArguments` 与 `ArgumentsError`，并追加 `Diagnostic{Code: "tool_call.invalid_arguments", ...}`（使 `Response.CanExecuteToolCalls()` / `ToolCall.HasValidArguments()` 返回 `false`，由 `agent` 以 `StopReasonInvalidModelOutput` 安全停机）；
   - 当响应因输出上限截断（`stop_reason == "max_tokens"` → `FinishReasonLength`）或安全拒答（`"refusal"` / `"sensitive"` → `FinishReasonContentFilter`）结束，但 `content` 里已经带出了部分或看似完整的 `tool_use` 块时：一律将其标记为 `Complete: false, Arguments: nil` 并记录 `tool_call.truncated` / `tool_call.filtered` 诊断，**确保模型截断时绝不触发本地工具执行**。
5. **用双协议验证公共契约，不向 `ai/chat` 或 `agent` 泄漏任何协议分支**：
   - 检查结论：现有的 `chat.Tool`、`chat.ToolChoice`、`chat.ContentBlock`（`ContentToolCall`）、`chat.Message`（`RoleTool` + `ToolCallID` + `IsError`）以及 `agent.Agent` 完全足以表达本卡全部场景，**不需要修改 `ai/chat` 或 `agent` 的任何一行代码**。

---

## 先看全局：Anthropic Messages 两轮工具循环报文对照

```text
【第一轮请求】POST /v1/messages（声明工具 + 选择策略）
  {
    "model": "claude-sonnet-4-5",
    "max_tokens": 1024,
    "system": "请根据工具结果回答，不要编造天气。",
    "messages": [
      {"role": "user", "content": "对比杭州和上海现在的天气。"}
    ],
    "tools": [
      {
        "name": "get_weather",
        "description": "查询指定城市当前的天气。",
        "input_schema": {
          "type": "object",
          "properties": {"city": {"type": "string"}},
          "required": ["city"],
          "additionalProperties": false
        }
      }
    ],
    "tool_choice": {"type": "auto"},
    "stream": false
  }

【第一轮响应】stop_reason = "tool_use" -> FinishReasonToolCalls
  {
    "id": "msg_01Turn1",
    "type": "message",
    "role": "assistant",
    "model": "claude-sonnet-4-5",
    "content": [
      {"type": "text", "text": "我先查询两座城市的天气。"},
      {"type": "tool_use", "id": "toolu_01Hz", "name": "get_weather", "input": {"city": "杭州"}},
      {"type": "tool_use", "id": "toolu_01Sh", "name": "get_weather", "input": {"city": "上海"}}
    ],
    "stop_reason": "tool_use",
    "usage": {"input_tokens": 280, "output_tokens": 65}
  }
  ──► 统一历史追加 3 条 chat.Message：
      1. RoleAssistant: [ContentText("我先查询两座城市的天气。"), ContentToolCall(toolu_01Hz), ContentToolCall(toolu_01Sh)]
      2. RoleTool(ToolCallID="toolu_01Hz", IsError=false): [ContentText("22°C, 晴")]
      3. RoleTool(ToolCallID="toolu_01Sh", IsError=true):  [ContentText("upstream weather station timeout")]

【第二轮请求】POST /v1/messages（Assistant tool_use + 合并后的单条 User tool_result）
  {
    "model": "claude-sonnet-4-5",
    "max_tokens": 1024,
    "system": "请根据工具结果回答，不要编造天气。",
    "messages": [
      {"role": "user", "content": "对比杭州和上海现在的天气。"},
      {
        "role": "assistant",
        "content": [
          {"type": "text", "text": "我先查询两座城市的天气。"},
          {"type": "tool_use", "id": "toolu_01Hz", "name": "get_weather", "input": {"city": "杭州"}},
          {"type": "tool_use", "id": "toolu_01Sh", "name": "get_weather", "input": {"city": "上海"}}
        ]
      },
      {
        "role": "user",
        "content": [
          {"type": "tool_result", "tool_use_id": "toolu_01Hz", "content": "22°C, 晴"},
          {"type": "tool_result", "tool_use_id": "toolu_01Sh", "content": "upstream weather station timeout", "is_error": true}
        ]
      }
    ],
    "tools": [ ... ],
    "stream": false
  }
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **工具定义与 `tool_choice` 映射**（`references/pi/packages/ai/src/api/anthropic-messages.ts:292, 1316-1321, 1622-1662`）：
  - `convertTools`（`1622-1662` 行）将每个工具映射为 `{ name, description, input_schema, ...(strict === true ? { strict: true } : {}) }`；
  - `buildParams`（`1316-1321` 行）将字符串型 `"auto" | "any" | "none"` 包装为 `{ type: options.toolChoice }`，将指定工具对象原样传为 `{ type: "tool", name }`。
- **Assistant `tool_use` 与连续 `toolResult` 聚合**（`anthropic-messages.ts:1338-1344, 1477-1524`）：
  - 在 `assistant` 分支（`1477-1483` 行）中，把 `toolCall` 块映射为 `{ type: "tool_use", id: block.id, name: ..., input: block.arguments ?? {} }`，与同消息内的 `text` 块保序放进 `content` 数组；
  - 在 `toolResult` 分支（`1500-1524` 行）中，用 `while (j < transformedMessages.length && transformedMessages[j].role === "toolResult")` 把所有相邻 `toolResult` 消息一次性收集为 `tool_result` 块列表（携带 `tool_use_id`、`content`、`is_error`），合成**单条 `role: "user"` 消息**，并推进外层循环下标 `i = j - 1`。
- **Pi 行为与 sion-core T24 的明确取舍差异**：
  1. **不裁剪调用方 Schema**：Pi 在 `convertTools`（`1640-1651` 行）非 `strict` 模式下只摘取 `{ type: "object", properties, required }` 构造 `legacyInputSchema`，会丢掉调用方显式编写的 `additionalProperties: false`、顶层 `description` 或子约束；**sion-core 原样克隆保留通过校验的 `Tool.Parameters` JSON 字节作为 `input_schema`**（与 [anthropic-messages-tools.json](../examples/requests/anthropic-messages-tools.json) 完全一致）。
  2. **不把损坏参数伪装成 `{}`**：Pi 在 `1481` 行与 `765` 行用 `block.arguments ?? {}` 兜底；**sion-core 严格维持 `ToolCall.Arguments` 原生 `json.RawMessage` 字节，损坏或截断时保持 `Arguments == nil`、`Complete == false`，重放未完成 `ToolCall` 时在本地直接报 `KindValidation` 拒绝发送**。
  3. **不悄悄改写 `toolCallId`**：Pi 的 `normalizeToolCallId`（`1333-1335` 行）用于跨协议历史迁移（把非法字符替换为 `_` 并截断 64 字符）；跨协议历史重放与 ID 归一化在 sion-core 属于 `T30`，本卡对不满足 Anthropic `^[a-zA-Z0-9_-]{1,64}$` 约束的历史调用 ID 明确报 `KindValidation`，不暗中改写 ID。

### 2. DeepSeek Harness 的设计与实现
- **统一 `role: "tool"` 历史与协议无关 Agent 循环**（`references/deepseek-harness/packages/llm/llm-pi-ai/src/context.ts:32-46, 202-215, 261-265`、`src/replay.ts:44-54`、`packages/agent/agent/src/agent.ts`）：
  - 上层 `ReactLoopAgent` 只产出和消费统一的 `tool-call` 内容块与 `role: 'tool'` 消息（携带 `toolCallId` 与 `isError`），完全不写任何 `if (protocol === 'anthropic-messages')` 判断；协议差异全部下沉在 `llm-pi-ai` 适配层。
- **DeepSeek Harness 行为与 sion-core T24 的差异**：
  - `llm-pi-ai/src/context.ts:41-43` 对空工具输出替换占位符 `"(no output)"`，且 `replay.ts:44-54` 对损坏参数兜底返回 `{}`；**sion-core 原样保留合法的空串工具输出 `""`（编码为 `"content": ""`），不向模型注入未授权的英文占位词，并严禁将损坏参数兜底成 `{}`**。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [ai/api/anthropic/compat.go](../../../sion-core/ai/api/anthropic/compat.go) | `anthropic` | 在 `Options` 中增加可选 `SupportsStrictTools *bool` 与 `BoolPtr(v bool) *bool` 辅助函数（并在 `cloneOptions` 中深拷贝），与 `openaichat.Options` 保持对称的兼容语义 |
| [ai/api/anthropic/tools.go](../../../sion-core/ai/api/anthropic/tools.go) | `anthropic` | 定义 `wireTool` 与 `wireToolChoice`；实现 `convertTools`（映射 `name` / `description` / `input_schema` 及 6 格 `Strict` 兼容矩阵）与 `convertToolChoice`（映射 `auto` / `none` / `any` / `{"type":"tool","name":...}`） |
| [ai/api/anthropic/messages.go](../../../sion-core/ai/api/anthropic/messages.go) | `anthropic` | 支持 `RoleAssistant` 中的 `ContentToolCall`（编码为有序 `wireToolUseBlock`，校验 Anthropic ID 格式 `^[a-zA-Z0-9_-]{1,64}$` 与完整对象 `Input`）；支持将连续 `RoleTool` 消息（及紧随其后的可选单条 `RoleUser` 文本）合并编码为单条 `"role": "user"` 消息内的有序 `wireToolResultBlock`（含 `tool_use_id`、`content`、`is_error`） |
| [ai/api/anthropic/request.go](../../../sion-core/ai/api/anthropic/request.go) | `anthropic` | 为 `wireRequest` 增加 `Tools []wireTool`（`omitempty`）与 `ToolChoice *wireToolChoice`（`omitempty`）；移除 T23 的 `KindUnsupported` 临时拦截，接入 `convertTools` 与 `convertToolChoice` |
| [ai/api/anthropic/response.go](../../../sion-core/ai/api/anthropic/response.go) | `anthropic` | 为 `wireResponseContent` 增加 `ID`、`Name`、`Input`；解析 `"tool_use"` 块（校验唯一合法 ID/Name 与完整 JSON 对象 `Input`、大整数无损保留、损坏参数或 `max_tokens`/`refusal` 截断时置 `Complete: false, Arguments: nil` 并写入 `Diagnostics`）；拦截 `stop_reason == "tool_use"` 却无 `tool_use` 块的退化响应 |

> **零改动红线验证**：本卡**不修改** `ai/chat/`、`ai/` 门面或 `agent/` 包中的任何代码，以此严格证明公共契约与 Agent Runtime 对第二协议的独立性。

---

## 核心设计与实现规格

### 1. `compat.go` 与 `tools.go`：工具声明与 `ToolChoice` 映射
```go
// compat.go 新增字段：
type Options struct {
	DefaultMaxTokens    *int
	Version             *string
	SupportsStrictTools *bool // nil 表示按请求原样表达；false 表示目标网关不支持 strict（请求 Strict=true 时报 KindUnsupported）
}

// tools.go：
type wireTool struct {
	Name        string          `json:"name"`
	Description string          `json:"description,omitempty"`
	InputSchema json.RawMessage `json:"input_schema"`
	Strict      *bool           `json:"strict,omitempty"`
}

type wireToolChoice struct {
	Type string `json:"type"`
	Name string `json:"name,omitempty"`
}
```
- `convertTools(tools []chat.Tool, supportsStrictTools *bool) ([]wireTool, aierr.Kind, string)`：
  - `len(tools) == 0` 时返回 `nil, "", ""`（`wireRequest` 通过 `omitempty` 不输出 `"tools"`）；
  - `InputSchema` 使用 `bytes.Clone(bytes.TrimSpace(t.Parameters))` 无损保留原始 Schema；
  - `Strict` 处理规则与 `openaichat.convertTools` 完全一致：
    - `t.Strict == nil` → `strictPtr = nil`（省略 `"strict"`）；
    - `supportsStrictTools != nil && !*supportsStrictTools`：若 `*t.Strict == true` 返回 `aierr.KindUnsupported`；若 `*t.Strict == false` 省略 `"strict"`；
    - 其余情况克隆布尔指针写入 `Strict`。
- `convertToolChoice(tc chat.ToolChoice) (*wireToolChoice, aierr.Kind, string)`：
  - `tc.IsZero()` → `nil, "", ""`（`wireRequest` 省略 `"tool_choice"`）；
  - `ToolChoiceAuto` → `&wireToolChoice{Type: "auto"}`；
  - `ToolChoiceNone` → `&wireToolChoice{Type: "none"}`；
  - `ToolChoiceRequired` → `&wireToolChoice{Type: "any"}`；
  - `ToolChoiceNamed` → `&wireToolChoice{Type: "tool", Name: tc.ToolName}`。

### 2. `messages.go`：`tool_use` 与连续 `tool_result` 编码规则
```go
type wireToolUseBlock struct {
	Type  string          `json:"type"`  // 固定为 "tool_use"
	ID    string          `json:"id"`
	Name  string          `json:"name"`
	Input json.RawMessage `json:"input"` // 原生 JSON 对象，绝不转义成字符串
}

type wireToolResultBlock struct {
	Type      string `json:"type"`               // 固定为 "tool_result"
	ToolUseID string `json:"tool_use_id"`
	Content   any    `json:"content"`            // 单块文本（含 ""）编码为 string，多块编码为 []wireTextBlock
	IsError   bool   `json:"is_error,omitempty"` // true 时显式发送 "is_error": true
}
```
- **`tool_use_id` / `id` 协议字符集校验**：
  - Anthropic Messages 要求 `tool_use.id` 与 `tool_result.tool_use_id` 匹配 `^[a-zA-Z0-9_-]{1,64}$`（仅 ASCII 字母、数字、下划线、连字符，长度 `1..64`）。若历史消息中的调用 ID 超出该范围（例如含冒号、点号或超过 64 字符），在本地构造请求时返回清晰的 `aierr.KindValidation`（跨协议 ID 重写留归 `T30`）。
- **`RoleAssistant` 消息转换**：
  - 若仅含 `ContentText`：保持 T23 行为（单块非空字符串编码为 `string`，多块编码为 `[]wireTextBlock`）；
  - 若含 `ContentToolCall`（可与非空 `ContentText` 混排）：按 `msg.Content` 原始顺序生成 `[]any` 内容块数组（跳过纯空串 `""` 的 `ContentText` 块，保留有效 `wireTextBlock` 与 `wireToolUseBlock`）；对每个 `ToolCall` 必须确认 `tc.HasValidArguments()` 为真，否则返回 `aierr.KindValidation`（拒绝把截断或损坏参数的未完成调用重放给上游）。
- **`RoleTool` 连续分组与角色交替校验**：
  - 遍历非 `System` 会话序列 `conv` 时，遇到 `RoleTool`：
    1. 用内层循环吸收从当前下标起**所有连续的 `RoleTool` 消息**，按顺序逐条转换为 `wireToolResultBlock`：
       - 单块 `ContentText`（含合法空输出 `""`）编码为 `Content: msg.Content[0].Text`；
       - 多块 `ContentText` 若过滤空串后仍有 `>1` 块则编码为 `[]wireTextBlock`，若只有 `1` 块编码为 `string`，若全为空串 `""` 则编码为 `""`（避免向 Anthropic 发送非法的空数组 `content: []`）；
       - `IsError: msg.IsError`。
    2. 若紧跟在这组连续 `RoleTool` 之后恰好是一条 `RoleUser` 消息，将该 `RoleUser` 的有效 `wireTextBlock` 追加在同一 `content` 切片末尾（保证 `tool_result` 在前、`text` 在后，合成单条 `"role": "user"` 原生消息；若其后还紧跟第二条 `RoleUser` 则在下一轮命中连续 `"user"` 拦截）。
  - 对最终生成的 `wireMsgs` 校验：非空、`wireMsgs[0].Role == "user"`，且相邻两条 `wireMessage` 严格满足 `"user"` 与 `"assistant"` 交替（拦截连续两条普通 `RoleUser` 或连续两条 `RoleAssistant`）。

### 3. `response.go`：`tool_use` 块解析与安全门禁
- 在 `parseHTTPResponse` 中处理 `item.Type == "tool_use"`：
  1. 校验 `item.ID` 与 `item.Name`：
     - 若处于截断或内容过滤终态（`finishReason == FinishReasonLength || finishReason == FinishReasonContentFilter`）且 `id == ""` 或 `name == ""`，与 `openaichat` 一致跳过该残缺尾块（若 `id != ""` 仍检查重复 ID）；
     - 否则若 `id` 或 `name` 为空或包含空白/控制字符，返回 `aierr.KindDecode`；
     - 用 `seenToolIDs` 拦截同一条响应内的重复 `tool_use.id`（报 `aierr.KindDecode`）。
  2. 根据 `finishReason` 与 `item.Input` 决定 `ToolCall` 完成态（与 `openaichat/stream.go` 严格同构）：
     - **`finishReason == FinishReasonLength`**：无论 `item.Input` 是否看似合法 JSON，均构造 `Complete: false, Arguments: nil, RawArguments: rawInput, ArgumentsError: "assistant response truncated by output token limit (finish_reason=length); tool call arguments must not be executed"`，并追加 `Diagnostic{Code: "tool_call.truncated", Field: fmt.Sprintf("message.content[%d].tool_call", contentIdx), Reason: reason}`；
     - **`finishReason == FinishReasonContentFilter`**：构造 `Complete: false, Arguments: nil, RawArguments: rawInput, ArgumentsError: "assistant response stopped by content_filter; tool call must not be executed"`，并追加 `Diagnostic{Code: "tool_call.filtered", ...}`；
     - **其余正常终态（如 `FinishReasonToolCalls`）**：校验 `item.Input` 是否为完整合法的 JSON 对象 `{...}`（使用 `json.NewDecoder` + `UseNumber()` 校验无尾随垃圾，并用 `bytes.Clone(trimmedInput)` 原样保留字节）：
       - 合法对象 → `Complete: true, Arguments: bytes.Clone(trimmedInput)`；
       - 缺失、`null`、数组/基础类型或语法非法 → `Complete: false, Arguments: nil, RawArguments: rawInput, ArgumentsError: argErr.Error()`，并追加 `Diagnostic{Code: "tool_call.invalid_arguments", Field: fmt.Sprintf("message.content[%d].tool_call.arguments", contentIdx), Reason: argErr.Error()}`。
  3. 循环结束后：
     - 若 `finishReason == FinishReasonToolCalls && toolUseCount == 0`：返回 `aierr.KindDecode`（`"stop_reason is tool_use but response contained no tool_use blocks"`）；
     - 组装 `Response.Message` 时，若含 `Complete == false` 的块（`NewMessage` 会因 `Validate` 放行合法 `Complete: false + ArgumentsError != ""` 块），确保 `Response.Message` 原样承载有序文本与工具块。
- `"server_tool_use"` 与 `"mcp_tool_use"` 继续明确返回 `aierr.KindUnsupported`（服务端托管工具不在本地函数工具范畴）。

---

## 怎样分三步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 更新 `compat.go`（`SupportsStrictTools` / `BoolPtr`）、实现 `tools.go` 并在 `request.go` 接入 `Tools` 与 `ToolChoice` | 验证 `tools[i].input_schema` 字节无损保留、空 `Description` 省略、6 格 `Strict` 兼容矩阵准确，以及 `ToolChoice` 的未指定省略与 `auto` / `none` / `any` / `{"type":"tool","name":...}` 四种模式精确序列化 |
| 2 | 更新 `messages.go` 与 `response.go`，打通 `tool_use` 与连续 `tool_result` 往返编解码 | 验证前导文本 + 多并行 `tool_use` 块顺序与 64 位大整数精度无损；连续多条 `RoleTool`（含空输出 `""` 与 `IsError: true`）合并为单条 `"role": "user"` 原生消息；`max_tokens` 截断或非法 `input` 时 `Complete == false` 且 `Arguments == nil` |
| 3 | 通过 `ai.Client` 与 `agent.Agent.Run` 跑通 `openai-chat` 与 `anthropic-messages` 双协议同场景循环验收 | 验证同一业务工具与 `RunInput` 在两个协议下均以 2 次模型请求完成、多工具 ID 顺序与错误结果正确、模型 `max_tokens` 截断零工具执行、工具执行中取消传播为 `StopReasonCanceled`（绝不变成普通 `IsError: true` 继续下一轮），且 `agent` 包零修改 |

## 验收场景

1. **同一脚本化工具循环在双协议中均两次请求完成（零业务与 Runtime 改动）**：注册同一个业务工具（例如 `get_weather`），构造相同的 `System + User` 输入，仅切换 `Provider`（`openai-chat` vs `anthropic-messages`），`agent.Agent.Run` 均经过“第 1 次模型请求返回工具调用 → 本地执行工具 → 第 2 次模型请求携带工具结果返回最终回答”两轮结束（`StopReasonCompleted`、`ModelCalls == 2`、`ToolCalls == 1`），`agent` 源码零新增协议分支。
2. **多工具并行 ID、结果顺序、`is_error`、空输出与大整数精度**：当单轮返回前导文本 + 2 个并行 `tool_use`（其中一个参数含 `9007199254740993` 大整数，且第 1 个工具成功返回空串 `""` 或正常文本、第 2 个工具返回业务错误）时，第二轮发往 Anthropic 的 JSON 中：
   - `assistant.content` 保序包含 `text` 与 2 个 `tool_use`（`input` 为原生 JSON 对象且大整数未失真）；
   - 紧随其后的**单条** `user.content` 按顺序包含 2 个 `tool_result` 块，`tool_use_id` 一一对应，成功项带准确文本（含 `""`），失败项显式携带 `"is_error": true`；
   - 四种 `ToolChoice`（`auto` → `{"type":"auto"}`、`none` → `{"type":"none"}`、`required` → `{"type":"any"}`、`named` → `{"type":"tool","name":...}`）与 `SupportsStrictTools` 矩阵均符合契约。
3. **截断零执行门禁与取消边界保持成立**：
   - 当 Anthropic 返回 `stop_reason: "max_tokens"` 且 `content` 中包含 `tool_use` 块时，解析出的 `ToolCall.Complete == false`、`Arguments == nil`、`Response.CanExecuteToolCalls() == false`，`agent.Agent.Run` 立即以 `StopReasonLength` 停机，本地工具执行次数为 `0`；
   - 当 Anthropic 返回 `stop_reason: "tool_use"` 但 `input` 非 JSON 对象（如 `[]` 或 `null`）时，解析记录 `Diagnostics` 且 `agent.Agent.Run` 以 `StopReasonInvalidModelOutput` 停机，本地工具执行次数为 `0`；
   - 当本地工具执行期间外部 `ctx` 取消或超时时，`agent.Agent.Run` 立即以 `StopReasonCanceled` / `StopReasonTimeout` 结束，不会把取消伪装成 `is_error: true` 的 `tool_result` 继续请求第三轮模型。

## 理解核对（完成后审阅时交流）

1. 在并行调用两个工具的场景下，为什么统一契约里是两条连续的 `RoleTool` 消息，到了 `anthropic/messages.go` 里却**必须**合并成同一条 `"role": "user"` 消息下的两个 `tool_result` 块，而不能每条 `RoleTool` 各生成一条 `"role": "user"` 消息？如果两条 `RoleTool` 后面还紧跟着一条 `RoleUser` 追问文本，为什么要把 `tool_result` 排在 `text` 前面？
2. 对比 OpenAI Chat Completions 的 `tool_calls[i].function.arguments` 与 Anthropic Messages 的 `content[i].input`，二者在 JSON 类型上有什么根本区别？为什么我们在 Go 里让 `wireToolUseBlock.Input` 直接使用 `json.RawMessage` 而不是 `map[string]any` 或 `string`？
3. 在非流式 JSON 响应中，即便 `stop_reason` 是 `"max_tokens"`，上游返回的某个 `tool_use.input` 在语法上可能碰巧已经是一个闭合的 `{}` 对象。为什么 `response.go` 仍然必须强制把它标为 `Complete: false`、`Arguments: nil`，决不允许执行？

完成标准是在 `ai/api/anthropic`、`ai` 与 `agent` 联调下通过本地 `httptest` 跑通上述全部验收场景（含请求体快照核对、双协议对照、20 并发 `-race` 检查及 `go list -deps ./agent` 零反向依赖检查）。理解问题保留为学习核对，不预先标记掌握。
