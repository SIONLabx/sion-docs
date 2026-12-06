<!-- T06：指导手写 OpenAI Chat Completions 文本请求转换与 HTTP 请求构造，逐一说明每个文件、结构体字段与函数的作用和实现步骤，不生成 Go 实现。 -->

# T06：把统一文本请求转换为原生请求

状态：功能实现与本地请求构造验收已完成，理解核对待完成。更新于 2026-12-06。实现提交并推送为 `bdc8769`，临时单测按用户要求在验证通过后删除。前置任务：[T03：请求与完整结果](T03-request-response.md)、[T04：解析调用目标](T04-provider-target.md)、[E01：统一错误契约](E01-unified-errors.md)、[T05：定义协议接口、HTTP 注入点与错误](T05-protocol-http.md)（已在 `04ddcb1` 完成）。所属阶段：[第一条文本调用，T01—T09](01-first-chat.md)。

本卡在 `ai/api/openaichat` 包内实现“从 SDK 统一请求到 OpenAI Chat Completions 原生 `*http.Request`”的完整转换逻辑。本卡不发起网络请求，不解析响应（留给 T07），也不组装 `Adapter.Stream` 的调用生命周期（留给 T08）。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

调用方构造的是跨协议统一的 `chat.Request` 和由 `provider.Resolve` 得到的 `provider.Target`。但上游 HTTP 接口并不认识 SDK 的内部结构——不同协议的线上 JSON 差异很大（例如 OpenAI Chat Completions 用 `messages`，OpenAI Responses 用 `input` + `instructions`，Anthropic Messages 把 `system` 放在顶层且必填 `max_tokens`）。

因此，`openaichat` 必须在包内完成一层明确的协议翻译：
1. 拦截不合法、不一致或当前阶段尚未支持的数据（如 `Target` 协议不匹配、`Target.Model != req.Model`、`RoleTool` 消息），用统一的 `*aierr.Error` 返回准确分类。
2. 将 `[]chat.Message` 按顺序翻译为 Chat Completions 的 `messages` JSON 结构，保留原始模型 ID 与文本中的空白、换行。
3. 组装顶层 JSON 请求体并构造绑定了 `context.Context`、目标 `Endpoint` 与隔离 `Headers` 的 `*http.Request`，供后续 T08 直接交给 `api.HTTPDoer.Do` 发送。

---

## 先看全局：两个文件与 6 个函数的调用关系

在动手写之前，先看清楚本卡所有结构体与函数是怎么串起来的（后续 T08 只调用最外层的 `newHTTPRequest`）：

```text
request.go: newHTTPRequest(ctx, target, req, stream) -> (*http.Request, error)
  │
  ├── 1. 检查 ctx != nil
  ├── 2. 调用 buildWireRequest(target, req, stream) -> (wireRequest, error)
  │        │
  │        ├── 校验 target（Operation / Protocol / Endpoint）
  │        ├── 校验 req.Validate() 与 target.Model == req.Model
  │        └── 调用 messages.go: convertMessages(req.Messages) -> ([]wireMessage, aierr.Kind, string)
  │                 │
  │                 ├── 对每条消息调用 mapRole(msg.Role)        -> 转成 "system" / "user" / "assistant"
  │                 └── 对每条消息调用 convertContent(msg.Content) -> 单块转 string，多块转 []wireContentPart
  │
  ├── 3. json.Marshal(wireRequest) 得到请求体字节
  ├── 4. http.NewRequestWithContext 构造 POST 请求
  ├── 5. 克隆 target.Headers 并设置 Content-Type: application/json
  └── （任一步出错时，调用 requestError 统一包装成 *aierr.Error）
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

确定 Go 的文件拆分、类型与函数形状前，对照两份参考源码的真实做法：

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **公共契约与协议报文分层**：公共消息类型定义在 `references/pi/packages/ai/src/types.ts`；OpenAI Chat Completions 的原生参数拼装全部关在具体协议模块 `references/pi/packages/ai/src/api/openai-completions.ts` 里，绝不把某一家协议的 wire 结构写回公共类型文件。
- **函数职责拆分**：
  - `convertMessages`（`openai-completions.ts:1178-1360`）：专门负责把统一消息列表翻译成 `ChatCompletionMessageParam[]`。其中 `instructionRole` 默认使用 `"system"`，仅当推理模型且显式支持 `supportsDeveloperRole` 时才切 `"developer"`（1220 行）；`user` 单字符串发字符串，多块发 `[{ type: "text", text }]` 数组（1250-1279 行）。
  - `buildParams`（`openai-completions.ts:785-855`）：调用 `convertMessages` 得到原生 `messages`，再组装顶层参数对象（`model: model.id`、`messages`、`stream` 等）。
  - 请求头与客户端构造（`createClient`，`openai-completions.ts:740-783`）：合并基础头与每次调用的自定义头，连同 `baseUrl` 一起用于发起请求。
- **Pi 源码记录的一条线上兼容经验**（`openai-completions.ts:1319-1346`）：Pi 对 `assistant` 消息即使内部有多个文本块也会 `.join("")` 拼成单字符串发送，注释说明部分第三方兼容网关（如经 NVIDIA NIM 部署的 DeepSeek V3.2）收到 `assistant` 的 `[{"type":"text","text":"..."}]` 数组时会在输出里复读 JSON 结构。

### 2. DeepSeek Harness 的设计与实现
- **文件级三段职责拆分**（`references/deepseek-harness/packages/llm/llm-deepseek/src/` 与 `llm-pi-ai/src/`）：
  - `wire-types.ts`（1-41 行）：单独定义只属于该协议线上报文的私有结构 `WireRequest`、`WireMessage`、`WireBlock`、`WireInput`，与公共包 `@deepseek-ai/dsh-llm` 的 `Message` 严格隔离。
  - `context.ts`（50-65 行 `assertSupportedHistory`）与 `serialize.ts`（11-13、57-130 行 `serialize`）：**先做前置能力断言，再做纯数据序列化**。遇到当前协议不支持的角色或非文本块时，当场抛出明确的 `UNSUPPORTED_CONTENT` 错误，绝不静默丢弃；文本内容原样传递，不在序列化层擅自 `trim`。
  - `adapter.ts`（138-150 行）：将序列化后的 JSON 请求体与 `'POST'`、`signal`、`'content-type': 'application/json'` 及认证请求头组装成一次实际的 HTTP 请求。

### 3. sion-core 在 T06 的落地取舍
- **采纳的分层与函数边界**：
  1. 原生 `wire*` 类型只放在 `ai/api/openaichat/` 包内（且全部小写非导出），绝不放进公共的 `ai/chat/` 包。
  2. 照搬 Pi 与 Harness 的职责分离：`messages.go` 只管消息与内容块翻译（对应 Pi `convertMessages`），`request.go` 管前置校验、顶层 `wireRequest` 组装（对应 Pi `buildParams` / Harness `serialize`）与 `*http.Request` 构造（对应 Harness `adapter.ts`）。
  3. 照搬 Harness 的前置显式拦截：不支持的角色（本期 `RoleTool`）或内容块直接报 `aierr.KindUnsupported`，不静默跳过。
- **本阶段的明确差异**：
  1. T06—T08 先跑通一次完整 JSON 响应，因此 `buildWireRequest` / `newHTTPRequest` 将 `stream bool` 作为参数传入，本期传 `false`（输出 `"stream": false`，对齐 [deepseek-chat-text.json](../examples/requests/deepseek-chat-text.json)），T12 传 `true` 即可无缝切换流式。
  2. 本卡按阶段验收要求，对单块编码为 `string`、多块编码为 `[]wireContentPart` 以保留块边界；Pi 记录的“`assistant` 在特定网关退化为单字符串”以及 `developer` 角色切换，留作后续 `compat.go` 的显式兼容配置开关。

---

## 文件清单与严格边界

| 文件路径 | 包名 | 本卡要定义的全部内容 | 为什么放在这里 |
|---|---|---|---|
| [ai/api/openaichat/messages.go](../../../sion-core/ai/api/openaichat/messages.go) | `openaichat` | 结构体：`wireMessage`、`wireContentPart`<br>函数：`mapRole`、`convertContent`、`convertMessages` | 把消息翻译独立出来，后续扩展图文（T29）、工具历史（T18）、思考重放（T28）时只改消息层，不污染 HTTP 组装 |
| [ai/api/openaichat/request.go](../../../sion-core/ai/api/openaichat/request.go) | `openaichat` | 结构体：`wireRequest`<br>函数：`requestError`、`buildWireRequest`、`newHTTPRequest` | 集中管理请求级校验、顶层 JSON 参数与 `*http.Request` 头/Body 组装，离线即可完整测试 |
| [ai/api/openaichat/testdata/requests/](../../../sion-core/ai/api/openaichat/testdata/requests/README.md) | — | 测试时可按需放置预期 JSON 快照 | 保存 SDK 实际输出的原生请求快照，与知识库文档示例区分 |

依赖约束：`openaichat` 只允许导入 Go 标准库及 `ai/chat`、`ai/provider`、`ai/aierr`；不得导入 `ai` 根包或其他协议包。

---

## 第一部分：`ai/api/openaichat/messages.go` 完整定义与实现说明

### 1. 结构体与字段定义

#### （1）`wireMessage`（非导出）
表达 Chat Completions 请求体 `messages` 数组中的单条原生消息对象。

```go
type wireMessage struct {
	Role    string `json:"role"`
	Content any    `json:"content"`
}
```

| 字段 | 类型与 Tag | 目的与设计原因 |
|---|---|---|
| `Role` | `string` `` `json:"role"` `` | 发送给上游的原生角色字符串（本期为 `"system"`、`"user"`、`"assistant"`）。**为什么不用 `chat.Role`**：把 SDK 内部角色与上游协议字面量解耦，后续 `compat.go` 开启 `developer` 支持时，内部 `chat.RoleSystem` 可以映射成上游 `"developer"` 而不改动公共类型。 |
| `Content` | `any` `` `json:"content"` `` | 发送给上游的消息内容。**为什么类型是 `any`**：Chat Completions 的 `content` 字段是 JSON 多态结构——单文本块时编码为 JSON 字符串（`"你好"`），多内容块时编码为 JSON 数组（`[{"type":"text","text":"..."}]`）。代码里只允许向它赋 `string` 或 `[]wireContentPart` 两种值。 |

#### （2）`wireContentPart`（非导出）
当一条消息包含 **2 个及以上** 内容块时，表达 `content` 数组中的单个块对象。

```go
type wireContentPart struct {
	Type string `json:"type"`
	Text string `json:"text"`
}
```

| 字段 | 类型与 Tag | 目的与设计原因 |
|---|---|---|
| `Type` | `string` `` `json:"type"` `` | 上游内容块类型标识，本卡文本块固定填 `"text"`。**为什么不直接序列化 `chat.ContentBlock`**：公共 `ContentBlock` 没有协议专属 JSON tag，且未来图片块在 Chat Completions 中是嵌套对象 `image_url`，在 Anthropic 中是 `source`，必须在各自协议包内单独定义。 |
| `Text` | `string` `` `json:"text"` `` | 对应 `chat.ContentBlock.Text` 的原始文本。保留首尾空格和换行符，绝不执行 `strings.TrimSpace`。 |

---

### 2. `messages.go` 的三个函数：作用、签名与逐步实现

这里沿用你在 E01（`provider/target.go`）已经写熟的模式：**`messages.go` 里的函数不接收 `provider.Target`，遇到问题时直接返回确定的 `aierr.Kind` 和简短安全的 `reason` 字符串**，由外层 `request.go` 统一包装成带 `ProviderID`、`Model` 等上下文的 `*aierr.Error`。当没有错误时，`aierr.Kind` 和 `reason` 都返回空字符串 `""`。

#### 函数（1）：`mapRole` —— 把 SDK 角色翻译成 Chat Completions 角色

- **作用与拆分原因**：单独隔离“角色映射与角色支持边界”。未来增加 `developer` 角色兼容或接入 `RoleTool`（T18）时，只需要改这一个小函数，不用动外层循环。
- **函数签名**：
  ```go
  func mapRole(role chat.Role) (string, aierr.Kind, string)
  ```
- **输入与返回值**：
  - 输入 `role`：`chat.Message.Role`。
  - 返回第 1 项 `string`：转换后的原生角色名；失败时返回 `""`。
  - 返回第 2 项 `aierr.Kind`：成功时返回 `""`；角色当前阶段未实现时返回 `aierr.KindUnsupported`；角色本身非法时返回 `aierr.KindValidation`。
  - 返回第 3 项 `string`：成功时返回 `""`；失败时返回简短英文原因。
- **具体怎么实现**：
  用 `switch role` 分支判断：
  1. `case chat.RoleSystem`: 返回 `"system", "", ""`（本期固定映射为 `"system"`，不根据模型名猜 `"developer"`）。
  2. `case chat.RoleUser`: 返回 `"user", "", ""`。
  3. `case chat.RoleAssistant`: 返回 `"assistant", "", ""`。
  4. `case chat.RoleTool`: 工具结果消息归 T18 实现，当前明确拦截，返回 `"", aierr.KindUnsupported, "tool message role is not supported yet"`。
  5. `default`: 未知或空角色，用 `%q` 带上转义后的角色值方便排障：返回 `"", aierr.KindValidation, fmt.Sprintf("invalid message role %q", role)`。

#### 函数（2）：`convertContent` —— 把单条消息的内容块列表翻译成 `string` 或 `[]wireContentPart`

- **作用与拆分原因**：处理 Chat Completions 中 `content`“单块发字符串、多块发对象数组”的多态编码规则，并拦截非文本内容块（对齐 DeepSeek Harness `context.ts` 的块级能力检查与 Pi `openai-completions.ts:1250-1279`）。
- **函数签名**：
  ```go
  func convertContent(blocks []chat.ContentBlock) (any, aierr.Kind, string)
  ```
- **输入与返回值**：
  - 输入 `blocks`：单条消息的 `msg.Content` 切片。
  - 返回第 1 项 `any`：成功时为 `string`（单块）或 `[]wireContentPart`（多块）；失败时为 `nil`。
  - 返回第 2、3 项 `aierr.Kind, string`：成功时均为 `""`；失败时返回对应错误分类与原因。
- **具体怎么实现（按顺序 4 步）**：
  1. **防空切片**：如果 `len(blocks) == 0`，返回 `nil, aierr.KindValidation, "message content must not be empty"`。
  2. **逐块校验内容类型**：遍历 `blocks`：
     - 如果 `block.Type == ""`，说明字段未填，返回 `nil, aierr.KindValidation, "content block type is required"`；
     - 如果 `block.Type != chat.ContentText`，说明是当前阶段尚未接入的内容块类型（如未来的图片块），返回 `nil, aierr.KindUnsupported, fmt.Sprintf("content block type %q is not supported yet", block.Type)`（不要静默 `continue` 跳过！）。
  3. **单块分支（`len(blocks) == 1`）**：直接返回 `blocks[0].Text, "", ""`。注意原样返回 `Text`，不做 `strings.TrimSpace`。
  4. **多块分支（`len(blocks) > 1`）**：用 `make([]wireContentPart, len(blocks))` 分配切片，按原下标 `i` 依次填入 `wireContentPart{Type: "text", Text: block.Text}`，最后返回 `parts, "", ""`。两块之间绝不合并成一个字符串，从而完整保留块边界、空格和换行。

#### 函数（3）：`convertMessages` —— 按顺序转换整组对话历史

- **作用与拆分原因**：对应 Pi `openai-completions.ts:1178` 的 `convertMessages`。它负责把整个 `req.Messages` 历史切片按顺序转换为 `[]wireMessage`，供 `request.go` 的 `buildWireRequest` 直接放入顶层请求体。
- **函数签名**：
  ```go
  func convertMessages(msgs []chat.Message) ([]wireMessage, aierr.Kind, string)
  ```
- **输入与返回值**：
  - 输入 `msgs`：`req.Messages` 消息切片。
  - 返回第 1 项 `[]wireMessage`：成功时返回与 `msgs` 等长、同序的原生消息切片；失败时返回 `nil`。
  - 返回第 2、3 项 `aierr.Kind, string`：成功时均为 `""`；遇到第一处失败时立即返回内层的 `kind` 与 `reason`。
- **具体怎么实现（按顺序 3 步）**：
  1. 如果 `len(msgs) == 0`，返回 `nil, aierr.KindValidation, "messages are required"`（兜底防御）。
  2. 预分配结果切片：`out := make([]wireMessage, 0, len(msgs))`。
  3. 按顺序遍历每一条 `msg`（不重排顺序，也不合并相邻同角色消息）：
     - 先调 `role, kind, reason := mapRole(msg.Role)`；若 `kind != ""`，直接 `return nil, kind, reason`。
     - 再调 `content, kind, reason := convertContent(msg.Content)`；若 `kind != ""`，直接 `return nil, kind, reason`。
     - 追加 `out = append(out, wireMessage{Role: role, Content: content})`。
  4. 循环结束后返回 `out, "", ""`。

---

## 第二部分：`ai/api/openaichat/request.go` 完整定义与实现说明

### 1. 结构体与字段定义

#### `wireRequest`（非导出）
表达发送给 Chat Completions 端点的完整顶层 JSON 请求体（对照 Pi `buildParams` 的 `params` 与 [deepseek-chat-text.json](../examples/requests/deepseek-chat-text.json)）。

```go
type wireRequest struct {
	Model    string        `json:"model"`
	Messages []wireMessage `json:"messages"`
	Stream   bool          `json:"stream"`
}
```

| 字段 | 类型与 Tag | 目的与设计原因 |
|---|---|---|
| `Model` | `string` `` `json:"model"` `` | 本次请求的模型标识，原样取自 `req.Model`（如 `"deepseek-flash"` 或 `"deepseek/deepseek-v4-pro"`），不做前缀截断。 |
| `Messages` | `[]wireMessage` `` `json:"messages"` `` | 由 `convertMessages` 生成的原生消息数组。 |
| `Stream` | `bool` `` `json:"stream"` `` | 控制上游返回单个 JSON 响应（`false`）还是 SSE 流（`true`）。**为什么不加 `omitempty`**：Go 中 `bool` 零值为 `false`，加 `omitempty` 会导致 `false` 时字段被省略；不加 `omitempty` 才能显式输出 `"stream": false`（与 `deepseek-chat-text.json` 一致），且到 T12 传 `true` 时直接输出 `"stream": true`。本阶段不声明 `tools`、`tool_choice`、`stream_options` 等无关字段，保证 JSON 纯净。 |

---

### 2. `request.go` 的三个函数：作用、签名与逐步实现

#### 函数（1）：`requestError` —— 包内统一构造 `*aierr.Error`

- **作用与拆分原因**：`buildWireRequest` 和 `newHTTPRequest` 有多处校验失败分支，每处都要附带 `ProviderID`、`Model`、`Operation`、`Op` 等上下文。抽出这个小辅助函数后，每个分支只需一行返回，既干净又不会漏填元信息。
- **函数签名**：
  ```go
  func requestError(kind aierr.Kind, op string, target provider.Target, model, message string, err error) error
  ```
- **具体怎么实现**：
  1. 若传入的 `model == ""`，退回使用 `model = target.Model`（保证 `req.Model` 为空时如果 `target.Model` 有值也能记录）。
  2. 返回 `&aierr.Error{Kind: kind, Op: op, ProviderID: target.ProviderID, Model: model, Operation: string(target.Operation), Message: message, Err: err}`。
  - **安全约束**：`message` 只传 SDK 自己写的简短固定说明（如 `"target model does not match request model"`），绝不把提示词正文、`target.Headers` 或密钥拼进去。

#### 函数（2）：`buildWireRequest` —— 校验业务约束并组装 `wireRequest`

- **作用与拆分原因**：对应 Pi `openai-completions.ts:785` 的 `buildParams` 与 DeepSeek Harness `serialize.ts:57` 的 `serialize`。它只做纯内存的数据校验与协议结构组装，不依赖 `net/http`；这样在单测或问题排查时，不需要拆解 HTTP 流就能直接检查构造出的 `wireRequest` 对象。
- **函数签名**：
  ```go
  func buildWireRequest(target provider.Target, req chat.Request, stream bool) (wireRequest, error)
  ```
- **输入与返回值**：
  - `target`：T04 `provider.Resolve` 生成的调用目标；
  - `req`：T03 的统一请求；
  - `stream`：顶层 `"stream"` 布尔值（T06—T08 调用时传 `false`，T12 调用时传 `true`）；
  - 返回 `(wireRequest, error)`：成功返回填好的 `wireRequest` 和 `nil`；失败返回 `wireRequest{}` 和由 `requestError` 生成的 `*aierr.Error`（`op` 固定传 `"openaichat.buildWireRequest"`）。
- **具体怎么实现（按顺序 6 步）**：
  1. **校验操作**：若 `target.Operation != provider.OperationChat`，返回 `requestError(aierr.KindValidation, op, target, req.Model, "target operation must be chat", nil)`。
  2. **校验协议**：若 `target.Protocol != provider.ProtocolOpenAIChat`，返回 `requestError(aierr.KindValidation, op, target, req.Model, "target protocol must be openai-chat", nil)`。
  3. **校验地址非空**：若 `strings.TrimSpace(target.Endpoint) == ""`，返回 `requestError(aierr.KindValidation, op, target, req.Model, "target endpoint is required", nil)`。
  4. **校验统一请求结构**：调用 `if err := req.Validate(); err != nil`；失败时需要先看一个细节——如果 `req.Messages` 里含有 `RoleTool` 或未来不支持的 `ContentType` 怎么办？
     - 注意检查现有 `chat.Message.Validate()`：`RoleSet` 里包含 `RoleTool = true`，所以合法非空的 `RoleTool` 消息是能通过 `req.Validate()` 的，随后会在第 6 步 `convertMessages` 被准确识别为 `aierr.KindUnsupported`！
     - 而对于模型为空、消息为空、空消息等结构错误，`req.Validate()` 返回非 nil，此时返回 `requestError(aierr.KindValidation, op, target, req.Model, "invalid chat request", err)`，把 `err` 放进 `Err` 保留原因链。
  5. **校验模型一致性**：若 `target.Model != req.Model`，返回 `requestError(aierr.KindValidation, op, target, req.Model, "target model does not match request model", nil)`（防止用模型 A 去 `Resolve` 路由，请求体里却发了模型 B）。
  6. **转换消息并组装返回**：
     - 调用 `msgs, kind, reason := convertMessages(req.Messages)`；
     - 若 `kind != ""`，返回 `requestError(kind, op, target, req.Model, reason, nil)`（这里会把 `mapRole`/`convertContent` 给出的 `KindUnsupported` 或 `KindValidation` 准确透传出去）；
     - 全部通过，返回 `wireRequest{Model: req.Model, Messages: msgs, Stream: stream}, nil`。

#### 函数（3）：`newHTTPRequest` —— 序列化 JSON 并构造可发送的 `*http.Request`

- **作用与拆分原因**：对应 DeepSeek Harness `adapter.ts:138-150` 组装 HTTP 请求的步骤，是 T06 对包内后续任务（T08 `Adapter.Stream`）暴露的唯一请求构造入口。它把 `wireRequest` 序列化成 JSON 字节流，绑定 `ctx`、目标 `Endpoint` 和深拷贝隔离后的请求头。
- **函数签名**：
  ```go
  func newHTTPRequest(ctx context.Context, target provider.Target, req chat.Request, stream bool) (*http.Request, error)
  ```
- **具体怎么实现（按顺序 6 步，`op` 为 `"openaichat.newHTTPRequest"`）**：
  1. **检查 `ctx`**：若 `ctx == nil`，返回 `nil, requestError(aierr.KindValidation, op, target, req.Model, "context must not be nil", nil)`。
  2. **生成 `wireRequest`**：调用 `payload, err := buildWireRequest(target, req, stream)`；若 `err != nil`，直接 `return nil, err`（`buildWireRequest` 已经包装好了 `*aierr.Error`，不要再套第二层）。
  3. **JSON 序列化**：调用 `body, err := json.Marshal(payload)`；若 `err != nil`，返回 `nil, requestError(aierr.KindValidation, op, target, req.Model, "failed to encode request body", err)`。
  4. **创建 `*http.Request`**：调用 `httpReq, err := http.NewRequestWithContext(ctx, http.MethodPost, target.Endpoint, bytes.NewReader(body))`；若 `err != nil`（例如手工传入了非法 URL），返回 `nil, requestError(aierr.KindValidation, op, target, req.Model, "invalid target endpoint", err)`（`Message` 用固定安全短语，不把原始 URL 拼进摘要）。
  5. **克隆请求头并设置 `Content-Type`**：
     - 若 `target.Headers != nil`，执行 `httpReq.Header = target.Headers.Clone()`（必须用 `Clone()` 深拷贝，否则下一行 `Set("Content-Type", ...)` 或外部修改 `httpReq.Header` 会直接污染复用的 `target.Headers`）；
     - 执行 `httpReq.Header.Set("Content-Type", "application/json")`（保留 `Authorization` 等全部已有请求头，同时声明 JSON 请求体；绝不读取环境变量补齐凭证）。
  6. 返回 `httpReq, nil`。

---

## 一个完整的输入与输出样例

假设已通过 `provider.Resolve` 得到如下 `Target`，并构造如下 `Request`：

- **`target`**：
  - `ProviderID`: `"codingplan"`
  - `Model`: `"deepseek/deepseek-v4-pro"`
  - `Operation`: `provider.OperationChat`
  - `Protocol`: `provider.ProtocolOpenAIChat`
  - `Endpoint`: `"http://127.0.0.1:8080/v1/chat/completions"`
  - `Headers`: `{"Authorization": ["Bearer test-token"], "X-Client": ["sion-demo"]}`
- **`req`**：
  - `Model`: `"deepseek/deepseek-v4-pro"`
  - `Messages`:
    1. `RoleSystem`，1 个文本块：`"请用简短的中文回答。"`
    2. `RoleUser`，2 个文本块：`"第一行\n"`、`"  第二行  "`

调用 `newHTTPRequest(ctx, target, req, false)` 后，应得到的 `*http.Request` 为：
- **Method**：`"POST"`
- **URL**：`"http://127.0.0.1:8080/v1/chat/completions"`（`/v1` 前缀完整保留）
- **Header**：
  - `Authorization`: `"Bearer test-token"`
  - `X-Client`: `"sion-demo"`
  - `Content-Type`: `"application/json"`
- **Body 解析后的等价 JSON**：
```json
{
  "model": "deepseek/deepseek-v4-pro",
  "messages": [
    {
      "role": "system",
      "content": "请用简短的中文回答。"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "第一行\n"
        },
        {
          "type": "text",
          "text": "  第二行  "
        }
      ]
    }
  ],
  "stream": false
}
```

---

## 怎样分两步手写完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 在 `ai/api/openaichat/messages.go` 补齐 `mapRole`、`convertContent`、`convertMessages` | 单块得到 `string`，双块得到 `[]wireContentPart` 且空格/换行原样保留；`RoleSystem` 映射为 `"system"`；`RoleTool` 返回 `aierr.KindUnsupported` |
| 2 | 在 `ai/api/openaichat/request.go` 补齐 `requestError`、`buildWireRequest`、`newHTTPRequest` | `ctx == nil`、`req.Validate()` 失败、`target.Model != req.Model`、非 `openai-chat` 协议均返回 `KindValidation`；成功时生成 `POST` 请求、`Headers` 深拷贝隔离、JSON 可被标准库严格反序列化 |

## 验收场景

1. **多角色与顺序**：`System` → `User` → `Assistant` → `User` 转换后顺序与角色一致，`system` 未被改为 `developer`。
2. **单块与多块编码**：单块文本编码为 JSON 字符串；两个文本块编码为长度为 2 的对象数组，首尾空白与换行不变，两块未被偷偷合并。
3. **模型标识与纯净字段**：带斜杠的 `"deepseek/deepseek-v4-pro"` 原样出现在 `"model"`；JSON 顶层只有 `model`、`messages`、`stream`（为 `false`），没有多余的 `tools`、推理或 `stream_options` 字段。
4. **地址与请求头隔离**：`Endpoint` 保留 `BaseURL` 的 `/v1` 等 API 前缀；`Authorization` 与 `Content-Type: application/json` 正确存在；修改返回的 `httpReq.Header` 不会改变原 `target.Headers`。
5. **前置拒绝与安全错误**：非法输入或模型不一致返回 `aierr.KindValidation`；`RoleTool` 或非文本块返回 `aierr.KindUnsupported`；无任何网络请求发生，且 `err.Error()` 不包含提示词正文与凭证。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T07 | 在 `openaichat/response.go` 解析 2xx JSON 响应体与非 2xx 错误响应，还原 `chat.Response`、`usage.Usage` 与上游错误元信息 |
| T08 | 在 `openaichat/adapter.go` 实现 `api.Chat`（`Stream` 方法），调用本卡的 `newHTTPRequest(..., false)` 发送请求、调用 T07 解析结果并管理 `Body` 关闭 |
| T12 | 调用同一个 `newHTTPRequest(..., true)` 发起流式请求，解析 SSE 增量事件流 |
| T18 / T31+ | 在 `tools.go` / `messages.go` 增加工具声明与 `RoleTool` 历史；在 `compat.go` 增加显式的 `developer` 角色与兼容网关开关 |

## 理解核对（手写完成后审阅时交流）

1. 为什么 `wireRequest`、`wireMessage`、`wireContentPart` 必须放在 `ai/api/openaichat` 且首字母小写，而不能放在 `ai/chat`？
2. 为什么 `wireMessage.Content` 用 `any`，而 `wireRequest.Stream` 用不带 `omitempty` 的 `bool`？
3. 为什么要强制校验 `target.Model == req.Model`？什么情况下这两者可能出现不一致？
4. 为什么设置 `httpReq.Header` 前要先 `target.Headers.Clone()`？如果不 `Clone` 会发生什么？
5. 在本卡中，哪些情况返回 `aierr.KindValidation`，哪些情况返回 `aierr.KindUnsupported`？为什么不能混成同一种？

完成标准是你手写的 `openaichat/messages.go` 与 `openaichat/request.go` 通过上述验收场景。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `bdc8769`（`feat(openaichat): 实现统一文本请求到 Chat Completions 原生 HTTP 请求的转换`）。
- **涉及文件**：`ai/api/openaichat/messages.go`、`ai/api/openaichat/request.go`。
- **验证证据**：
  1. 执行 `go test -v -cover ./ai/api/openaichat && go test ./...`，`ai/api/openaichat` 语句覆盖率 **96.9%**。
  2. 验证 `System` → `User`（多块）→ `Assistant` → `User`（含空块的多块）顺序与角色映射正确（`system` 未被改为 `developer`），单块编码为 `string`，双块编码为长度为 2 的 `[{"type":"text","text":...}]` 数组且空白与换行原样保留。
  3. 验证带斜杠模型 ID `"deepseek/deepseek-v4-pro"` 原样保留，顶层仅有 `model`、`messages`、`stream` 三个键，且 `stream: false` 与 `stream: true` 均准确输出。
  4. 串联 `provider.Resolve` 验证 `/v1` API 前缀保留、不读取 `OPENAI_API_KEY` / `DEEPSEEK_API_KEY` 环境变量、以及修改返回的 `httpReq.Header` 底层切片不污染原 `target.Headers`。
  5. 验证 `ctx == nil`、错误 `Operation` / `Protocol`、空白或相对 `Endpoint`、`req.Validate()` 失败、`target.Model != req.Model` 返回 `aierr.KindValidation`，`RoleTool` 与非 `ContentText` 块返回 `aierr.KindUnsupported`（附带消息与块下标），默认 `Error()` 摘要不泄露密钥与提示词正文。
  6. 按用户要求删除临时单测 `ai/api/openaichat/request_test.go` 后，复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：本卡未发起网络请求、未解析响应（T07）、未接入 `Adapter.Stream` 生命周期（T08）；理解核对问题保留待完成。下一项开发任务为 **T07：还原完整回答、usage 与错误**。
