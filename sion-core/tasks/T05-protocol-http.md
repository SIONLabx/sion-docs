<!-- T05：指导手写流式对话接口、消费流得到完整结果的函数、可替换的 HTTP 执行点和错误约定，不生成 Go 实现。 -->

# T05：定义协议接口、HTTP 注入点与错误

状态：功能实现与本地契约验收已完成，理解核对待完成。更新于 2026-12-06。实现提交并推送为 `04ddcb1`，临时单测按用户要求在验证通过后删除。前置任务：[T03：请求与完整结果](T03-request-response.md)、[T04：解析调用目标](T04-provider-target.md)、[E01：统一错误契约](E01-unified-errors.md)。E01 的公共类型与 Resolve 迁移已在 `66d87ec` 完成。所属阶段：[第一条文本调用，T01—T09](01-first-chat.md)。

本卡定义内置协议和调用方自己的协议共同使用的入口。适配器只提供流；需要完整 `chat.Response` 时，调用 `Complete`，由它打开流并取 `Result`。`Result` 自己等到流结束，`Complete` 不循环 `Next`。当前不做的是流的事件字段、真实读取和网络实现。编码请求、解析一次响应和真正发送 HTTP 分别留给 T06、T07、T08。本次不访问网络，也不生成 Go 源码。

## 这次要解决什么问题

对话 adapter 有一个稳定的调用形状：拿到 `context`、已经解析好的 `provider.Target` 和统一的 `chat.Request`，返回可关闭的 `chat.Stream`。完整结果由 `api.Complete` 消费这条流得到，adapter 不再写第二个返回 `chat.Response` 的方法。测试要能换掉真实的 HTTP 客户端。失败要能用已经写好的 `aierr.Error` 区分校验、传输、上游 HTTP、解码和不支持，并读到状态码、上游错误码、请求标识和底层原因。

`net/http.Client` 可以直接当作 HTTP 执行者。把 `context` 取消包装进 `aierr.Error` 之后，调用方仍然能用 `errors.Is` 认出来。图片生成仍是另一组接口，不放进这个对话接口。

## 文件与依赖

| 文件 | 本次职责 |
|---|---|
| [ai/api/chat.go](../../../sion-core/ai/api/chat.go) | 对话 adapter 的流方法，以及打开流后取 `Result` 的函数 |
| [ai/chat/stream.go](../../../sion-core/ai/chat/stream.go) | 流的四个方法签名；事件字段留给 T11 |
| [ai/api/transport.go](../../../sion-core/ai/api/transport.go) | 可替换的 HTTP 执行接口 |
| [ai/api/errors.go](../../../sion-core/ai/api/errors.go) | 保持职责注释，不定义第二份通用调用错误 |
| [ai/aierr/error.go](../../../sion-core/ai/aierr/error.go) | 复用已有 Kind、Error、Error() 和 Unwrap()，本卡不改这些字段 |
| [ai/api/images.go](../../../sion-core/ai/api/images.go) | 本次不增加图片方法 |

`api` 可以依赖标准库、`provider`、`chat` 和 `aierr`。它不导入 `openaichat` 等具体协议实现，也不导入 `ai` 入口包。`aierr` 继续只依赖标准库，不反向导入 `api`。

接口只放在确实要被替换的边界上。请求和响应继续使用 T03 的普通结构体，不把 `chat.Request` 改成 interface。

## 第一步：定义流，以及消费流得到完整结果

在 `api/chat.go` 定义对话 adapter 的唯一方法。接口名保持 `Chat`，方法名保持 `Stream`。以后 `Client.Chat` 表示调用方要完整结果，它内部调用 `Complete`；adapter 的 `Chat` 是这条流本身。两个 `Chat` 不合并成一个方法。

```go
type Chat interface {
    Stream(ctx context.Context, target provider.Target, req chat.Request) (chat.Stream, error)
}
```

| 部分 | 约定 |
|---|---|
| `ctx` | 本次调用的取消和截止时间。由调用方传入，并在以后构造 HTTP 请求时放进请求，不保存到 Client 或 adapter 的长期字段 |
| `target` | T04 已经解析好的单次调用目标，包含协议、最终地址和本次请求头 |
| `req` | T03 的统一请求。模型 ID 原样使用，不在接口里按名字选择协议 |
| `Stream` 的返回值 | 成功时返回可关闭的 `chat.Stream`；打开流之前失败时返回 nil 和 `error`，不把两者同时返回 |

完整结果是函数，写在同一个文件里，由它消费上面的流：

```go
func Complete(ctx context.Context, c Chat, target provider.Target, req chat.Request) (chat.Response, error)
```

`Complete` 只把 `ctx` 传给 `Stream`，自己不再轮询取消，也不调用 `Next` 或 `Event`。顺序和 Pi 的 `complete` 一样：

1. 调用 `Stream`。返回错误时，流为 nil，直接返回该错误，不调用 `Close`。
2. 调用 `Result`。它自己等到流结束并返回最终 `Response`；失败在这个 `error` 里。
3. 打开成功后调用 `Close`，成功和失败都要关。

`Result` 已经返回错误时，以这个错误为准，不用 `Close` 的错误替换它。`Result` 成功而 `Close` 返回错误时，返回 `Close` 的错误。这两条已确认。

想逐条看事件的调用方自己循环 `Next` 和 `Event`。`Complete` 不走那条路。一次完整 JSON 响应的 `Stream`，`Result` 直接返回那次 `chat.Response`。

`chat.Stream` 在本卡只固定调用方已经需要的四个方法，方便签名能够编译：

```go
type Stream interface {
    Next() bool
    Event() Event
    Result() (Response, error)
    Close() error
}
```

`Event` 先使用一个有名字的结构体，字段留空。T11 再补事件种类、文本增量和用量快照，不改这四个方法的名字和参数。本卡不实现 `Next` 的真实读取，也不解析 SSE。`ai/api/chat.go` 现有的文件注释改成这张卡的职责：对话 adapter 只提供流，完整结果由 `Complete` 消费得到。

T06—T08 仍可以向上游发送一次完整 JSON 响应。请求 JSON 里的 `stream` 字段按 T06 写成 false，那是上游报文。Go 这边的 adapter 仍然只实现 `Stream`，把这一次响应放进 `chat.Stream`；`Complete` 读完后从 `Result` 拿到 T07 的 Response。事件可以先是空的。adapter 上不增加直接返回 `chat.Response` 的方法。响应 Body 的关闭落在 `Stream.Close` 上，T08 不要在 `Result` 被取走之前把 Body 关掉。

本卡不编写网络实现，不编码 JSON，也不读取响应。返回的 `error` 使用普通 `error`，这样调用方可以继续包装；需要读取分类时用 `errors.As` 找 `*aierr.Error`。

`images.go` 继续只保留文件职责注释。图片和图片流是另一组操作，不放进这个对话接口。

## 第二步：定义 HTTPDoer

在 `transport.go` 定义可替换的 HTTP 执行点。建议只要求标准库已经使用的方法：

```go
type HTTPDoer interface {
    Do(req *http.Request) (*http.Response, error)
}
```

`net/http.Client` 的 `Do` 方法与这个签名一致，所以它可以直接传入，不需要适配器再包一层。测试可以提供一个只记录请求、返回固定响应的小实现。

`Do` 不接收 `context`。取消和超时放在 `http.Request` 里，由以后的调用使用 `http.NewRequestWithContext` 带入。不要把 `context` 存在 `HTTPDoer` 的实现里，也不要另起一套 `Get`、`Post` 或中间件接口。

谁在构造 adapter 时接收 `HTTPDoer`、谁负责关闭 `Response.Body`，留到 T08。本卡只把这个替换点定下来。

## 第三步：复用 aierr，不复制错误类型

`errors.go` 现在只有职责注释。本卡保持不定义类型：通用调用错误已经在 `aierr.Error`。这里不新增 `Kind`、`Error`、状态码字段，也不做 `type Kind = aierr.Kind` 这类转发别名。文件首行注释改成说明通用错误在 `aierr`，这个文件留给以后真正的协议专属错误。以后只有某种协议专属、而且不能放进 `aierr` 的类型，才写进这个文件。

阶段文档里的错误说法按下面的已有字段理解：

| 阶段文档中的说法 | 已有表达 |
|---|---|
| 配置或校验失败 | `aierr.KindValidation` |
| 连接、发送、读取、取消或超时 | `aierr.KindTransport` |
| 上游返回非成功 HTTP 状态 | `aierr.KindHTTP` |
| 响应无法按协议解析 | `aierr.KindDecode` |
| 当前没有所需实现，或不能满足显式能力 | `aierr.KindUnsupported` |
| HTTP 状态 | `Error.StatusCode`；没有响应时为 `0` |
| 上游原生错误码 | `Error.UpstreamCode` |
| 上游请求标识 | `Error.RequestID` |
| 底层原因 | `Error.Err`，通过 `Unwrap()` 交给 `errors.Is` 和 `errors.As` |
| 给人看的摘要 | `Error.Error()` |

`UpstreamCode` 是上游自己的代码。它和 `FieldIssue.Code` 的 `required`、`invalid_value` 不是同一种标识，也不要把 `401`、`429` 再定义成新的 `Kind`。

人工构造一个错误就能验收这些字段，不必等真实响应。传输失败不填写 `StatusCode`。上游 HTTP 失败只填写已经取得的状态和请求标识。`Error()` 使用 `Message`、`Kind` 和 `Op`；不要把测试凭证、请求头或正文放进 `Message`，也不要把任意底层错误原文拼进摘要。

`chat.Request.Validate` 仍使用现有的 `fmt.Errorf` / `errors.Join`。把它改成 `FieldIssue` 不属于本卡。

## 怎样分几次完成

| 顺序 | 本次只做的事情 | 先验证什么 |
|---|---|---|
| 1 | 在 `api/chat.go` 写出只有 `Stream` 的 `Chat` 和 `Complete`，并在 `chat/stream.go` 固定 `Stream` 的四个方法 | 实现 `Stream` 的类型可以赋值给 `Chat`。用内存中的假 `Stream` 确认：打开失败不 `Close`；`Complete` 不调用 `Next`，直接从 `Result` 取到 Response；`Result` 失败时保留它的错误。`Event` 可以还没有字段 |
| 2 | 在 `transport.go` 写出 `HTTPDoer` | `*http.Client` 可以赋值给它；另一个只记录请求的假实现也能赋值 |
| 3 | 确认 `errors.go` 没有第二份错误类型，并用人工构造的 `*aierr.Error` 核对分类、原因链和摘要 | `errors.As` 读到外层错误；取消和超时能 `errors.Is`；没有响应时状态码为 0；摘要不含测试凭证 |

每一步完成后可以先交审阅。本卡不实现 OpenAI 请求编码，不解析响应，不调用 `Do`，也不增加重试、插件注册器或中间件流水线。

## 验收场景

| 场景 | 应观察到的行为 |
|---|---|
| 标准库客户端 | `*http.Client` 能作为 `HTTPDoer` 使用，不经过额外包装 |
| 假的 HTTP 实现 | 测试实现能替换 `HTTPDoer`，并观察到传入的 `*http.Request` |
| 测试 adapter | 只实现 `Stream` 就能赋值给 `Chat`；它只依赖公开的 `api`、`chat`、`provider`、`aierr`，不导入 `ai` 入口包或具体协议包 |
| `Complete` | 打开失败时返回该错误，流为 nil，不调用 `Close`。打开成功后不调用 `Next`，直接取 `Result`，成功和失败都 `Close`。`Result` 的错误优先于 `Close` 的错误 |
| 取消和超时 | `Err` 中保存 `context.Canceled` 或 `context.DeadlineExceeded` 的包装后，`errors.Is` 仍能识别 |
| 上游 HTTP 样例 | 人工填入的 `StatusCode`、`UpstreamCode`、`RequestID` 可以读出；这不表示已经完成响应解析 |
| 没有响应的传输失败 | `Kind` 为 `transport`，`StatusCode` 为 `0`，不编造上游错误码或请求标识 |
| 摘要安全 | 默认 `Error()` 不包含测试凭证和请求头；底层原因仍可通过 `Unwrap` 检查 |

验收可以用临时测试完成。验证通过后是否删除测试，按当时的明确要求处理。记录实际跑过的命令；接口能编译，不等于已经发送过 HTTP。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T06 | 用 Target 和 Request 构造某一种协议的原生请求 |
| T07 | 从真实响应填写内容、用量，以及已取得的状态、上游错误码和请求标识 |
| T08 | 调用 `HTTPDoer.Do`，传递带 context 的请求，保留网络、取消和超时原因。Body 随返回的 `chat.Stream` 一起关闭，不在 `Result` 之前释放 |
| T09 | Client 选择入口、调用 Resolve，再按 `Target.Protocol` 找到实现 `Chat` 的 adapter。要完整结果时调用 `Complete`；要逐条事件时直接调用 `Stream`。不每包一层就复制一份相同的 `aierr.Error` |
| T11 | 为 `Event` 增加字段，并实现单消费者的读取、结束和关闭行为；不改变 `Chat.Stream` 的参数和 `Stream` 的四个方法 |

## 参考与理解核对

以后确定接口形状时，先看这两个代码库。本卡的对话 adapter 按它们的分法来写。

Pi 的协议模块只实现流。`ProviderStreams` 有 `stream` 和 `streamSimple`，没有单独的完整调用方法；`fetchDeferred` 用可选方法表示少数实现才有的能力。公开的 `complete` 只是消费这条流并返回 `result()`，不让每个协议再写一套非流式请求。图片生成是另一个接口 `ProviderImages`，不放进 `ProviderStreams`。依据：[ProviderStreams](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L319)、[complete](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/compat.ts#L269)。本地源码在 `references/pi/packages/ai/src/types.ts` 与 `compat.ts`。版本为 `d5b3de22d0e24a3e9c38a9410d3329b099717283`。

DeepSeek Harness 的适配器同样只要求 `stream`。`LlmAdapter.stream` 是唯一的抽象方法，返回 `AsyncIterable<StreamChunk>`。完整助手消息由 `BlockAssembler` 从这些分片组装，不要求适配器再实现一个完整调用。依据：本地 `references/deepseek-harness/packages/llm/llm/src/index.ts` 的 `LlmAdapter`，以及同目录 `assembler.ts`。

sion-core 的对话 adapter 采用同一形状：`Chat` 只有 `Stream`。`Complete` 对应 Pi 的 `complete`：打开流，然后取 `Result`，不在函数里循环事件。Pi 的 `result()` 由流在结束时完成；Go 的 `Result` 同样自己等到结束，这个等待的读取行为留到 T11。Pi 还有 `streamSimple`，那是另一组更少参数的流入口，本卡先不增加。`fetchDeferred` 也留到真正有延迟结果时再定。Harness 的正式消费会逐条使用分片，那是要看事件的调用方，不是 `Complete`。

错误字段仍以 [E01 实现记录](E01-unified-errors.md#本次实现记录) 和 [统一错误处理参考](../error-handling.md) 为准。请求注入点还可对照 [ProviderRequestOptions，types.ts:160](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L160)。本卡使用标准 `Do`，不复制 Pi 的异步流实现。

审阅时尝试解释：为什么 adapter 只有 `Stream`，完整结果是 `Complete` 函数？为什么 `Complete` 不调用 `Next`？为什么现在就固定 `Stream` 的四个方法，却不实现事件？为什么 `HTTPDoer` 只有 `Do`？为什么 `context` 不放进 `Do` 的参数，也不存在实现里？为什么 `api` 不再定义一套 `Error`？`UpstreamCode` 和 `FieldIssue.Code` 各表示什么？`StatusCode` 为 `0` 表示什么？

完成标准是你手写的接口和实际能观察到的赋值、错误读取行为。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `04ddcb1`（`feat: 定义流优先对话协议接口、Complete 辅助函数与 HTTPDoer`）。
- **涉及文件**：`ai/api/chat.go`、`ai/api/transport.go`、`ai/api/errors.go`、`ai/chat/stream.go`、`ai/chat/event.go`。
- **验证证据**：
  1. 使用外部测试包 `package api_test` 运行 `go test -v -cover ./ai/api && go test ./...`，`ai/api` 语句覆盖率 **100.0%**。
  2. 验证 `*http.Client` 直接满足 `api.HTTPDoer`、模拟 `HTTPDoer` 保留传入 `*http.Request` 及 `Context`、自定义 adapter 仅依赖公开契约即可满足 `api.Chat`。
  3. 验证 `Complete` 打开失败不调 `Close`、正常完成不调 `Next` / `Event`、`Result` 成功而 `Close` 失败返回 `Close` 错误、`Result` 失败优先保留原错误与已累积的部分 `Response`，以及 `Result` panic 时仍经 `defer` 执行 `Close`。
  4. 验证 `aierr.Error` 包装 `context.Canceled` / `DeadlineExceeded` 后 `errors.Is` 可识别、上游 HTTP 元信息可 `errors.As` 读取、无响应传输失败 `StatusCode == 0`、默认 `Error()` 摘要不泄露凭证或请求头。
  5. 按用户要求删除临时单测 `ai/api/contract_test.go` 后，再次执行 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：本卡未发起真实 HTTP 请求、未实现 OpenAI 请求编码（T06）与响应解析（T07）、未定义 `Event` 具体字段与真实流读取（T11）；理解核对问题保留待完成。下一项开发任务为 **T06：把统一文本请求转换为原生请求**。
