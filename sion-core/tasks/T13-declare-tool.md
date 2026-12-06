<!-- T13：指导手写公共工具声明、工具选择策略与 OpenAI Chat Completions 工具请求转换（ai/chat/tool.go、options.go、request.go 与 ai/api/openaichat/tools.go、compat.go、request.go），逐一说明每个结构体字段、类型取舍与函数步骤，不生成 Go 实现。 -->

# T13：向模型声明一个工具

状态：功能验证已完成（`3bef208`），理解核对待完成。更新于 2026-12-06。前置任务：[T03：请求与完整结果](T03-request-response.md)（`5fae0a6`）、[T09：通过 ai.Client 完成统一调用](T09-ai-client-chat.md)（`64787dd`）、[T12：将 Chat Completions 文本流还原成完整结果](T12-openai-chat-stream.md)（`cb2cf5e`）。所属阶段：[第二阶段：流式文本与工具历史，T10—T15](02-stream-tools.md)。

从本卡起进入第二阶段的后半程（工具调用链路 T13—T15）。本卡只聚焦**工具请求的第一步**：让调用方能够在统一的 `chat.Request` 中声明诸如 `get_weather` 的函数工具（名称、描述、参数 JSON Schema、可选 `Strict` 约束意图）以及协议中立的 `ToolChoice`（未指定、`auto`、`none`、`required`、指定工具名），并在 `openaichat` 适配器中完成本地校验与原生请求编码。本卡不包含工具执行函数，也不处理模型返回 `tool_calls` 后的历史重放（归属 T14/T15）或运行时参数校验（归属 T17）。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

参考 [协议请求格式场景三](../protocol-request-examples.md#场景三声明一个函数工具)，同一份 `get_weather` 工具声明在不同协议中的外层包装与 `tool_choice` 写法并不相同（Chat Completions 套一层 `"type": "function", "function": {...}`，Responses 平铺 `"type": "function", "name": ...`，Anthropic 使用 `"input_schema"` 且 `tool_choice` 为对象 `{"type": "auto"}` 或 `{"type": "tool", "name": "..."}`）。要让公共契约一次成型且后续接入 Anthropic（T24）与 Responses（T34）不返工，需要解决五个关键问题：

1. **原样保留 JSON Schema，不因 Go 反序列化丢失精度或擅自删改关键字**：
   - 如果把参数 Schema 定义为 `map[string]any`，经 Go `encoding/json` 重新序列化不仅可能把数字边界转成 `float64`，如果在适配层做粗暴结构体映射还会意外吞掉 `required`、`enum`、`additionalProperties`、`anyOf`、`$defs` 等标准关键字！
   - 因此 `Tool.Parameters` 必须使用 `json.RawMessage` 原样持有字节切片：在发请求前做**语法 + 基础 JSON Schema 结构校验**（必须是顶层 `"type": "object"` 的合法 JSON 对象，检查 `properties` / `required` / `additionalProperties` / `enum` 基本结构、属性常见类型笔误如 `"int"`/`"bool"`、以及 `additionalProperties: false` 下自相矛盾的 `required`），校验通过后原封不动写入原生请求。
2. **发请求前拦截重名、空白/控制字符工具名、非法 Schema 与不存在的指定工具**：
   - 同一请求内 `Tools` 出现空名称、含任何空白或控制字符的名称（如 `"get weather"`、`"get\nweather"`）、重复工具名、损坏或非对象 Schema，必须在本地 `Request.Validate()` 阶段直接返回 `aierr.KindValidation` 错误，不把明显非法的请求发往网络。
3. **严格区分“未指定 `ToolChoice`”与“显式 `none` / `auto` / `required` / 指定工具名”**：
   - 未指定 `ToolChoice` 时，线上 JSON **不包含 `"tool_choice"` 键**（交由服务端默认策略决定）；显式指定 `none` 时，线上 JSON 明确输出 `"tool_choice": "none"`，二者绝不能混淆！
   - 同时，OpenAI 与 Anthropic 原生接口均规定：只有在请求携带非空 `tools` 列表时才允许发送 `tool_choice`（否则上游直接报 HTTP 400）；且当 `ToolChoice` 指定某个具体工具名时，该名称必须存在于本次 `Request.Tools` 中。
4. **`Strict` 是可选意图，绝不能默认声称所有网关都支持**：
   - OpenAI 官方 Structured Outputs 支持在 `function` 内传 `"strict": true`，但 DeepSeek、部分国产入口或第三方兼容代理可能不认识 `strict` 字段（甚至传 `"strict": false` 也会触发未知字段 400）。
   - 因此：`Tool.Strict` 设计为 `*bool`（缺省 `nil` 时线上 JSON **完全省略 `"strict"` 字段**）；同时在 `openaichat.Options` 提供 `SupportsStrictTools *bool`：当网关显式配置为不支持（`false`）而调用方请求了 `Strict: true` 时，发请求前立即报 `aierr.KindUnsupported`（绝不静默丢弃调用方的严格约束意图！）。
5. **声明层与执行层彻底解耦**：
   - `chat.Tool` 纯粹是发给模型的协议声明数据，不包含任何 Go `func` 回调（工具函数绑定归属第三阶段 `agent.Tool`）。

---

## 先看全局：工具声明校验与原生编码链路

```text
调用方构造 chat.Tool + chat.ToolChoice 填入 chat.Request
  ├── 1. 本地公共契约校验（ai/chat/）
  │     ├── validateToolName(name)                                       [ai/chat/tool.go]
  │     │     └── 非空且不含任何空白字符（unicode.IsSpace）或控制字符（unicode.IsControl）
  │     ├── (*Tool).Validate()                                           [ai/chat/tool.go]
  │     │     ├── 校验 Name
  │     │     └── validateToolParametersSchema(Parameters)：
  │     │           ├── 非空合法 JSON 对象 {...}（拒绝 null / [] / 标量 / 语法错误）
  │     │           ├── 根对象 "type" 必须为字符串 "object"
  │     │           ├── 校验 properties（属性定义及标准 JSON Schema 7 种基础类型）/ required / additionalProperties / enum
  │     │           └── 当 additionalProperties 显式为 false 时，要求 required 中每一项都存在于 properties
  │     ├── (ToolChoice).Validate()                                      [ai/chat/options.go]
  │     │     ├── 零值 IsZero()（Mode=="" && ToolName==""）表示“未指定”，合法放行
  │     │     ├── Mode 为 auto / none / required 时禁止携带 ToolName
  │     │     └── Mode 为 tool（指定工具）时调用 validateToolName(ToolName)
  │     └── (*Request).Validate()                                        [ai/chat/request.go]
  │           ├── 逐项校验 Tools[i].Validate()；凡 validateToolName(Name)==nil 即记入 seenTools 拦截重名（不因 Schema 错漏报重名或误报未声明）
  │           ├── 校验 ToolChoice.Validate()
  │           └── 若 !ToolChoice.IsZero()：要求 len(Tools) > 0；若为指定工具，要求名称存在于 seenTools
  │
  └── 2. OpenAI Chat Completions 协议转换（ai/api/openaichat/）
        └── buildWireRequest(target, req, stream, opts)                  [request.go -> tools.go]
              ├── convertTools(req.Tools, opts.SupportsStrictTools)      [tools.go]
              │     ├── 按 6 格矩阵处理 Tool.Strict × SupportsStrictTools（克隆 bool 指针防别名）：
              │     │     - Strict=nil               -> 省略 "strict"
              │     │     - Strict=true,  Supp=false -> 立即报 aierr.KindUnsupported
              │     │     - Strict=false, Supp=false -> 省略 "strict"（网关本为非严格，防未知字段 400）
              │     │     - Strict!=nil,  Supp=nil|true -> 输出克隆后的 "strict": true/false
              │     └── 映射为 wireTool{Type: "function", Function: wireToolFunction{...}}（Parameters 克隆原字节）
              └── convertToolChoice(req.ToolChoice)                      [tools.go]
                    ├── IsZero() ──► nil（wireRequest 省略 "tool_choice"）
                    ├── auto / none / required ──► 字符串 "auto" / "none" / "required"
                    └── tool(name) ──► wireNamedToolChoice{Type: "function", Function: {Name: name}}
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **工具结构与转换**（`references/pi/packages/ai/src/types.ts:769-775`、`api/openai-completions.ts:840-856, 1471-1505`）：
  - `Tool` 定义包含 `name`、`description`、`parameters`（TypeBox JSON Schema）和可选 `constrainedSampling`；
  - `convertTools` 将普通工具映射为 `{ type: "function", function: { name, description, parameters, ... } }`。
- **Pi 在 `strict` 与 `toolChoice` 上的取舍及 sion-core 的改进**：
  1. 在 `openai-completions.ts:1502` 中，Pi 写了 `...(compat.supportsStrictMode !== false && { strict: strict ?? false })`——即只要没把 `supportsStrictMode` 设为 `false`，即便调用方根本没要求 `strict`，Pi 也会默认在每个工具里塞入 `"strict": false`，并且开启 `strict: true` 时会通过 `makeStrictJsonSchema`（`api/constrained-sampling.ts:127-140`）自动改写调用方的 `required` 和 `additionalProperties`！
     - **sion-core 的明确边界**：遵循本卡要求，**不擅自改写调用方传入的 Schema**（保留调用方自己的 `required`、`enum`、`additionalProperties`），且当 `Tool.Strict == nil` 时**绝不默认发送 `"strict": false`**，避免声称所有兼容网关都认识 `strict` 字段。
  2. 在 `types.ts:135` 中，Pi 的跨协议 `SimpleStreamOptions.toolChoice` 只定义了 `"auto" | "none"`，而把 `"required"` 和指定工具留在了各协议专有 `Options` 中。
     - **sion-core 的明确边界**：在公共层 `chat.ToolChoice` 一次性用协议中立的值结构覆盖 **未指定、`auto`、`none`、`required`、指定工具名** 五种语义，后续在 Anthropic（映射为 `{type: "auto" | "any" | "tool"}`，其中 `none` 按协议能力处理）与 Responses 中直接复用同一公共类型。

### 2. DeepSeek Harness 的设计与实现
- **纯数据声明与执行分离**（`references/deepseek-harness/packages/llm/llm/src/types.ts:491-502, 547-548`）：
  - `llm` 包只定义纯声明 `ToolSchema { name, description, parameters }`，与 `dsh-tools` 中的可执行工具定义分离——与 sion-core 将协议层 `chat.Tool` 与运行层 `agent.Tool` 分离的架构完全一致。
- **发请求前严格拦截不一致的工具配置**（`references/deepseek-harness/packages/llm/llm-deepseek/src/serialize.ts:135-167`）：
  - 在序列化阶段直接做一致性校验并抛出 `INVALID_REQUEST`，不在适配器中偷偷修补或静默忽略非法工具项。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [ai/chat/tool.go](../../../sion-core/ai/chat/tool.go) | `chat` | 定义 `Tool` 结构体、`NewTool`、`(*Tool).Validate()`、工具名校验 `validateToolName` 及基础 JSON Schema 结构校验 `validateToolParametersSchema` |
| [ai/chat/options.go](../../../sion-core/ai/chat/options.go) | `chat` | 定义 `ToolChoiceMode`、`ToolChoice`、四个语义化构造辅助函数（`AutoToolChoice`、`NoneToolChoice`、`RequiredToolChoice`、`NamedToolChoice`）、`IsZero` 与 `Validate` |
| [ai/chat/request.go](../../../sion-core/ai/chat/request.go) | `chat` | 为 `Request` 增加 `Tools []Tool` 与 `ToolChoice ToolChoice`；在 `(*Request).Validate()` 中完成工具列表唯一性校验及 `ToolChoice` 与 `Tools` 的交叉引用校验 |
| [ai/api/openaichat/compat.go](../../../sion-core/ai/api/openaichat/compat.go) | `openaichat` | 在 `Options` 中增加可选 `SupportsStrictTools *bool`（`nil` 表示未知能力、按协议原样表达；`false` 表示明确不支持 `strict` 工具） |
| [ai/api/openaichat/tools.go](../../../sion-core/ai/api/openaichat/tools.go) | `openaichat` | 定义 `wireTool`、`wireToolFunction`、`wireNamedToolChoice`、`wireNamedToolFunction`，实现 `convertTools` 与 `convertToolChoice` |
| [ai/api/openaichat/request.go](../../../sion-core/ai/api/openaichat/request.go) | `openaichat` | 为 `wireRequest` 增加 `Tools []wireTool`（`omitempty`）与 `ToolChoice any`（`omitempty`）；在 `buildWireRequest` 中串联工具与 `tool_choice` 转换（同步在 `adapter.go` 透传 `Adapter` 持有的 `Options`） |

> **包依赖约束**：`ai/chat` 仅依赖 Go 标准库（`bytes`、`encoding/json`、`errors`、`fmt`、`strings`、`unicode`）及已有的 `ai/usage`；`ai/api/openaichat` 单向依赖 `ai/chat`、`ai/provider`、`ai/aierr`，不引入任何第三方 JSON Schema 库。

---

## 第一部分：公共契约结构体与字段设计（`ai/chat/`）

### 1. `ai/chat/tool.go`：`Tool`
```go
// Tool 向模型声明一个可调用工具的名称、用途说明与参数 JSON Schema。
// 本结构仅描述协议层声明，不包含本地工具执行函数。
type Tool struct {
	Name        string          `json:"name"`
	Description string          `json:"description,omitempty"`
	Parameters  json.RawMessage `json:"parameters"`
	Strict      *bool           `json:"strict,omitempty"`
}
```

| 字段 | Go 类型 | 为什么这样设计 |
|---|---|---|
| `Name` | `string` | 工具唯一标识（如 `"get_weather"`），必填且不得包含任何空白字符（空格、制表符、换行）或控制字符。同一 `Request.Tools` 内不可重名。 |
| `Description` | `string` | 供模型判断何时及如何调用该工具的自然语言描述；允许为空字符串，为空时在原生 JSON 中省略 `description` 键。 |
| `Parameters` | `json.RawMessage` | 保存工具输入参数的原始 JSON Schema 对象字节（例如含 `type`、`properties`、`required`、`enum`、`additionalProperties`）。不反序列化成通用 `map[string]any` 再回写，确保不丢失数字精度、不删改任何调用方声明的 Schema 约束。 |
| `Strict` | `*bool` | 可选的严格结构化参数约束意图：`nil` 表示未指定（默认不向网关发送 `"strict"` 字段，不假定所有网关都支持）；指向 `true` 或 `false` 表示显式指定。 |

### 2. `ai/chat/options.go`：`ToolChoiceMode` 与 `ToolChoice`
```go
// ToolChoiceMode 表示模型选择工具的策略模式。
type ToolChoiceMode string

const (
	ToolChoiceAuto     ToolChoiceMode = "auto"     // 允许模型自行决定生成文本或调用一个或多个工具
	ToolChoiceNone     ToolChoiceMode = "none"     // 明确禁止模型调用任何工具
	ToolChoiceRequired ToolChoiceMode = "required" // 要求模型必须至少调用一个工具
	ToolChoiceNamed    ToolChoiceMode = "tool"     // 强制模型调用 ToolName 指定的具体工具
)

// ToolChoice 表示协议中立的工具调用选择意图。
// 零值 ToolChoice{}（Mode 与 ToolName 均为空）表示“未指定”，序列化到协议请求时省略 tool_choice 字段。
type ToolChoice struct {
	Mode     ToolChoiceMode `json:"mode,omitempty"`
	ToolName string         `json:"tool_name,omitempty"`
}
```

| 字段 | Go 类型 | 为什么用值结构 `ToolChoice` + 显式 `Mode` 而不是裸字符串或指针 |
|---|---|---|
| `Mode` | `ToolChoiceMode` | 合法线上模式均为非空枚举（`"auto"` / `"none"` / `"required"` / `"tool"`），因此空串 `""` 天然唯一对应“未指定（Unspecified）”，无需额外指针即可严格区分“未指定”与“显式 `none`”，同时避免浅拷贝 `Request` 时的指针别名污染。 |
| `ToolName` | `string` | 仅在 `Mode == ToolChoiceNamed` 时填写目标工具名；若调用方误写了 `ToolChoice{Mode: "", ToolName: "get_weather"}` 或 `ToolChoice{Mode: ToolChoiceAuto, ToolName: "x"}`，`Validate()` 能立即捕获矛盾输入。 |

### 3. `ai/chat/request.go`：扩展 `Request`
```go
type Request struct {
	Model      string     `json:"model"`
	Provider   string     `json:"provider,omitempty"`
	Messages   []Message  `json:"messages"`
	Tools      []Tool     `json:"tools,omitempty"`
	ToolChoice ToolChoice `json:"tool_choice,omitzero"`
}
```
- `Tools`：当前请求向模型公开的工具声明列表；为空切片或 `nil` 时表示不声明工具。
- `ToolChoice`：使用 Go 1.25 标准库支持的 `omitzero` 标签；零值 `ToolChoice{}` 表示未指定。

---

## 第二部分：OpenAI Chat Completions 原生工具结构设计（`ai/api/openaichat/`）

### 1. `ai/api/openaichat/compat.go`：扩展 `Options`
```go
type Options struct {
	IncludeStreamUsage *bool

	// SupportsStrictTools 声明目标网关是否支持 function.strict 字段。
	// nil 表示未知（当调用方未设置 Tool.Strict 时省略该字段；显式设置时按协议原样发送交由上游验证）；
	// 指向 false 表示已知目标网关不支持 strict（调用方若显式请求 Tool.Strict = true 将在本地报 KindUnsupported；
	// 若显式设置 Tool.Strict = false 则省略该字段以避免未知字段 HTTP 400）。
	SupportsStrictTools *bool
}
```

### 2. `ai/api/openaichat/tools.go`：原生 JSON 映射结构
```go
type wireTool struct {
	Type     string           `json:"type"`
	Function wireToolFunction `json:"function"`
}

type wireToolFunction struct {
	Name        string          `json:"name"`
	Description string          `json:"description,omitempty"`
	Parameters  json.RawMessage `json:"parameters"`
	Strict      *bool           `json:"strict,omitempty"`
}

type wireNamedToolChoice struct {
	Type     string                `json:"type"`
	Function wireNamedToolFunction `json:"function"`
}

type wireNamedToolFunction struct {
	Name string `json:"name"`
}
```
- 对照 [openai-chat-tools.json](../examples/requests/openai-chat-tools.json)：
  - `wireTool.Type` 固定为 `"function"`；
  - `wireToolFunction.Parameters` 直接持有经校验与克隆后的 `json.RawMessage`，**百分百保留**调用方 Schema 中的 `required`、`enum`、`additionalProperties` 等全部字段；
  - `wireToolFunction.Strict` 带 `omitempty`，按明确的 6 格兼容规则填入独立克隆的 `*bool`。
- `wireRequest`（`request.go`）新增两个可选字段：
  ```go
  Tools      []wireTool `json:"tools,omitempty"`
  ToolChoice any        `json:"tool_choice,omitempty"`
  ```
  其中 `ToolChoice` 在未指定时为 `nil`（`omitempty` 自动省略）；在 `auto`/`none`/`required` 时为对应 `string`；在指定工具时为 `wireNamedToolChoice`（序列化为 `{"type":"function","function":{"name":"get_weather"}}`）。

---

## 第三部分：每个函数与方法的作用、签名与逐步实现

### 函数（1）：`validateToolName`、`validateToolParametersSchema` 与 `NewTool` / `(*Tool).Validate`（`ai/chat/tool.go`）
- **签名**：
  ```go
  func NewTool(name, description string, parameters json.RawMessage) (Tool, error)
  func (t *Tool) Validate() error
  func validateToolName(name string) error
  func isValidJSONSchemaPrimitiveType(typ string) bool
  func validatePropertyTypeField(rawType json.RawMessage) error
  func validateToolParametersSchema(raw json.RawMessage) error
  ```
- **逐步实现**：
  1. `validateToolName(name string) error`：
     - 若 `name == ""` 返回 `errors.New("tool name is required")`；
     - 若 `strings.IndexFunc(name, func(r rune) bool { return unicode.IsSpace(r) || unicode.IsControl(r) }) != -1`，返回 `fmt.Errorf("tool name %q must not contain whitespace or control characters", name)`（同时拦截纯空白、首尾空格、中间空格/换行与控制字符）；
     - 返回 `nil`。
  2. `(*Tool).Validate()`：
     - 若 `t == nil`：返回 `errors.New("tool is nil")`。
     - 调用 `if err := validateToolName(t.Name); err != nil { return err }`。
     - 调用 `validateToolParametersSchema(t.Parameters)`，若出错包装为 `fmt.Errorf("tool %q parameters: %w", t.Name, err)`。
  3. `isValidJSONSchemaPrimitiveType(typ string) bool`：
     - 仅允许 JSON Schema 标准 7 种基础类型：`"object"`、`"array"`、`"string"`、`"number"`、`"integer"`、`"boolean"`、`"null"`（精准拦截手写常见的 `"int"`、`"float"`、`"bool"` 笔误）。
  4. `validatePropertyTypeField(rawType json.RawMessage) error`：
     - `trimmed := bytes.TrimSpace(rawType)`；若为空或 `"null"` 返回错误；
     - 若 `trimmed[0] == '"'`：反序列化为 `string` 并校验 `isValidJSONSchemaPrimitiveType`；
     - 若 `trimmed[0] == '['`：反序列化为 `[]string`，要求 `len > 0`、无重复且每项均满足 `isValidJSONSchemaPrimitiveType`（兼容 `["string", "null"]` 联合可空属性）；
     - 其余形态返回 `"property type must be a valid JSON Schema type string or non-empty array of type strings"`。
  5. `validateToolParametersSchema(raw json.RawMessage)`（只做语法与基础 JSON Schema 结构检查，绝不修改 `raw`）：
     - `trimmed := bytes.TrimSpace(raw)`；若 `len(trimmed) == 0` 返回 `"schema is required"`；若 `trimmed[0] != '{'` 返回 `"schema must be a JSON object"`。
     - 用 `var root map[string]json.RawMessage` 执行 `json.Unmarshal(trimmed, &root)`；失败或 `root == nil` 返回 `"invalid JSON object"`。
     - **校验根 `"type"`**：查找 `rawType, ok := root["type"]`；若 `!ok` 返回 `"root schema must declare \"type\": \"object\""`；反序列化 `var schemaType string`：若失败或 `schemaType != "object"` 返回 `"root schema type must be \"object\""`。
     - **若存在 `"properties"` 键**：不可为 `null`，必须能反序列化为 `map[string]json.RawMessage`；遍历每个属性名与定义：
       - 属性名不能为空串 `""`；
       - 属性值去空白后若是 `"true"` / `"false"`（合法布尔 Schema）放行；若以 `'{'` 开头，反序列化为 `map[string]json.RawMessage`（非 `nil`）：若内含 `"type"` 键则调用 `validatePropertyTypeField` 校验，若内含 `"enum"` 键则校验其为非空 JSON 数组 `[]json.RawMessage`；其余值（`null`、数组、字符串、数字）一律报错。
     - **若存在 `"required"` 键**：不可为 `null`，必须能反序列化为 `[]string`（拦截 `"required": "city"` 或 `[123]`），且数组内不能有空字符串或重复属性名。
     - **若存在 `"additionalProperties"` 键**：去空白后必须为 `"true"`、`"false"` 或合法 JSON 对象 `{...}`（拦截 `"additionalProperties": "false"` 字符串或 `null`）；同时记录 `disallowAdditional := string(trimmedAP) == "false"`。
     - **一致性交叉检查**：若 `disallowAdditional` 为真且 `len(requiredList) > 0`，要求 `requiredList` 中的每个字段名都存在于根 `propertiesMap` 中（否则该对象 Schema 在逻辑上永远无法被满足）。
     - **若根对象存在 `"enum"` 键**：必须为非空 JSON 数组 `[]json.RawMessage`。
     - 返回 `nil`。
  6. `NewTool(name, description, parameters)`：
     - 若 `len(bytes.TrimSpace(parameters)) > 0` 则克隆 `bytes.Clone(bytes.TrimSpace(parameters))`，构造 `Tool` 后调用 `Validate()` 通过后返回。

### 函数（2）：`ToolChoice` 构造辅助函数、`IsZero` 与 `Validate`（`ai/chat/options.go`）
- **签名**：
  ```go
  func AutoToolChoice() ToolChoice
  func NoneToolChoice() ToolChoice
  func RequiredToolChoice() ToolChoice
  func NamedToolChoice(name string) ToolChoice
  func (tc ToolChoice) IsZero() bool
  func (tc ToolChoice) Validate() error
  ```
- **逐步实现**：
  1. 四个构造器分别返回对应 `Mode` 的 `ToolChoice` 值。
  2. `IsZero()`：返回 `tc.Mode == "" && tc.ToolName == ""`。
  3. `Validate()`：
     - 若 `tc.IsZero()`：返回 `nil`（未指定合法）。
     - `switch tc.Mode`：
       - `case ToolChoiceAuto, ToolChoiceNone, ToolChoiceRequired`：若 `tc.ToolName != ""` 返回错误（非指定工具模式不能附带 `ToolName`）；返回 `nil`。
       - `case ToolChoiceNamed`：调用 `if err := validateToolName(tc.ToolName); err != nil { return fmt.Errorf("tool_name: %w", err) }`；返回 `nil`。
       - `default`：返回 `fmt.Errorf("invalid tool_choice mode %q", tc.Mode)`（含 `Mode == ""` 但 `ToolName != ""` 的情况）。

### 函数（3）：更新 `(*Request).Validate`（`ai/chat/request.go`）
- **逐步实现**：
  1. 保留原有 `Model` 与 `Messages` 校验。
  2. 声明 `seenTools := make(map[string]int, len(r.Tools))`，遍历 `r.Tools`：
     - 调用 `tool.Validate()`，失败收集 `fmt.Errorf("tools[%d]: %w", i, err)`；
     - 独立检查 `if validateToolName(tool.Name) == nil`（即便该工具的 `Parameters` 校验失败，只要名称本身合法仍登记名称）：若已在 `seenTools` 出现过（首次下标 `firstIdx`），收集 `fmt.Errorf("tools[%d]: duplicate tool name %q (already declared at tools[%d])", i, tool.Name, firstIdx)`；否则记 `seenTools[tool.Name] = i`。
  3. 调用 `if err := r.ToolChoice.Validate(); err != nil { errs = append(errs, fmt.Errorf("tool_choice: %w", err)) }`，若 `ToolChoice` 自身合法且 `!r.ToolChoice.IsZero()`：
     - 若 `len(r.Tools) == 0`：收集 `errors.New("tool_choice requires at least one tool in tools")`；
     - 若 `r.ToolChoice.Mode == ToolChoiceNamed` 且 `len(r.Tools) > 0`：检查 `_, ok := seenTools[r.ToolChoice.ToolName]`，若不存在则收集 `fmt.Errorf("tool_choice references undeclared tool %q", r.ToolChoice.ToolName)`。
  4. `return errors.Join(errs...)`。

### 函数（4）：`convertTools` 与 `convertToolChoice`（`ai/api/openaichat/tools.go`）及 `request.go` 串联
- **签名**：
  ```go
  func convertTools(tools []chat.Tool, supportsStrictTools *bool) ([]wireTool, aierr.Kind, string)
  func convertToolChoice(tc chat.ToolChoice) (any, aierr.Kind, string)
  ```
- **逐步实现**：
  1. `convertTools`：
     - 若 `len(tools) == 0`：返回 `nil, "", ""`。
     - 预分配 `out := make([]wireTool, 0, len(tools))`，遍历每个 `t`：
       - 按唯一定死的 6 格矩阵计算 `var strictPtr *bool`：
         - 当 `t.Strict != nil`：
           - 若 `supportsStrictTools != nil && !*supportsStrictTools`：
             - 若 `*t.Strict` 为 `true`：返回 `nil, aierr.KindUnsupported, fmt.Sprintf("tool %q requests strict schema validation, which is not supported by target gateway", t.Name)`；
             - 若 `*t.Strict` 为 `false`：保持 `strictPtr = nil`（目标网关本身即为非严格模式，省略不支持的 `"strict"` 字段避免未知字段 400）；
           - 其余情况（`supportsStrictTools == nil || *supportsStrictTools`）：克隆布尔值 `v := *t.Strict; strictPtr = &v`（隔离外部指针修改）；
       - 克隆 `params := bytes.Clone(bytes.TrimSpace(t.Parameters))`；
       - 构造 `wireTool{Type: "function", Function: wireToolFunction{Name: t.Name, Description: t.Description, Parameters: params, Strict: strictPtr}}` 追加到 `out`。
     - 返回 `out, "", ""`。
  2. `convertToolChoice`：
     - 若 `tc.IsZero()`：返回 `nil, "", ""`。
     - 按 `tc.Mode` 映射：
       - `ToolChoiceAuto` → `"auto", "", ""`
       - `ToolChoiceNone` → `"none", "", ""`
       - `ToolChoiceRequired` → `"required", "", ""`
       - `ToolChoiceNamed` → `wireNamedToolChoice{Type: "function", Function: wireNamedToolFunction{Name: tc.ToolName}}, "", ""`
       - `default` → `nil, aierr.KindValidation, fmt.Sprintf("unsupported tool_choice mode %q", tc.Mode)`。
  3. 在 `openaichat/request.go` 的 `buildWireRequest(target, req, stream, opts)`（已先运行 `req.Validate()` 拦截所有本地契约错误）中调用 `convertTools(req.Tools, opts.SupportsStrictTools)` 与 `convertToolChoice(req.ToolChoice)`，写入 `wireReq.Tools` 与 `wireReq.ToolChoice`；`Adapter` 保存完整的 `opts Options` 并传给 `newHTTPRequest` / `buildWireRequest`。

---

## 输入 → 原生请求 JSON 对照样例

### 样例 1：声明 `get_weather`（含 `required`、`enum`、`additionalProperties: false` 与 `Strict: true`）+ `AutoToolChoice()`
- **输入**：
  ```go
  strict := true
  tool, _ := chat.NewTool(
      "get_weather",
      "查询指定城市当前的天气。",
      json.RawMessage(`{"type":"object","properties":{"city":{"type":"string"},"unit":{"type":"string","enum":["celsius","fahrenheit"]}},"required":["city"],"additionalProperties":false}`),
  )
  tool.Strict = &strict
  req := chat.Request{
      Model:      "gpt-6-astra",
      Messages:   []chat.Message{userMsg},
      Tools:      []chat.Tool{tool},
      ToolChoice: chat.AutoToolChoice(),
  }
  ```
- **发出的原生 JSON 请求体（流式）**：
  ```json
  {
    "model": "gpt-6-astra",
    "messages": [{"role": "user", "content": "查询杭州现在的天气。"}],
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
              "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
            },
            "required": ["city"],
            "additionalProperties": false
          },
          "strict": true
        }
      }
    ],
    "tool_choice": "auto",
    "stream": true,
    "stream_options": {"include_usage": true}
  }
  ```

### 样例 2：“未指定 `ToolChoice`” vs “显式 `NoneToolChoice()`” vs “指定 `NamedToolChoice("get_weather")`”
- `ToolChoice: chat.ToolChoice{}`（未指定） → 请求 JSON **不含 `"tool_choice"` 字段**；
- `ToolChoice: chat.NoneToolChoice()` → 请求 JSON 包含 `"tool_choice": "none"`；
- `ToolChoice: chat.NamedToolChoice("get_weather")` → 请求 JSON 包含 `"tool_choice": {"type": "function", "function": {"name": "get_weather"}}`。

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 完成 `ai/chat/tool.go`、`ai/chat/options.go` 与 `ai/chat/request.go` | 独立验证空名、含空白/控制字符工具名、重名、非法 JSON / 非对象 Schema、错误属性类型（如 `"int"`）、矛盾 `required`、未声明工具引用、无工具时传 `ToolChoice` 均在 `Validate()` 失败 |
| 2 | 完成 `ai/api/openaichat/compat.go`、`tools.go`、`request.go`、`adapter.go` 串联 | 本地 `httptest` 捕获实际发出的 HTTP 请求 JSON：核对 `tools` 包装层、Schema 字节无损保留、四种 `ToolChoice` 形态与未指定省略、以及 `SupportsStrictTools=false` 时的 6 格矩阵行为 |

## 验收场景

1. **原生工具定义准确映射**：通过 `ai.Client` 发送带 `Tools` 的请求，服务端收到的 JSON 准确映射为 `tools[i] = {"type": "function", "function": {"name": ..., "description": ..., "parameters": ...}}`；`Tool.Strict == nil` 时不发送 `"strict"` 字段，显式设置 `Strict: true` 时正确输出 `"strict": true`（且当网关配置 `SupportsStrictTools: false` 时对 `Strict: true` 在发请求前报 `KindUnsupported`，对 `Strict: false` 省略该字段）。
2. **发请求前拦截全部非法输入（零网络请求发出）**：空工具名、含空白或控制字符的工具名、同一请求内重复工具名、空/非法 JSON、非对象或缺少 `"type": "object"` 的 Schema、形态错误的 `properties`/`required`/`additionalProperties`/`enum`、属性类型笔误（如 `"int"`/`"bool"`）、`additionalProperties: false` 下不存在于 `properties` 的 `required`、无工具却设置 `ToolChoice`、以及 `NamedToolChoice` 指定不存在的工具名，均在本地发请求前失败（HTTP 服务端收到请求数为 `0`）。
3. **未指定 `ToolChoice` 与显式模式严格区分**：未指定时线上 JSON 不含 `"tool_choice"`；显式 `none`、`auto`、`required` 与 `NamedToolChoice("get_weather")` 分别准确编码为对应字符串或 `{"type":"function","function":{"name":"get_weather"}}`。
4. **Schema 约束完整无损保留**：调用方 Schema 中的 `required`、`enum`、`additionalProperties`、嵌套属性说明及大整数边界在发出的 JSON 中原样保留，不被删除或篡改，且外部修改原字节切片或 `*bool` 指针不影响已构造/转换的数据。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T14 | 在 `ai/chat` 与 `openaichat` 表达模型返回的 `ToolCall` 与调用方回传的 `ToolResult` 两轮完整历史（在 `messages.go` 与流式响应汇总中打通工具消息闭环） |
| T15 | 在 `chat.Event` 与 `openaichat/stream.go` 放开并实现流式多路交错 `delta.tool_calls` 参数拼接与截断判定 |
| T17 | 在 `agent` 运行时执行工具前，校验模型实际生成的参数 JSON 是否符合 `Tool.Parameters` 声明的 Schema |

## 理解核对（完成后审阅时交流）

1. 为什么 `chat.Tool.Parameters` 选用 `json.RawMessage` 而不是 `map[string]any` 或自定义 Go Schema 结构体？如果用 `map[string]any` 重新序列化会带来哪两个隐患？
2. 为什么当调用方没有设置 `Tool.Strict`（即为 `nil`）时，不能像 Pi 那样默认在请求 JSON 里塞入 `"strict": false`？如果目标网关明确声明 `SupportsStrictTools = false` 而调用方传了 `Strict = true`，为什么必须报错而不是悄悄去掉 `strict` 继续发请求？
3. 在 `chat.Request` 中，“`ToolChoice` 为零值（未指定）”和“`ToolChoice` 为 `NoneToolChoice()`”在线上协议语义上有什么本质区别？
4. 本卡的 `validateToolParametersSchema` 与后续 T17 的 Schema 校验各自负责检查什么对象？为什么要在发请求前先做一层基础 Schema 结构检查？

完成标准是 `ai/chat`、`ai/api/openaichat` 与 `ai` 端到端通过上述全部验收场景（含 `-race` 检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `3bef208`（`feat(chat,openaichat): 实现公共工具声明、选择策略与原生请求映射（T13）`）。
- **涉及文件**：`ai/chat/tool.go`、`ai/chat/options.go`、`ai/chat/request.go`、`ai/api/openaichat/compat.go`、`ai/api/openaichat/tools.go`、`ai/api/openaichat/request.go`、`ai/api/openaichat/adapter.go`（同步更新 `README.md` 与 `AGENTS.md`）。
- **验证证据**：
  1. 使用外部测试包 `package chat_test` 与 `package openaichat_test` 运行 `go test -race -coverprofile=... ./...`：`ai/chat/options.go` 全部 6 个导出函数/方法、`NewTool`、`(*Tool).Validate`、`validateToolName`、`isValidJSONSchemaPrimitiveType`、`cloneBoolPtr`、`cloneOptions` 语句覆盖率均为 **100.0%**，`validatePropertyTypeField` **95.8%**、`validateToolParametersSchema` **94.4%**、`convertTools` **91.7%**。
  2. 通过本地 `httptest` 捕获 `ai.Client.Chat` 发出的实际请求 JSON：验证未传工具时省略 `tools` 与 `tool_choice`；声明工具时准确映射为 `{"type":"function","function":{"name":...,"description":...,"parameters":...}}`（空描述省略 `description`）；零值 `ToolChoice{}` 省略 `tool_choice`，显式 `none` / `auto` / `required` 与 `NamedToolChoice("get_weather")` 精确编码不混淆。
  3. 验证 Schema 中的 `required`、`enum`、`additionalProperties: false`、`$defs`、`anyOf`、布尔属性 Schema 与超 `float64` 精度的 64 位整数（`9007199254740993`）原样无损透传，且外部修改切片或 `*bool` 指针不影响已构造/冻结的数据。
  4. 验证 40+ 组非法工具名（空串、首尾/内部空白、控制字符）、非法 Schema（非对象、缺少 `"type":"object"`、属性类型笔误如 `"int"`/`"bool"`、`additionalProperties: false` 下自相矛盾的 `required` 等）、重名工具、无工具携带 `ToolChoice`、引用未声明工具，以及 `SupportsStrictTools=false` 网关上请求 `Strict=true`（报 `KindUnsupported`）均在发请求前本地拦截，服务端请求计数为 `0`。按约定清理临时单测后复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：模型返回 `ToolCall` 与调用方回传 `ToolResult` 的两轮历史表达（T14）、流式 `delta.tool_calls` 事件增量与截断判定（T15）、运行时执行前参数对照 Schema 校验（T17）留待后续任务；理解核对问题保留待完成。下一项开发任务为 **[T14：完整表达一次工具调用及其结果历史](T14-tool-history.md)**。
