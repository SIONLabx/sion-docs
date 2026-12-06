<!-- 第一阶段手写任务卡：从统一文本消息逐步完成一次非流式模型调用与 usage 返回。 -->

# 第一阶段：完成第一条文本调用

状态（2026-12-06）：**第一阶段（T01—T09 + E01）全部代码实现已完成，端到端本地文本调用里程碑已在 `64787dd` 跑通！** 其中 T01（`79700f2`）、T03（`5fae0a6`）、T04（`7b8b0f5`）、E01（`66d87ec`）、T05（`04ddcb1`）、T06（`bdc8769`）、T07（`9c09a75`）、T08（`b62ac32`）、T09（`64787dd`）均已通过本地行为与契约验证（临时单测按用户要求在验证后删除）；T02 实现已提交为 `21a7df5`（独立单测待补，其字段与缺失语义已在 T07/T09 联调中验证）；各卡理解核对问题保留待交流。下一项主线开发任务进入第二阶段 [T10：从字节流读出完整 SSE 帧](02-stream-tools.md#t10从字节流读出完整-sse-帧)。目标是让调用方配置一个入口，使用 SDK 组织纯文本消息，通过 OpenAI Chat Completions 协议获得完整文本结果、usage 和调用元信息。先用本地 HTTP 服务验证；真实模型调用另行确认入口与模型，不作为每个小任务的前置条件。

主线编号保持 T01—T09，当前建议实施顺序为 T01 → T02 → T03 → T04 → E01 → T05 → T06 → T07 → T08 → T09。E01 是 T04 完成后的独立错误契约任务，T04 本身不依赖它。每次只拿一张需求卡实现、测试和审阅，完成后再细化下一张；本文件的字段和方法名称是建议，尚未发布为稳定 API。

本阶段不实现流、工具、图片调用、思考控制与思考内容块、Agent Runtime、自动重试或全套模型目录。共享 Usage 在 T02 一次定义基础、缓存、思考和图片计数字段。源码已有文件骨架，不需要为了填满文件而提前增加接口。

## T01：统一的纯文本消息

状态：功能验证通过，基线为提交 `79700f2`；临时单测按用户要求在验证后移除。前置任务：无。详见独立任务卡 [T01：调用方可以构造统一的纯文本消息](T01-text-messages.md)。单块可以为空，整条消息必须至少有一块包含实际内容；所有校验问题汇总返回。

## T02：用量缺失与零必须可以区分

**状态：实现已提交为 `21a7df5`，编译检查通过，待行为验收。前置任务：T01。用户可见目标：** 调用方可以判断模型确实报告了 0 token，还是根本没有报告；不会收到 SDK 编造的精确总量。字段解释、实现提示和验收矩阵见独立任务卡 [T02：保留模型返回的用量，区分缺失与零](T02-usage.md)。

**实现位置：** [ai/usage/usage.go](../../../sion-core/ai/usage/usage.go) 及该 package 的行为测试。

| 字段/能力 | 建议与语义 |
|---|---|
| `Usage.InputTokens` | 可选 int64；表示包含缓存输入在内的输入总量 |
| `Usage.OutputTokens` | 可选 int64；表示包含推理输出在内的输出总量 |
| `Usage.TotalTokens` | 可选 int64；保留上游报告值，缺失时不自动补齐 |
| `Usage.CacheReadTokens` / `CacheWriteTokens` | 两个可选 int64；输入缓存读写明细，已包含在统一 InputTokens 内 |
| `Usage.ReasoningTokens` | 可选 int64；思考明细，已包含在 OutputTokens 内 |
| `Usage.GeneratedImages` | 可选 int64；上游报告的生成图片数量，单位为张，与 token 分开 |
| `Usage.Raw` | 可选原始 usage JSON；只承载用量对象，不装入整个请求、响应或 headers |
| `Validate` | 检查已提供的计数非负；不要求每个字段都存在，不用一个等式强迫上游填齐字段 |

**方案与模式：** 普通数据结构即可，可选计数优先用指针表达。整个 usage 是否存在由 T03 的可选结果字段表达；本任务无需通用 Optional 类型、计费策略或累加器。原始 JSON 由 adapter 填充；若提供接收字节数据的构造帮助，应复制数据，避免调用方修改原切片改变已保存用量。

输入包含缓存、输出包含推理是 sion-core 的统一语义选择。缓存与推理明细字段在本任务一起定义，不能再次加到总数；图片数量不加入 token 计数。不同上游若采用不同口径，需要 adapter 换算，不能只根据字段名直接复制。

**范围：** 一次定义七个可选计数与 Raw，并完成各计数的非负校验。实际字段映射由 T07 等协议响应任务实现，流累计快照在 T12，Agent 逐次记录与汇总在 T20，图片操作与计数映射在 T38—T40；本期不计费。Total 缺失时即使能够计算也保持缺失，推导值以后另行提供并标明来源。

**验收场景：**

1. 七个计数都缺失时可表达“上游未提供明细”，不会自动变成零。
2. 任意一个计数明确为 0，其他计数缺失时，调用方能够区分；七个字段均需覆盖。
3. 只有 input 和 output 时，total 仍保持缺失；上游 total 存在时原样保留。
4. 已知计数为负数时报错，不归零掩盖异常；合法原始用量对象可保留其未知字段。
5. 缓存、思考明细不重复加入父计数，图片数量不加入 token 总量；只有明细时不反推缺失的父计数。

**Pi 对照与取舍：** 阅读 [Usage，types.ts:459](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L459) 和 [parseChunkUsage，openai-completions.ts:1508](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1508)。该 Pi 路径将 cacheRead/cacheWrite 从 input 中分离，并为若干缺失字段采用零。sion-core 选择包含式输入计数和显式缺失状态，不复制这段计算逻辑，也不搬入价格表。

## T03：表达一次请求和完整结果

**状态：实现已通过本地功能验证，临时测试按用户要求删除，实现已提交并推送为 `5fae0a6`；学习核对问题保留。前置任务：T01、T02。用户可见目标：** 调用方明确提出“让哪个模型基于哪些历史回答”，拿到可再次保存为历史的 Assistant 消息及相关结果。字段用途、请求校验、结束原因、非致命诊断及本次验证记录见独立任务卡 [T03：表达一次请求和完整结果](T03-request-response.md)。

**实现位置：** [ai/chat/request.go](../../../sion-core/ai/chat/request.go)、[response.go](../../../sion-core/ai/chat/response.go)。

| 字段/能力 | 建议与语义 |
|---|---|
| `Request.Model` | string，必填；只判断是否为空白，不裁剪或改写非空模型 ID |
| `Request.Provider` | string，可省略；空值表示使用 Client 的显式默认入口 |
| `Request.Messages` | 有序的 Message 切片；必填，逐条调用 T01 的校验 |
| `Request.Validate` | 结构校验，错误定位到消息/块；不解析入口，不推测模型能力 |
| `Response.Message` | 可选 Assistant 消息；有内容时完整保留，用于展示和下一轮历史；上游明确没有内容时允许缺失，不能构造假消息 |
| `Response.Usage` | 可选 Usage；nil 表示整个 usage 没有报告，内部字段仍各自可选 |
| `Response.FinishReason` | 规范化原因，本期区分 stop、length、content_filter、unknown 等已有语义；unknown 不等于正常完成 |
| `Response.RawFinishReason` | 保留原生结束原因；不能只留下归一化值 |
| `Response.ID`、`RequestID` | 分别表示响应对象 ID 和上游请求追踪 ID，不相互替代 |
| `Response.Model` | 上游实际报告的模型标识；未报告可为空，不自动用请求模型伪装成报告值 |
| `Response.Diagnostics` | 非致命提示列表；例如 usage 中存在不可用计数，调用方可以据此记录日志 |
| `Diagnostic.Code`、`Field`、`Reason` | 分别表示稳定分类、统一字段位置与可读原因；先定义最小载体，参数调整字段到 T28 扩充 |

**方案与模式：** 普通数据契约与显式校验。消息承担内容，Response 承担本次调用结果；不另建返回字符串的第二条主路径。失败通过 Go error 表达，错误分类在 T05 定义；不能用空响应和空错误表示失败。上游明确过滤等状态即使没有消息，也要保存结束原因与已有用量；缺少内容不能单独作为成功的证据。

仅 usage 异常时，后续 adapter 保留正常可用的回答和合法计数，将异常计数置为 nil，保存 Raw 并添加 Diagnostics。Usage.Validate 只返回校验结果；日志由调用方决定，统计异常不自动升级为模型调用失败。

**范围：** 暂不增加工具、推理和采样字段；System Prompt 通过 T01 的 system 消息表达，避免此时产生两份来源。以后添加 Temperature 等选项时必须保留未设置与显式 0 的区别。chat 不导入 provider、api 或 ai 入口包。

**验收场景：**

1. 请求模型为 `deepseek/deepseek-v4-pro` 时保留完整字符串；不据前缀选择入口。
2. Model 为空白或 Messages 为空时返回结构错误；非法第 2 条消息能定位到对应位置。
3. Provider 留空与显式设置都可表达；是否存在默认入口留给 T09 的 Client 判断，T04 只解析选定入口。
4. 没有 usage、没有上游 model 和 request ID 的结果仍能表达这些缺失；不编造字段。
5. length 和未知结束原因不会被归成 stop，原始原因可检查；响应文本能够作为 Assistant 历史保存。
6. 响应契约能够同时表达正常回答与 usage 诊断；实际异常计数处理在 T07 的响应回放中验证。

**Pi 对照与取舍：** 阅读 [AssistantMessage，types.ts:585](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L585) 和 [Context，types.ts:786](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L786)。学习完整回答与历史的联系；Go 方案单独定义 Response 包装，当前不照搬 Pi 的全部运行字段。

## T04：从入口配置解析一次调用目标

**状态：功能验收通过，理解核对待完成；临时测试按用户要求在验证通过后删除。前置任务：T03。用户可见目标：** 未提前注册的新模型 ID 也能通过已配置入口解析出调用目标，入口、协议与模型不再混为一谈。字段、参数、解析规则、分步提示与验收矩阵见 [T04：从入口配置解析一次调用目标](T04-provider-target.md)。

**实现位置：** [ai/provider/provider.go](../../../sion-core/ai/provider/provider.go)、[target.go](../../../sion-core/ai/provider/target.go)。本期无需填写 model.go 和 capabilities.go。

| 字段/能力 | 建议与语义 |
|---|---|
| `Provider.ID` | 入口的本地标识，用于配置查找；不是厂商品牌枚举 |
| `Provider.BaseURL` | 含 API 前缀的绝对 HTTP(S) 地址；实际调用使用的地址，不能由模型名称推导 |
| `Provider.Headers` | 调用方额外请求头，建议使用 http.Header；Resolve 复制到 Target，T09 构造 Client 时再隔离长期配置 |
| `Provider.Auth` | 可选静态认证材料；可用 HeaderName、Prefix、Value 表达 header 认证，本期覆盖 Bearer 与无认证本地服务 |
| `Provider.Routes` | 以 Operation 为键的路由配置；本期只实现 chat，但不能把所有操作约定为同一个协议 |
| `Route.Protocol`、`Route.Path` | 显式协议标识与端点路径；本期填写 Chat Completions 及相应路径 |
| `Target` | 一次调用的解析结果：ProviderID、原始 Model、Operation、Protocol、最终 Endpoint、包含认证的独立 Headers |
| `Resolve` | 接收明确的入口配置、模型 ID 和操作，返回 Target 或配置错误；不做网络请求 |

**方案与模式：** 配置解析函数即可，不建模型注册中心。统一规定 BaseURL 是 API 前缀，Route.Path 是追加的端点路径，例如以 `/v1` 结尾的 BaseURL 追加 `/chat/completions`；处理连接处一个斜杠，不能用会丢弃 `/v1` 的路径替换规则。协议 ID 是显式路由信息，不从 URL 猜测。

Auth 和 Headers 若同时设置同名认证 header，本期直接报告配置冲突，避免静默覆盖。Target 含敏感连接材料，不默认序列化、记录日志或塞进错误；调用请求单独复制 headers。provider 只依赖标准库，不导入 chat、api 或具体 adapter。

**范围：** 一个入口的确定性解析；不实现 OAuth、凭证文件发现、模型级覆盖、fallback、能力探测或专有 compat 合并。入口查找与默认入口选择由 T09 的 Client 完成。

**验收场景：**

1. 一个未注册、带斜杠的模型 ID 可解析，Model 原样保留。
2. BaseURL 包含 `/v1` 时最终 Endpoint 不丢失前缀，也不重复斜杠或 `/v1`。
3. chat 路由缺失、协议为空或地址格式非法时返回配置错误，不发网络请求。
4. 两个入口可以将同一个模型 ID 指向不同协议；模型名不参与协议选择。
5. 修改本次调用的 headers 不改变 Provider 的共享配置；认证冲突能明确定位。

**Pi 对照与取舍：** 阅读 [createProvider，models.ts:1077](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L1077)。学习把连接与协议组合成入口的职责；sion-core 不要求模型目录注册，也不搬入 Pi 的环境凭证发现与自动推断规则。

## T05：定义协议接口、HTTP 注入点与错误

**状态：功能实现与本地契约验收已完成，提交并推送为 `04ddcb1`，临时单测按用户要求在验证后删除，理解核对待完成。前置任务：T03、T04，以及已完成的 [E01：统一错误契约](E01-unified-errors.md)。用户可见目标：** 内置协议与用户自己的协议实现能接到同一调用入口，网络和错误行为可以在本地验证。字段、接口和验收记录见独立任务卡 [T05：定义协议接口、HTTP 注入点与错误](T05-protocol-http.md)。

2026-12-05，公共错误类型已由 [E01](E01-unified-errors.md) 放入只依赖标准库的 ai/aierr，提交 `66d87ec`。T05 复用它，不在 api 中再定义第二份通用调用错误。本节的错误分类、元信息与原因保留目标不变；HTTP 状态、上游错误码和请求标识仍等真实响应路径填写。

**实现位置：** [ai/api/chat.go](../../../sion-core/ai/api/chat.go)、[transport.go](../../../sion-core/ai/api/transport.go)、[errors.go](../../../sion-core/ai/api/errors.go)。

| 字段/能力 | 建议与语义 |
|---|---|
| 对话协议接口 | adapter 的 `Chat` 只有 `Stream`，返回 `chat.Stream`。完整 Response 由 `api.Complete` 打开流后取 `Result`，不在 `Complete` 里循环 `Next`。adapter 不另写一个直接返回 Response 的方法 |
| `HTTPDoer` | 仅要求标准 HTTP 请求/响应语义的 Do 方法，使 `net/http.Client` 可以直接满足，不包装成全新网络栈 |
| 调用错误 `Kind` | 区分配置/校验、传输、上游 HTTP、响应解码或不支持的响应语义 |
| `StatusCode`、`Code`、`RequestID` | 分别保存已知上游 HTTP 状态、原生错误码、请求标识；没有上游响应时不要编造 |
| `Cause` / `Unwrap` | 保留底层原因，允许 errors.Is/errors.As 检查取消、超时和具体错误 |
| 安全的错误摘要 | 描述阶段与原因；默认不输出 headers、凭证、请求体和完整提示词 |

**方案与模式：** 采用 Adapter 边界与构造注入，接口由需求驱动，保持最小。api 可以导入 provider、chat；不能导入 openaichat 等实现。HTTPDoer 由 adapter 构造时接收，context 传到实际 HTTP request；不要将 context 长期存到 Client 字段中。

**范围：** 定义流式对话接口、消费流得到完整结果的函数，以及错误约定。当前不实现事件读取和 SSE。图片仍是另一组接口。没有自动重试、全局插件注册器或中间件流水线。

**验收场景：**

1. 标准 `net/http.Client` 能直接用于 HTTPDoer；最小模拟实现也能替换它。
2. 测试 adapter 只导入公开数据契约和 api，即可满足协议接口，不需要 ai 入口包。
3. 包装后的 context 取消或超时仍可通过 errors.Is 判断。
4. 上游 HTTP 错误保存状态和 request ID；传输错误没有状态时不伪装成某个 HTTP 状态。
5. 错误默认字符串不包含用于测试的凭证或请求 headers。

**Pi 对照与取舍：** 阅读 [ProviderStreams，types.ts:319](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L319)、[complete，compat.ts:269](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/compat.ts#L269) 和 [ProviderRequestOptions，types.ts:160](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L160)。协议模块只实现流，`complete` 消费 `stream().result()`。DeepSeek Harness 的 `LlmAdapter` 同样只有 `stream`。Go 方案照这个形状：adapter 只有 `Stream`，`Complete` 打开流后取 `Result`，HTTP 执行点使用标准 HTTPDoer。流的事件和读取留到 T11。

## T06：把统一文本请求转换为原生请求

**状态：功能实现与本地请求构造验收已完成，提交并推送为 `bdc8769`，临时单测按用户要求在验证后删除，理解核对待完成。前置任务：T05（已在 `04ddcb1` 完成）。用户可见目标：** 调用方只构造统一消息，adapter 输出正确的 Chat Completions 请求，无需手拼厂商 JSON。详细分步约束、错误分类、参考源码对照与验收记录见独立任务卡 [T06：把统一文本请求转换为原生请求](T06-openai-chat-request.md)。

**实现位置：** [openaichat/messages.go](../../../sion-core/ai/api/openaichat/messages.go)、[request.go](../../../sion-core/ai/api/openaichat/request.go)，请求样本保存在本 adapter 的 testdata/requests。

| 转换对象 | 建议与语义 |
|---|---|
| `messages.go` 类型与函数 | 非导出的 `wireMessage`、`wireContentPart`，以及 `convertMessages`、`mapRole`、`convertContent`（保留外层顺序和角色；本期 `system` 映射为 `"system"`；单块编码为字符串，多块编码为块数组） |
| `request.go` 类型与函数 | 非导出的 `wireRequest`（显式 `"stream": false`），以及 `buildWireRequest`、`newHTTPRequest`、`requestError`（校验 Target/Request 一致性、克隆请求头、设置 JSON 内容类型，不读环境变量，不执行网络） |

**方案与模式：** Adapter 内部的纯转换逻辑，原生请求类型留在本 package。默认 system → system；需要 developer 角色的目标，必须在后续兼容任务中显式配置并测试，不能基于模型名偷偷切换。已知当前无法满足的要求返回明确错误。

**范围：** 普通非流式文本消息；不实现 tools、reasoning、图片或通用 map 参数透传。格式依据见 [已整理的协议文档](../protocol-request-examples.md)；默认 system 的具体写法可参照 [DeepSeek 文本请求](../examples/requests/deepseek-chat-text.json)。现有 OpenAI 文本示例采用 developer，不能直接当成本任务 system 默认配置的逐字快照。新增示例也必须是完整可解析的 JSON，并标明来源及验证方式。

**验收场景：**

1. System/User/Assistant 历史转换后角色与内容顺序一致，system 没有被改为 developer。
2. 单文本与两个文本块分别编码，空格/换行不变；不能把两块偷偷合并。
3. 带斜杠的模型 ID 完整出现在请求中；不附加工具、推理或流参数。
4. 请求路径保留 BaseURL 的 API 前缀；认证与 JSON 内容类型符合显式配置。
5. 非法消息在构造请求前被拒绝，没有网络副作用；原生 JSON 可被标准解析器解析。

**Pi 对照与取舍：** 阅读 [buildParams，openai-completions.ts:785](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L785) 和 [convertMessages，:1178](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1178)。学习原生参数与消息转换的分工；Pi 本路径以流为核心且包含许多兼容分支，本任务只提取文本转换职责。

## T07：还原完整回答、usage 与错误

> 细化实施卡：[T07：还原完整回答、usage 与错误](T07-openai-chat-response.md)

**状态：功能验证已完成（`9c09a75`），理解核对待完成。前置任务：T02、T03、E01、T05、T06。用户可见目标：** 调用方获得完整且含义明确的响应；有结果被截断或格式不受支持时能够发现。

**实现位置：** [openaichat/response.go](../../../sion-core/ai/api/openaichat/response.go)，响应样本保存在本 adapter 的 testdata/responses。

| 处理对象 | 建议与语义 |
|---|---|
| Assistant content | 转成统一 Message；只对当前能够完整表达的文本成功返回 |
| 原生 finish_reason | 同时保存 RawFinishReason 与规范化 FinishReason；length 和未知原因不能当作 stop |
| usage | 缺失整体与缺失计数分别保留；按 T02 口径映射合法计数，异常计数置为 nil，Raw 与 Diagnostics 保留原始数据及原因 |
| id/model/header 中 request ID | 分别映射到结果元信息，缺失时不编造 |
| 非 2xx 错误体 | 尽力提取原生错误码与安全摘要；即使错误体非法也保留 HTTP 状态与 request ID |
| 未知成功响应内容 | 明确返回当前不支持的响应错误，不能丢掉未知块后以普通文本成功返回 |

**方案与模式：** 小的解码与映射函数，不需要策略工厂。HTTP 2xx 只代表传输层成功，仍需检查响应结构与可表示的语义。本期若出现工具调用、推理块或无法表达的非文本内容，明确报告未实现；缺少选择、消息或必要结束证据也不能变成空字符串成功。

回答与 usage 分开解码和检查，避免仅 usage 的类型或数值异常使正常可用的回答丢失。只有统计异常时，通过 T03 的 Diagnostics 返回提示，保持调用成功；整份响应无法解析等调用故障仍返回 error。

**范围：** 只处理本阶段请求对应的完整非流式文本响应；不实现 SSE、工具参数拼接或失败自动重试。出现多个实际候选结果时，本期不静默只取第一个，先报当前不支持多候选响应；后续有明确需求再扩展返回契约。

**验收场景：**

1. 正常文本响应保留文本、结束原因、ID、上游 model 和已知 usage。
2. usage 整体缺失、其中一项缺失、明确为 0 三类样本返回不同的缺失状态。
3. length 与未知 finish_reason 保留原值，均不被归为 stop。
4. 2xx 非法 JSON、空候选、多个候选、未知内容块分别明确失败，不静默丢内容。
5. 非 2xx 的合法/非法错误体都保留可获得的 HTTP 状态和 request ID，默认错误摘要不输出凭证。
6. 缓存、思考明细在已报告、明确为 0、缺失时分别保留，不与输入或输出重复相加；Total 缺失不自动补齐。
7. 回答正常而 usage 中存在负数、不可转换类型或整数溢出时，保留回答与合法计数，异常计数为 nil，Raw 和诊断可检查，不仅因此返回调用错误。

**Pi 对照与取舍：** 阅读 [响应字段与 usage 处理，openai-completions.ts:548](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L548)、[parseChunkUsage，:1508](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1508) 和 [mapStopReason，:1556](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1556)。这些 Pi 位置处理流增量；本任务借鉴映射职责，使用完整响应解码和 sion-core 的缺失语义，不复制增量读取循环。

## T08：adapter 完成一次 HTTP 调用

> 细化实施卡：[T08：adapter 完成一次 HTTP 调用](T08-openai-chat-adapter.md)

**状态：功能验证已完成（`b62ac32`），理解核对待完成。前置任务：T05、T06、T07。用户可见目标：** 通过一个可注入 HTTP 客户端的 adapter 完成一次文本调用，并能正确取消和释放连接资源。

**实现位置：** [openaichat/adapter.go](../../../sion-core/ai/api/openaichat/adapter.go)、[adapter_test.go](../../../sion-core/ai/api/openaichat/adapter_test.go)。只有确有共享职责时才提取到 ai/internal/httpx，本期不强制使用空骨架文件。

| 方法/职责 | 建议与语义 |
|---|---|
| adapter 构造 | 接收 HTTPDoer；拒绝无效依赖，或采用一个文档明确的默认值，不每次请求重新创建客户端 |
| Chat | 校验请求与目标，调用 T06 构造，再执行 HTTPDoer，使用 T07 还原结果 |
| context | 传给实际 HTTP 请求；开始前已取消时不发请求，执行期间取消能终止等待/读取 |
| 资源所有权 | 一旦取得响应，由 adapter 在成功和失败路径关闭 Body |
| 失败传播 | 包装阶段信息并保留 Cause；不在错误后自行换协议、换模型或重试 |

**方案与模式：** 用组合实现 adapter，注入 HTTPDoer；不使用模板方法继承体系。HTTPDoer 契约遵循标准库行为，adapter 负责本次请求和响应 Body，调用方负责长期 HTTP 客户端配置。

**范围：** 一次非流式 HTTP 请求。超时通过 context 或调用方的 HTTP 客户端配置提供，不额外引入后台重试和 goroutine 池。测试以本地 HTTP 服务和可控的 HTTPDoer 为主，不调用真实付费入口。

**验收场景：**

1. 本地服务收到预期请求，返回固定样本后得到 T07 约定的完整结果。
2. 请求前取消以及等待响应时取消均返回可识别的 context 错误，不继续处理为成功。
3. 非 2xx、非法 JSON、读取 Body 失败都返回对应错误；已取得的 Body 被关闭。
4. 一次调用只发一次 HTTP 请求，错误不会触发隐式重试或切换协议。
5. 同一 adapter 可以复用，调用间的模型、消息和 headers 不串到另一请求。

**Pi 对照与取舍：** 阅读 [请求发起与 signal 传递，openai-completions.ts:361](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L361)。学习请求选项向下传递；Go 实现使用 context、HTTPDoer 与显式 Body 生命周期。Pi 的流循环不是本次必须实现的内容。

## T09：通过 ai.Client 完成统一调用

> 细化实施卡：[T09：通过 ai.Client 完成统一调用](T09-ai-client-chat.md)

**状态：功能验证已完成（`64787dd`），理解核对待完成。前置任务：T04、E01、T05、T08。用户可见目标：** 普通调用方配置入口后直接调用 Client；高级调用方能够注入自己的协议实现。

**实现位置：** [ai/config.go](../../../sion-core/ai/config.go)、[client.go](../../../sion-core/ai/client.go)、[builtins.go](../../../sion-core/ai/builtins.go)、[chat.go](../../../sion-core/ai/chat.go)。

| 字段/能力 | 建议与语义 |
|---|---|
| `Config.Providers` | 按 ID 保存入口配置，构造 Client 时验证重复或无效配置 |
| `Config.DefaultProvider` | 显式默认入口 ID；不根据 map 顺序或模型名称挑选入口 |
| `Config.HTTPClient` | HTTPDoer，供内置 adapter 复用；默认值与超时责任需写清楚 |
| 自定义 Chat adapter 配置 | 按协议 ID 注入实现；显式配置可以替换该 ID 的内置实现，规则固定并测试 |
| `NewClient` | 验证并复制必要配置，装配内置 adapter，再应用显式注入，不做网络探测 |
| `Client.Chat` | 校验 Request → 选择入口 → Resolve Target → 按 Protocol 查实现了 `api.Chat` 的 adapter → 调用 `api.Complete`。要逐条事件时调用同一个 adapter 的 `Stream` |

**方案与模式：** Client 是少量公开方法的门面；adapter 是策略实现，协议 ID 到实现的映射完成分派。使用普通配置与构造注入，不需要依赖注入容器、全局可变注册表或按模型名编写 switch。

配置在 Client 构造后视为固定。消息、结果和运行状态属于每次调用；Client 不能替调用方保存对话历史。自定义 adapter 的契约只依赖公共 package，具体实现不能反向导入 ai 入口包。

**范围：** 接通本阶段一个非流式文本操作；预设、模型级覆盖、能力矩阵和其它协议后续逐步加入。examples/chat 的可运行示例可在完成本任务时由你补充，凭证从调用方传入，不写进仓库。真实入口验证要另行记录实际协议、模型与时间；本地测试通过不代表真实网关兼容性已确认。

**验收场景：**

1. 调用方只配置一个默认入口并构造 Request，就可经 Client 完成本地文本调用，收到 usage 和元信息。
2. Provider 为空时使用显式默认值；显式选择另一入口时不再使用默认入口。
3. 默认入口缺失、指定入口不存在或协议实现未注册时明确失败，并且没有 HTTP 请求。
4. 未注册的新模型 ID 能原样发送；同一模型 ID 换入口时按入口路由选择协议。
5. 显式注入的测试 adapter 能替换对应内置实现；Client 不需要识别它的具体类型，调用之间没有历史或配置串扰。

**Pi 对照与取舍：** 阅读 [streamSimple 分派，models.ts:929](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L929) 和 [createProvider，:1077](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L1077)。借鉴统一入口到协议实现的分派；sion-core 的普通调用无需模型注册，也不把多轮工具循环塞进 Client.Chat。

## 第一阶段的交付边界

每张卡交付手写实现、针对公开行为的测试、简短取舍说明与实际验证结果。任务状态只能在实现并验收后更新；这些任务卡和既有骨架都不是功能完成证明。

T09 完成后进入 T10–T15 的流和工具历史，然后进入最小 Agent Runtime；其余参数、协议和图片能力按总路线展开，不要求现在冻结所有字段。上述 Pi 链接全部固定在提交 `d5b3de22d0e24a3e9c38a9410d3329b099717283`，借鉴的是职责与证据，不是要求逐行复刻。
