<!-- Agent Runtime 的手写需求卡：最小调用入口、工具循环、失败边界、用量、事件与流。 -->

# 03：逐步实现 Agent Runtime

这组任务把已能调用模型、表达工具历史的 SDK，扩展为由 SDK 调度工具并继续请求模型的运行时。用户手写实现；本文提供需求、候选字段、方案和验收条件，不提供 Go 实现。

**当前状态：第三阶段 T16—T22 已全部完成验收（收官卡 T22 为 `1ed5d4d`）。** 下一阶段进入 [第四阶段：第二协议检验，T23—T25](04-second-protocol.md)。完成一张卡后，应先说明设计选择并验证可观察行为，再推进下一张。`ai.Client` 仍表示一次模型调用；`agent.Agent` 才组织多次调用。只使用 `ai` 的应用不受 Runtime 影响。

下列字段名、默认值和失败策略都是可讨论的 sion-core 设计建议，尚未冻结，也不代表 Pi 的原有行为。开始实现时以已经写出的 `chat`、`usage` 契约为准，不重新定义另一套消息或用量结构。Pi 阅读基线统一为 `d5b3de22d0e24a3e9c38a9410d3329b099717283`。

建议先用可脚本化的模拟模型调用器和没有外部副作用的工具完成验收，再换成实际 `ai.Client`；真实接口验证单独记录，不能把模拟测试成功写成已通过网关验证。

## T16：先做一个只调用一次模型的 Agent

> 细化实施卡与验收记录：[T16：先做一个只调用一次模型的 Agent](T16-single-turn-agent.md)（已完成，`3e0d654`）

**状态：已完成（`3e0d654`），理解核对待完成。前置：T09、T14、T15。** 前置任务应已经提供单次调用契约，以及完整的工具调用、工具结果和历史表示。本任务只增加 Runtime 的入口，不运行工具。

**用户目标：** 我能将一个模型调用器交给 Agent，传入请求并拿到本次运行的结果；普通答案只发起一次模型请求。

**主要文件：** [agent/client.go](../../../sion-core/agent/client.go)、[agent/agent.go](../../../sion-core/agent/agent.go)、[agent/options.go](../../../sion-core/agent/options.go)、[agent/state.go](../../../sion-core/agent/state.go)、[agent/result.go](../../../sion-core/agent/result.go)。

**需要决定的字段与方法：**

| 候选项 | 语义 |
| --- | --- |
| `ModelCaller` | 由 `agent` 定义的最小调用接口，只要求接收 context 和 `chat.Request`，返回完整响应及错误；具体签名与已有 Client 保持一致。 |
| `Agent` / 构造入口 | 保存调用器和不可变的运行默认配置；不保存某次运行的历史。拒绝缺少调用器的配置。 |
| `Run` | 接收 context 和本次运行输入，返回 `RunResult`；失败时允许结果与错误同时存在，以保留已完成工作。 |
| `RunInput.Request` | 复用 `chat.Request`；System Prompt 已在消息中表达。本次输入的 Tools 必须为空，注册工具后由 T17 从声明生成，避免两份来源；不再复制一套模型请求字段。 |
| `RunOptions.MaxModelCalls` | 每次 Run 最多实际发起多少次模型请求。建议默认 8；未配置与显式非法值分开处理，显式值必须为正。本任务仍只发一次。 |
| `RunState` | 本次独立的消息快照、实际模型调用次数；内部维护，不挂在共享 Client 上。 |
| `RunResult` | 至少包含 `StopReason`、`LastResponse`、`Messages`、`ModelCallCount`；`LastResponse` 表示最近的完整模型响应，不保证是最终答案。 |
| `StopReason` | 本卡至少区分 `completed`、`tool_calls_pending`、`output_limit`、`canceled`、`deadline_exceeded`、`model_error`。后续扩充，不用一个布尔值代替。 |

**推荐方案：** 使用依赖注入与 Go 的隐式接口。接口属于使用者 `agent`；`agent` 导入 `ai/chat` 等公共契约，不导入 `ai` 入口包或具体 adapter。请求和历史在 Run 开始时形成独立快照，避免修改调用方原始切片或共享消息数据。只复制切片头不能保护其中可变的内容块和参数数据，需要明确所有权。

**本卡边界：** 暂无自动循环。遇到工具调用返回 `tool_calls_pending`，不能假装已经完成。输出截断不标记完成。发起调用前检查 context 和次数限制；调用时传递同一个 context，调用错误原样保留可检查的原因。即使错误矩阵在 T19 深入讨论，这些基本边界也不能留到以后。

**验收：**

1. 模型只返回正常文本时，恰好请求一次，返回 `completed`、响应与原始 usage。
2. 模型返回工具调用时，handler 调用次数为零，结果明确表示仍有待处理工具。
3. 已取消的 context 不发请求；请求中的取消传到调用器，结果不能标记 `completed`。
4. 同一 Agent 连续运行两次，输入历史、结果和调用次数各自独立；调用方输入未被修改。
5. 缺少调用器、显式非正的调用次数上限在执行前失败；返回长度截断时停止原因可辨认。

**Pi 对照：** [agent-loop.ts 的模型调用与停止处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L251)、[注入的 streamFunction](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L390)。Pi 通过流接口工作；本卡先使用完整响应，是为了先理解运行边界的 Go 实现选择。

## T17：注册工具，并在执行前验证参数

> 细化实施卡与验收记录：[T17：注册工具，并在执行前验证参数](T17-register-and-validate-tools.md)（已完成，`579a6c2`）

**状态：已完成（`579a6c2`），理解核对待完成。前置：T16，以及已经完成的 `chat.Tool` 和工具调用契约。**

**用户目标：** 我能把模型可见的工具声明与自己的业务函数绑定；Runtime 能拒绝无效注册，并在参数不合要求时阻止执行。

**主要文件：** [agent/tool.go](../../../sion-core/agent/tool.go)、[agent/executor.go](../../../sion-core/agent/executor.go)、[agent/agent.go](../../../sion-core/agent/agent.go)。

**需要决定的字段与方法：**

| 候选项 | 语义 |
| --- | --- |
| `Tool.Declaration` | 复用 `chat.Tool` 的名称、描述、参数 Schema；只有这些声明传给模型。 |
| `Tool.Handler` | 调用方提供的函数，接收 context、工具调用 ID、通过校验的完整参数，返回工具执行结果或错误。 |
| `ToolResult.Content` | 回给模型的内容，首步支持文本；后续图片仍复用公共内容契约。 |
| `ToolResult.IsError` | 明确标记业务失败，不能只在文本中写“失败”却将状态标为成功。 |
| `ToolResult.Details` | 可选的调用方结构化详情；与发送给模型的内容分开，不自动序列化进历史。 |
| 工具索引 | 按名称查找声明和 handler；注册时拒绝空名称、重复名称、缺 handler。 |
| 参数验证 | 先确认完整 JSON，再按声明的 Schema 验证；保持未设置、零值和 JSON 类型的差异，不默默做字符串到数值等转换。 |

**推荐方案：** 用组合表达“声明加函数”，不使用工具继承层次或全局单例注册表。工具集在构造或 Run 开始时形成稳定快照，本次运行期间不支持修改注册。Schema 编译与验证交给成熟依赖；进入本任务时再核对候选库、支持的 Schema 方言、关键词和维护情况，不在此预定未核对的库版本，也不自己写完整 JSON Schema 解释器。无法支持的 Schema 不能悄悄当作已验证。

注册工具列表是 Agent 请求中工具声明的唯一来源。RunInput.Request.Tools 必须为空；Runtime 用本次注册的 Tool.Declaration 生成发送给模型的声明，并用同一 Schema 验证参数。非空的输入 Tools 在运行前明确拒绝，不静默覆盖、不反向自动注册 handler。直接调用 ai.Client.Chat 的应用仍可自行提供 Request.Tools。

**本卡边界：** 先单独验证执行器，不自动续调模型。不添加工具并发、重试、业务凭证读取或自动生成 handler。工具声明与函数分离；只有声明而没有实现的工具，不能被 Runtime 假定可执行。

**验收：**

1. 重复名称、空名称、缺 handler 和无法接受的 Schema 在注册阶段给出可定位的错误；RunInput.Request.Tools 非空时不发模型请求，生成声明与执行校验始终使用同一 Schema。
2. 合法参数只触发一次 handler；调用 ID、参数内容和 context 正确传入。
3. JSON 不完整、类型错误、缺少必填项时，handler 调用次数为零，并能指出失败的工具与字段路径。
4. handler 与 `Details` 不进入发给模型的工具声明或工具历史。
5. 工具索引与参数验证可以使用本地函数独立验收，不需要真实模型或业务系统。

**Pi 对照：** [AgentTool 的声明与 execute](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/types.ts#L466)、[工具查找与参数验证](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L721)、[AgentToolResult](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/types.ts#L424)。Pi 的参数准备钩子等扩展不自动进入首版。

## T18：完成顺序的模型 → 工具 → 模型循环

> 细化实施卡与验收记录：[T18：完成顺序的模型 → 工具 → 模型循环](T18-sequential-tool-loop.md)（已完成，`6d02fa5`）

**状态：已完成（`6d02fa5`），理解核对待完成。前置：T16、T17，以及完整工具历史的协议支持。**

**用户目标：** 我提供工具实现之后，不再手写模型与工具之间的循环；Agent 能执行工具、追加结果并继续调用模型。

**主要文件：** [agent/loop.go](../../../sion-core/agent/loop.go)、[agent/executor.go](../../../sion-core/agent/executor.go)、[agent/state.go](../../../sion-core/agent/state.go)、[agent/result.go](../../../sion-core/agent/result.go)。

**需要决定的字段与方法：**

| 候选项 | 语义 |
| --- | --- |
| `RunState.Messages` | 按顺序保存输入、完整 Assistant 消息和关联工具结果；保留响应携带的必要重放信息。 |
| `RunState.ModelCallCount` | 每次真正调用模型接口前增加一次；配置校验失败不增加，工具调用不增加。 |
| `RunState.ToolResults` | 保留本次运行已完成的工具结果，含所属模型调用序号、工具调用 ID、名称、结果和失败状态。 |
| `RunOptions.MaxToolCalls` | 工具执行次数的独立有限上限，建议默认 32；只有准备实际调用 handler 时才消耗次数。 |
| `max_model_calls` / `max_tool_calls` | 限制导致的停止原因；结果仍包含已经取得的响应和工具结果。 |
| 批次顺序 | 同一 Assistant 响应里的工具按原有顺序执行，工具结果也按此顺序写入历史。 |

**推荐方案：** 使用一个清楚的循环与小型执行器函数即可。每轮得到完整响应，先检查停止/完整性，再识别工具，保存 Assistant 消息，顺序处理工具并追加结果，最后决定是否继续。核心循环只处理统一契约，不出现 OpenAI、Anthropic、模型名前缀或原生 JSON 字段判断。

本卡就需要有限次数和 context 检查：每次模型调用前、每个 handler 前检查 context；未完成、截断或错误响应中的工具不执行。未知工具、参数校验失败和普通业务错误先形成关联工具错误结果，让模型有机会修正；context 取消和模型传输错误直接停止。T19 将这些规则扩展为完整验收矩阵。

建议明确两个上限的边界：如果工具批次需要继续请求模型，而模型调用预算已经耗尽，停止并保留待处理工具，不再执行这个批次；如果剩余工具次数不足以容纳本批次计划执行的 handler，整批不开始。它们是便于理解的首版策略，可在实现前讨论，但不能让实际行为取决于循环里检查恰好放在哪里。

**本卡边界：** 顺序执行、单个 Agent、内存中一次 Run。不要引入通用状态机、调度队列、并行执行、持久化或崩溃恢复。同一响应内工具调用 ID 必须能唯一关联结果；不能仅凭工具名或参数相同在不同回合之间擅自去重。

**验收：**

1. 模拟第一轮返回一个工具、第二轮返回文本答案：模型调用两次，handler 一次，最终为 `completed`。
2. 第二次模型请求同时包含完整 Assistant 工具调用和 ID 正确关联的工具结果；推理等必要重放内容不丢失。
3. 一个响应包含两个工具时，执行顺序和历史结果顺序稳定；相同名称的不同调用仍按 ID 区分。
4. 模型持续请求工具时，运行会在有限预算内停止；限制原因及已有结果准确，不标记 `completed`。
5. 取消、截断或模型错误已能阻止后续执行；替换模拟调用器不需要修改循环逻辑。

**Pi 对照：** [核心循环](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L172)、[工具结果追加与继续判断](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L268)、[顺序工具执行](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L540)。Pi 同时存在并行路径；本卡只借鉴循环职责，不复刻全部调度能力。

## T19：让失败、截断、取消和限制都有明确结果

> 细化实施卡与验收记录：[T19：让失败、截断、取消和限制都有明确结果](T19-failure-truncation-cancel-limits.md)（已完成，`a9265b1`）

**状态：已完成（`a9265b1`），理解核对待完成。前置：T18。** 本卡补齐边界场景，不意味着此前可以先做无限循环或忽略取消。

**用户目标：** 我能分清工具业务失败、模型失败、用户取消和预算耗尽，并取得已经产生的结果；Runtime 不会在这些边界里偷偷继续执行。

**主要文件：** [agent/loop.go](../../../sion-core/agent/loop.go)、[agent/executor.go](../../../sion-core/agent/executor.go)、[agent/options.go](../../../sion-core/agent/options.go)、[agent/result.go](../../../sion-core/agent/result.go)。

**需要决定的字段与方法：**

| 情况或字段 | 建议的首版语义 |
| --- | --- |
| 未知工具、非法参数、handler 普通错误 | 生成带原调用 ID 的失败工具结果，继续受限循环；不伪造正常工具结果。 |
| context 取消 / 截止时间到达 | 分别返回 `canceled` / `deadline_exceeded`，停止新的模型和工具调用，保留可通过 Go 错误机制识别的原因。 |
| 模型/传输错误 | 返回 `model_error` 及原始原因，不转成工具错误，不自动重试或切换协议。 |
| 截断或无完整性证据的响应 | 返回 `output_limit` 或 `invalid_model_output`；其中的工具不执行，包括看起来恰好能解析的参数。 |
| `PartialResponse` | 保存调用器提供的未完成结果，与最近完整的 `LastResponse` 分开；不自动把不完整工具历史用于下一轮。 |
| `RunOptions.Timeout` | 可选的整个 Run 超时，和外部 context 的 deadline 取更早者；不需要新建永久后台任务。 |
| 限制停止 | `max_model_calls` / `max_tool_calls` 通过结果表达，不能等同正常完成；建议不附加虚假的网络错误。 |

**推荐方案：** 先写一张失败分类表，再把检查放到明确边界。使用 context 贯穿模型调用与工具 handler。取消只承诺协作式停止：handler 必须响应 context；Runtime 不能强杀任意 Go 函数，也不通过遗留后台 goroutine 假装已经释放它。

模型响应完整性是执行工具的前提，JSON 可解析并不能证明生成已经正常结束。工具有外部副作用时，不自动重试结果不明的调用；取消也不会回滚已完成的业务操作。建议首版固定上述错误策略，确有需求后再引入可配置策略函数。

**本卡边界：** 不实现自动重试、补偿事务、幂等键服务或可靠恢复。工具预算与模型预算的边界沿用 T18；取消发生在批次中途时，保留已执行结果，剩余工具不执行，不虚构它们的成功结果。

**验收：**

1. 未知工具、参数错误、普通业务失败分别产生关联错误结果；后续模型仍受有限次数约束。
2. 请求前取消、模型读取时取消、工具执行时取消都停止后续调度；context 错误可检查，取消不作为普通工具错误交回后继续循环。
3. 响应因 token 上限截断，即使参数恰好是合法 JSON，handler 仍不执行；重复/无法关联的调用 ID 不触发执行。
4. 模型传输失败或超时保留原始错误和已有结果，模型与工具都不会被自动重试。
5. 模型次数、工具次数和整体超时各自单独触发时，停止原因、计数和已完成结果一致；没有任何一种被报告为正常完成。

**Pi 对照：** [错误/取消停止以及 length 工具保护](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L251)、[截断工具的错误结果](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L489)、[执行前准备与取消检查](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L721)。Pi 对截断工具生成错误结果；sion-core 此处推荐直接以明确停止状态结束，是有意选择的不同策略。

## T20：返回逐次用量，并正确汇总已知部分

> 细化实施卡与验收记录：[T20：返回逐次用量，并正确汇总已知部分](T20-per-call-and-total-usage.md)（已完成，`3bfac99`）

**状态：已完成（`3bfac99`），理解核对待完成。前置：T19、T02 的共享用量字段与计数关系契约。**

**用户目标：** 我既能知道一次 Run 每次请求各用了多少，也能看到可靠的累计值；上游没有报告的内容不会被 SDK 当成零。

**主要文件：** [agent/result.go](../../../sion-core/agent/result.go)、[agent/state.go](../../../sion-core/agent/state.go)、[agent/loop.go](../../../sion-core/agent/loop.go)，复用 T02 已定义的 [ai/usage/usage.go](../../../sion-core/ai/usage/usage.go)。各协议的用量映射在对应 response.go、stream.go 任务中实现。

**需要决定的字段与方法：**

| 候选项 | 语义 |
| --- | --- |
| `Usage.CacheReadTokens` / `CacheWriteTokens` | 复用 T02 定义的输入缓存读写明细及缺失状态，分别统计已知小计与覆盖情况；不再次加到 InputTokens 或 TotalTokens。 |
| `Usage.ReasoningTokens` | 复用 T02 定义的思考明细及缺失状态，分别统计已知小计与覆盖情况；不再次加到 OutputTokens 或 TotalTokens。 |
| `CallUsages` | 按实际模型请求保存记录，含调用序号、可获得的上游请求 ID、usage 和完整性状态。失败请求也有记录，缺少 usage 不影响其实际调用次数。 |
| `UsageStatus` | 至少区分完整、部分、缺失；响应完整与 usage 完整不能混为同一概念。 |
| `KnownUsage` | 每个可比较计数字段的已知小计；保留字段级覆盖信息，某项缺失不影响其他已知项。 |
| `UsageComplete` / 字段覆盖 | 表示是否所有实际请求都提供了所需计数；不能只因有一个 total 值就宣称全部明细完整。 |
| 工具内部 usage | 工具确实另发模型请求时，只在显式上报后保存在独立记录；不得自动混入或重复计入主循环用量。 |

**推荐方案：** 每次调用建立一个记录，终止时更新该记录，再从逐次记录计算汇总。无需建立独立计费系统。本卡读取各 adapter 已按 T02 契约转换的 Usage，聚焦逐次记录、字段级小计与完整性；基础计数、缓存、思考和图片计数的字段定义均沿用 T02。明细独立汇总，不再次加入父计数；图片与 token 保持各自单位。逐次记录保留原始 usage 以便追溯，不能把无法确认的明细硬凑成规范化总数。

沿用 T03 的非致命诊断约定：仅 usage 异常不停止原本正常的模型与工具循环；逐次结果保留诊断，不可用计数不按零累计，也不标为完整统计。

流里同一请求多次出现的累计用量属于一个记录的更新，不是多次费用。后续 T22 接入流时仍维持这个不变量。完全缺失的计数不输出零；只有明确报告零时才是已知零。图片生成等工具请求的用量如果来源和包含关系不清楚，就保持独立，而不是拼成看似精确的总数。

**本卡边界：** 不维护价格表、不计算账单、不根据字符数补全 token。整体 token 预算暂不作为精确硬上限；部分用量缺失时，模型次数与 context 仍提供独立的停止边界。

**验收：**

1. 两次请求各自 input/output 为 10/5 和 20/7 时，已知小计为 30/12；记录数与实际请求数一致。
2. 一次完整、一次缺失时，保留前一次已知小计并标记不完整；缺失记录没有被改成零。
3. 同一请求连续报告输出累计值 2、5、7 时，最终只计 7；推理或缓存子计数不重复加入父计数。
4. 中断请求携带部分 usage 时，保留该已知部分和 partial 状态；失败但无 usage 的请求仍能追溯。
5. 工具显式报告的内部请求用量与主循环分开；未报告的工具用量不会被推断或凭空补齐。

**Pi 对照：** [统一 Usage 类型](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L459)、[工具结果中独立的 usage](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/types.ts#L424)。字段级缺失与累计完整性是本项目需要明确设计的契约，不能仅凭 Pi 的字段形式认为已解决。

## T21：让调用方观察运行、回合和工具事件

> 细化实施卡与验收记录：[T21：让调用方观察运行、回合和工具事件](T21-observe-run-turn-tool-events.md)（已完成，`dc5f9d3`）

**状态：已完成（`dc5f9d3`），理解核对待完成。前置：T20。**

**用户目标：** 我能展示 Agent 当前正在请求模型还是执行哪个工具，并将最终结果与整个运行过程关联起来。

**主要文件：** [agent/event.go](../../../sion-core/agent/event.go)、[agent/agent.go](../../../sion-core/agent/agent.go)、[agent/loop.go](../../../sion-core/agent/loop.go)、[agent/executor.go](../../../sion-core/agent/executor.go)。

**需要决定的字段与方法：**

| 候选项 | 语义 |
| --- | --- |
| `RunID` | 一次运行的稳定标识，由调用方传入或 SDK 生成；不用于推断跨进程恢复状态。 |
| `Sequence` | 本次 Run 内单调递增的事件序号，用于验证顺序，不替代上游事件 ID。 |
| `TurnIndex` | 对应本次模型调用序号；回合包括这次 Assistant 响应及其后工具处理。 |
| `ToolCallID` | 工具事件携带原调用 ID，与所属回合一起关联。 |
| `Kind` | 至少包含 RunStarted、TurnStarted、ToolStarted、ToolEnded、TurnEnded、RunEnded；后续增加 ModelEvent 包装 `chat.Event`。 |
| 事件负载 | 按事件携带工具名、结果/错误、usage 或停止原因；不让每个事件复制整份历史。 |
| `Observer` | 可选同步观察函数，接收 context 和事件快照；先不提供队列、广播、多消费者或后台发送。 |

**推荐方案：** 直接同步调用 observer，并定义顺序。事件快照不能允许观察方改写正在运行的状态；尤其注意内容块、参数和结果切片的所有权。observer 用于观察，本卡不允许它偷偷改请求或控制执行；控制上下文使用 T22 的独立函数。

初始化验证失败、尚未开始 Run 时，不虚构 RunStarted。开始之后，运行返回前应产生一个 RunEnded，携带真实停止原因。为减少歧义，ToolStarted 表示即将实际调用 handler，参数验证失败应通过明确的未执行失败结果表达，不能制造“已执行”的事件。

**本卡边界：** 同步观察会带来背压，文档要求 observer 尽快返回并配合 context；SDK 不承诺强制中断阻塞的用户函数。暂不吞掉或改写用户 observer 的 panic，也不实现通用事件总线。模型内容增量在 T22 接入。

**验收：**

1. 一轮普通答案的事件按 RunStarted、TurnStarted、TurnEnded、RunEnded 顺序出现，终止事件只有一次。
2. 两轮一个工具的过程能用 RunID、TurnIndex、ToolCallID 完整关联，Sequence 不回退、不重复。
3. 参数校验失败没有 ToolStarted；结果表明未执行。实际 handler 的开始与结束可以配对。
4. 模型错误、取消和次数限制都以准确的 RunEnded 结束；尚未通过初始验证的调用不伪造运行事件。
5. 同步 observer 看到的结果与最终 RunResult 一致，观察事件不会改变运行历史。

**Pi 对照：** [AgentEvent 事件类型](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/types.ts#L516)、[循环中的回合结束和运行结束](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L251)。事件命名、关联字段和同步 observer 是 sion-core 的候选接口；无需复刻 Pi 全部事件。

## T22：接入模型流，并提供简单的上下文准备函数

> 细化实施卡与验收记录：[T22：接入模型流，并提供简单的上下文准备函数](T22-stream-model-and-prepare-context.md)（已完成，`1ed5d4d`）

**状态：已完成（`1ed5d4d`），理解核对待完成。前置：T21，以及已有的 `chat.Stream` 生命周期与取消约定。**

**用户目标：** 我能边运行边看到模型文本/推理/工具参数增量，并在每次模型请求前按应用需要准备上下文；Runtime 仍只执行完整工具。

**主要文件：** [agent/client.go](../../../sion-core/agent/client.go)、[agent/loop.go](../../../sion-core/agent/loop.go)、[agent/options.go](../../../sion-core/agent/options.go)、[agent/event.go](../../../sion-core/agent/event.go)、[agent/state.go](../../../sion-core/agent/state.go)、[agent/result.go](../../../sion-core/agent/result.go)。

**需要决定的字段与方法：**

| 候选项 | 语义 |
| --- | --- |
| 最小流式调用接口 | 接收同样的 context 与 `chat.Request`，返回已有 Stream；作为可选扩展，不要求只实现完整响应的调用器伪造流能力。 |
| `RunOptions.StreamModel` | 是否需要模型流；显式开启但调用器不支持时，调用前明确报错，不静默降级。 |
| `ModelEvent` | 包装原始的统一 `chat.Event`，加上 RunID 和 TurnIndex；不解析上游协议的 SSE 事件。 |
| `PrepareContext` | 可选的同步准备函数，接收 context、运行/回合标识、历史快照，返回本轮发给模型的消息列表或错误。 |
| `ContextView` | 本次原始历史的只读快照和下一次模型调用的信息；本卡只允许准备消息，不在此替换工具函数、凭证或整个 Client。 |
| 原始历史与有效输入 | 原始完整历史继续归 RunState；准备后的列表只用于下一请求，不能就地删除历史来“节省上下文”。 |
| `context_preparation_error` | 准备函数失败或输出历史不合法时的停止原因；没有实际模型请求，不增加模型调用次数。 |

**推荐方案：** 继续使用 T21 的简单同步 observer 逐个转发事件；上下文准备也是普通函数调用。两者职责分开，不引入事件总线、钩子框架或通用状态机。未开启流时保留原先路径；开启时 Runtime 自己消费并关闭 Stream，取得最终完整/部分结果后进入原来的循环判断。

工具参数的增量仅供观察。只有终止证据、完整结果、完整参数和校验全部满足，才允许执行 handler；不能因为某个 JSON 增量已经能解析就提前执行。正常完成、提前返回、取消和错误都需要关闭 Stream；无正常终止证据的 EOF 继续按失败处理。

PrepareContext 在每次实际模型调用前执行，并接收 context。准备后的工具调用与结果必须保持可关联的合法历史；任意删掉一半工具交互应在发请求前被拒绝。首版由应用实现裁剪策略，Runtime 只负责调用时机、输入快照和输出验证，不内置摘要模型或长期记忆。

**本卡边界：** 不添加工具参数边生成边执行、不并发消费模型流、不添加后台事件队列。同步 observer 或准备函数如果不响应 context，Runtime 无法强制中断；不要用无人负责的 goroutine 掩盖阻塞。工具更新流、多 Agent 与持久化恢复仍是后续独立需求。

**验收：**

1. 文本与工具参数增量能通过 ModelEvent 观察；在完整终止和校验之前，handler 调用次数始终为零。
2. 正常流结束与非流调用得到等价的完整响应、工具历史和逐次 usage；流中的累计 usage 仍只计一次。
3. 流中断、无终止证据的 EOF 和取消都保留部分结果，关闭流，不继续模型或工具调用。
4. 准备函数每次请求前各执行一次；它可以返回较短但合法的输入，同时 RunResult 保留原始完整历史。输出孤立工具结果时，模型请求不会发出。
5. 显式要求不支持的流能力、准备函数错误和准备阶段取消，都返回可辨认的原因；未发生的模型请求不计数。

**Pi 对照：** [transformContext、convertToLlm 与 streamFunction](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L390)、[统一流工具](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/event-stream.ts)、[AgentEvent 对模型事件的包装](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/types.ts#L516)。Go 的流关闭、context 和同步 observer 需要按本项目契约实现，不照搬 JavaScript 的异步机制。

## 完成本组以后应能说明的事

- 为什么工具声明属于 `chat`，可执行函数属于 `agent`，而协议 adapter 不应该执行工具。
- 为什么模型完整响应、工具完整参数和运行完成是三个不同的状态。
- 为什么一次请求的累计 usage 只能更新一次请求记录，而不能逐事件累加。
- 为什么 Runtime 可以更换协议而不改循环，以及它为何不负责长期会话存储、业务工具实现或具体上下文压缩策略。

这些是之后的理解与验收目标，当前没有将任何任务或知识点标记为已完成。
