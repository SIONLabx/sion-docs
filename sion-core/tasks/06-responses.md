<!-- 将 OpenAI Responses 按文本、工具、图片、流和推理逐步接入。 -->

# 第六阶段：OpenAI Responses

全部任务待开始。沿用前两个协议已经验证的公共契约；每张卡只增加一种可观察能力。具体输入项、输出项与事件格式归本 adapter，Runtime 不认识这些原生格式。

## T33：Responses 的一次完整文本调用

**前置：T02、T09、T26。文件：ai/api/openairesponses/adapter.go、request.go、messages.go、response.go、compat.go；ai/builtins.go。**

**需求：** 显式选择 Responses 路由后，同一文本请求能返回统一结果。

**字段与方案：** 将 Model、System/User/Assistant 文本转换为该协议的输入项；解析输出项、实际模型、响应标识、usage 与状态。结束状态区分成功、未完成和失败。既有 FinishReason 若无法准确表达，应带原始值并明确处理，不能把所有 2xx 都归为正常完成。

继续使用 Adapter 与 HTTP 注入。不要把 Chat Completions 原生结构改几个字段后复用。

**验收：**
- 同一纯文本意图生成独立的 Responses 请求快照。
- 多个输出文本项按顺序保留。
- completed、incomplete、failed 各自归一化为确定结果/错误。
- usage 缺失与缓存、推理等细分项按 T02 已定义的字段与包含关系映射。

**对照：** [Responses 请求示例](../protocol-request-examples.md)、[Pi Responses 实现](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses.ts)。

## T34：Responses 的工具调用与完整历史

**前置：T14、T30、T33。文件：ai/api/openairesponses/tools.go、messages.go、response.go。**

**需求：** 同一个工具和 Runtime 可以经 Responses 完成两轮调用。

**字段与方案：** 区分原生 item ID、call ID 和工具名称；工具结果必须关联原生调用要求的 ID。按顺序保留工具、文字、推理或其他必需的重放项。通用 ToolCallID 和 ReplayData 的含义保持一致，不能把不同标识塞进同一字段后靠猜测恢复。

**验收：**
- 两轮工具请求中的关联 ID 正确。
- 多调用、混合输出和必需重放项保持原顺序。
- 参数非法/截断时不触发 handler。
- 第三种协议接入后，agent 不增加协议分支。

**对照：** [Pi Responses 历史转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses-shared.ts#L192)。

## T35：Responses 的图片输入

**前置：T31、T32、T33。文件：ai/api/openairesponses/messages.go。**

**需求：** T32 的图文输入测试也能用于 Responses。

**字段与方案：** 输入继续使用有序 Text/Image 块；该协议的 input_text/input_image 等具体格式由 adapter 生成。URL 与数据输入按目标能力分别校验。

**验收：**
- 相同图文意图在三种协议都有原生请求快照。
- 多图、文本交错顺序不变。
- 不支持的角色/图片来源类型明确失败。
- 修改协议配置不改变调用方消息组装方式。

**对照：** [Responses 图文请求](../protocol-request-examples.md)。本卡复用公共 Image，不另设 ResponsesImage 类型给普通调用方使用。

## T36：Responses 的流式事件与终止状态

**前置：T11、T33、T34。文件：ai/api/openairesponses/stream.go、response.go。**

**需求：** 文本、工具参数、原生结束状态都能转换成同一 chat.Stream。

**字段与方案：** 维护原生 item ID/索引到公共块索引的映射；明确新增项、增量和完成项的关系。保留每次请求最新 usage，不重复汇总。失败与 incomplete 的语义分别传到最终结果。

**验收：**
- 多输出项增量不会错接到别的文本或工具。
- 完成、失败、未完成三类事件有不同最终结果。
- 无成功终止证据的 EOF/取消保留部分结果与错误。
- 复用 T22 的流式 Agent 消费方式，工具只在响应完整后执行。

**对照：** [Pi Responses 流处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses-shared.ts#L503)。

## T37：Responses 的推理控制与不透明状态

**前置：T26、T27、T30、T36。文件：ai/api/openairesponses/options.go、compat.go、messages.go、response.go、stream.go。**

**需求：** 推理意图、可见结果和下一轮所需状态，在第三种协议中仍然分别保存。

**字段与方案：** 使用现有 Reasoning、Diagnostic、ReplayData；该协议支持哪些原生等级、是否能表示关闭或预算，由明确配置和目标能力决定。加密状态/摘要/可见文本分别处理，不能把一个摘要当作完整原生推理内容。发送 high 也不代表证明模型实际用了高预算。

**验收：**
- 未指定、关闭、等级、预算请求分别有正确映射或明确拒绝。
- 必需的不透明状态能够在同目标下一轮重放。
- 换到不兼容目标按 T30 的策略处理。
- 现有文本、图片和工具场景不因推理功能加入而丢失内容。

**对照：** [Pi Responses 参数与推理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses.ts)、[本项目兼容清单](../pi-compatibility.md)。本期不扩展为供应商全部服务端工具或会话管理接口。
