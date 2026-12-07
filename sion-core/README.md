# sion-core 手写 Go 知识库

## 学习目标

亲手实现一个可被其他 Go 应用使用的模型调用与 Agent Runtime SDK，理解统一请求如何转换成入口协议，响应如何还原为完整结果、流式事件与 usage，以及模型和工具之间的自动循环。覆盖文本对话、图片理解和图片生成，能解释各层职责并独立增加入口、协议或可执行工具。

## 协作约定

- 用户手写实现，助手提供源码阅读、设计解释、练习、验收标准和代码审阅。
- 先理解一次调用，再覆盖流、工具历史、图片输入、不同协议与图片生成。
- 每节说明要解决的问题、Pi 与 DeepSeek Harness 的对应实现、Go 组织方式、手写任务与验收标准。两份源码都不是 Go，分别在仓库 `references/pi` 与 `references/deepseek-harness`。确定接口形状前先读对应源码。
- 区分已确认需求、推荐设计与已验证行为；不把计划或未验证练习标为完成。
- 协议讲解必须给出完整、可解析的真实 JSON 请求体，写明地址、鉴权、版本与官方依据；把协议事实和 SDK 内部设计分开。
- 默认在进入相应步骤时创建目标文件；用户明确要求创建结构时，可先建立带职责注释的源码骨架。
- 后续按 tasks/README.md 中的小需求逐项实现；助手提供字段、约束、方案、验收和代码审阅，用户手写实现与测试。“继续任务”不视为代写 Go 代码的授权。

## 当前状态

2026-12-07，第四阶段首卡 T23 Anthropic Messages 文本协议适配、前置 `RoleSystem` 提取、显式 `DefaultMaxTokens` 本地门禁、请求头优先级、T02 含缓存输入 `Usage` 换算与内置协议装配（`ai/provider/provider.go`、`ai/builtins.go`、`ai/api/anthropic/compat.go`、`messages.go`、`request.go`、`response.go`、`adapter.go`）在 `22eec0d` 完成并跑通双协议（`openai-chat` + `anthropic-messages`）同一套 `chat.Request` 与 `agent.Agent.Run` 零改动切换及 20 并发 `-race` 验收（`ai/api/anthropic` 整包语句覆盖率 **88.0%**，`compat.go` 全函数及 `parseUsagePayload` / `mapStopReason` / `parseHTTPError` 等均为 **100.0%**），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。下一项开发任务已细化起草第四阶段第二卡 **[T24：同一工具与 Agent 循环可以走 Messages](tasks/T24-anthropic-messages-tools.md)**。[T23 验收记录](tasks/T23-anthropic-messages-text.md#本次实现与验收记录2026-12-07)

2026-12-07，**第三阶段（T16—T22：Agent Runtime）收官里程碑达成**：T22 可选模型流 `StreamModelCaller` / `EventModel`、全路径 `stream.Close()`、单槽流式 `Usage` 更新与请求前 `PrepareContext` 历史隔离/配对门禁（`agent/client.go`、`options.go`、`event.go`、`result.go`、`agent.go`、`state.go`、`loop.go`）在 `1ed5d4d` 完成并跑通脚本化流调用器与真实 `*ai.Client` OpenAI SSE 两轮联调、中断关闭计数与 20 并发 `-race` 验收（`consumeModelStream` **84.2%**，`buildContextView` / `BoolPtr` / `cloneChatEventPtr` / `cloneEvent` **100.0%**，`go list -deps ./agent` 零反向依赖），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T22 验收记录](tasks/T22-stream-model-and-prepare-context.md#本次实现与验收记录2026-12-07)

2026-12-06，第三阶段 T21 运行、回合与工具生命周期事件（`EventKind` / `Event`）、稳定 `RunID`、单调递增 `Sequence`、未知工具/Schema 校验失败零 `ToolStarted` 钩子边界与全载荷深拷贝同步 `Observer`（`agent/event.go`、`options.go`、`result.go`、`agent.go`、`executor.go`、`state.go`、`loop.go`）在 `dc5f9d3` 完成并跑通真实 `*ai.Client` OpenAI SSE 两轮联调、观察方原地恶意篡改防污染测试与 20 并发 `-race` 验收（`event.go` 全部 7 个克隆辅助函数覆盖率 **100.0%**，`options.go` **100.0%**，`runLoop` **95.1%**，`go list -deps ./agent` 零反向依赖），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T21 验收记录](tasks/T21-observe-run-turn-tool-events.md#本次实现与验收记录2026-12-06)

2026-12-06，第三阶段 T20 逐次模型用量记录 `CallUsages`、单槽累计快照替换、字段级已知小计 `KnownUsage` 与覆盖率 `UsageCoverage`、负数非致命降级与 `int64` 溢出保护以及工具内部显式用量隔离（`agent/result.go`、`tool.go`、`executor.go`、`state.go`、`loop.go`）在 `3bfac99` 完成并跑通真实 `*ai.Client` OpenAI SSE 多帧累计快照联调、中途断流部分用量保留与 20 并发 `-race` 验收（`state.go` 中 20 个核心用量与克隆函数覆盖率 **100.0%**，`finalizeModelCall` **96.2%**，`go list -deps ./agent` 零反向依赖），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T20 验收记录](tasks/T20-per-call-and-total-usage.md#本次实现与验收记录2026-12-06)

2026-12-06，第三阶段 T19 失败分类矩阵、整体运行超时 `RunOptions.Timeout`（与外部 `ctx` deadline 自动取早）、流返回竞态取消复查、`FinishReasonLength` 空壳消息防护与 `Executor` 双重取消原因链（`agent/options.go`、`agent.go`、`loop.go`、`executor.go`）在 `a9265b1` 完成并跑通真实 `*ai.Client` OpenAI SSE 截断/中途断流/超时联调与 16 并发 `-race` 验收（`options.go` 全部 7 个函数覆盖率 **100.0%**，`runLoop` 语句覆盖率 **89.2%**，`go list -deps ./agent` 零反向依赖），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T19 验收记录](tasks/T19-failure-truncation-cancel-limits.md#本次实现与验收记录2026-12-06)

2026-12-06，第三阶段 T18 顺序“模型 → 工具 → 模型”循环、双独立预算预检（`MaxModelCalls` / `MaxToolCalls`）、重复调用 ID 防护与已完成工具结果收集（`agent/loop.go`、`options.go`、`result.go`、`state.go`、`executor.go`、`agent.go`）在 `6d02fa5` 完成并跑通真实 `*ai.Client` OpenAI SSE 分片流两轮联调与 20 并发 `-race` 验收（`runLoop` 语句覆盖率 **96.7%**，`go list -deps ./agent` 零反向依赖），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T18 验收记录](tasks/T18-sequential-tool-loop.md#本次实现与验收记录2026-12-06)

2026-12-06，第三阶段 T17 工具注册、`google/jsonschema-go v0.4.3` 失败闭合编译与执行前实参校验（`agent/tool.go`、`executor.go`、`agent.go`、`state.go`）在 `579a6c2` 完成。`RunInput.Request.Tools` 仍被拒绝，发给模型的声明由已注册工具派生；模型返回工具调用时仍是 `StopReasonToolCallsPending`，不自动执行。验收套件含 20 并发 `-race`，整包语句覆盖率 **71.6%**（本轮未重跑 T16 的取消与截断分支），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T17 验收记录](tasks/T17-register-and-validate-tools.md#本次实现与验收记录2026-12-06)

2026-12-06，第三阶段首卡 T16 单轮 `agent.Agent`、最小 `ModelCaller` 接口、配置预算校验、双向全深拷贝状态隔离与 `StopReason` 判定（`agent/client.go`、`options.go`、`result.go`、`state.go`、`agent.go`）在 `3e0d654` 完成并跑通 `*ai.Client` 端到端与 20 并发 `-race` 验收（整包语句覆盖率 **98.0%**，21/24 函数达 100.0%，`go list -deps ./agent` 零反向依赖），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T16 验收记录](tasks/T16-single-turn-agent.md#本次实现与验收记录2026-12-06)

2026-12-06，**第二阶段（T10—T15：流式文本与工具历史）收官里程碑达成**：T15 流式工具参数增量事件、多调用交错拼接、半截断流保留与截断不可执行门禁（`ai/chat/event.go`、`content.go`、`response.go`、`ai/api/openaichat/messages.go`、`stream.go`）在 `c6e5392` 完成并跑通交错分片、跨帧 UTF-16 代理对、半截 `EOF` 保留与 `length` 截断零执行 `-race` 验收（`IsExecutable`、`CanExecuteToolCalls`、`bindToolCallID`、`applyToolCallDeltas` 覆盖率均为 **100.0%**），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T15 验收记录](tasks/T15-stream-tool-arguments.md#本次实现与验收记录2026-12-06)

2026-12-06，第二阶段 T14 工具调用内容块、结果消息、两轮历史配对校验与 OpenAI Chat Completions 往返编解码（`ai/chat/content.go`、`message.go`、`request.go`、`stream.go`、`ai/api/openaichat/messages.go`、`response.go`、`stream.go`）在 `5fe6add` 完成并跑通大整数无损往返、前导文本与并行工具混合、非法参数保留与 10 类配对异常 `-race` 端到端验收，理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T14 验收记录](tasks/T14-tool-history.md#本次实现与验收记录2026-12-06)

2026-12-06，第二阶段 T13 公共工具声明、`ToolChoice` 选择策略与 OpenAI Chat Completions 原生请求映射（`ai/chat/tool.go`、`options.go`、`request.go`、`ai/api/openaichat/tools.go`、`compat.go`、`request.go`）在 `3bef208` 完成并跑通 40+ 组 Schema 校验、6 格 `Strict` 兼容矩阵与 `-race` 端到端验收，理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T13 验收记录](tasks/T13-declare-tool.md#本次实现与验收记录2026-12-06)

2026-12-06，第二阶段 T12 Chat Completions SSE 文本流解析与完整结果还原在 `cb2cf5e` 完成并跑通任意字节分片、`usage` 逐字段合并与取消断连 `-race` 验收（随后在 `8ddb2af` 清理非流式遗留死代码并收敛只读角色/内容枚举校验），理解核对待完成。[T12 验收记录](tasks/T12-openai-chat-stream.md#本次实现与验收记录2026-12-06)

2026-12-06，第二阶段 T11 对话流事件结构与单消费者拉取流生命周期契约（`ai/chat/event.go`、`ai/chat/stream.go`、`ai/api/chat.go`）在 `e8d8907` 完成并跑通本地契约与 `-race` 验收（`ai/api` 语句覆盖率 100.0%，`stream.go` 语句覆盖率 99.1%），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T11 验收记录](tasks/T11-chat-stream-contract.md#本次实现与验收记录2026-12-06)

2026-12-06，第二阶段首卡 T10 协议无关拉取式 SSE 帧解码器（`ai/internal/sse/decoder.go`）在 `f16eb59` 完成并跑通逐字节分片与 `-race` 验收（全部 7 个函数/方法语句覆盖率 **100.0%**），理解核对待完成；临时单测按约定在验证后移除并复跑全模块检查通过。[T10 验收记录](tasks/T10-sse-decoder.md#本次实现与验收记录2026-12-06)

2026-12-06，**第一阶段（T01—T09 + E01）收官里程碑达成**：T09 `ai.Client` 配置冻结校验、内置/自定义协议分派与统一对话入口在 `64787dd` 完成并跑通本地端到端与 `-race` 并发验收（`ai` 包语句覆盖率 96.9%），临时单测按用户要求在验证后删除并复跑全模块检查通过。[T09 验收记录](tasks/T09-ai-client-chat.md#本次实现与验收记录2026-12-06)

2026-12-06，T08 `openaichat.Adapter` 单次 HTTP 调用、`context` 取消传递与 `Body` 关闭生命周期在 `b62ac32` 完成并跑通本地 `httptest` 与 `-race` 并发验收（`adapter.go` 语句覆盖率 100.0%），理解核对待完成；临时单测按用户要求在验证后删除并复跑全模块检查通过。[T08 验收记录](tasks/T08-openai-chat-adapter.md#本次实现与验收记录2026-12-06)

2026-12-06，T07 Chat Completions 完整响应解码、`usage` 降级诊断与非 2xx 错误还原在 `9c09a75` 完成并跑通本地 29 项验收子用例（`response.go` 语句覆盖率约 97.8%），理解核对待完成；临时单测按用户要求在验证后删除并复跑全模块检查通过。[T07 验收记录](tasks/T07-openai-chat-response.md#本次实现与验收记录2026-12-06)

2026-12-06，T06 Chat Completions 文本请求编码与 `*http.Request` 构造在 `bdc8769` 完成并跑通本地验收（`ai/api/openaichat` 覆盖率 96.9%），理解核对待完成；临时单测按用户要求在验证后删除并复跑全模块检查通过。[T06 验收记录](tasks/T06-openai-chat-request.md#本次实现与验收记录2026-12-06)

2026-12-06，T05 流优先对话协议接口、`Complete` 与 `HTTPDoer` 在 `04ddcb1` 完成并跑通本地契约验收（`ai/api` 覆盖率 100%），理解核对待完成；临时单测按用户要求在验证后删除并复跑全模块检查通过。[T05 验收记录](tasks/T05-protocol-http.md#本次实现与验收记录2026-12-06)

2026-12-05，E01 的公共错误类型与 Resolve 迁移在 `66d87ec` 完成，理解核对待完成；单测按用户要求在提交前删除。[E01 实现记录](tasks/E01-unified-errors.md#本次实现记录)

2026-11-29，T04 目标解析在 `7b8b0f5` 通过本地功能验收，理解核对待完成；临时行为测试按用户要求在验证通过后删除。[T04 验收记录](tasks/T04-provider-target.md#本次功能验收记录)

2026-10-29：已确认 sion-core 定位为通用 Go SDK，接入 DeepSeek、火山方舟、第三方 Coding Plan 等入口；首版只覆盖文本和图片，模型名保持可配置。补充明确 OpenAI 与 Anthropic 协议兼容要求，目录按 Chat Completions、Responses、Messages、OpenAI Images 与方舟图片生成分别组织实现。

目录采用 ai / agent 两个顶层功能目录，仍是一个 Go module。ai.Client、ai/chat、ai/images、共享表示、入口配置与协议实现共同组成模型调用层；agent 使用统一模型契约组织工具循环。Client、预设和默认协议装配移入 ai，项目根目录保留模块配置与文档。普通调用无需模型注册，具体 Go 签名尚未冻结。

已按用户要求创建源码骨架，并初始化 github.com/SIONLabx/sion-core 模块（Go 1.25）。ai/chat 已实现消息与内容块、构造函数、请求校验和响应契约，ai/usage 已实现统一用量字段与非负校验，其余实现仍以骨架为主；示例与协议样本目录先保存说明。模型调用、协议转换与 Agent Runtime 尚未实现。

实现路线现已拆为 8 个阶段、47 张小需求任务卡。2026-10-30：T01 已在提交 `79700f2` 完成功能验证并推送，临时单测验证通过后按用户要求移除；T02 的七个可选用量计数、Raw 与基础校验已提交为 `21a7df5`，编译检查通过，行为验收待补充；T03 提交 `5fae0a6` 的实现通过 19 项请求校验场景和 6 个响应契约样例，Request.Validate 语句覆盖率为 100%，临时测试已按用户要求删除，实现已推送。字段定义归 T02，协议映射和 Agent 用量累计分别在后续任务实现。T03 增加响应诊断契约，使正常可用的回答与 usage 异常提示能够同时返回；实际转换留待 T07。每卡提供字段语义、方案、实现位置和验收场景，由用户手写代码与测试。功能验证记录与学习练习分别保留。

结合 Pi 兼容分析，模型调用层进一步明确 ai/chat/reasoning.go、带来源的历史重放数据和转换诊断，并展开 adapter 内部的 compat、options、messages、tools、response、stream 及回放样例职责。兼容项按当前接入需求逐项实现。

2026-11-02：T04 已细化为独立任务卡，明确入口、模型、操作与协议的分工，以及 Provider、Route、Auth、Target 和 Resolve 的字段与契约。实现按配置定义、基本解析、地址拼接、请求头与认证四步推进；本次仅更新文档，T04 的 Go 实现与验收仍待完成。

2026-11-08：T04 正在手写实现。新增 [统一错误处理参考与推荐方案](error-handling.md)，核对 AWS、Azure、Anthropic Go SDK 的公开错误类型与标准错误链，提出 FieldIssue、ValidationError 和带调用上下文的 Error；公共位置建议为 ai/aierr。该方案仍是设计建议，尚未生成错误类型或迁移现有 Go 校验代码。

统一错误方案单独拆为 [E01 实现任务](tasks/E01-unified-errors.md)，在 T04 功能与验收完成后，再按字段明细、校验集合、调用错误与原因链、既有 Resolve 迁移四步手写。T04 沿用 fmt.Errorf / errors.Join，不同时实施统一错误改造；主线仍为 47 个任务，另有独立任务 E01。

Agent Runtime 作为 agent package 与 ai 并列，调用方可选择是否使用，由它管理循环、注册工具的执行、运行内状态、事件、限制与用量汇总。应用提供工具业务函数和策略；Client 的单次调用语义保持独立。运行时与模型调用层分别设计，具体接口尚未冻结。

协议参考文档包含 12 份基础请求 JSON，推理兼容文档另补 4 份思考开关与强度示例，共 16 份完整请求体及同内容的独立文件。已核对官方文档并检查 JSON 解析，尚未执行真实模型调用。

Pi 兼容说明已补齐推理等级映射、关闭行为、预算与回退规则，并逐项索引当前源码六组 compat Schema 的 55 个字段条目。其他兼容处理及支持边界见专项文档；这些行为不自动成为 sion-core 首版需求。

## 阅读入口

- [逐个小需求完成 SDK：8 个阶段、47 个任务](tasks/README.md)
- [下一项开发任务 · 第四阶段首卡 T23 同一套文本请求可以走 Anthropic Messages](tasks/T23-anthropic-messages-text.md)
- [第三阶段收官 · 已完成模型流与上下文准备验收的 T22](tasks/T22-stream-model-and-prepare-context.md#本次实现与验收记录2026-12-07)
- [已完成运行/回合/工具事件与同步 Observer 验收的 T21](tasks/T21-observe-run-turn-tool-events.md#本次实现与验收记录2026-12-06)
- [已完成逐次与汇总用量及工具用量隔离验收的 T20](tasks/T20-per-call-and-total-usage.md#本次实现与验收记录2026-12-06)
- [已完成失败/截断/取消/超时边界验收的 T19](tasks/T19-failure-truncation-cancel-limits.md#本次实现与验收记录2026-12-06)
- [已完成顺序工具循环与双预算控制验收的 T18](tasks/T18-sequential-tool-loop.md#本次实现与验收记录2026-12-06)
- [已完成工具注册与参数校验验收的 T17](tasks/T17-register-and-validate-tools.md#本次实现与验收记录2026-12-06)
- [第三阶段首卡已验收 · T16 先做一个只调用一次模型的 Agent](tasks/T16-single-turn-agent.md#本次实现与验收记录2026-12-06)
- [第二阶段收官 · T15 拼接工具参数流，区分完整与截断](tasks/T15-stream-tool-arguments.md#本次实现与验收记录2026-12-06)
- [已完成两轮工具历史与配对校验验收的 T14 完整表达一次工具调用及其结果历史](tasks/T14-tool-history.md#本次实现与验收记录2026-12-06)
- [已完成工具声明与选择策略验收的 T13 向模型声明一个工具](tasks/T13-declare-tool.md#本次实现与验收记录2026-12-06)
- [已完成 SSE 文本流解析与结果汇总验收的 T12](tasks/T12-openai-chat-stream.md#本次实现与验收记录2026-12-06)
- [已完成单消费者流契约验收的 T11 对话流事件与生命周期](tasks/T11-chat-stream-contract.md#本次实现与验收记录2026-12-06)
- [已完成逐字节分片验收的 T10 SSE 帧解码器](tasks/T10-sse-decoder.md#本次实现与验收记录2026-12-06)
- [第一阶段收官 · T09 通过 ai.Client 完成统一调用](tasks/T09-ai-client-chat.md#本次实现与验收记录2026-12-06)
- [已完成 HTTP 调用与资源关闭验收的 T08 Adapter](tasks/T08-openai-chat-adapter.md#本次实现与验收记录2026-12-06)
- [已完成响应解析验收的 T07 完整回答、usage 与错误还原](tasks/T07-openai-chat-response.md#本次实现与验收记录2026-12-06)
- [已完成请求构造验收的 T06 文本请求转换](tasks/T06-openai-chat-request.md#本次实现与验收记录2026-12-06)
- [已完成契约验收的 T05 协议接口与 HTTP 契约](tasks/T05-protocol-http.md#本次实现与验收记录2026-12-06)
- [已完成公共类型与 Resolve 迁移的 E01](tasks/E01-unified-errors.md#本次实现记录)
- [已通过功能验收的 T04 目标解析](tasks/T04-provider-target.md#本次功能验收记录)
- [统一错误处理：成熟 Go SDK 参考与推荐方案](error-handling.md)
- [已验证的 T03：请求、响应与非致命诊断](tasks/T03-request-response.md)
- [T02：统一用量，已实现、待行为验收](tasks/T02-usage.md)
- [已验证的 T01：统一文本消息](tasks/T01-text-messages.md)
- [01：SDK 职责、目录与依赖方向](01-directory-structure.md)
- [Agent Runtime：职责、目录与循环语义](agent-runtime.md)
- [协议请求格式：真实 JSON 与差异](protocol-request-examples.md)
- [Pi 怎样支持多协议模型：调用链与差异处理](pi-protocol-flow.md)
- [Pi 推理参数与兼容清单：开关、强度、预算及其他差异](pi-compatibility.md)
- [Pi 源码对照表](pi-source-map.md)
- [源码仓库说明](../../sion-core/README.md)
- [已有应用侧模型配置示例](../models.md)：旧示例，不代表最新模型能力或 SDK 固定格式。

## 主题索引

下表保留原先按主题组织的章节索引，第 02 至 11 节尚未创建；实际手写顺序以 [小需求任务路线](tasks/README.md) 为准，章节编号与任务编号不一一对应。最小 Runtime 可在单一协议的工具历史打通后验证，无需等待全部协议完成。

| 步骤 | 主题 | 手写之后应能证明什么 | 状态 |
|---|---|---|---|
| 01 | SDK 职责、目录与依赖 | 能区分入口、模型、协议、操作，以及文本/图片能力 | 推荐方案已整理，待练习 |
| 02 | chat、content、usage | 能以有序内容块表达文本和图片消息，保留工具语义，区分用量缺失和零 | 待开始 |
| 03 | ai/provider、ai.Client 与 ai/api | 未注册的新模型 ID 可按操作路由到 adapter | 待开始 |
| 04 | 第一条文本调用 | 从统一请求构造原生请求并返回完整结果及 usage | 待开始 |
| 05 | 流式响应 | 正确消费增量，合成结果，处理取消、异常和资源释放 | 待开始 |
| 06 | 工具调用与两轮历史 | 用单次调用契约表达工具请求与结果，为 Runtime 提供基础 | 待开始 |
| 07 | 图片理解 | 同一对话请求可带文字与图片，参数被转换或明确拒绝 | 待开始 |
| 08 | Chat Completions / Messages / Responses | 共用 chat 请求与调用入口，协议和网关差异集中在 adapter | 待开始 |
| 09 | OpenAI Images 与方舟图片生成 | 共用 images 契约，返回图片、逐项状态及 usage，处理支持的图片流 | 待开始 |
| 10 | 跨模型历史与扩展验收 | 保留必要重放信息，自定义 adapter 只依赖公共契约 | 待开始 |
| 11 | Agent Runtime | 注入 Client 与工具函数，自动完成循环，处理取消、限制和逐次/累计 usage | 设计已整理，待实现 |

基本错误与关闭语义在定义请求/流时就要考虑；真实入口的兼容问题影响当前步骤时立即处理，不留待最后补齐。

## 第一版实现路径

首版协议目标为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、OpenAI Images 和方舟图片生成。Chat Completions 可用于 DeepSeek / 方舟等兼容入口；现有 KSO 示例使用 Messages。具体入口选择哪种协议、接受哪些参数，由其配置与验证结果决定。

模型 ID 在实现时根据可用配置提供。对每种协议先验证统一请求和结果，再处理入口专有的兼容差异；协议目录和源码骨架已创建，不代表相应功能已经实现。

完成一个协议的对话、流和工具历史后，即可实现最小 agent 循环；然后继续扩展其他协议和图片操作。Runtime 的设计可用模拟模型调用器和工具函数验证，不需要依赖真实付费调用。

优先使用本地请求快照、HTTP 测试服务和响应回放验证协议行为，再验证真实入口。文档未执行真实模型调用，第三方网关的图片、工具、推理等能力尚待确认。

## 文档依据

Pi 源码基线为本地 references/pi 的提交 `d5b3de22d0e24a3e9c38a9410d3329b099717283`。该版本同时提供对话与图片生成契约，具体位置见源码对照表。

原生请求、协议版本和字段差异见协议请求示例；本项目的目录与职责取舍记录在第 01 节；项目总览见 [sion-core README](../../sion-core/README.md)。Go 目录与流契约按本项目需求设计，SDK 支持能力不直接由 Pi 或模型名称推定。
