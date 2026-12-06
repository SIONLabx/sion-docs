<!-- T09：指导手写 ai.Client 配置校验、内置与自定义协议装配及统一对话调用入口，逐一说明 ai/ 下各文件职责、结构体字段原因与方法步骤，不生成 Go 实现。 -->

# T09：通过 `ai.Client` 完成统一调用（第一阶段收官卡）

状态：功能验证已完成（`64787dd`），理解核对待完成。更新于 2026-12-06。前置任务：[T04：解析调用目标](T04-provider-target.md)（`7b8b0f5`）、[E01：统一错误契约](E01-unified-errors.md)（`66d87ec`）、[T05：协议接口与 HTTP 契约](T05-protocol-http.md)（`04ddcb1`）、[T08：adapter 完成一次 HTTP 调用](T08-openai-chat-adapter.md)（`b62ac32`）。所属阶段：[第一条文本调用，T01—T09](01-first-chat.md)。

本卡是**第一阶段（T01—T09）的收官里程碑**。前面八张卡已经分别把公共消息（T01）、用量（T02）、请求/响应（T03）、入口路由解析（T04）、统一错误（E01）、流优先协议契约（T05）以及 Chat Completions 适配器（T06—T08）逐块搭好；本卡在顶层 `ai` 包（`config.go`、`builtins.go`、`client.go`、`chat.go`）提供面向业务调用方的统一门面 `ai.Client`，把“选入口 → 解析 `Target` → 按 `Protocol` 分派 `api.Chat` → 拿完整响应或流”串成一条干净的一次请求调用链。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

如果没有顶层 `ai.Client`，每个业务方都要自己保管 `provider.Provider`、每次调用手动执行 `provider.Resolve`、手动创建并维护 `openaichat.Adapter`、再自己调 `api.Complete`。`ai.Client` 要解决四件事：

1. **构造期一次性校验与深拷贝冻结**：在 `NewClient(cfg)` 时检查入口列表非空、入口 ID 不重复、各入口地址/路由/请求头/认证合法、`DefaultProvider` 指向已存在的入口、注入的自定义 adapter 非空，并把切片、指针和 `map` 全部深拷贝进私有字段，防止调用方在构造后修改外部 `Config` 污染正在运行的 `Client`；构造过程纯内存完成，**不做任何网络探测**。
2. **内置协议开箱即用 + 自定义协议可替换/扩展**：默认装配内置 `openai-chat` 适配器并共享同一个 `HTTPDoer`；若 `Config.ChatAdapters` 传入了同协议实现，则覆盖内置实现；若传入新协议 ID（如 `"mock-chat"`），则直接扩展协议分派表，`Client` 无需认识具体实现类型。
3. **显式入口选择，绝不猜测**：`req.Provider` 非空时只按该 ID 查找（找不到直接报错，绝不回退默认入口）；`req.Provider` 为空串 `""` 时使用显式配置的 `DefaultProvider`（若未配置 `DefaultProvider` 则明确报错，绝不按列表第一个、map 遍历顺序或模型名字猜测入口）。
4. **单次无状态调用，错误不重复套壳**：`Client` 不替调用方保存多轮对话历史；`Chat` 内部复用 `api.Complete`，`StreamChat` 直接返回 `adapter.Stream`；下层 `provider.Resolve` 或 `adapter` 已经返回的 `*aierr.Error` 原样向上返回，不再外包一层重复的 `*aierr.Error`。

---

## 先看全局：4 个文件的职责分工与完整调用链

```text
ai/ (package ai)
├── config.go     定义公开输入 Config（Providers、DefaultProvider、HTTPClient、ChatAdapters）
├── builtins.go   定义 builtinChatAdapters(httpClient) 与默认 HTTPDoer 初始化
├── client.go     定义 Client 结构体、NewClient(cfg) 校验/深拷贝/装配逻辑、入口选择 selectProvider
└── chat.go       定义 (*Client).Chat 与 (*Client).StreamChat，以及共用的 prepareChatCall

调用链：
caller -> client.Chat(ctx, req)                                       [ai/chat.go]
            │
            ├── 1. c.prepareChatCall(ctx, "ai.Client.Chat", req)      [ai/chat.go]
            │        ├── 校验 c 已初始化、ctx != nil、req.Validate()   -> 失败报 KindValidation
            │        ├── p, err := c.selectProvider(op, req)          [ai/client.go]
            │        │     ├── req.Provider == "" -> 取 c.defaultProvider（为空报 KindValidation）
            │        │     └── req.Provider != "" -> 只查 c.providers[req.Provider]（不存在报 KindValidation）
            │        ├── target, err := provider.Resolve(p, req.Model, provider.OperationChat)  [T04]
            │        │     └── 若报错，直接原样返回 Resolve 的 *aierr.Error（不重复套壳！）
            │        └── adapter, ok := c.chatAdapters[target.Protocol]
            │              └── !ok -> 报 KindUnsupported（零 HTTP 请求！）
            │
            └── 2. api.Complete(ctx, adapter, target, req)            [T05 -> T08 -> T06/T07]
                   （若是 client.StreamChat，则直接调 adapter.Stream(ctx, target, req)）
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与实现（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **按协议标识（`Api`）分派与覆盖**（`references/pi/packages/ai/src/compat.ts:128-216, 244-276`）：
  - `BUILTIN_APIS`（180 行）将 `"openai-completions"`、`"anthropic-messages"`、`"openai-responses"` 等内置协议注册进按协议 ID 索引的表；`registerApiProvider`（128 行）允许测试桩（如 `registerFauxProvider`，162 行）或自定义实现覆盖同名协议或注册新协议。
  - `complete`（269 行）内部直接调 `stream(...).result()`；实例化的 `ModelsImpl`（`models.ts:942-948`）同样让 `completeSimple` 调 `this.streamSimple(...).result()`。
- **Pi 与 sion-core T09 的取舍差异**：
  1. **去掉包级全局可变注册表**：Pi 的 `apiProviderRegistry` 是模块级全局 `Map`，并发测试时需要 `resetApiProviders()`（209 行）清理全局副作用；sion-core 把协议表放在每个 `*ai.Client` 实例内部，不同 `Client` 完全隔离，无需全局锁或重置函数。
  2. **无需预先注册模型目录**：Pi 的 `Model<TApi>` 对象要求先把模型登记为结构化对象；sion-core 只需在请求里传字符串 `Model: "deepseek-v4-preview"`，通过入口的 `OperationChat` 路由决定协议，新模型上线零改代码即可调用。

### 2. DeepSeek Harness 的设计与实现
- **实例级注册、原子校验与配置深拷贝隔离**（`references/deepseek-harness/packages/llm/llm/src/index.ts:440-476, 956-1020, 1194-1203`）：
  - `LlmRuntime` 在实例内部持有 `this.adapters`（`Map<string, AdapterRegistration>`，无全局单例），注册时先做全量唯一性与非空校验，任一项不合法则整批拒绝（440-458 行），并对传入配置做深拷贝脱钩（`detachDirectoryEntry` 1194 行、`structuredClone` 972 行），保证外部后续修改不影响已注册状态。
  - 路由未注册时在发起任何网络 I/O 前直接抛出明确错误（`this.registration(provider)` 1015-1019 行）。
- **Harness 与 sion-core T09 的结构差异**：
  - Harness 采用“一层映射”（`provider ID -> LlmAdapter` 直接绑定）；sion-core 采用和 Pi 一致的**“两跳解耦”（`Provider ID -> provider.Provider -> Target.Protocol -> api.Chat`）**：这样 DeepSeek、火山方舟、第三方 Coding Plan 等多个入口都能共用同一个 `openaichat.Adapter`，同时同一入口下的 `chat` 和未来 `images` 又能各自走向不同协议实现。

---

## 文件清单与边界

| 文件路径 | 包名 | 本卡要定义的全部内容 |
|---|---|---|
| [ai/config.go](../../../sion-core/ai/config.go) | `ai` | 导出配置结构体：`Config` |
| [ai/builtins.go](../../../sion-core/ai/builtins.go) | `ai` | 非导出默认装配函数：`resolveHTTPClient`、`builtinChatAdapters` |
| [ai/client.go](../../../sion-core/ai/client.go) | `ai` | 导出门面结构体与构造函数：`Client`、`NewClient`<br>非导出校验与拷贝辅助：`validateAndCopyProviders`、`cloneProvider`、`isNilChatAdapter`、`selectProvider` |
| [ai/chat.go](../../../sion-core/ai/chat.go) | `ai` | 导出对话方法：`(*Client).Chat`、`(*Client).StreamChat`<br>非导出前置准备方法：`(*Client).prepareChatCall` |
| `ai/presets.go`、`ai/images.go` | `ai` | **本期保持不动**（预设入口与图片操作留给后续对应阶段） |

依赖方向：`ai` 是模型调用层最外层门面，单向导入 `ai/aierr`、`ai/api`、`ai/api/openaichat`、`ai/chat`、`ai/provider`；内部子包绝不反向导入 `ai`。

---

## 第一部分：结构体定义与每个字段的设计原因

### 1. `Config`（位于 `ai/config.go`，导出的构造输入）
```go
type Config struct {
	Providers       []provider.Provider
	DefaultProvider string
	HTTPClient      api.HTTPDoer
	ChatAdapters    map[provider.Protocol]api.Chat
}
```
| 字段 | 类型 | 目的与为什么这样设计类型 |
|---|---|---|
| `Providers` | `[]provider.Provider` | **为什么用切片 `[]provider.Provider` 而不是 `map[string]provider.Provider`**：<br>① `provider.Provider` 自身已经带有 `ID` 字段，如果外层再用 `map` 会迫使调用方把 `"deepseek"` 重复写两遍，还会引入“map key 与 `Provider.ID` 不一致”的额外歧义；<br>② 切片能直接在 `NewClient` 中检测**重复配置同一入口 ID**（报 `aierr.CodeConflict`），且校验报错顺序严格遵循调用方书写顺序，不受 Go `map` 遍历随机性影响。 |
| `DefaultProvider` | `string` | 显式指定的默认入口 ID（可留空 `""`）。当某次 `chat.Request.Provider == ""` 时使用它；留空表示每次请求都必须显式填写 `Request.Provider`。绝不因为 `Providers` 只有 1 个元素就暗中把它当默认入口！ |
| `HTTPClient` | `api.HTTPDoer` | 供所有内置 adapter 共享复用的 HTTP 客户端（如配置了连接池或代理的 `*http.Client`）。为 `nil` 时由 `NewClient` 一次性创建独立的 `&http.Client{}`（超时责任由每次请求的 `ctx` 承担）。注意：调用方在 `ChatAdapters` 中自己构造并传入的自定义 adapter 使用它自己持有的客户端，`Client` 不会强行篡改它。 |
| `ChatAdapters` | `map[provider.Protocol]api.Chat` | 按协议 ID 注入的对话适配器表（可选，允许为 `nil`）。用于两类场景：① 用测试桩或自定义实现**替换**同名内置协议（如替换 `"openai-chat"`）；② 注册新的自定义协议 ID（如 `"custom-chat"`）。 |

### 2. `Client`（位于 `ai/client.go`，导出的统一调用门面）
```go
type Client struct {
	providers       map[string]provider.Provider
	defaultProvider string
	httpClient      api.HTTPDoer
	chatAdapters    map[provider.Protocol]api.Chat
}
```
| 字段 | 类型（全部非导出） | 目的与设计原因 |
|---|---|---|
| `providers` | `map[string]provider.Provider` | `NewClient` 校验通过并深拷贝后，转存为按 `Provider.ID` 索引的只读表，调用期 \(O(1)\) 查找，且构造后不可被外部修改。 |
| `defaultProvider` | `string` | 保存已验证存在的默认入口 ID（或 `""`）。 |
| `httpClient` | `api.HTTPDoer` | 保存共享的底层 HTTP 执行器（供内置协议使用，后续阶段内置图片协议也复用它）。 |
| `chatAdapters` | `map[provider.Protocol]api.Chat` | 合并了“内置协议 + `Config.ChatAdapters` 覆盖/扩展”后的最终协议分派表，运行期只读，支持多 goroutine 并发无锁调用。 |
| *(为什么没有 `messages` / `history` 字段)* | — | 单次请求语义约束：对话历史属于上层应用或 `agent` 运行时，`Client` 绝不跨调用驻留用户消息或模型上下文。 |

---

## 第二部分：每个文件中的函数与方法：作用、签名与逐步实现

### 文件一：`ai/builtins.go` —— 默认 HTTP 客户端与内置协议表

#### 函数（1）：`resolveHTTPClient` 与 `builtinChatAdapters`
- **作用**：集中管理当前版本 SDK 默认装配哪些内置协议。后续 T23（`anthropic`）、T33（`openairesponses`）只需在 `builtinChatAdapters` 里加一行，不用改动 `Client` 的核心分派代码。
- **签名**：
  ```go
  func resolveHTTPClient(httpClient api.HTTPDoer) api.HTTPDoer
  func builtinChatAdapters(httpClient api.HTTPDoer) map[provider.Protocol]api.Chat
  ```
- **实现步骤**：
  1. `resolveHTTPClient`：检查 `httpClient == nil`，以及 `c, ok := httpClient.(*http.Client); ok && c == nil`；若为空则返回新建的 `&http.Client{}`，否则原样返回 `httpClient`。
  2. `builtinChatAdapters`：创建并返回 `map[provider.Protocol]api.Chat{provider.ProtocolOpenAIChat: openaichat.NewAdapter(httpClient)}`。

---

### 文件二：`ai/client.go` —— 配置深拷贝、全量校验、构造与入口选择

#### 函数（2）：`cloneProvider` —— 深拷贝单个 `provider.Provider`
- **作用**：切断外部 `Config.Providers` 中引用类型（`Headers`、`Auth` 指针、`Routes` map）与 `Client` 内部状态的共享引用。
- **签名**：
  ```go
  func cloneProvider(p provider.Provider) provider.Provider
  ```
- **实现步骤**：
  - `cloned := p`
  - 若 `p.Headers != nil`：`cloned.Headers = p.Headers.Clone()`
  - 若 `p.Auth != nil`：`authCopy := *p.Auth; cloned.Auth = &authCopy`
  - 若 `p.Routes != nil`：`cloned.Routes = maps.Clone(p.Routes)`
  - 返回 `cloned`。

#### 函数（3）：`validateAndCopyProviders` —— 校验全部入口配置并构建只读映射表
- **作用**：复用 T04 `provider.Resolve` 的成熟校验规则，一次性收集所有入口的空列表、重复 ID、非法 `BaseURL`、空路由、非法 `Headers`/`Auth` 问题，并按 `providers[i].xxx` 路径汇总成 `[]aierr.FieldIssue`。
- **签名**：
  ```go
  func validateAndCopyProviders(list []provider.Provider) (map[string]provider.Provider, []aierr.FieldIssue)
  ```
- **实现步骤**：
  1. 若 `len(list) == 0`：返回 `nil, []aierr.FieldIssue{{Field: "providers", Code: aierr.CodeRequired, Reason: "at least one provider must be configured"}}`。
  2. 准备 `out := make(map[string]provider.Provider, len(list))`、`seenIndex := make(map[string]int, len(list))` 和 `var issues []aierr.FieldIssue`。
  3. 按下标 `i, p := range list` 遍历：
     - `prefix := fmt.Sprintf("providers[%d]", i)`
     - **检查 `ID` 与重复性**：
       - 若 `strings.TrimSpace(p.ID) == ""`：追加 `{Field: prefix + ".id", Code: aierr.CodeRequired, Reason: "must not be blank"}`；
       - 否则若 `firstIdx, dup := seenIndex[p.ID]; dup`：追加 `{Field: prefix + ".id", Code: aierr.CodeConflict, Reason: fmt.Sprintf("duplicate provider id %q (already defined at providers[%d])", p.ID, firstIdx)}`；
       - 否则记录 `seenIndex[p.ID] = i`。
     - **检查 `Routes` 非空并复用 `provider.Resolve` 校验每个路由及公共连接字段**：
       - 若 `len(p.Routes) == 0`：
         - 追加 `{Field: prefix + ".routes", Code: aierr.CodeRequired, Reason: "at least one operation route must be configured"}`；
         - （即使没有路由，也可构造一个带占位路由的临时副本调一次 `provider.Resolve` 或在有路由时校验，或直接用一个探测操作如 `provider.OperationChat` 收集 `base_url` / `headers` / `auth` 问题并过滤掉探测路由自身的 `missing_route` 问题，确保 `BaseURL` 错误不会漏检！）
       - 对 `slices.Sorted(maps.Keys(p.Routes))` 中的每个 `op`：
         - 若 `strings.TrimSpace(string(op)) == ""`：追加 `{Field: prefix + ".routes", Code: aierr.CodeInvalidValue, Reason: "operation key must not be blank"}`；
         - 调用 `_, err := provider.Resolve(p, "__config_validation__", op)`：若返回 `*aierr.ValidationError`（经 `errors.As` 提取），遍历其中的每条 `issue`：
           - 把字段前缀 `"provider."` 替换为 `prefix + "."`（例如 `"provider.base_url"` 变为 `"providers[0].base_url"`，复制成新 `FieldIssue` 不修改原切片）；
           - 对跨路由共享的入口级字段（如 `.base_url`、`.headers`、`.auth`），在同一个 `i` 内只记录第一次，避免一个入口配了 `chat` 和 `images` 两条路由时把同一个 `base_url` 错误重复报两遍；路由级字段（`.routes[...]`）全部保留！
     - 若当前入口无重复 ID 且 ID 非空，存入 `out[p.ID] = cloneProvider(p)`。
  4. 返回 `out, issues`。

#### 函数（4）：`NewClient` 与 `isNilChatAdapter` —— 构造并冻结 `*Client`
- **作用**：校验 `Providers`、`DefaultProvider` 与 `ChatAdapters`，装配内置与自定义协议 adapter，返回可并发复用的 `*Client`；任何配置问题统一返回 `KindValidation` 的 `*aierr.Error`（内含 `*aierr.ValidationError`）。
- **签名**：
  ```go
  func NewClient(cfg Config) (*Client, error)
  func isNilChatAdapter(a api.Chat) bool
  ```
- **实现步骤（`const op = "ai.NewClient"`）**：
  1. 调用 `providers, issues := validateAndCopyProviders(cfg.Providers)`。
  2. **校验 `cfg.DefaultProvider`**（允许为空串 `""`）：
     - 若 `cfg.DefaultProvider != ""`：
       - 若 `strings.TrimSpace(cfg.DefaultProvider) == ""`：追加 `{Field: "default_provider", Code: aierr.CodeInvalidValue, Reason: "must not be whitespace-only"}`；
       - 否则若 `providers != nil` 且 `_, ok := providers[cfg.DefaultProvider]; !ok`（且 `len(cfg.Providers) > 0`）：追加 `{Field: "default_provider", Code: aierr.CodeInvalidValue, Reason: fmt.Sprintf("provider %q is not configured", cfg.DefaultProvider)}`。
  3. **校验 `cfg.ChatAdapters`**（按键名排序 `slices.Sorted(maps.Keys(cfg.ChatAdapters))` 遍历）：
     - 若 `strings.TrimSpace(string(proto)) == ""`：追加 `{Field: "chat_adapters", Code: aierr.CodeInvalidValue, Reason: "protocol key must not be blank"}`；
     - 若 `isNilChatAdapter(adapter)` 为 `true`（检查 `adapter == nil`，或通过 `reflect.ValueOf(adapter)` 检查 `Kind() == reflect.Pointer && IsNil()` 防范类型化空指针）：追加 `{Field: fmt.Sprintf("chat_adapters[%q]", proto), Code: aierr.CodeInvalidValue, Reason: "chat adapter must not be nil"}`。
  4. 若 `len(issues) > 0`：返回 `nil, &aierr.Error{Kind: aierr.KindValidation, Op: op, Message: "invalid client config", Err: &aierr.ValidationError{Issues: issues}}`。
  5. **装配协议表**：
     - `httpClient := resolveHTTPClient(cfg.HTTPClient)`
     - `chatAdapters := builtinChatAdapters(httpClient)`
     - `maps.Copy(chatAdapters, cfg.ChatAdapters)`（显式注入覆盖同名内置协议，并复制隔离外部 map）
  6. 返回 `&Client{providers: providers, defaultProvider: cfg.DefaultProvider, httpClient: httpClient, chatAdapters: chatAdapters}, nil`。

#### 方法（5）：`(*Client).selectProvider` —— 按请求与默认配置确定本次入口
- **签名**：
  ```go
  func (c *Client) selectProvider(op string, providerID string, model string) (provider.Provider, error)
  ```
- **实现步骤**：
  1. 若 `providerID == ""`：
     - 若 `c.defaultProvider == ""`：返回 `KindValidation` 的 `*aierr.Error`（`Op: op, Model: model, Operation: string(provider.OperationChat), Message: "provider is required when default provider is not configured"`, `Err: &aierr.ValidationError{Issues: []aierr.FieldIssue{{Field: "provider", Code: aierr.CodeRequired, Reason: "must be specified when default_provider is empty"}}}`）；
     - 否则令 `providerID = c.defaultProvider`。
  2. 若 `strings.TrimSpace(providerID) == ""`（调用方显式传了全空白 `"   "`）：不回退默认入口，直接返回 `KindValidation`（`Field: "provider", Code: aierr.CodeInvalidValue`）。
  3. 在 `c.providers` 中查找 `p, ok := c.providers[providerID]`：
     - 若 `!ok`：返回 `KindValidation` 的 `*aierr.Error`（`Op: op, ProviderID: providerID, Model: model, Operation: string(provider.OperationChat), Message: fmt.Sprintf("provider %q is not configured", providerID)`）。
  4. 返回 `p, nil`。

---

### 文件三：`ai/chat.go` —— 统一对话入口 `Chat` 与 `StreamChat`

#### 方法（6）：`(*Client).prepareChatCall`、`(*Client).StreamChat` 与 `(*Client).Chat`
- **为什么提取 `prepareChatCall`**：`Chat` 和 `StreamChat` 的前置逻辑（校验 `Client`、校验 `ctx`、校验 `Request`、选入口、`provider.Resolve`、按 `Target.Protocol` 查 `api.Chat`）100% 相同，唯一区别只是最后一步调 `api.Complete` 还是调 `adapter.Stream`！共用一个私有方法彻底消除重复逻辑。
- **签名**：
  ```go
  func (c *Client) prepareChatCall(ctx context.Context, op string, req chat.Request) (api.Chat, provider.Target, error)
  func (c *Client) StreamChat(ctx context.Context, req chat.Request) (chat.Stream, error)
  func (c *Client) Chat(ctx context.Context, req chat.Request) (chat.Response, error)
  ```
- **`prepareChatCall` 逐步实现**：
  1. 若 `c == nil || len(c.providers) == 0`（防范零值 `&ai.Client{}` 或空指针调用）：返回 `nil, provider.Target{}, &aierr.Error{Kind: aierr.KindValidation, Op: op, Model: req.Model, Operation: string(provider.OperationChat), Message: "client is not initialized"}`。
  2. 若 `ctx == nil`：返回 `nil, provider.Target{}, &aierr.Error{Kind: aierr.KindValidation, Op: op, ProviderID: req.Provider, Model: req.Model, Operation: string(provider.OperationChat), Message: "context must not be nil"}`。
  3. 校验请求 `if err := req.Validate(); err != nil`：返回 `nil, provider.Target{}, &aierr.Error{Kind: aierr.KindValidation, Op: op, ProviderID: req.Provider, Model: req.Model, Operation: string(provider.OperationChat), Message: "invalid chat request", Err: err}`。
  4. 选定入口 `p, err := c.selectProvider(op, req.Provider, req.Model)`；若 `err != nil` 直接返回 `nil, provider.Target{}, err`。
  5. 解析目标 `target, err := provider.Resolve(p, req.Model, provider.OperationChat)`；若 `err != nil` **直接原样返回 `nil, provider.Target{}, err`**（不重复包第二层 `*aierr.Error`！）。
  6. 查找协议实现 `adapter, ok := c.chatAdapters[target.Protocol]`：
     - 若 `!ok`：返回 `nil, provider.Target{}, &aierr.Error{Kind: aierr.KindUnsupported, Op: op, ProviderID: target.ProviderID, Model: req.Model, Operation: string(provider.OperationChat), Message: fmt.Sprintf("no chat adapter registered for protocol %q", target.Protocol)}`。
  7. 返回 `adapter, target, nil`。
- **`StreamChat` 实现**：
  ```go
  adapter, target, err := c.prepareChatCall(ctx, "ai.Client.StreamChat", req)
  if err != nil {
      return nil, err
  }
  return adapter.Stream(ctx, target, req)
  ```
- **`Chat` 实现**：
  ```go
  adapter, target, err := c.prepareChatCall(ctx, "ai.Client.Chat", req)
  if err != nil {
      return chat.Response{}, err
  }
  return api.Complete(ctx, adapter, target, req)
  ```

---

## 一个完整的调用方使用样例（第一阶段里程碑展示）

完成本卡后，外部应用只需几行清晰代码就能跑通整条 SDK 链路：

```go
client, err := ai.NewClient(ai.Config{
	DefaultProvider: "deepseek",
	Providers: []provider.Provider{
		{
			ID:      "deepseek",
			BaseURL: "http://127.0.0.1:8080/v1",
			Auth: &provider.Auth{
				HeaderName: "Authorization",
				Prefix:     "Bearer",
				Value:      apiKey,
			},
			Routes: map[provider.Operation]provider.Route{
				provider.OperationChat: {
					Protocol: provider.ProtocolOpenAIChat,
					Path:     "/chat/completions",
				},
			},
		},
	},
})
if err != nil {
	return err
}

block, _ := chat.NewContentBlock(chat.ContentText, "用一句话解释什么是 SDK")
userMsg, _ := chat.NewMessage(chat.RoleUser, block)

resp, err := client.Chat(ctx, chat.Request{
	Model:    "deepseek-chat", // 未在任何注册表登记的新模型 ID 也原样直通！
	Messages: []chat.Message{userMsg},
})
```

---

## 怎样分三步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 写出 `ai/config.go`（`Config`）与 `ai/builtins.go`（`resolveHTTPClient`、`builtinChatAdapters`） | 内置 `openai-chat` 适配器共享传入的 `HTTPDoer` |
| 2 | 写出 `ai/client.go`（`Client`、`cloneProvider`、`validateAndCopyProviders`、`NewClient`、`selectProvider`） | 构造后修改外部 `Config`（切片、`Headers`、`Auth`、`ChatAdapters`）不影响 `Client`；重复 ID、无效 `DefaultProvider`、空 `ChatAdapters` 值均在 `NewClient` 报 `KindValidation` |
| 3 | 写出 `ai/chat.go`（`prepareChatCall`、`Chat`、`StreamChat`） | 默认入口、显式切入口、未注册协议拦截、未注册新模型名直通全部符合契约，且错误不重复套壳 |

## 验收场景

1. **最小端到端文本调用（第一阶段里程碑）**：调用方只配置一个默认入口与 `chat.Request`（不写 `req.Provider`、不手动接触 `openaichat` 包），即可经 `Client.Chat` 访问本地 HTTP 服务并拿到完整文本、`Usage`、`FinishReason` 与 `RequestID`。
2. **默认入口与显式入口切换**：`req.Provider == ""` 时走 `DefaultProvider`；显式指定另一已配置入口时切到另一入口（不再走默认入口）；指定不存在的入口时明确报 `KindValidation`（绝不暗中回退到默认入口）。
3. **前置拦截零网络请求**：未配置 `DefaultProvider` 且 `req.Provider == ""`、指定入口不存在、入口缺少 `chat` 路由、或路由配置的协议未注册对应 adapter（如 `"unregistered-proto"`）时，分别明确返回 `KindValidation` / `KindUnsupported`，且没有发出任何 HTTP 请求。
4. **未注册模型名直通与按入口选协议**：任意新模型 ID（如 `"deepseek/deepseek-v4-experimental"`）无需提前登记即可原样发送；同一个模型 ID 发往不同入口时，严格按所选入口配置的 `Protocol` 分派到对应 adapter。
5. **自定义 adapter 替换与配置冻结隔离**：`Config.ChatAdapters` 能替换内置 `"openai-chat"` 或新增自定义协议，`Client` 不关心其具体类型；在 `NewClient` 返回后修改原 `Config` 的 `Providers`、`Headers`、`Auth` 或 `ChatAdapters`，以及多次/并发调用之间，均无配置污染或历史串扰。

## 与后续阶段的分工

| 阶段 / 任务 | 后续负责什么 |
|---|---|
| 第二阶段（T10—T15） | 实现 SSE 解码（`T10`）、流事件结构（`T11`）、Chat Completions 真实流读取（`T12`）与工具声明/两轮工具历史（`T13—T15`），让 `Client.StreamChat` 产出逐帧增量事件 |
| 第三阶段（T16—T22） | 在独立 `agent` 包中注入 `Client`，实现自动工具执行循环、停止条件、运行事件与累计 `Usage` |
| 第四阶段（T23—T25） | 接入第二个对话协议 Anthropic Messages，在 `builtins.go` 增加一行注册即可验证多协议抽象 |

## 理解核对（完成后审阅时交流）

1. 为什么 `Config.Providers` 设计成切片 `[]provider.Provider`，而 `Client` 内部又把它转存成 `map[string]provider.Provider`？
2. 为什么路由协议未注册（例如某条路由写了 `"anthropic-messages"` 但还没装该 adapter）要在调用时返回 `KindUnsupported`，而不是在 `NewClient` 构造时直接拒绝整个入口？
3. 为什么 `NewClient` 里必须对 `Provider.Headers`、`Provider.Auth`、`Provider.Routes` 和 `Config.ChatAdapters` 做深拷贝？如果直接赋值引用会有什么隐患？
4. 为什么 `Client.Chat` 拿到 `provider.Resolve` 或 `adapter` 返回的 `err` 后要直接返回，不能再包一层新的 `&aierr.Error{..., Err: err}`？

完成标准是 `ai/config.go`、`ai/builtins.go`、`ai/client.go`、`ai/chat.go` 通过上述全部验收场景，跑通第一阶段端到端本地文本调用里程碑。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `64787dd`（`feat(ai): 实现 Client 统一对话入口、配置冻结校验与协议分派（第一阶段收官）`）。
- **涉及文件**：`ai/config.go`、`ai/builtins.go`、`ai/client.go`、`ai/chat.go`。
- **验证证据**：
  1. 使用外部测试包 `package ai_test` 执行 `go test -v -race -coverprofile=... ./ai`，`ai` 包语句覆盖率 **96.9%**（12 个函数中 10 个核心函数/方法覆盖率 **100.0%**）。
  2. **第一阶段端到端里程碑跑通**：调用方仅配置 `DefaultProvider` 与 `Providers`（无需导入 `openaichat`），经 `Client.Chat` 和 `Client.StreamChat` 请求本地 `httptest.NewServer`，完整还原回答文本、三态 `Usage`、`FinishReason` 与 `RequestID`。
  3. 验证 `req.Provider == ""` 走默认入口、显式指定另一入口准确切流、指定不存在或空白入口直接报 `KindValidation`（不回退默认入口、零 HTTP 请求）。
  4. 验证 `NewClient` 检出空入口列表、空 ID、重复 ID（`CodeConflict`）、空路由、空白操作键、多路由共享 `BaseURL` 去重、无效 `DefaultProvider` 及 `nil` / 类型化空指针 `ChatAdapters`；验证调用期缺默认入口、缺路由（原样透传 `provider.Resolve` 的 `*aierr.Error` 不双层包装）、未注册协议（`KindUnsupported`）均在本地失败且零 HTTP 请求。
  5. 验证带斜杠未注册模型名原样直通、同一模型名换入口按路由选协议、`Config.ChatAdapters` 替换内置协议、构造后篡改外部 `Config` 不影响 `Client`、以及 10 个并发 goroutine 在 `-race` 下安全复用无历史串扰。
  6. 按用户要求删除临时单测 `ai/client_test.go` 后，复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：理解核对问题保留待完成；`examples/chat` 可运行示例与真实付费网关连通记录留待按需补充。主线下一项开发任务进入第二阶段：**T10：从字节流读出完整 SSE 帧**。
