<!-- T17：指导手写可执行工具注册、google/jsonschema-go 编译校验、单次工具执行器与 Agent 声明派生（go.mod、agent/tool.go、agent/executor.go、agent/agent.go、agent/state.go），逐一说明结构体字段、Schema 失败闭合规则与函数步骤，不生成 Go 实现。 -->

# T17：注册工具，并在执行前验证参数

状态：功能验证已完成（`579a6c2`），理解核对待完成。更新于 2026-12-06。前置任务：[T13：向模型声明一个工具](T13-declare-tool.md)（`3bef208`）、[T15：拼接工具参数流，区分完整与截断](T15-stream-tool-arguments.md)（`c6e5392`）、[T16：先做一个只调用一次模型的 Agent](T16-single-turn-agent.md)（`3e0d654`）。所属阶段：[第三阶段：逐步实现 Agent Runtime，T16—T22](03-agent-runtime.md)。

在 [T16](T16-single-turn-agent.md) 中，`agent.Agent` 已经具备单轮调用、预算校验、取消传播与 `StopReason` 判定；同时 [T13](T13-declare-tool.md)—[T15](T15-stream-tool-arguments.md) 已完成 `chat.Tool` 声明与 `chat.ToolCall` 完整性契约。本卡将“模型可见的 JSON 声明（`chat.Tool`）”与“应用提供的本地业务函数（`ToolHandler`）”组合为 `agent.Tool`，引入经过核对的 **`github.com/google/jsonschema-go v0.4.3`** 完成注册期 Schema 编译与执行前实参严格校验，并让 `Agent` 从已注册工具派生唯一工具声明列表。本卡只单独验证工具索引与单次执行器，**暂不开启自动续调模型循环（归属 T18）**。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

围绕可执行工具注册与执行前安全校验，必须解决五个核心问题：

1. **模型可见声明与本地业务实现必须解耦，且来源唯一**：
   - 模型只能看到 `chat.Tool`（`Name`、`Description`、`Parameters`、`Strict`），绝不能看到 Go 函数指针或内部业务元数据；反过来，只有 `chat.Tool` 声明而没有绑定 `Handler` 的工具，Runtime 绝不能假定它可执行。
   - 因此 `Config.Tools []agent.Tool` 是 `Agent` 请求中工具声明的**唯一来源**：`RunInput.Request.Tools` 继续强制要求为空；Runtime 在发请求时用已注册工具的 `Declaration` 生成 `chat.Request.Tools`，在执行时用同一份预编译 Schema 校验实参。
2. **JSON Schema 编译与实参校验选型及“失败闭合（fail-closed）”边界**：
   - 已核对选定 **`github.com/google/jsonschema-go v0.4.3`**（Google Go 团队维护、官方 MCP Go SDK 配套库，MIT 协议，主包仅依赖 Go 标准库，支持 Draft 2020-12 与 Draft-07，底层使用 `math/big.Rat` 精确比较 `json.Number`）。
   - **源码实测发现的关键防坑点**：`google/jsonschema-go` 的 `Schema.UnmarshalJSON` 默认将未识别的 JSON 键存入 `Schema.Extra`，且对 `format` / `contentEncoding` / `contentMediaType` / `contentSchema` 只记录不校验，`$schema` 版本字符串默认推迟到 `Validate` 时检查。为满足“**无法支持的 Schema 不能悄悄当作已验证**”，本卡在注册编译阶段遍历整棵 `*jsonschema.Schema` 语法树：凡出现不支持的 `$schema` 版本、非空 `Extra`（未知或拼写错误的关键词）、或上述不执行校验的注解型约束关键词，均在注册阶段直接报错拒绝！
3. **严格保持 JSON 类型、大整数精度与缺失/零值语义（禁止静默类型转换）**：
   - 校验前先检查 `ToolCall.Complete` 与 `ToolCall.Validate()`（拦截 T15 标记的半截断流、`length` 截断或语法损坏参数）。
   - 使用 `json.NewDecoder` + `dec.UseNumber()` 将 `ToolCall.Arguments` 解码为 `map[string]any` 送入 `resolved.Validate(instance)`：既保留超过 `float64` 53 位精度的大整数（如 `9007199254740993`），又严格区分字符串 `"42"` 与整数 `42`、布尔 `true` 与字符串 `"true"`、`null`、零值 `""`/`0` 与字段未设置（缺失），**绝不做静默类型转换**。
4. **失败可定位到具体工具名与字段路径，且 `Handler` 调用次数严格为 `0`**：
   - 当工具不存在、JSON 不完整、字段类型不匹配、缺少 `required` 必填项、或违反 `additionalProperties: false` / `enum` / 数值边界时，在调用 `Handler` 之前直接拦截，错误信息同时包含工具名与失败字段路径（如 `/properties/city` 或缺失字段名）。
5. **模型可见内容 `Content` 与调用方私有详情 `Details` 严格分流**：
   - 工具结果 `agent.ToolResult` 同时承载发回给模型的 `Content []chat.ContentBlock`、`IsError bool` 以及仅供应用日志/UI 使用的结构化 `Details any`。转换为 `chat.Message`（`RoleTool`）时，只写入 `ToolCallID`、`Content` 与 `IsError`，**`Details` 绝不序列化进发往模型的历史消息**。

---

## 先看全局：工具注册编译与单次执行校验链路

```text
注册阶段：NewExecutor(tools) / agent.New(Config{Caller, Tools})
  └── 逐项校验 tools[i]：
        ├── 1. Declaration.Validate()（非空合法名称、顶层 type=="object" 等 T13 基础契约）
        ├── 2. 唯一性检查：拦截重复工具名（定位到 tools[i].declaration.name）
        ├── 3. Handler 非 nil 检查（定位到 tools[i].handler）
        └── 4. compileToolSchema(Declaration.Parameters)
              ├── json.Unmarshal -> jsonschema.Schema
              ├── 遍历整棵 Schema 树执行 fail-closed 检查：
              │     ├── 拦截不支持的 $schema 方言 URI
              │     ├── 拦截非空 Extra（未知/拼写错误关键词）
              │     └── 拦截库不实际执行的 format / contentEncoding / contentMediaType / contentSchema
              └── schema.Resolve(&ResolveOptions{ValidateDefaults: true})（预编译正则、本地 $ref，拦截外部远程 $ref）
                    │
                    ▼
          冻结 compiledTool{declaration, handler, resolved}（深拷贝 Parameters 切片）
            ├── Declarations() ──► 供 Agent.Run 注入发给模型的 chat.Request.Tools（不含 Handler）
            └── Execute(ctx, call) ──► 单次工具调用前校验与执行：
                  ├── 1. ctx.Err() 非 nil ──► 直接返回取消/超时错误（Handler 调用 0 次）
                  ├── 2. Lookup(call.Name) 未命中 ──► 返回未执行错误结果（IsError=true, Executed=false）
                  ├── 3. !call.Complete || call.Validate() != nil ──► 返回未执行错误结果（指出不完整/损坏参数）
                  ├── 4. UseNumber() 解码 + resolved.Validate(instance) 失败 ──► 返回未执行错误结果（含工具名与字段路径）
                  └── 5. 校验全部通过 ──► 调用 tool.Handler(ctx, call.ID, bytes.Clone(call.Arguments))
                        ├── Handler 返回 ctx 取消/超时（或 ctx.Err() != nil）──► 向上返回取消错误
                        ├── Handler 返回普通业务 error ──► 封装为 ToolResult{IsError: true, Content: [errText]}
                        └── Handler 返回正常 ToolResult ──► 校验 Content 非空合法（保留 Details 在本地 Outcome，不进 chat.Message）
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **声明与执行绑定及结果分流**（`references/pi/packages/agent/src/types.ts:424-499`、`src/agent-loop.ts:718-865, 940-954`）：
  - `AgentTool` 在模型可见的 `Tool`（`name`、`description`、`parameters`）之上附加 `execute(toolCallId, params, signal, onUpdate)`；发送给模型时经 `toToolDeclaration` 剥离执行函数。
  - `AgentToolResult` 将发给模型的 `content`、`isError` 与仅供 UI/调用方消费的 `details` 分开存储。
- **Pi 行为与 sion-core T17 的关键差异**：
  - Pi 在 `packages/ai/src/utils/validation.ts:59-130, 317-343` 中使用 `typebox/compile` 校验前会执行 `Value.Convert` 与 `coerceWithJsonSchema`，把 `"42"` 静默转成数字 `42`、把 `null` 转成 `""` 或 `0`。**sion-core 明确不采用这种隐式类型转换**，坚持严格按声明的 JSON Schema 类型原样校验，防止模型传错类型时掩盖语义歧义。

### 2. DeepSeek Harness 的设计与实现
- **白名单派生声明与失败闭合 Schema 校验**（`references/deepseek-harness/packages/core/tools/src/contracts.ts:26-70, 152-165`、`src/json-schema.ts:1-88`）：
  - `ToolDefinition` 将运行期配置与 `execute` 留在宿主侧，`schemas()` 仅白名单导出 `name`、`description`、`parameters` 给模型；`ToolResult` 将模型可见 `content`、`isError` 与宿主私有展示载荷 `meta` 分离。
  - `json-schema.ts` 对任何未纳入受支持集合的关键词一律在定义阶段报错拒绝（*"Unsupported or misplaced keywords reject rather than being accepted without enforcement"*）。sion-core 结合 `google/jsonschema-go` 的标准编译器与树级未知/未执行关键词预检，兼顾标准 Draft 2020-12 / Draft-07 覆盖度与 fail-closed 严谨性。

---

## 文件清单与职责边界

| 文件路径 | 所属包 | 本卡职责 |
|---|---|---|
| [go.mod](../../../sion-core/go.mod) / `go.sum` | 模块根 | 引入 `github.com/google/jsonschema-go v0.4.3` |
| [agent/tool.go](../../../sion-core/agent/tool.go) | `agent` | 定义 `ToolHandler`、`Tool`（组合 `chat.Tool` + `ToolHandler`）、`ToolResult`（含 `Content`、`IsError`、`Details` 及转 `chat.Message` 方法与便利构造函数） |
| [agent/executor.go](../../../sion-core/agent/executor.go) | `agent` | 定义不可变工具执行器 `Executor`、`ToolCallOutcome`、`NewExecutor`（名称/Handler 校验 + `google/jsonschema-go` 严格编译）、`Declarations`、`Lookup`、`ValidateArguments` 与 `Execute` |
| [agent/agent.go](../../../sion-core/agent/agent.go) | `agent` | 在 `Config` 增加 `Tools []Tool`，在 `New` 中调用 `NewExecutor` 预编译并冻结工具集 |
| [agent/state.go](../../../sion-core/agent/state.go) | `agent` | 在 `runState` 携带派生的只读 `[]chat.Tool` 声明切片，`nextRequest()` 自动填入 `chat.Request.Tools`（`RunInput.Request.Tools` 仍必须为空） |

---

## 第一部分：数据结构与公开契约设计

### 1. `agent/tool.go`：`Tool`、`ToolHandler` 与 `ToolResult`
```go
package agent

import (
	"context"
	"encoding/json"

	"github.com/SIONLabx/sion-core/ai/chat"
)

// ToolHandler 是调用方提供的工具业务执行函数。
// arguments 保证已通过完整性检查与注册时的 JSON Schema 校验，且为独立深拷贝字节切片。
type ToolHandler func(ctx context.Context, toolCallID string, arguments json.RawMessage) (ToolResult, error)

// Tool 将模型可见的工具声明与本地可执行函数绑定在一起。
type Tool struct {
	Declaration chat.Tool   // 模型可见的名称、描述、参数 JSON Schema 与可选 Strict 意图
	Handler     ToolHandler // 本地执行函数；绝不序列化或暴露给模型
}

// ToolResult 表示工具执行产生的结果。
type ToolResult struct {
	Content []chat.ContentBlock // 发回给模型的内容块（当前支持文本块，允许单个空字符串文本块表示无输出）
	IsError bool                // 明确标记工具执行失败；不能只在文本写“失败”却让 IsError 为 false
	Details any                 // 可选的调用方私有结构化详情（仅供日志/UI/上层读取，绝不进入模型对话历史）
}

// TextToolResult 构造一条正常（IsError=false）的单文本块工具结果。
func TextToolResult(text string) ToolResult

// ErrorToolResult 构造一条明确标记失败（IsError=true）的单文本块工具结果。
func ErrorToolResult(text string) ToolResult

// ToChatMessage 将 ToolResult 转换为关联指定 toolCallID 的 chat.Message（RoleTool），剥离 Details。
func (r ToolResult) ToChatMessage(toolCallID string) (chat.Message, error)
```

### 2. `agent/executor.go`：可独立测试的 `Executor` 与 `ToolCallOutcome`
```go
// ToolCallOutcome 记录单次工具调用经查找、参数校验与（若通过）Handler 执行后的完整产物。
type ToolCallOutcome struct {
	ToolCallID string       // 关联的模型 ToolCall.ID
	ToolName   string       // 目标工具名称
	Result     ToolResult   // 工具输出或校验/查找失败生成的错误结果（IsError=true）
	Message    chat.Message // 已转换好可直接追加进对话历史的 RoleTool 消息（不含 Details）
	Executed   bool         // 是否真正调用了业务 Handler（未知工具或参数校验失败时为 false！）
}

// Executor 持有冻结后的有序工具声明与按名称索引的预编译 Schema 及 Handler。
// 可在单元测试或上层代码中独立构造和调用，无需依赖真实模型服务。
type Executor struct {
	// 私有只读切片与 map
}

func NewExecutor(tools []Tool) (*Executor, error)
func (e *Executor) Len() int
func (e *Executor) Declarations() []chat.Tool
func (e *Executor) Has(name string) bool
func (e *Executor) ValidateCall(call chat.ToolCall) error
func (e *Executor) Execute(ctx context.Context, call chat.ToolCall) (ToolCallOutcome, error)
```

---

## 第二部分：核心实现步骤与防坑细节

### 步骤 1：`compileToolSchema` 的注册期严格编译（`agent/executor.go`）
1. 先调用 `tool.Declaration.Validate()`（复用 T13 的工具名与顶层 `"type": "object"` 等基础结构检查）。
2. 将 `tool.Declaration.Parameters` 反序列化进 `var root jsonschema.Schema`。
3. 编写递归检查函数 `checkUnsupportedSchemaKeywords(s *jsonschema.Schema, path string) error` 遍历整棵 Schema 树的所有子 Schema 节点：
   - 检查 `s.Schema`（仅在根节点或子 `$schema` 非空时）：若不等于 `""`、`"http://json-schema.org/draft-07/schema#"`、`"https://json-schema.org/draft-07/schema#"`、`"https://json-schema.org/draft/2020-12/schema"`，立即返回错误（例如拒绝 Draft-04 URI）；
   - 检查 `len(s.Extra) > 0`：按字典序取出未知关键词键名，返回如 `unsupported or unknown JSON Schema keyword "xxx" at <path>`（这能精准揪出把 `"additionalProperties"` 拼错成 `"additional_properties"` 或使用了草案外私有扩展关键词的错误！）；
   - 检查 `s.Format != ""`、`s.ContentEncoding != ""`、`s.ContentMediaType != ""`、`s.ContentSchema != nil`：因为 `google/jsonschema-go` 文档明确说明不执行这些关键词的校验，直接返回明确错误告知该关键词不受运行时强制校验支持，严禁静默放行。
4. 调用 `resolved, err := root.Resolve(&jsonschema.ResolveOptions{ValidateDefaults: true})`：
   - 自动校验 `pattern` / `patternProperties` 正则合法性、本地 `#/$defs/...` 引用可达性、`default` 默认值与 Schema 自洽性，并自动拒绝任何未配置 Loader 的远程外部 `$ref`！
5. 若注册列表中存在任何问题（空名称、重名、`Handler == nil`、Schema 编译失败），统一汇总进 `*aierr.Error{Kind: aierr.KindValidation, Op: "agent.NewExecutor", Err: &aierr.ValidationError{Issues: ...}}`，字段路径精确到 `tools[i].declaration.name`、`tools[i].handler` 或 `tools[i].declaration.parameters`。

### 步骤 2：执行前参数校验 `ValidateCall` 与单次执行 `Execute`
1. **上下文取消优先**：`Execute(ctx, call)` 入口先检查 `ctx == nil` 与 `ctx.Err() != nil`；若已取消/超时，立即返回 `(ToolCallOutcome{}, ctx.Err())`，`Handler` 调用次数为 `0`。
2. **工具查找**：按 `call.Name` 查找已编译工具；未找到时**不报错中断整个进程**（为 T18/T19 模型自修正预留统一结构），返回 `Executed: false`、`Result: ErrorToolResult(fmt.Sprintf("unknown tool %q", call.Name))` 及对应的 `RoleTool` 消息，`err == nil`。
3. **完整性与 JSON 对象解码**：
   - 检查 `!call.Complete || call.Validate() != nil`：若不完整（如半截 JSON、`ArgumentsError != ""`），返回 `Executed: false` 与包含工具名及 `call.ArgumentsError` 的错误 `ToolResult`（`Handler` 调用次数为 `0`）。
   - 用 `dec := json.NewDecoder(bytes.NewReader(call.Arguments))` + `dec.UseNumber()` 解码为 `var instance map[string]any`（确保无尾随垃圾 token 且顶层为对象）。
4. **JSON Schema 严格校验**：
   - 调用 `compiled.resolved.Validate(instance)`；
   - 若返回非 `nil` 错误 `valErr`：`google/jsonschema-go` 的错误链已包含形如 `validating /properties/city: ...` 或 `required: missing properties: ["city"]` 的精确位置；将其包装进 `ErrorToolResult(fmt.Sprintf("invalid arguments for tool %q: %v", call.Name, valErr))`，返回 `Executed: false`（`Handler` 调用次数严格为 `0`！）。
5. **调用业务 `Handler` 并归一化结果**：
   - 传入 `bytes.Clone(call.Arguments)` 隔离切片所有权：`res, runErr := compiled.handler(ctx, call.ID, bytes.Clone(call.Arguments))`。
   - 若 `runErr != nil`：
     - 若 `errors.Is(runErr, context.Canceled)`、`errors.Is(runErr, context.DeadlineExceeded)` 或 `ctx.Err() != nil`：返回取消/超时错误（取消绝不伪装成普通工具失败结果！）；
     - 否则将普通业务错误转为 `ErrorToolResult(runErr.Error())`（若 `res.Details != nil` 可保留其 `Details`），`Executed: true`。
   - 若 `runErr == nil`：若 `len(res.Content) == 0`，默认补一个空文本块 `ContentBlock{Type: ContentText, Text: ""}`（或校验每个块合法），调用 `res.ToChatMessage(call.ID)` 生成干净的 `RoleTool` 消息（不含 `Details`），返回 `Executed: true`。

### 步骤 3：接入 `Agent` 配置与请求声明派生（`agent/agent.go`、`agent/state.go`）
- `Config` 新增 `Tools []Tool`；`agent.New(cfg)` 调用 `NewExecutor(cfg.Tools)` 校验并冻结保存 `*Executor`。
- `RunInput.Request.Tools` 与 `RunInput.Request.ToolChoice` 在 `Run` 入口继续保持拦截（非空报错，`ModelCallCount == 0`；注：`RunOptions` 后续如需暴露统一工具选择策略可按需扩展，本卡保持 `RunInput.Request.Tools` 严禁手填）。
- 当 `a.executor.Len() > 0` 时，`newRunState` / `nextRequest` 自动把 `a.executor.Declarations()` 填入发给 `ModelCaller.Chat` 的 `chat.Request.Tools`，确保发给模型的声明与 `Executor` 校验使用的 Schema 100% 同源！

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | `go get github.com/google/jsonschema-go@v0.4.3`，完成 `agent/tool.go` 与 `agent/executor.go` | 不启动任何 HTTP 或模拟模型，直接用本地函数测试 `NewExecutor`、`ValidateCall` 与 `Execute` 的注册报错、类型/必填/枚举/额外字段拦截、大整数保真与 `Details` 剥离 |
| 2 | 在 `agent/agent.go` 与 `agent/state.go` 接入 `Config.Tools` 声明派生 | 验证 `Agent.New` 拦截非法工具注册、`Agent.Run` 自动向 `ModelCaller` 注入 `Declarations()` 且继续拦截非空 `RunInput.Request.Tools` |

## 验收场景

1. **注册阶段精准拦截非法定义，且唯一工具来源受保护**：空工具名、重复工具名、缺少 `Handler`（`nil`）、非法 JSON Schema、不支持的 `$schema` 版本、未知关键词（如拼写错误的 `"additional_properties"`）或未强制执行的 `"format"` / 远程 `$ref` 在 `NewExecutor` / `agent.New` 阶段即返回带字段定位的校验错误；`RunInput.Request.Tools` 非空时不发任何模型请求（`ModelCallCount == 0`），发往模型的声明与执行前校验始终使用同一份 Schema。
2. **合法参数只触发一次 `Handler`，参数与上下文完整传递**：合法 JSON 对象参数（含 >53 位大整数与嵌套数组/对象）调用 `Execute` 时，`Handler` 恰好执行 `1` 次，收到的 `toolCallID`、完整参数字节与 `ctx` 完全一致，`Executed == true`。
3. **不完整 JSON、类型错误、缺必填项、多余字段或超界时 `Handler` 零执行且错误可定位**：半截/未完成 `ToolCall`（`Complete == false`）、把整数传成字符串 `"42"`（验证零隐式类型转换！）、缺少 `required` 字段、违反 `additionalProperties: false` 或 `enum` 时，`Handler` 调用次数严格为 `0`（`Executed == false`），返回 `IsError == true` 且错误文本明确包含工具名与失败字段路径。
4. **`Handler` 与 `Details` 绝不泄漏进模型声明或历史消息**：检查 `Executor.Declarations()` 序列化出的 JSON 与 `ToolCallOutcome.Message`（以及经 `openaichat` 编码后的请求报文），确认均不包含 `Handler` 或 `Details` 中的任何私有字段，而调用方仍可从 `Outcome.Result.Details` 读取完整结构化详情。
5. **纯本地独立可测**：`Executor` 的工具索引、Schema 编译校验与 `Handler` 调度可完全通过本地内存函数与 `-race` 并发测试独立验收，不依赖真实模型或外部服务。

## 理解核对（完成后审阅时交流）

1. 为什么在 `Agent.Run` 中要强制拒绝非空的 `RunInput.Request.Tools`，而要求所有工具统一在 `agent.Tool` 中注册后再派生出 `chat.Request.Tools`？如果允许两边各自传一份会发生什么不一致？
2. 为什么校验工具实参时不能像某些动态语言框架那样把 `"42"` 自动转换成 `42` 或把 `null` 自动转换成空串 `""`？
3. `ToolResult.Content` 和 `ToolResult.Details` 分别给谁看？为什么不能把 `Details` 直接 JSON 序列化塞进发给模型的工具结果历史里？

完成标准是 `agent` 包通过上述全部 5 项验收场景（含 `-race` 并发检查与包依赖红线检查）。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `579a6c2`（`feat(agent): 实现工具注册、Schema 校验与声明派生（T17）`）。
- **涉及文件**：`go.mod`、`go.sum`、`agent/tool.go`、`agent/executor.go`、`agent/agent.go`、`agent/state.go`（同步更新 `README.md` 与 `AGENTS.md`）。直接依赖为 `github.com/google/jsonschema-go v0.4.3`。
- **相对任务卡的实现选择**：`google/jsonschema-go v0.4.3` 的数值比较认识 `json.Number`，但类型检查会把 `json.Number`（底层是字符串类型）当成 JSON 字符串。因此实参先用 `UseNumber` 解码，再把能精确放入 `int64` / `uint64` 的整数转成对应整数，其余可解析数值转成 `float64` 后交给 `Resolved.Validate`。字符串 `"42"` 不会被转成数字。`Handler` 收到的仍是 `bytes.Clone` 后的原始参数字节，`9007199254740993` 原样保留。
- **验证证据**：
  1. 包依赖红线：`go list -deps ./agent` 只增加 `github.com/google/jsonschema-go/jsonschema`，原有依赖仍是标准库与 `ai/aierr`、`ai/chat`、`ai/usage`，没有 `ai` 入口包或任何 `ai/api/*`。
  2. 语句覆盖率与并发：验收套件下 `go test -race -cover ./agent` 整包语句覆盖率 **71.6%**。本轮聚焦 T17 路径，没有重跑 T16 的取消、截断和用量分支，所以整包数字低于 T16 当时的 98.0%。`TextToolResult`、`ErrorToolResult`、`newRunState`、`nextRequest`、`normalizeJSONNumbers`、`schemaPath`、`displaySchemaPath`、`checkSchemaChild`、`checkSchemaMap` 为 **100.0%**；`Execute` 为 **82.1%**。20 个 goroutine 并发调用同一个 `Executor` 通过 `-race`。
  3. 五项验收均通过：注册阶段拒绝空名称、重复名称、空 `Handler`、Draft-04、`$schema` 之外的未知关键词 `additional_properties`、不强制执行的 `format` 和远程 `$ref`；`RunInput.Request.Tools` 非空时不调用模型。合法参数（含超过 2^53 的整数和嵌套对象）只调用一次 `Handler`，调用 ID、原始参数字节和 context 一致。半截参数、字符串 `"42"`、缺 `city`、多余字段和非法 enum 时 `Handler` 调用次数为 0，错误结果带工具名和字段位置。`Details` 不出现在 `chat.Message` 或经 `openaichat.Adapter` 发出的请求体里。模型返回工具调用时 `Agent.Run` 仍是 `StopReasonToolCallsPending`，不执行工具。按约定清理临时单测后，`gofmt -l agent`、`go vet ./...` 与 `go test ./...` 通过。
- **后续衔接**：进入 [T18：完成顺序的模型 → 工具 → 模型循环](03-agent-runtime.md#t18完成顺序的模型--工具--模型循环)；理解核对问题保留待完成。
