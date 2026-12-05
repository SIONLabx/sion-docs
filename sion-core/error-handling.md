<!-- 记录成熟 Go SDK 的错误处理证据，以及 sion-core 公共错误契约的推荐设计与落地步骤。 -->

# sion-core：统一错误处理参考与推荐方案

核对日期：2026-11-08。本次阅读官方文档及带版本标签的源码，没有安装这些 SDK、执行它们的测试或调用远程模型。第 1—6 节记录参考项目的实际行为，第 7 节起是 sion-core 的推荐设计，尚未生成 Go 实现或完成行为验收。类型名称与字段是供用户手写时采用的建议，不把它们描述为当前仓库已有的能力。

准备动手时阅读 [E01：独立实现 SDK 统一错误契约](tasks/E01-unified-errors.md)：该任务在 T04 功能验收完成后开始，按字段定义、方法职责、既有 Resolve 迁移与验收场景组织。T04 当前沿用 fmt.Errorf / errors.Join，不把新错误类型作为完成条件，实现仍由用户手写。

## 1. 参考基线

| 项目 | 本文采用的源码版本 | 核对重点 |
|---|---|---|
| AWS Smithy Go | `v1.28.8` | 操作上下文、API 错误接口、参数错误汇总、取消错误 |
| AWS SDK for Go v2 | `v1.41.1` | HTTP 状态与 Request ID 包装 |
| Azure SDK for Go azcore | `sdk/azcore/v1.24.0` | 结构化 HTTP 错误与错误字符串边界 |
| Anthropic SDK for Go | `v2.6.0` | API 错误、连接错误、Request ID、调试数据 |

这些版本用于让结论可复核，不表示它们是最新版本，也不表示这些版本必须搭配安装。官方在线指南可能持续更新；涉及具体实现的结论以下面带版本的源码为准。

## 2. AWS：错误链保留“在哪个操作失败”和“为什么失败”

AWS 的官方指南把调用失败拆成可逐层检查的错误：通过 `errors.As` 获取操作上下文、服务 API 错误、HTTP 响应或请求标识，无需解析错误字符串。[AWS 错误处理指南](https://docs.aws.amazon.com/sdk-for-go/v2/developer-guide/handle-errors.html)

### 操作上下文与 API 错误

`smithy.OperationError` 保存 `ServiceID`、`OperationName` 和底层 `Err`，并实现 `Unwrap() error`。`smithy.APIError` 则是协议无关接口，提供错误码、消息和已知的责任方分类；不属于已建模类型的服务错误可使用 `GenericAPIError`。序列化与反序列化错误也各自保留原始原因。这说明“外层操作信息”和“内层实际原因”可以分开，而不必把所有字段堆进一种错误。[Smithy errors.go](https://github.com/aws/smithy-go/blob/v1.28.8/errors.go)

### HTTP 状态与请求标识

Smithy 的 HTTP `ResponseError` 保存响应和底层错误，提供 `HTTPStatusCode()`、`HTTPResponse()` 与 `Unwrap()`。AWS 在其外层补充 `RequestID`，通过 `ServiceRequestID()` 暴露。状态码、上游错误码、Request ID 是不同信息，不能用一个字符串相互替代。[Smithy HTTP ResponseError](https://github.com/aws/smithy-go/blob/v1.28.8/transport/http/response.go)、[AWS HTTP ResponseError](https://github.com/aws/aws-sdk-go-v2/blob/v1.41.1/aws/transport/http/response_error.go)

### 参数错误汇总

`InvalidParamsError` 收集多个 `InvalidParamError`，字段错误具有 `Field()`；`AddNested` 将嵌套错误合入同一集合并补充路径，`Errs()` 返回全部成员。它不只是一个拼接好的字符串。[Smithy validation.go](https://github.com/aws/smithy-go/blob/v1.28.8/validation.go)

需要注意，该版本的聚合类型**没有**实现 `Unwrap() []error`；读取全部参数问题依靠 `Errs()`，不能声称 `errors.As` 会自动遍历这些成员。参考其字段与集合设计，不等于必须照搬其全部方法。[Smithy validation.go](https://github.com/aws/smithy-go/blob/v1.28.8/validation.go)

### 取消与输出边界

Smithy 的 HTTP 层发现调用 Context 已结束时，以 `CanceledError{Err: ctx.Err()}` 保留原因；该类型通过 `Unwrap()` 暴露原因，因此错误链可保留标准取消语义。[HTTP 发送逻辑](https://github.com/aws/smithy-go/blob/v1.28.8/transport/http/client.go)、[CanceledError](https://github.com/aws/smithy-go/blob/v1.28.8/errors.go)

已核对的操作及 HTTP 包装器会输出上下文和底层错误；它们没有主动把整个响应体附加到字符串中。但底层服务消息仍会进入错误字符串，不能由此推出“AWS 所有错误都会自动去除敏感信息”。反序列化错误还有 `Snapshot` 字节字段，其 `Error()` 本身不输出该字段。[Smithy 错误类型](https://github.com/aws/smithy-go/blob/v1.28.8/errors.go)、[HTTP 错误格式](https://github.com/aws/smithy-go/blob/v1.28.8/transport/http/response.go)

## 3. Azure：通过公共类型读取状态，不承诺错误文本格式

Azure Go 设计指南建议：有助于诊断时包装底层错误，调用方使用 `errors.As`、`errors.Is`；进行 I/O 的方法接收 Context。指南还明确区分 SDK 自身参数和直接传给服务的参数，两类参数的本地校验策略不同。因此，不能把某一家 SDK 的校验范围当成所有 SDK 都必须遵守的规则。[Azure Go 设计指南：错误处理](https://azure.github.io/azure-sdk/golang_introduction.html#error-handling)、[参数校验](https://azure.github.io/azure-sdk/golang_introduction.html#parameter-validation)

`azcore.ResponseError` 用于服务返回非成功 HTTP 状态，导出 `ErrorCode`、`StatusCode`、`RawResponse`。上游错误码优先从 `x-ms-error-code` 读取，否则尝试响应体。这个类型没有独立的 `RequestID` 字段，也没有通用底层 `Err` 字段或 `Unwrap` 方法；不能把其他 SDK 的字段套到它身上。[azcore ResponseError 源码](https://github.com/Azure/azure-sdk-for-go/blob/sdk/azcore/v1.24.0/sdk/azcore/internal/exported/response_error.go)

该版本注释明确说明 `Error()` 的文本内容不是稳定契约。实现会打印方法、地址中的 scheme/host/path、响应状态、错误码和响应体；JSON 会尝试格式化，无法格式化时原样输出。这里没有把请求体打印出来，但**响应体会进入字符串**，不能默认把 `Error()` 当作已脱敏内容。程序判断应读取结构化字段。[azcore Error() 实现](https://github.com/Azure/azure-sdk-for-go/blob/sdk/azcore/v1.24.0/sdk/azcore/internal/exported/response_error.go#L112)

## 4. Anthropic：API 错误与传输失败不强行合并

`anthropic.Error` 是对内部 `apierror.Error` 的公共别名。[公共别名](https://github.com/anthropics/anthropic-sdk-go/blob/v2.6.0/aliases.go#L14)

在该版本普通 HTTP 调用路径中，`StatusCode >= 400` 时读取响应并创建这个错误；连接错误直接返回，调用方 Context 结束时返回其错误。读取错误响应体失败也可能直接返回读取错误，所以不能无条件认为“凡是收到了 4xx/5xx，就一定能取得 `*anthropic.Error`”。错误响应构造时从 `request-id` 头取得请求标识。[请求执行与 API 错误构造](https://github.com/anthropics/anthropic-sdk-go/blob/v2.6.0/internal/requestconfig/requestconfig.go#L570)

这个错误具有 `StatusCode`、`Request`、`Response`、`RequestID`、`Message` 等字段，提供 `Type()`、`ErrorCode()` 和 `RawJSON()`。调用方可以根据类型、状态或上游代码处理失败，而不是匹配整段消息。该 API 错误类型本身没有包裹一个传输层原因的 `Unwrap`。[apierror.Error](https://github.com/anthropics/anthropic-sdk-go/blob/v2.6.0/internal/apierror/apierror.go#L13)

其 `Error()` 会输出请求方法、URL、状态、可用标识以及原始响应内容。`DumpRequest`、`DumpResponse` 会遮盖已知敏感请求头，但这不代表请求体、响应体或 URL 自动完成内容脱敏；调用 `DumpRequest(true)` 会包含请求体。是否默认输出这些信息，是 sion-core 需要独立作出的选择。[Error() 与 dump 实现](https://github.com/anthropics/anthropic-sdk-go/blob/v2.6.0/internal/apierror/apierror.go#L59)

本次结论限定在已阅读的 HTTP 请求和错误类型路径，没有穷举其所有 SSE 错误、工具运行器、云厂商集成或重试路径。

## 5. Go 标准库已经提供的基础能力

标准 `error` 不限定只能返回字符串。自定义类型实现 `Error() string` 后，可以同时保存供程序读取的字段；通过 `Unwrap() error` 或 `Unwrap() []error` 保留原因树，`errors.Is` 检查可匹配的错误，`errors.As` 查找可赋值的错误类型。[Go errors 包](https://pkg.go.dev/errors)

`errors.Join` 忽略 nil，全部为 nil 时返回 nil；非空结果实现 `Unwrap() []error`，所以可被 `Is`、`As` 遍历。但 `As` 只返回首次匹配，**并不直接返回全部同类型字段错误**；需要全部字段时，应明确提供集合读取方式。标准 Context 的 `Canceled` 和 `DeadlineExceeded` 也已有统一身份，无需靠错误字符串判断。[errors.Join](https://pkg.go.dev/errors#Join)、[errors.As](https://pkg.go.dev/errors#As)、[Context 错误](https://pkg.go.dev/context#pkg-variables)

## 6. 可以从证据中归纳的共同点

以下是本文对上述源码的归纳，不是三家共同发布的规范：

- 保留 Go 的 `error` 返回形式，再提供少量公共错误类型或接口，让程序读取结构化信息。
- 区分参数问题、操作上下文、远程 API 失败与传输失败，不要求它们都有 HTTP 状态码。
- 嵌套原因通过标准错误链保留；参数汇总同时需要字段路径与完整成员读取方式。
- 错误文本服务于阅读，程序分支依赖稳定类型、字段或标准错误身份。
- 原始响应、错误字符串与脱敏策略是独立问题；本次参考的 SDK 并不具有完全相同的默认输出行为。

这些机制可以通过标准库和项目自己的小型类型实现；以上研究没有发现必须引入某个第三方错误框架才能做到这些事情的依据。

## 7. sion-core 的推荐选择

推荐采用标准 `error`、项目自己的少量公共错误类型，以及标准库 `errors.Is` / `errors.As`。第三方错误框架不是这套设计的前置条件。依据是前文的共同做法；下面的具体类型、分类、字段与默认输出策略属于本项目自己的选择。

目标是让调用方稳定地处理以下问题：输入的哪些字段不合法？失败发生在哪一步？是否有上游响应？能否取得状态码与请求标识？是否因 Context 取消？这些信息不应该只能从英文报错文本中猜测。

### 两个错误类型和一个字段明细结构

| 建议类型 | 是否实现 error | 用途 |
|---|---|---|
| `FieldIssue` | 不要求 | 表达一个具体字段的问题 |
| `ValidationError` | 是 | 一次返回完整的字段问题列表 |
| `Error` | 是 | 表达带调用上下文、分类、上游元信息及底层原因的 SDK 失败 |

普通校验函数可以直接返回 ValidationError。Resolve、adapter 和 Client 等已知调用上下文的位置，可以用 Error 包裹它或其他真正的失败原因。这样调用方既能取得调用信息，也能通过 errors.As 读取底层 ValidationError。

这里没有照搬 AWS 的所有错误层次，也没有要求每个 SDK 错误都必须存在 HTTP 状态。统一的是可识别的契约与原因链，字段问题和远程失败仍各自表达已有信息。

### FieldIssue：指出哪个字段、违反什么规则

| 字段 | 建议类型 | 用途 |
|---|---|---|
| `Field` | string | 字段路径，例如 `provider.id`、`model`、`operation`、`provider.routes[chat].protocol` |
| `Code` | string | SDK 定义的稳定规则标识，例如 `required`、`invalid_value`、`conflict`、`missing_route` |
| `Reason` | string | 面向人的说明，例如 `must not be blank` |

调用方按 Code 和 Field 判断，Reason 可以改善措辞，不承担分类职责。字段路径要保留消息与内容块下标；嵌套校验时在原路径前补充所属位置，而不是丢掉原问题重新生成一条笼统字符串。

先落实 T04 所需路径与规则即可，不预先创建一套覆盖所有模块的数值错误码表。这里也不增加 `Value any` 自动保存全部错误输入：凭证、请求头、消息正文和整个配置对象不属于默认字段明细。

### ValidationError：完整、可枚举的校验结果

建议先只保存 `Issues []FieldIssue`，实现 Error() 生成可读摘要。没有 Issue 时返回真正的 nil，不返回空的 ValidationError，也不把一个具体类型的 nil 指针装进 error 接口返回。

调用方通过 errors.As 取得 ValidationError 后，直接遍历 Issues，就能一次处理全部字段。不要为了拿到所有字段而解析 Error()，也不要只调用一次 errors.As 查找某个字段错误就宣称取得了全部成员。

现有 errors.Join 仍可用于需要保留多个独立 error 的地方。但对外的字段问题应有明确集合，不能把 Join 的字符串作为唯一公共契约。这与 Smithy 为参数错误提供 Errs() 的动机一致；Issues 是本项目建议的简化形式，不是 Smithy 同名字段。

## 8. SDK Error 的字段与分类

### 建议字段

| 字段 | 建议类型 | 用途 |
|---|---|---|
| `Kind` | 自定义 string 类型 | SDK 自己的错误分类，供调用方分支处理 |
| `Op` | string | 失败位置，例如 `provider.Resolve`、`openaichat.Chat`、`ai.Client.Chat` |
| `ProviderID` | string | 已知的入口 ID，未知时为空 |
| `Model` | string | 本次请求的模型 ID，尚未取得时为空 |
| `Operation` | string | 对话或图片生成等业务操作；与表示代码位置的 Op 分开 |
| `Message` | string | SDK 控制的简短说明，不默认使用整段上游响应或底层错误文本 |
| `StatusCode` | int | 已知上游 HTTP 状态；没有响应时为 0 |
| `UpstreamCode` | string | 上游报告的原生错误码，未知时为空 |
| `RequestID` | string | 已知上游请求标识，缺失时为空 |
| `Err` | error | 需要向调用方保留的真实底层原因；允许为空 |

这些字段可以在契约设计时一起明确，实际功能仍按任务实现。当前 Resolve 只填写自己掌握的字段，不伪造状态码、Request ID 或上游代码，也不需要为填写这些字段提前发送 HTTP 请求。

Operation 等上下文在公共错误中使用 string，是为了让错误 package 不依赖 provider 等上层数据类型。不要为通用错误额外引入 Headers、RequestBody、ResponseBody、任意 Data map 或日志实例。

### Kind 与其他 Code 的区别

| 建议 Kind | 覆盖范围 |
|---|---|
| `validation` | 本地请求、参数或配置不符合契约；包括必填字段、缺少操作路由和认证冲突 |
| `transport` | 发送、连接或读取失败；包含被保留原因链的取消与超时 |
| `http` | 上游返回非成功 HTTP 状态；保留可获得的 StatusCode、UpstreamCode、RequestID |
| `decode` | 已收到的数据不能按预期协议解析或缺少必要结构与完成证据 |
| `unsupported` | 显式请求的操作、协议实现或返回内容超出当前支持范围 |

本方案先把请求与配置校验合在 validation；例如默认入口不存在，可通过字段问题的 Code 进一步说明，不急于拆成多个相互重叠的顶层 Kind。它细化了 T05 原有的“配置/校验、传输、HTTP、解码、不支持”规划。

Kind 是 SDK 分类，FieldIssue.Code 是校验规则，UpstreamCode 是服务端原生代码，三个含义不同。401、429 等仍通过 HTTP 状态判断，不给每一种状态再建立一套重复枚举；收到某个状态也不自动触发重试。

### Error 与原因链

Error() 生成受控摘要，Unwrap() 返回 Err。底层 Context 取消或超时保持标准身份，调用方使用 errors.Is 检查；不创建另一套互不兼容的“取消”字符串或新错误替代原始 ctx.Err()。

程序通过 errors.As 读取 Error 或 ValidationError，不依赖整个 Error() 文本，也不只做直接类型断言。错误被其他项目继续包装后，标准错误检查仍应生效。包装的原因会成为调用方可观察的信息，因此只对确实需要保留的原因作公开承诺。[Go 关于包装与公共契约的说明](https://go.dev/blog/go1.13-errors)

同一个失败应保留真实分类。adapter 已产生 http 类 SDK 错误时，Client 不再把它覆盖为一个泛化 validation 错误。需要补充阶段信息时保留原链；避免每经过一个函数就再套一份重复的 SDK Error 并复制状态。

本项目建议默认摘要不输出完整原始数据。这是沿用已有 sion-core 文档的选择，不是对所有成熟 SDK 默认行为的描述。日志由调用方决定；上游非 2xx 的错误体无法解析时，仍保留实际 HTTP 状态和 Request ID，不把已有信息丢成一条纯解码错误。

## 9. 应用到当前 Resolve

假设 Provider.ID 为 `codingplan`，model 和 operation 都为空。推荐分两部分保存：

| 所属位置 | 内容 |
|---|---|
| 外层 Error | Kind 为 validation，Op 为 provider.Resolve；ProviderID、Model、Operation 分别保留 `codingplan`、空字符串、空字符串 |
| 内层 ValidationError 的第 1 项 | Field 为 model，Code 为 required，Reason 为 must not be blank |
| 内层 ValidationError 的第 2 项 | Field 为 operation，Code 为 required，Reason 为 must not be blank |

这样既满足“能够取出三个值”的需求，又明确列出真正有问题的两个字段。Provider.ID 合法，不会也被描述成失败字段。调用方想展示全部问题，可以遍历 Issues；需要调试调用位置和三个已知值，则读取外层 Error。

Resolve 的推荐处理顺序是：逐字段收集 FieldIssue，继续完成可以独立判断的配置检查；有问题时形成 ValidationError，再带上一次调用的上下文返回；没有问题才返回 Target。不要为了使用新错误类型改成只检查第一项就退出。

错误类型只负责表达已有问题，不负责日志、修改输入、发送 HTTP、选择默认入口或执行重试。它不会改变 T04 的业务职责。

## 10. 与 Diagnostics 的关系

仅 usage 异常而回答正常时，继续采用已确认的 Diagnostics 策略，不把统一错误类型误用成“任何异常都让调用失败”。Usage.Validate 将来可以用结构化字段问题报告校验结果，但 adapter 仍应按已有规则保留正常回答、合法计数和 Raw，通过 Diagnostics 交给调用方处理。

FinishReason 继续表达模型如何结束。正常结束、截断、过滤及原生未知原因，不能为了“统一”全部变成 transport 或 http 错误。协议完成证据和不支持内容的检查仍按 T07 的任务范围处理。

## 11. 建议放在哪里

建议新增公共基础 package `ai/aierr`，只依赖标准库。暂不在 ai 入口包或 ai/api 内定义所有通用错误：chat、usage、provider 等 package 需要返回同样的校验结果，却不能反向导入 ai 入口包或 api。

| 建议文件 | 职责 |
|---|---|
| `ai/aierr/validation.go` | FieldIssue、ValidationError 及其可读摘要 |
| `ai/aierr/error.go` | Kind、Error、错误摘要与 Unwrap |

`validation.go` 与 `error.go` 已在 E01 提交 `66d87ec` 创建。依赖关系为 chat / images / usage / provider / api 按需依赖 aierr，aierr 不依赖它们。agent 以后可以检查模型调用传来的这些公共错误，但它自己的工具执行和运行停止语义仍到对应任务定义，不把 ai 的实现层引入 runtime。

这会在 E01 迁移时调整“provider 只依赖标准库”的字面约束：届时允许它额外依赖这个只依赖标准库的公共错误 package；T04 阶段仍使用标准库，其他分层约束保持。T05 原计划放在 ai/api/errors.go 的通用调用错误应由 E01 放到 aierr，api/errors.go 只有真实协议专属职责时再使用，不先增加转发别名或重复类型。

## 12. 从当前阶段怎样落地

T04 的目标解析、E01 的公共类型与 Resolve 迁移、以及 T05 的公开协议与 HTTPDoer 契约已经完成，提交分别为 `7b8b0f5`、`66d87ec` 与 `04ddcb1`。下一步继续 T06。T01—T03 的校验迁移仍按下面的后续步骤单独进行。

| 小步骤 | 本次实现内容 | 验收重点 |
|---|---|---|
| 1 | 先定义 FieldIssue、ValidationError | 无问题返回 nil，多字段可完整遍历，Error 文案改变不影响字段判断 |
| 2 | 在 E01 定义 Kind、Error 与 Unwrap，迁移既有 Resolve | 错误表达改变，已验收的目标解析行为不变；标准 errors.As 能读到两层类型 |
| 3 | 统一 T01—T03 的本地校验输出 | 内容块、消息、请求嵌套时路径不丢、错误不漏，保留已有合法性规则 |
| 4 | 在 T05—T08 逐步填写调用错误信息 | 上游状态与原因保留，取消可 errors.Is 判断，已知非 2xx 信息不因错误体损坏而丢失 |
| 5 | Client 与 runtime 接通后验证包装行为 | 上层包装不破坏已有类型、分类、底层原因和非致命诊断策略 |

主线仍为 T01—T47，另设独立编号 E01，不在一个练习中完成全部迁移。E01 可以一次定义已明确的公共字段，再让已经完成的 Resolve 使用它们，其余位置按模块逐步接入。不要在迁移完成前宣称整个 SDK 已经统一。

本次只有源码研究与设计文档，未修改用户正在编写的 Provider 或 Resolve，未运行新方案的 Go 行为测试，也未提交或推送代码。后续单测应特别覆盖：所有字段问题可枚举、Context 错误可穿透、上层包装仍可 As/Is、没有上游响应时 StatusCode 为 0、错误默认摘要不包含测试凭证，以及 usage 诊断不令可用回答失败。
