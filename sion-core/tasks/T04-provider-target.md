<!-- T04：指导手写入口配置与单次调用目标解析，提供字段语义和验收提示，不生成 Go 实现。 -->

# T04：从入口配置解析一次调用目标

**功能验收通过，理解核对待完成。** 验收基线为 `sion-core` 提交 `7b8b0f5`。前置任务：[T03：请求与完整结果](T03-request-response.md)，实现已提交并推送为 `5fae0a6`。所属阶段：[第一条文本调用，T01—T09](01-first-chat.md)。更新于 2026-11-29。临时行为测试按用户要求在验证通过后删除。T02 的行为验收仍为独立待办。

2026-11-08 范围确认：T04 只完成入口配置与目标解析，沿用现有 fmt.Errorf / errors.Join 表达错误并汇总独立问题，不要求创建 aierr 或结构化错误类型。统一错误契约单独放入 [E01：独立实现 SDK 统一错误契约](E01-unified-errors.md)，在 T04 功能与验收完成后实施；缺少这些新类型不影响 T04 验收。

## 这次要解决什么问题

T03 的 Request 已经能表达“使用哪个入口、哪个模型、哪些消息”。接下来需要确定：这个入口使用什么协议、请求发到哪里、附带哪些请求头。

例如，模型 ID 为 `deepseek/deepseek-v4-pro`，调用方选定了本地名为 `codingplan` 的入口。SDK 应当按照该入口的配置得到调用目标，完整保留模型 ID；模型名里的 `deepseek/` 不会让 SDK 自动改用 DeepSeek 官方地址。

本任务完成后，输入一个已经选定的 Provider、模型 ID 和操作，可以得到 Target。它是一份供后续 adapter 使用的单次调用配置。本次不发送 HTTP 请求，也不验证网关是否真的支持这个模型。

```mermaid
flowchart LR
    A["Request.Provider / 显式默认入口"] --> B["Client 选择 Provider：T09"]
    B --> C["Resolve：T04"]
    D["原始 Model + Operation"] --> C
    C --> E["Target：协议、地址、请求头"]
    E --> F["Client 按 Protocol 找 adapter：T09"]
```

## 先区分四个概念

| 概念 | 回答的问题 | 本任务中的例子 |
|---|---|---|
| Provider | 从哪一个已配置的入口调用？ | 本地入口标识 `codingplan` |
| Model | 希望入口调用哪个模型？ | `deepseek/deepseek-v4-pro` |
| Operation | 这次要做什么？ | `chat`，表示对话；图文理解以后也属于这个操作 |
| Protocol | 按什么格式交互？ | `openai-chat`，本项目建议的 Chat Completions 协议标识 |

这些协议标识是 SDK 内部的配置值，不是发送给上游的请求字段，也不是厂商提供的模型清单。同一模型 ID 可以在两个入口分别配置不同协议，不能根据模型 ID 或 URL 猜测协议。

一个入口未来可以同时有 chat 和图片生成路由。即使这次只实现 chat，也将协议放在操作对应的 Route 上，避免以后把入口拆成多套重复配置。

## 文件与推荐方案

| 文件 | 本次职责 |
|---|---|
| [ai/provider/provider.go](../../../sion-core/ai/provider/provider.go) | Operation、Protocol、Provider、Route、Auth 的定义 |
| [ai/provider/target.go](../../../sion-core/ai/provider/target.go) | Target 的定义，以及 Resolve 的校验、地址拼接和请求头整理 |
| [ai/provider/model.go](../../../sion-core/ai/provider/model.go) | 本次保持骨架；可选模型描述与模型级覆盖以后实现 |
| [ai/provider/capabilities.go](../../../sion-core/ai/provider/capabilities.go) | 本次保持骨架；模型能力声明以后实现 |

推荐普通结构体加一个配置解析函数。调用方只需要提供配置、读取结果；地址拼接、认证冲突与请求头复制集中在 Resolve 内部。不需要为这些数据定义 Go interface，也不要求 Builder、NewProvider 或模型注册中心。

provider 只依赖标准库，不导入 chat、images、api、ai 入口包或具体 adapter。T09 的 Client 从 Request 中取出必要值再调用 Resolve，不能让 provider 为了读取 Model 而导入 chat。

## 第一步：定义入口配置

### Operation 与 Protocol

建议两个类型都以 string 为底层类型，分别表达操作与协议，避免在函数参数中把它们混用。

| 建议定义 | 值或约束 | 用途 |
|---|---|---|
| `OperationChat` | `chat` | 当前需要的对话操作 |
| `ProtocolOpenAIChat` | `openai-chat` | 当前要接通的 Chat Completions 协议 |
| 自定义 Protocol 值 | 非空、非纯空白，原样保留 | 给后续显式注入的 adapter 留出配置方式 |

Resolve 检查操作是否有对应路由、协议是否填写，不检查某个协议的 adapter 是否已经注册。后者由 T09 负责。当前只验收 chat 路径；能保存其他协议标识，不代表已经实现该协议的调用。

### Provider

| 字段 | 建议类型 | 用途与约束 |
|---|---|---|
| `ID` | string | 本地入口标识，不能为空或纯空白；与 Request.Provider 对应，合法值原样保留 |
| `BaseURL` | string | 含 API 前缀的绝对 HTTP(S) 地址，例如 `http://127.0.0.1:8080/v1` |
| `Headers` | `http.Header` | 调用方提供的额外请求头，可省略；该类型能保存同名头的多个值 |
| `Auth` | `*Auth` | 可选静态 header 认证配置；nil 表示不由这个字段添加认证 |
| `Routes` | `map[Operation]Route` | 按操作保存路由；本次至少需要 chat 对应的配置 |

Provider 不保存本次的 Model 或 Messages。同一个入口可被多次调用复用，每次模型与消息由请求决定。

### Route

| 字段 | 建议类型 | 用途与约束 |
|---|---|---|
| `Protocol` | Protocol | 显式协议标识，不能为空或纯空白 |
| `Path` | string | 追加在 BaseURL 后的普通端点路径，例如 `/chat/completions`；不能为空 |

本期一个操作对应一条路由；如果希望同一模型使用另一协议，可以另配一个入口 ID。按请求切换同一入口内的多条候选路由、自动 fallback、模型级覆盖都留待真实需求出现后再扩展。

### Auth

| 字段 | 建议类型 | 用途与约束 |
|---|---|---|
| `HeaderName` | string | 放置凭证的请求头名称，例如 `Authorization` 或 `x-api-key`；Auth 非 nil 时不能为空或纯空白 |
| `Prefix` | string | 可选前缀，例如 `Bearer`；填写时前后不带空白 |
| `Value` | string | 调用方传入的凭证值；Auth 非 nil 时不能为空或纯空白，不自动 trim |

组合规则要固定：Prefix 为空时直接使用 Value；非空时，在 Prefix 与 Value 之间插入一个空格。例如，`Authorization`、`Bearer`、`test-token` 对应 `Authorization: Bearer test-token`；`x-api-key`、空前缀、`test-token` 对应 `x-api-key: test-token`。

这里的 `test-token` 仅用于本地配置样例。SDK 不从协议或厂商名称推断认证方式，也不读取环境变量补齐凭证。无认证的本地服务可以使用 nil Auth；调用方也可以在 Auth 为 nil 时通过 Headers 显式提供认证头。

先完成这些类型和字段，并尝试用表格中的具体值组装一个 Provider。暂时不需要同时实现 Resolve。

## 第二步：定义 Target 与 Resolve

Target 表示已经解析好的单次调用目标，建议使用以下字段：

| 字段 | 建议类型 | 用途 |
|---|---|---|
| `ProviderID` | string | 来自选定 Provider 的本地标识 |
| `Model` | string | 本次请求的模型 ID，原样保留 |
| `Operation` | Operation | 本次操作 |
| `Protocol` | Protocol | 该操作路由中显式配置的协议 |
| `Endpoint` | string | BaseURL 与 Route.Path 组合后的最终地址 |
| `Headers` | `http.Header` | 本次调用独立使用的有效请求头，已经包含显式配置的认证 |

Target 不再保存第二份 Auth，以免后续 adapter 面对两套认证来源。它的 Headers 包含敏感材料，不默认把整个 Target 序列化或打印进错误。

建议 Resolve 的参数和返回值为：`Resolve(p Provider, model string, operation Operation) (Target, error)`。这里只说明函数契约，由你手写实现。

| 参数 | 由谁提供 | 需要注意什么 |
|---|---|---|
| `p` | 已选定的一个入口 | T04 不接收入口列表，不负责查找默认入口 |
| `model` | 请求的 Model | 不要求预先注册，拒绝空白但不改写原值 |
| `operation` | 调用入口决定 | 例如 Client.Chat 以后明确传入 OperationChat，不从模型名推断 |

成功时返回可用的 Target 与 nil。配置存在问题时返回零值 Target 与 error；不要返回一份看似可以继续调用的半成品目标。

## 第三步：完成解析规则

### 1. 检查基本输入与对应路由

检查 Provider.ID、model、operation 是否为空或纯空白。模型 ID 包含 `/` 是合法情况，不能要求它属于某个厂商或模型目录。

使用 operation 精确查找 Routes；找不到就报告缺少该操作路由。找到后检查该条 Route 的 Protocol 与 Path。不把“路由未配置”改成默认使用 Chat Completions，也不在本任务检查 adapter 是否已经装配。

本期 Resolve 校验选中的路由；整个 Client 配置与全部入口的检查由 T09 组织。操作为空时，不必继续生成一条含义重复的“空操作路由不存在”错误。

### 2. 组合最终地址

先确定本项目的规则：BaseURL 是 API 前缀，Route.Path 是追加路径。路径是否以单个 `/` 开头，都不表示替换 BaseURL 已有的路径。

| BaseURL | Route.Path | 应得到的 Endpoint |
|---|---|---|
| `http://127.0.0.1:8080/v1` | `/chat/completions` | `http://127.0.0.1:8080/v1/chat/completions` |
| `http://127.0.0.1:8080/v1/` | `chat/completions` | `http://127.0.0.1:8080/v1/chat/completions` |
| `http://127.0.0.1:8080` | `/chat/completions` | `http://127.0.0.1:8080/chat/completions` |
| `http://127.0.0.1:8080/api/v3` | `/chat/completions` | `http://127.0.0.1:8080/api/v3/chat/completions` |

这些是本地地址的纯解析示例，不表示对应端口已有服务。SDK 不自动添加 `/v1`，调用方应把版本前缀放在配置的一处；也不靠字符串替换猜测并删除配置中看似重复的版本段。

BaseURL 需要有 http 或 https scheme 和非空主机，不接受相对地址、URL 内嵌用户名密码、查询串或片段。本期 Route.Path 只表达普通端点路径，不接受绝对 URL、以 `//` 开头的地址、查询串、片段或 `.`、`..` 路径段；检查时应考虑 URL 解码后的路径。

可以阅读标准库 [net/url.JoinPath](https://pkg.go.dev/net/url#JoinPath)，理解如何在已有 URL 路径后追加元素。注意它会清理点路径，因此要先按约定校验输入；单纯解析成功也不代表地址满足上述约束。不要直接把以 `/` 开头的路径交给 URL 的引用替换规则，导致 `/v1` 等前缀丢失。

### 3. 整理请求头与认证

先把 Provider.Headers 复制到本次调用的新 map，再处理认证。即使输入 Headers 为 nil，也建议返回可写的非 nil Target.Headers，方便后续请求构造使用。

请求头名称不区分大小写。整理时可以统一成标准名称；如果原始 map 同时包含 `X-Client` 与 `x-client` 这样的重复键，本期明确报告配置冲突，避免结果依赖 map 遍历顺序。每个名称下原有多个值的顺序需要保留。

Auth 非 nil 时，先校验 HeaderName、Prefix、Value，再检查 Headers 中是否已经存在同名头。`Authorization` 和 `authorization` 算同名；只要键存在就算冲突，即使它的值为空。不能只根据读取到的值是否为空判断是否存在，也不能静默覆盖调用方传入的认证。

本期关注头名称非空、认证前缀格式和认证来源冲突；完整 HTTP 头字符合法性在 T06 的请求构造中继续处理，不在这里增加通用校验工具包。

### 4. 保持输入与调用之间独立

`http.Header` 底层包含 map 和切片。只复制 map，里面的值切片仍可能共享；可以阅读 [Header.Clone](https://pkg.go.dev/net/http#Header.Clone)，避免自己漏掉这一层。

至少需要保证：修改 Target.Headers 的键或某个值切片，不影响 Provider；同一个 Provider 连续 Resolve 两次，两个 Target 的请求头互不影响；之后修改原 Provider.Headers，也不改变已经得到的 Target。

直接用结构体字面量组装 Provider，不会自动复制调用方传入的 map。T04 在 Resolve 时隔离 Target；T09 构造长期复用的 Client 时，再复制入口配置、Routes、Headers 等必要材料。不要把这两次复制的职责混为一谈。

### 5. 汇总可独立检查的问题

可以沿用 T03 的方式收集错误，最后统一返回。模型空白、BaseURL 非法和已存在路由的 Protocol 为空等问题，能够独立判断时一起报告；地址解析失败后不再继续拼接地址。

错误应指出配置位置，例如 `provider(id=codingplan).base_url`、`provider(id=codingplan).routes[chat].protocol` 或 `provider(id=codingplan).auth`。本任务使用普通 Go error；完成后再由独立的 E01 迁移错误契约，T05/T09 复用它。

报错描述字段与原因即可，不附带凭证值、完整 headers 或原始 BaseURL。尤其不要将 URL 解析错误中可能包含的原始输入直接暴露到最终错误文本，也不要在校验出错时打印整个 Provider 或 Target。

## 一个完整的解析样例

以下是具体的 SDK 配置与期望结果，使用本地测试地址，不是上游协议请求体，也不要求此时实现配置文件的 JSON 读写。

| 输入项 | 具体值 |
|---|---|
| Provider.ID | `codingplan` |
| Provider.BaseURL | `http://127.0.0.1:8080/v1` |
| Provider.Headers | `X-Client: sion-core-demo` |
| Provider.Auth | HeaderName 为 `Authorization`，Prefix 为 `Bearer`，Value 为 `test-token` |
| Provider.Routes 中的 chat | Protocol 为 `openai-chat`，Path 为 `/chat/completions` |
| model | `deepseek/deepseek-v4-pro` |
| operation | `chat` |

| 输出字段 | 期望结果 |
|---|---|
| Target.ProviderID | `codingplan` |
| Target.Model | `deepseek/deepseek-v4-pro` |
| Target.Operation | `chat` |
| Target.Protocol | `openai-chat` |
| Target.Endpoint | `http://127.0.0.1:8080/v1/chat/completions` |
| Target.Headers | 包含 `X-Client: sion-core-demo`、`Authorization: Bearer test-token`，且与输入独立 |

完成后换一个任意非空模型 ID，仍应能解析成功。同名模型在另一个入口改配 `anthropic-messages` 与 `/messages` 时，解析结果应跟随配置变化；这只验证配置表达，不代表 Anthropic adapter 已实现或模型已被入口支持。

## 怎样拆成几次小需求

| 顺序 | 本次只做的事情 | 自查提示 |
|---|---|---|
| 1 | 写出 Operation、Protocol、Provider、Route、Auth | 每个字段保存哪一种信息？模型为什么不放在 Provider？ |
| 2 | 加入 Target 和 Resolve 的基本输入、路由检查 | 能否接收未注册模型，并明确指出缺失的路由？ |
| 3 | 完成 URL 校验与端点拼接 | `/v1` 是否保留？不同首尾斜杠是否得到同一个目标？ |
| 4 | 加入请求头复制、静态认证、冲突检查及错误汇总 | 一次调用修改 headers，会不会影响另一次调用？ |

每一步写完可以先交我审阅，再继续下一步。无需一口气完成所有规则；也不用为了先填满文件而编写 Client 或 adapter。

## 验收场景

| 场景 | 应观察到的行为 |
|---|---|
| 完整有效入口与未注册模型 | Resolve 成功，Model 原样保留 |
| 非空模型字符串两端带空白 | 不擅自裁剪；原值保留，与 T03 规则一致 |
| Provider.ID、model 或 operation 为空或纯空白 | 返回对应字段错误 |
| Routes 为 nil、空 map，或缺少请求操作 | 返回路由缺失，不推断默认协议 |
| 路由 Protocol 为空或纯空白 | 返回该路由字段错误 |
| 自定义非空协议 ID | Resolve 保留它；实现是否存在交给 T09 判断 |
| 上表四种地址组合及首尾斜杠变化 | 保留 API 前缀，不由 SDK 自动插入或删除版本段 |
| BaseURL 为相对地址、无主机或非 HTTP(S) | 返回地址配置错误 |
| BaseURL 含内嵌认证、query 或 fragment | 明确拒绝，错误不泄露其中的测试凭证 |
| Route.Path 为空、绝对 URL、带 query/fragment 或点路径段 | 返回路径配置错误，不替换主机或丢弃 API 前缀 |
| Auth 为 nil、Headers 为 nil | 可以解析，得到独立可写的 Headers，不添加认证 |
| Bearer 与无前缀 header 认证 | 分别得到约定的 header 值，不读取额外凭证来源 |
| Auth 非 nil 但必需字段空白 | 返回认证配置错误，不静默退回无认证 |
| Auth 与 Headers 存在同名头，包含大小写差异及空值 | 返回认证冲突，不覆盖已有头 |
| Headers 同时包含仅大小写不同的重复键 | 明确返回冲突，不依赖 map 遍历顺序 |
| 修改 Target.Headers、其中的值切片或原 Provider.Headers | 输入与输出互不影响，两次 Resolve 的结果也互不影响 |
| 多个可独立判断的配置错误同时出现 | 一次返回所有这些问题，并能定位字段，不输出秘密值 |
| 同一模型在两个入口配置不同协议 | 各自返回对应路由，模型名不参与选择 |
| 成功与失败路径 | Provider、Routes、Auth、Headers 和模型原值都不被修改；不访问网络 |

行为测试曾放在 ai/provider/target_test.go，通过公开 Resolve 检查结果与输入独立性。本任务不需要真实 API Key、不访问真实模型，也不需要先运行本地 HTTP 服务。

验收当时的检查命令为 `go test ./ai/provider` 和 `go test ./...`。没有行为测试时，只能记录编译通过，不能把整个 T04 标为验收完成。该文件已在验证通过后按用户要求删除；当前工作树以 `go test ./...` 确认编译，历史测试源码见提交 `7b8b0f5`。

## 本次功能验收记录

2026-11-29 在 `sion-core/main` 的 `7b8b0f5` 上逐项核对了上表 19 个场景。下列测试均从公开的 `provider.Resolve` 入口调用。[当时的行为测试源码](https://github.com/SIONLabx/sion-core/blob/7b8b0f59896161c94aea7bfa121f0c3af237ec61/ai/provider/target_test.go)

| 核对内容 | 观察结果 |
|---|---|
| 模型、操作与路由 | 未注册模型及其首尾空白原样保留。同一模型配置在两个入口时，分别得到各自路由的协议和端点。空参数、缺失路由和空协议均定位到对应字段。 |
| 端点地址 | 六组拼接样例得到预期地址，包括保留 `/v1` 和 `/api/v3`。非法 BaseURL、绝对路由、查询串、片段及编码后的点路径段均返回配置错误。 |
| 认证与请求头 | Bearer 和无前缀认证产生预期值。普通头之间、普通头与认证头之间的大小写冲突均被检出，包含头名有内部空格的回归样例。 |
| 配置隔离与失败结果 | 每次调用得到可独立修改的头 map 和值切片。失败返回零值 Target，多个独立问题可一次定位，错误文本未包含测试凭证。 |

在源码仓库根目录复验：

- 保留临时测试时，`go test ./ai/provider -cover -count=1 -v` 通过，语句覆盖率为 99.0%。
- 当时 `go test ./... -count=1` 和 `go vet ./...` 均通过。

经用户明确授权，验证通过后删除 `ai/provider/target_test.go`。删除后再次执行 `go test ./... -count=1`，`ai/provider` 无测试文件，全仓编译检查通过。

验收范围为本地配置解析。当时的下一项开发任务是 [E01 统一错误契约](E01-unified-errors.md)；该任务的公共类型与 Resolve 迁移已在 2026-12-05 提交 `66d87ec` 完成。

## 与后续任务怎样衔接

| 任务 | 后续负责什么 |
|---|---|
| T05 | 定义接收 Target 的公开协议契约、HTTPDoer 与调用错误 |
| T06 | 用 Target.Endpoint、Target.Headers 和统一 Request 构造原生 HTTP 请求，设置协议需要的 JSON 内容类型等信息 |
| T08 | 执行一次 HTTP 调用、传递 context、处理失败与关闭 Body |
| T09 | 入口列表、默认入口选择、长期配置复制，以及按 Target.Protocol 分派 adapter |
| T27、T45 | 后续能力声明、入口预设及按需要补充的模型描述或覆盖 |

本次不实现模型注册、能力探测、OAuth、凭证文件发现、自动重试、协议切换或兼容配置合并。只要当前入口与路由配置完整，未知模型也可以得到调用目标；模型是否实际可调用，由后续真实入口验证确认。

## 对照 Pi 阅读

本次直接核对本地 Pi 源码，提交为 `d5b3de22d0e24a3e9c38a9410d3329b099717283`，不是对最新线上版本的声明。

| 源码入口 | Pi 的实现与本项目取舍 |
|---|---|
| [Provider，models.ts:158](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L158) | Pi 的 Provider 同时带连接元信息、认证、模型列表与操作能力；T04 的 Provider 先只表达连接和路由配置 |
| [CreateProviderOptions / createProvider，models.ts:1032](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L1032) | Pi 组合认证、模型目录与实际协议实现；sion-core 将 adapter 的装配留给 T09，不把实现依赖放入 provider |
| [apiFor，models.ts:1106](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L1106) | Pi 的混合协议入口可以按 model.api 查实现；sion-core 本次按显式 Operation 路由得到 Protocol，模型 ID 本身不承担选择职责 |
| [requireProvider / applyAuth，models.ts:843](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L843) | Pi 查找入口并解析、合并认证与请求选项；本项目把入口选择留给 Client，T04 只处理选定入口的静态配置，不搬入其凭证存储或环境发现流程 |

这些取舍是 sion-core 的设计，不是 Pi 已经提供同名 Resolve 或同样冲突规则的证据。Go 标准库用法已通过本地 go doc 核对；本次未验证任何真实供应商接口。

## 完成条件与理解核对

审阅时尝试解释：为什么入口与模型分开？为什么 Protocol 放在 Route？Provider 与 Target 的寿命有什么不同？Headers 为什么要复制两层？为什么 Resolve 不处理默认入口？这些问题作为学习核对保留，不预先标为已掌握。
