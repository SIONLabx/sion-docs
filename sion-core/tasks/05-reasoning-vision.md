<!-- 将可选参数、模型兼容、思考历史和图文输入拆成实现任务。 -->

# 第五阶段：参数差异、思考与图片理解

全部任务待开始。本阶段字段和策略属于 sion-core 的设计建议，不代表各模型都支持这些选项。原生协议事实继续以已有协议文档及开工时核对的目标入口为准。

## T26：表达未指定、显式关闭、零值与推理要求

**前置：T03。文件：ai/chat/options.go、reasoning.go、request.go。**

**需求：** 调用方能准确表达自己的参数意图，SDK 不用猜零值含义。

**字段与方案：** Temperature、TopP 使用可选数值；MaxOutputTokens 使用可选正整数，表示包含推理在内的总输出额度。Reasoning.Mode 的语义为 default/off/on；default 表示未指定，建议用 Go 的空字符串零值表达。省略整个 Reasoning 与 Mode 为零值均表示未指定，已有文本请求仍然有效；未知非空模式应拒绝。Effort 是可选等级，先约定 low/medium/high 的语义标签；BudgetTokens 是可选正整数。标签表达相对意图，不承诺跨模型消耗相同。

建议 Effort/BudgetTokens 只能在 on 时设置；off 不能同时指定等级或预算。等级和预算首版互斥，避免一个请求同时提出两套冲突控制；以后某个协议确有组合需要时再扩展。具体模型的合法范围在 adapter 判断，不给所有模型套上同一温度上限。

用普通选项结构和校验函数；此时不需要 Functional Options、Builder 或通用 Optional 框架。缺省由入口/协议规则处理，绝不把未指定自动解释为关闭。

**验收：**
- Temperature 未指定与显式 0 可区分。
- 原有不设置 Reasoning 的纯文本请求继续通过校验，零值不会变成 off。
- MaxOutputTokens 为 0 或负数明确失败，未指定保持缺失。
- off 加等级、default 加预算、同时指定等级与预算按约定拒绝。
- 明确总输出上限不会被预算逻辑悄悄增大。

**对照：** [Pi 推理与预算差异](../pi-compatibility.md)。本任务只定义意图，不发送任何原生字段。

## T27：为入口和模型添加可解释的能力与覆盖规则

**前置：T04、T26。文件：ai/provider/model.go、capabilities.go、target.go；各 adapter 的 compat.go。**

**需求：** 同一入口的某个模型有特殊规则时，通过配置表达，不修改 Client 的模型名分支。

**字段与方案：** CapabilityState 为 unknown/supported/unsupported，零值选 unknown；按操作表达图片输入、工具、流、推理等已知能力。可选 Model 描述包含模型 ID、路由覆盖、能力与兼容材料。Route 包含协议标识及该协议独立的配置材料；推荐 json.RawMessage 承载，由对应 adapter 的类型化配置构造帮助产生并校验。

覆盖顺序为协议默认 → 显式入口预设 → 入口配置 → 模型级配置 → 本次允许覆盖的参数。可选布尔/数值保留未设置，不能用 false/0 代替“没传”。不同协议的材料不能混合合并。目标解析不修改共享配置。

使用明确合并函数和显式分派，不引入配置继承框架。自定义 adapter 需要的类型保持公开，provider 不导入具体协议。

**验收：**
- 未注册模型仍可使用入口默认路由，ID 原样保留。
- unsupported 的显式要求在发送前失败；unknown 不被误判为不支持。
- 模型覆盖只影响目标模型，后续请求的默认配置不被污染。
- 协议不匹配或拼错的兼容项明确失败，不能被静默忽略。

**对照：** [目录中的覆盖规则](../01-directory-structure.md)、[Pi compat Schema](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/compat-schema.ts)。不复制 Pi 的全部字段，也不根据模型 ID 自动选择预设。

## T28：在 Chat Completions 中处理思考控制与输出

**前置：T02、T15、T26、T27。文件：ai/api/openaichat/compat.go、options.go、response.go、stream.go；ai/chat/content.go、event.go、response.go。**

**需求：** 相同的“关闭思考”或“high”等意图，可以按入口的实际格式发送，返回的思考与答案也能完整保存。

**字段与方案：** 协议配置明确 ReasoningFormat、支持的模式、等级映射、预算支持及已知范围；先实现当前 DeepSeek/目标网关确实需要的格式。复用 T03 已定义的 Diagnostic.Code、Field、Reason，本卡增加 Requested、Applied，区分调用方意图、实际发送值和上游报告。默认策略 strict：无法表达显式要求就报错；允许调整必须显式启用并返回诊断。

采用配置驱动的转换函数。默认不自动升档、不丢参数、不在失败后改用另一个协议。

本卡同时定义公共 Thinking 内容块与对应增量事件，解析完整响应和流中的思考字段。已核对的 reasoning_content 等别名按配置归一化，不重复拼接同一内容；可见思考、文字答案、工具调用按原生可确定的顺序保存，必要原生重放材料完整保留，T30 再细化来源与跨目标策略。复用 T02 已定义的 ReasoningTokens；用量映射沿用响应与流任务的契约，不把思考文字长度当作 token 用量。

**验收：**
- default/off/on/low/high/预算分别构造符合已核对格式的请求或明确失败。
- 同一个带斜杠的模型 ID 经不同配置得到不同格式，ID 不参与推断。
- 不支持的等级不会无声降级；显式允许的调整有诊断。
- 显式输出上限、推理预算和采样选项冲突时有可解释结果。
- 完整响应及流中的“思考＋答案＋工具”均不丢内容；增量、用量和必要历史材料有对应验收。

**对照：** [完整推理 JSON](../pi-compatibility.md#4-对照原生请求的完整-json)、[Pi Chat 参数转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L785)。真实格式进入任务时重新核对，不能把一个入口成功当作其他网关支持。

## T29：在 Messages 中映射思考控制及响应块

**前置：T24、T25、T26、T27、T28。文件：ai/api/anthropic/options.go、compat.go、response.go、stream.go；复用 ai/chat/content.go 的 Thinking 契约。**

**需求：** 公共推理意图在 Messages 中仍可使用，并且响应里的推理、签名和隐藏状态能保存下来。

**字段与方案：** 区分该入口支持的预算式/自适应控制。Thinking 内容块包含可选可见文本、是否隐藏及不透明的原生重放材料；原生材料不能假装成可读思考内容。未知/不可读信息保留原有语义，不编造内容。签名和来源的通用承载按 T30 细化；本任务先保持原生材料不丢失。

使用 adapter 局部映射和内容块解析；公共 Effort 不直接改名为某个厂商字段。不能表达的 off、预算或等级按严格策略反馈。

**验收：**
- 两种已支持的思考控制配置各有请求快照。
- 可见思考、文字答案、隐藏状态分别表示，块顺序保留。
- 流式签名/思考片段完整聚合，截断时不标为完整。
- 预算或 effort 冲突的行为与 T26/T28 的公共规则一致。

**对照：** [Pi Messages 思考控制](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L956)、[兼容说明](../pi-compatibility.md)。

## T30：保留历史重放信息，并明确换目标后的行为

**前置：T14、T28、T29；若第一条工具链已经需要它，可提前最小子范围。文件：ai/chat/message.go、content.go；各对话 adapter 的 messages.go、response.go。**

**需求：** 第二轮调用能带回必需的推理/签名信息；切换模型或入口时不会误用原状态。

**字段与方案：** ReplayData 包含协议标识、入口标识、请求模型、上游实际模型（若有）、原生条目标识、OpaquePayload；不保存认证头。原生材料可以附在消息或内容块上，按协议真实粒度选择，不能仅保留一个“思考摘要”。ReplayPolicy 首版默认严格：来源不兼容且不能证明可转换时明确失败；以后允许转换也必须给诊断。

用 adapter 内的校验与转换函数。Client 和 agent 只保存完整消息，不解释签名，不维护跨模型猜测规则。历史数据复制时包含嵌套切片和原生材料，避免运行间共享可变数据。

**验收：**
- 同目标工具第二轮保留全部必需状态，原始内容不被改写。
- 不兼容目标明确失败，不能把签名跨入口乱发。
- 不需要重放材料的普通文本仍然可以跨目标使用。
- Runtime 继续保存完整 Assistant 历史；取消后的未完成历史不会被当作可无条件重放的完整回合。

**对照：** [Pi 历史转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/transform-messages.ts#L91)。Pi 的降级策略不是 sion-core 必须照搬的策略。

## T31：表达一张图片的 URL 或内存数据

**前置：T01。文件：ai/content/image.go；ai/chat/content.go、message.go。**

**需求：** 调用方用公共方法提供图片，不需要提前生成各协议的图片 JSON。

**字段与方案：** Image.SourceKind 区分 url/data；URL 使用字符串，Data 使用字节数据，MIMEType 在 data 时必填。两种来源互斥；URL 首版限定可发送的 HTTP/HTTPS 地址，不含文件路径隐式读取。Data 非空，MIME 的实际可接受范围由目标协议校验。Image 构造时复制数据；对话 ContentBlock 新增 Image 载荷，并验证类型与载荷一致。

普通值对象和构造函数即可；先不建立文件存储模块，不隐式下载 URL、读文件或压缩图片。

**验收：**
- URL 与数据两种表示都能构造；同时传、都没传或缺 MIME 明确失败。
- 修改传入字节切片不会改变已构造图片。
- Text/Image/Text/Image 的顺序保持不变。
- 纯文本使用 T01 原来的表示与方法。

**对照：** [Pi ImageContent](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L438)。公共表示支持 URL 与原始字节是本项目选择，Pi 基线的结构不是直接照抄模板。

## T32：让图文消息穿过 Chat Completions 与 Messages

**前置：T23、T27、T31。文件：ai/api/openaichat/messages.go；ai/api/anthropic/messages.go。**

**需求：** 同一条包含文字和图片的 User 消息可经两个协议分别发送。

**字段与方案：** 复用 Image 来源、MIME 和有序块；由 adapter 编码为各自的 URL、data URL 或 base64 来源形式。角色约束分别验证；User 能带图不代表 System/ToolResult 都能带图。已知不支持或协议表达不了时拒绝，未知能力允许按可表达格式交上游验证。

这是同一公共需求的两份 Adapter 实现；先完成 Chat 快照，再完成 Messages 快照，各自验收。

**验收：**
- 两个协议各覆盖纯文本、单图、文字与两张图交错。
- URL/内存数据编码正确，没有重复 base64 或错误的 MIME 前缀。
- 不支持 URL 的入口明确报错，不偷偷下载转换。
- 不能静默删图后仍把请求判为成功。

**对照：** [完整图文 JSON 对照](../protocol-request-examples.md)。完成后，图文输入和纯文本继续共用 chat 操作。
