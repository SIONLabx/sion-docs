<!-- 将流式文本和工具历史拆成可独立验收的小需求。 -->

# 第二阶段：流式文本与工具历史

**第二阶段（T10—T15）已全部完成本地契约与端到端验收：** T10（`f16eb59`）、T11（`e8d8907`）、T12（`cb2cf5e`）、T13（`3bef208`）、T14（`5fe6add`）、T15（`c6e5392`）。下一阶段进入 [03：逐步实现 Agent Runtime](03-agent-runtime.md) 首卡 [T16：先做一个只调用一次模型的 Agent](T16-single-turn-agent.md)。先保持一个 Chat Completions 协议；字段名是建议，语义是验收依据。每个任务都由你手写实现和测试。

## T10：从字节流读出完整 SSE 帧

> 细化实施卡与验收记录：[T10：从字节流读出完整 SSE 帧](T10-sse-decoder.md)（已完成，`f16eb59`）

**前置：T08。文件：ai/internal/sse/decoder.go。**

**需求：** 网络读取可以在任意位置分段，协议实现仍能拿到完整事件。

**字段与方案：** 帧包含 Event（可选事件名）、Data（数据文本）、ID（可选事件 ID）。解码器接收 io.Reader，逐帧读取；使用普通解析器，不需要观察者或事件总线。HTTP 请求的取消和 Body 关闭由上一层管理。限制单帧大小时用明确配置和错误，不能用一个隐含的小缓冲区截断工具参数。

**验收：**
- 同一份输入一次读完和每次只读几个字节，得到相同帧。
- 处理换行、CRLF、注释行、空行边界和多行 data；保持 data 内文本。
- 大事件完整读取或明确报大小错误，不能返回截断后看似合法的内容。
- 读到 EOF 只报告底层结束，不自行认定模型成功；没有帧分隔符的未完成帧按 SSE 规则处理。

**边界与对照：** 本模块不解析 JSON、不识别模型、usage 或终止标记。Pi 的统一事件流见 [event-stream.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/event-stream.ts)；它是统一事件契约的参考，不是要照搬的 Go SSE 解码器。

## T11：约定调用方如何消费、结束和关闭对话流

> 细化实施卡与验收记录：[T11：约定调用方如何消费、结束和关闭对话流](T11-chat-stream-contract.md)（已完成，`e8d8907`）

**前置：T03、T05、T10。文件：ai/chat/event.go、stream.go；ai/api/chat.go。**

T05 已经固定 `api.Chat.Stream` 的参数，以及 `chat.Stream` 的 `Next`、`Event`、`Result`、`Close`。本任务补事件字段和消费行为，不改这组签名。`api.Complete` 继续只调用 `Result`，不循环 `Next`。

**需求：** 调用方能逐条读事件，并在结束后取得最终或部分结果。

**字段与方案：** Event.Kind 区分内容开始、文本增量、usage 更新、完成、失败；ContentIndex 标识块位置，TextDelta 保存新增文本，Usage 保存该次请求最新快照，不能当作本次新增用量。各事件只携带对应类型的数据。先用带类型的结构体，不用无约束的 map。

建议 Stream 提供 Next、Event、Result、Close 四项能力：单消费者；Next 推进读取；Event 返回当前事件；Result 自己等到流结束并返回最终结果与错误，调用方不必先把 Next 走完；Close 幂等并释放资源。通过创建流时的 context 传递取消。对话 adapter 只有 `Stream` 这一个方法，完整结果由 `api.Complete` 取 `Result` 得到。先在 Result 或 Next 这次调用里读取，确有需要再加入后台 goroutine。

**验收：**
- 无事件、正常完成、读取失败、调用方提前 Close 的状态可以区分。
- 还没人调用 `Next` 时，`Result` 自己读到结束并返回最终结果；正常完成和失败可以区分。重复读取最终结果不重复记账。
- Close 后不再产生新事件，重复 Close 不报二次关闭错误。
- 消费者不继续读取时，也能通过 Close/context 释放资源。

**边界与对照：** 现在可以用内存帧和假的读取器验证契约；先不写模型原生事件转换。[Pi 统一流与事件](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/event-stream.ts)提供行为参考；这里选择 Go 的单消费者拉取语义。

## T12：将 Chat Completions 文本流还原成完整结果

> 细化实施卡与验收记录：[T12：将 Chat Completions 文本流还原成完整结果](T12-openai-chat-stream.md)（已完成，`cb2cf5e`）

**前置：T09、T10、T11。文件：ai/api/openaichat/stream.go、response.go；ai/chat.go。**

**需求：** 同一次调用既能展示文字增量，也能获得最终文本和 usage。

**字段与方案：** adapter 保存当前内容块、原始结束原因、已知 usage、终止证据和底层错误；流事件中的累计 usage 更新当前快照。只有成功终止才返回成功；上游已明确完成后是否需要额外标记，按该协议已核对的终止规则判断。未知原生内容不能悄悄丢弃。`Stream` 复用现有目标解析和 HTTP 注入；请求选项由明确配置控制。

用量复用 T02 的完整字段与口径，响应和流共用计数映射规则，处理上游实际报告的基础、缓存和思考计数。按上游事件语义逐字段更新，未报告的字段不以默认零覆盖已有值。

仅 usage 解析或数值异常时，保留有效文本和已有合法用量，通过最终 Response.Diagnostics 告知调用方；统计异常不单独终止正常的模型流。真正的传输、取消或协议终止错误仍按流契约处理。

**验收：**
- 多个文字增量合并正确，最终结果保留响应 ID 与结束原因。
- 相同请求的 usage 快照先为 10 后为 15，最终为 15，不是 25。
- 结束后补发 usage 的场景不漏计；usage 缺失仍保持缺失。
- 缓存与思考明细的已知值、明确零与缺失分别保留，不重复加入父计数或总量。
- 没有成功终止证据的 EOF、非法事件和读取错误返回部分结果及错误。
- context 取消/提前关闭后，测试服务观察到连接或请求被取消；不留下后台读取。

**对照：** [Pi Chat 流处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L542)。测试样本属于本地回放，不能称为真实入口验证。

## T13：向模型声明一个工具

> 细化实施卡与验收记录：[T13：向模型声明一个工具](T13-declare-tool.md)（已完成，`3bef208`）

**前置：T03、T09。文件：ai/chat/tool.go、request.go、options.go；ai/api/openaichat/tools.go。**

**需求：** 调用方能够声明 get_weather 这样的工具，让模型知道名称、描述与输入格式。

**字段与方案：** Tool.Name 为非空名称，Description 为说明，Parameters 用 json.RawMessage 保存 JSON Schema；同一请求内名称唯一。Request.Tools 为声明列表。ToolChoice 表达未指定、auto、none、required、指定名称，指定名称须存在。Strict 是可选意图，不能默认声称所有网关支持。

用数据结构和转换函数即可。声明中没有执行函数；本任务校验 JSON/Schema 的基本结构，完整的“实际参数符合 Schema”在 T17 执行前完成。

**验收：**
- 工具名称、描述、Schema 被映射为原生工具定义。
- 重名、空名称、非法 JSON、指定不存在的工具在发请求前失败。
- 未指定 ToolChoice 与显式 none 不混淆。
- Schema 中的 required、枚举、additionalProperties 不被任意删除。

**边界与对照：** 本任务不执行工具。样本见 [工具请求](../protocol-request-examples.md)；Pi 参考 [convertTools](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1471)。

## T14：完整表达一次工具调用及其结果历史

> 细化实施卡与验收记录：[T14：完整表达一次工具调用及其结果历史](T14-tool-history.md)（已完成，`5fe6add`）

**前置：T13。文件：ai/chat/content.go、message.go、response.go；ai/api/openaichat/messages.go、response.go。**

**需求：** 调用方拿到工具调用后，可以手动提供结果，再发第二次模型请求。

**字段与方案：** ToolCall 包含 ID、Name、Arguments；完整参数用 json.RawMessage 保存，避免先解码成浮点数导致精度丢失。ToolResult 包含 ToolCallID、Content 和 IsError；工具消息通过调用 ID 关联。Assistant 的 Content 允许文本与工具调用按原顺序共存。非法 JSON、非完整参数需保留诊断或明确解析失败，不能替换为一个看似可执行的空对象。

使用带类型的内容块与显式历史校验；先保存完整 Assistant 消息，再保存各工具结果。调用方不能只保留提取出来的工具名而丢掉 Assistant 其他内容。

**验收：**
- 一次工具调用 → 一个结果 → 第二次请求，调用 ID 正确关联。
- 同一响应多个工具调用保持顺序，结果不会绑定到错误调用。
- 文本和工具调用混合时，文本仍能在结果/历史中找到。
- 孤立的工具结果、重复冲突 ID、无效参数被明确发现。

**边界与对照：** 只做手动两轮，自动执行归 agent。目标若已经要求推理状态重放，应把 T30 必需的最小部分提前完成，不能删除必要状态后宣称第二轮已支持。[Pi 历史转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/transform-messages.ts#L91)。

## T15：拼接工具参数流，区分完整与截断

> 细化实施卡与验收记录：[T15：拼接工具参数流，区分完整与截断](T15-stream-tool-arguments.md)（已完成，`c6e5392`）

**前置：T12、T14。文件：ai/chat/event.go；ai/api/openaichat/stream.go。**

**需求：** 工具参数即使分成多段、多个调用交错到达，也能得到正确的最终调用。

**字段与方案：** 以原生调用索引和 ID 管理每个调用的缓冲；事件包含 ToolCallIndex、ToolCallID、ArgumentsDelta。原始增量可供展示，最终 Arguments 与可执行状态只在结束并校验后产生。整个响应的截断/失败状态也参与判断，参数恰好能解析不等于该响应允许执行。

采用局部解析状态，不需要通用状态机框架。增量字符串不是可执行命令。

**验收：**
- 两个交错工具调用的参数分别正确拼接。
- 字符串转义、Unicode 和跨网络分段不会被错误解码。
- 参数只收到一半时保留部分结果，完整状态为否。
- 输出长度截断或流失败时，之后的 Runtime 测试能够证明 handler 不会执行。

**对照：** [Pi Chat 工具增量](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L542)。完成本阶段后进入 [最小 Agent Runtime](03-agent-runtime.md)。
