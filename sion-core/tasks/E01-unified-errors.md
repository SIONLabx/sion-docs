<!-- E01 独立任务：在 T04 功能完成后手写公共错误类型并迁移既有 Resolve，不生成 Go 实现。 -->

# E01：独立实现 SDK 统一错误契约

状态：公共错误类型与 Resolve 迁移已完成，理解核对待完成。更新于 2026-12-05。实现提交并推送为 `66d87ec`。前置任务：[T04：解析调用目标](T04-provider-target.md)的功能与验收完成。建议顺序为 T04 → E01 → T05；T04 不依赖本任务，也不以实现 aierr 为验收条件。主线仍为 8 个阶段、47 个任务，另增加本张独立任务卡 E01，不调整原 T 编号。

设计依据见 [统一错误处理参考与推荐方案](../error-handling.md)。该文档负责记录成熟 SDK 的证据和取舍，本卡负责说明实现步骤。`ai/aierr` 的公共类型和 `provider.Resolve` 的错误表达已在 `66d87ec` 落地。T01—T03 的校验、HTTP 执行和上游错误解析仍按后续任务推进，不把这次完成说成整个 SDK 的错误都已统一。

## 这次要完成什么

调用方收到 SDK 错误后，既能直接打印可读说明，也能通过标准 errors.As、errors.Is 判断错误类型、读取全部字段问题、检查取消或超时。

例如，Resolve 的 model 和 operation 都为空时，调用方能取得两条问题，分别定位 model 和 operation；同时仍可读取本次的 ProviderID、Model、Operation。合法的 Provider.ID 不会被误报为错误字段。

本卡先完成公共错误类型，再迁移已经通过 T04 功能验收的 Resolve。旧的 Message、ContentBlock、Request、Usage 校验后续逐个迁移，HTTP 执行与上游错误解析仍按 T05—T08 推进。T04 当前先沿用 fmt.Errorf / errors.Join 完成解析逻辑，错误类型的改造全部归 E01。

## 文件与依赖

建议由你手动创建 validation.go、error.go 两个实现文件，并按项目约定在第一行写清职责。测试文件和已有接入位置也列在下面，随相应步骤完成：

| 建议文件 | 职责 |
|---|---|
| `ai/aierr/validation.go` | FieldIssue、规则常量、ValidationError 及其可读说明 |
| `ai/aierr/error.go` | Kind、分类常量、Error，以及调用摘要和底层原因的保留 |
| `ai/aierr/validation_test.go` | 校验集合和调用方读取方式的行为测试 |
| `ai/aierr/error_test.go` | 错误包装、分类、元信息、原因链和摘要的行为测试 |
| [ai/provider/target.go](../../../sion-core/ai/provider/target.go) | 在已有 Resolve 校验中使用新契约 |

aierr 是公共基础 package，只依赖标准库。provider、chat、usage、api 可以按需依赖它，aierr 不反向依赖它们。错误中的业务操作使用 string，避免为了引用 Operation 类型而导入 provider，造成循环依赖。

在本任务迁移时，再将 provider 的依赖扩展为还可以使用只依赖标准库的 aierr。T04 实现阶段仍只需要标准库；provider 不依赖 chat、api、ai 入口包等约束始终保留。

这次使用普通结构体和标准错误链即可，不需要引入错误框架、全局注册表、日志组件或错误处理 interface。先完成必要字段与三个方法；本卡不要求构造函数或链式调用。

## 第一步：定义 FieldIssue

FieldIssue 表示一个字段的一条校验问题。它是普通数据结构，本卡不要求它实现 error。

| 字段 | 建议类型 | 用途与例子 |
|---|---|---|
| `Field` | string | 定位 SDK 输入字段，例如 `provider.id`、`model`、`operation` |
| `Code` | string | 稳定的校验规则标识，供程序判断 |
| `Reason` | string | 面向人的具体说明，例如 `must not be blank` |

字段名不是上游厂商的错误码。Field 使用校验对象的字段路径，Code 使用 SDK 自己的规则，Reason 可以改善措辞。业务判断不要依赖 Reason 的完整文本。

### 本次可以一起定义的规则常量

| 建议常量 | 值 | 何时使用 |
|---|---|---|
| `CodeRequired` | `required` | 必填项没有提供，或字符串为空、纯空白 |
| `CodeInvalidValue` | `invalid_value` | 已提供的值不满足约束，例如 BaseURL 格式不合法 |
| `CodeConflict` | `conflict` | 两个配置来源相互冲突，例如重复配置认证头 |
| `CodeMissingRoute` | `missing_route` | 没有当前操作对应的路由 |

Code 先使用 string，常量统一既有规则的拼写。无需为自定义校验规则建立强制注册表，也不预先列出所有未来错误。

同一个字段可以产生多条不同问题，不自动按 Field 去重。字段检查的顺序和问题插入的顺序保持一致；不要为了显示错误重新排序消息或输入数据。

### 路径约定

| 校验位置 | Field 示例 |
|---|---|
| Resolve 的入口 ID 参数 | `provider.id` |
| Resolve 的模型参数 | `model` |
| Resolve 的操作参数 | `operation` |
| 入口地址 | `provider.base_url` |
| chat 路由的协议 | `provider.routes[chat].protocol` |
| 认证值 | `provider.auth.value` |

消息与内容块迁移时继续保留下标，例如 `messages[1].content[0].type`。嵌套问题需要补充路径时，复制明细再加前缀，不原地修改已经返回的内层错误集合。

FieldIssue 不增加自动保存输入的 Value 字段。需要记录 ProviderID、Model、Operation 时，放在后面的调用上下文中；Auth.Value、完整 headers 和消息正文不属于默认错误明细。

先完成本步骤并组装两条具体问题：model 的 required，operation 的 required。此时不需要同时完成 Error 类型。

## 第二步：定义 ValidationError

ValidationError 表示一次校验中发现的全部字段问题。

| 字段 | 建议类型 | 用途 |
|---|---|---|
| `Issues` | `[]FieldIssue` | 按检查顺序保存所有问题，供调用方完整遍历 |

需要实现的方法是 `func (e *ValidationError) Error() string`。它使这个类型满足标准 error 接口：签名中的 Error 是 Go 要求的方法名，返回的是人能读懂的说明。

### Error() 应该做什么

把 Issues 中的 Field、Code、Reason 组成可读文本，保留顺序。可以采用下面的显示形式；标点不是对外的程序判断契约：

```text
model [required]: must not be blank
operation [required]: must not be blank
```

即使 Issues 为空，Error() 也应能返回诸如 `validation failed` 的兜底文本。但空集合不应作为业务校验失败返回：校验函数先判断是否有问题，没有问题就返回真正的 nil。

### 调用方怎样读取全部问题

调用方的目标类型是 `*aierr.ValidationError`，用 errors.As 找到它，再遍历 Issues。方法使用指针接收者时，As 的目标变量也按这个指针类型声明，再把目标变量的地址传进去。

不要把“一个内容块一个错误，然后 Join”当成唯一公开结构。errors.As 只返回首次匹配；一个 ValidationError 保存完整 Issues，调用方才能直接取出所有字段。ValidationError 本身不要求实现 Unwrap，因为 FieldIssue 是数据明细，不是一组底层原因。

errors.Join 仍可用于组合真正独立的 error。它和这个字段集合的用途分开；本次不需要把 FieldIssue 逐个变成 error 再 Join。

### nil 的返回规则

校验函数只在 Issues 非空时创建并返回 ValidationError。不要先声明一个 nil 的 `*ValidationError`，再将它直接作为 error 返回；那可能得到一个不等于 nil 的接口值。

建议先验证：两个字段问题可完整读取，顺序正确；无问题时调用方判断 err 为 nil。暂时不把已经实现的 T01—T03 全部改一遍。

## 第三步：定义调用错误 Error

ValidationError 负责具体字段，Error 负责一次 SDK 失败的上下文、分类和原因。

### Kind 与常量

Kind 建议以 string 为底层类型。以下五个分类可以一次定义：

| 建议常量 | 值 | 用途 |
|---|---|---|
| `KindValidation` | `validation` | 本地请求、参数或配置校验失败 |
| `KindTransport` | `transport` | 连接、发送、读取失败，或原因链中的取消、超时 |
| `KindHTTP` | `http` | 上游返回非成功 HTTP 状态 |
| `KindDecode` | `decode` | 响应无法按预期协议解析，或缺少必要结构与完成证据 |
| `KindUnsupported` | `unsupported` | 当前没有所需实现，或不能表达、满足显式能力要求 |

401、429 等状态保存在 StatusCode，不为每个 HTTP 状态再定义一个 Kind。字段问题的 Code 和上游原生代码也不与 Kind 混用。

### Error 的字段

| 字段 | 建议类型 | 用途与零值 |
|---|---|---|
| `Kind` | Kind | SDK 失败分类，由创建错误的位置明确填写 |
| `Op` | string | 代码中的失败位置，例如 `provider.Resolve`；未知时为空 |
| `ProviderID` | string | 已知入口 ID，未取得时为空 |
| `Model` | string | 本次请求模型的原始值，未取得时为空 |
| `Operation` | string | 业务操作，例如 chat；未取得时为空 |
| `Message` | string | SDK 控制的简短说明，例如 `validation failed` |
| `StatusCode` | int | 实际取得的 HTTP 状态；没有响应时为 0 |
| `UpstreamCode` | string | 上游报告的原生错误码，缺失时为空 |
| `RequestID` | string | 上游请求标识，缺失时为空 |
| `Err` | error | 要保留的底层原因；没有独立原因时允许为 nil |

这些字段可以一起定义。Resolve 只填写自己知道的部分；HTTP 字段等到 adapter 真正取得响应时填写，不为了填满结构体提前联网。

Op 和 Operation 含义不同：`provider.Resolve` 是代码位置，`chat` 是要执行的业务操作。ProviderID、Model、Operation 用于描述这一次调用，不意味着这些字段本身都存在问题。

### 两个必要方法

| 方法签名 | 职责 |
|---|---|
| `func (e *Error) Error() string` | 返回受控、可读的错误摘要 |
| `func (e *Error) Unwrap() error` | 返回实际保存的 Err，保留标准原因链 |

Error() 可以先使用 Message 作为摘要，Message 为空时用 Kind 生成可读说明；两者都为空时提供非空兜底说明。Op 非空时附上失败位置，不要求打印所有上下文字段。

当 Err 中存在 ValidationError 时，可以附上其字段问题文本，让直接打印错误的人也能看出哪个字段有问题。其他底层原因不要未经处理就整段拼入摘要；需要检查原始原因的调用方可以通过标准错误链读取。

例如，下面是一种可接受的显示结果，不要求逐字照搬：

```text
provider.Resolve: validation failed
model [required]: must not be blank
operation [required]: must not be blank
```

Error() 不负责打印日志，不修改 Err，也不从 Err.Error() 反向解析状态码或字段。SDK 创建的摘要与字段原因不输出认证值、完整请求头、请求体或原始响应体；上游原生说明也不能直接假设为安全文本。

Unwrap() 直接表达底层原因。Context 取消或超时的原始错误应能穿过这层包装，分别由 errors.Is 检查 context.Canceled、context.DeadlineExceeded；不重新生成一条同文字的新错误替代它。

先用人工创建的原因验证包装行为即可，不需要实现 HTTP 客户端、重试或上游错误解析器。

## 第四步：迁移已完成的 Resolve

前提是 [T04](T04-provider-target.md)的目标解析已经验收。本步骤保留其职责、已有校验规则和成功行为，只替换错误的表达形式：

1. 逐字段检查，收集 FieldIssue；例如 ID、model、operation 分别判断空白，不用一条笼统错误代替三个独立结果。
2. 继续做可以独立完成的检查。操作为空时跳过依赖它的路由查找，不制造重复问题；地址非法时跳过地址拼接。
3. 收集到问题后，以 ValidationError 保存全部 Issues。
4. 用外层 Error 保存 KindValidation、provider.Resolve 和本次入口、模型、操作，将 ValidationError 保存在 Err 中。
5. 返回零值 Target 和该错误。没有问题时沿用 T04 已验证的成功路径，生成真实 Target。

### 具体输入与预期结果

输入的 Provider.ID 为 `codingplan`，model 为空，operation 为空。假设其他可独立检查的入口配置有效：

| 检查对象 | 结果 |
|---|---|
| Provider.ID | 合法，不产生 FieldIssue |
| model | 一条 Field 为 model、Code 为 required 的问题 |
| operation | 一条 Field 为 operation、Code 为 required 的问题 |
| 返回的 Target | 零值，不能作为可调用目标使用 |
| 外层 Error | Kind 为 validation，Op 为 provider.Resolve |
| 外层上下文 | ProviderID 为 codingplan；Model 与 Operation 保持原始空字符串 |
| 外层 Err | 内层 ValidationError，包含上述两条问题 |

调用方先取得 Error，能够读取你希望保留的三个原值；再取得 ValidationError，能够精确处理两个错误字段。只打印摘要和读取结构化明细是两种消费方式，信息都来自同一份错误。

Resolve 可以仍然返回 `(Target, error)`，无需把返回类型改成 `*aierr.Error`。标准 error 返回形式允许调用方继续包装，errors.As / Is 仍可检查。

## 怎样分几次完成

| 小步骤 | 交付内容 | 先验证什么 |
|---|---|---|
| 1 | FieldIssue、四个规则常量 | 能明确表达 model 和 operation 的不同问题 |
| 2 | ValidationError 及 Error() | 全字段列表、顺序、可读说明与真正的 nil 返回 |
| 3 | Kind、五个分类常量、Error 及 Error()/Unwrap() | 两层类型可 As，Context 原因可 Is，元信息保持原样 |
| 4 | 将已完成的 Resolve 校验迁移到新契约 | 上下文与字段问题分开，继续汇总独立问题，不改变目标解析规则 |

每一步完成后可以先交审阅。公共类型能够单独在 aierr 中测试；Resolve 迁移时需复测 T04 已通过的成功、路由、地址和请求头行为，确认没有回归，不需要同时迁移全部旧模块。

## 验收场景

| 场景 | 应观察到的行为 |
|---|---|
| 两条字段问题 | errors.As 得到一个 ValidationError，可从 Issues 完整读取两项 |
| 三个必填参数同时空白 | 三项分别列出，不只返回第一项，也不漏掉后续项 |
| Provider.ID 合法，其余两项空白 | 只列两个字段问题，三个原值仍能从外层上下文读取 |
| 同字段不同规则、多个有序问题 | 明细全部保留，顺序稳定，不自动去重 |
| 没有字段问题 | 校验函数返回真正的 nil，不是包含 nil 指针的 error 接口 |
| ValidationError 被 SDK Error 包裹 | errors.As 能分别找到外层 Error 和内层 ValidationError |
| SDK 错误又被调用方用 `%w` 包裹 | 两种类型仍可 As，字段与元信息不丢失 |
| Err 是 context.Canceled 或其包装错误 | errors.Is 能识别取消；超时原因同样覆盖 |
| Err 为 nil | Unwrap 返回 nil，Error() 仍可读取已保存的错误摘要 |
| 纯本地校验失败 | StatusCode 为 0，UpstreamCode、RequestID 不被编造 |
| 人工构造 HTTP 错误样例 | 已填的状态、原生代码、请求标识可直接读取；不声称已经完成原生解析 |
| 底层原因文本带测试凭证或响应体 | 默认 Error() 不自动拼出这些原始内容，底层原因仍可被显式检查 |
| 嵌套字段加前缀的后续迁移 | 不修改内层已有集合，不丢消息和块下标；本卡可先保留为后续验收项 |

测试关注调用方能观察到的类型、字段、原因链和原值，不用一整段固定英文文案代替行为断言。摘要可以检查是否包含 Op 和必要字段，避免标点调整导致所有测试失效。

先运行 `go test ./ai/aierr` 验证新 package；Resolve 接入并可编译后运行 `go test ./ai/provider` 和 `go test ./...`。T04 的 `target_test.go` 已在功能验收通过后按用户要求删除，当前 `ai/provider` 无测试文件；迁移 Resolve 时若要复测成功、路由、地址和请求头行为，需要重新写公开 Resolve 的行为测试。记录是独立错误类型测试、Resolve 集成验证还是全仓编译检查，不因为一种通过就宣称另外两种已经完成。

## 与后续任务的分工

| 位置 | 后续动作 |
|---|---|
| T01—T03 的校验 | 逐个迁移为结构化问题集合，补充对应行为测试；保留已有合法性规则，不在迁移时顺手改变角色或空内容策略 |
| T05 | 公开协议契约复用 aierr；通用调用错误不在 api 中再定义第二份 |
| T07 | 根据真实响应填写错误元信息；保留 HTTP 失败已有信息，正常回答仅 usage 异常时继续返回 Diagnostics |
| T08 | 保留实际网络、读取、取消与超时原因，取得响应后仍负责关闭 Body |
| T09 | 补充 Client 调用信息，保留 adapter 已有分类，不每经过一层就重建一份相同 SDK Error |
| Agent Runtime | 以后按运行与工具任务定义业务语义，并保留模型错误链；正常结束原因继续使用结果契约 |

本卡不把 FinishReason、Diagnostics 改成失败。只因 usage 异常而使正常回答不可用，会违反已有约定；错误类型统一不会改变这一点。

## 参考与理解核对

先读 [研究文档](../error-handling.md)的 AWS 参数集合、Go 错误链和本项目推荐方案部分。对应的一手来源包括 [Smithy 参数错误](https://github.com/aws/smithy-go/blob/v1.28.8/validation.go)、[AWS 错误链指南](https://docs.aws.amazon.com/sdk-for-go/v2/developer-guide/handle-errors.html)及 [Go errors](https://pkg.go.dev/errors)。参考项目的版本与适用边界已在研究文档记录；本卡中的 aierr、FieldIssue 与字段命名是 sion-core 的设计选择。

审阅时尝试解释：FieldIssue 为什么不必实现 error？ValidationError 为什么保存全部 Issues？errors.Join 与字段集合各自适合哪里？Error() 与 Unwrap() 为什么承担不同职责？Op 与 Operation 为什么分开？底层错误被包装后，调用方为什么还可以 As/Is？

完成标准是公共类型、方法和实际行为验证；理解问题保留为学习核对，不预先标记掌握。

## 本次实现记录

2026-12-05，公共类型与 Resolve 迁移已提交并推送为 `66d87ec`。

| 位置 | 已落地的内容 |
|---|---|
| `ai/aierr/validation.go` | FieldIssue、四个规则常量、ValidationError 及按原顺序生成的可读说明 |
| `ai/aierr/error.go` | Kind、五个分类常量、Error 的摘要与 Unwrap |
| `ai/provider/target.go` | 逐项收集 FieldIssue；有问题时返回零值 Target，外层保存 validation、`provider.Resolve` 和原始入口、模型、操作 |

字段路径使用 `provider.id`、`model`、`operation`、`provider.base_url`、`provider.routes[chat].protocol`、`provider.auth.value` 这一类稳定路径。入口 ID 放在外层 `ProviderID`，不再写进 `provider(id=...)`。空或纯空白用 `required`，已提供但不满足约束用 `invalid_value`，重复配置用 `conflict`，当前操作没有路由用 `missing_route`。Code 在看见原值的检查点选定，不根据 Reason 的句子反推。成功时的地址拼接、请求头、认证和输入隔离保持 T04 已验收的行为。

删除单测前核对这些行为：

- `go test ./ai/aierr` 通过，覆盖字段问题的顺序、两层 `errors.As`、`Unwrap`、取消与超时，以及摘要不带出底层凭证。
- `go test ./ai/provider` 通过，覆盖成功路径、路由、地址、请求头、认证，以及各检查的 Field、Code、Reason。
- Resolve 迁移后 `go test ./...` 通过。随后只把 Code 改成检查点显式选择，并复测了 `./ai/aierr` 与 `./ai/provider`。

用户要求删除单测后再提交，因此 `66d87ec` 不包含 `*_test.go`。全仓测试没有在删除测试之后再跑一遍。T01—T03 的校验还没有迁移，HTTP 状态、上游错误码和请求标识也还没有从真实响应填入。
