<!-- 用第二种协议验证统一契约与 Agent Runtime 的独立性。 -->

# 第四阶段：尽早用 Anthropic 验证公共契约

当前状态：第三阶段已收官（T22 `1ed5d4d`），第四阶段首卡 **[T23：同一套文本请求可以走 Anthropic Messages](T23-anthropic-messages-text.md)** 已完成（`22eec0d`）；当前推进 **[T24：同一工具与 Agent 循环可以走 Messages](T24-anthropic-messages-tools.md)**。先实现 Messages 的本地协议行为；使用它的真实入口可以是第三方网关，不要求先接入 Anthropic 官方账号。兼容格式与具体模型能力分别验证。

## T23：同一套文本请求可以走 Anthropic Messages

> 细化实施卡：[T23：同一套文本请求可以走 Anthropic Messages](T23-anthropic-messages-text.md)

**前置：T02、T09；默认顺序路线在 T22 后进入，也可在 T09 后先验证本卡的文本路径。文件：ai/api/anthropic/adapter.go、request.go、messages.go、response.go、compat.go；ai/builtins.go。**

**需求：** 调用方保持 chat.Request 的用法，通过显式配置更换协议。

**字段与方案：** 复用 Model、Messages、Usage、FinishReason。adapter 配置包含版本头、认证方式和默认输出上限；这些是目标入口明确提供的配置。System 消息映射到该协议要求的位置，不能简单复制 Chat Completions 的消息数组。初期只接受可明确映射的前置 System 文本；不能表示的中途 System 更新先明确拒绝。用量按 T02 已定义的字段与缓存、推理包含关系映射，保留各字段的缺失状态；本卡不依赖 Agent 的累计用量功能。

采用第二个 Adapter，继续注入同一 HTTP 执行接口。禁止引入 agent 中的协议判断。本任务先通过 adapter 的显式默认输出上限满足协议要求，未配置时报清楚的配置错误；公共请求的 MaxOutputTokens 在 T26 加入后，再允许它覆盖此默认值。

**验收：**
- 相同 System/User 文本意图得到正确的原生请求。
- 请求头遵循配置，未传必需上限且无默认时不会发送无效请求。
- 完整响应、缺失 usage、响应标识、上游错误进入同一公共结果。
- 切换协议不要求调用方维护两套业务消息类型。

**对照：** [Messages 请求样本](../protocol-request-examples.md)、[Pi 请求构造](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L1155)。

## T24：同一工具与 Agent 循环可以走 Messages

> 细化实施卡：[T24：同一工具与 Agent 循环可以走 Messages](T24-anthropic-messages-tools.md)

**前置：T14、T18、T23。文件：ai/api/anthropic/tools.go、messages.go、response.go。**

**需求：** 已注册的业务工具不用修改，就能通过 Messages 完成模型 → 工具 → 模型。

**字段与方案：** Tool.Name/Parameters 映射到该协议的工具定义；ToolCall.ID/Arguments 与 ToolResult.ToolCallID/IsError 映射到原生调用和结果块。错误结果的表达由 adapter 决定，统一契约保持不变。原生内容块有序；工具结果在该协议要求的角色和位置发送。

仍使用 Adapter。若遇到统一契约不足，先用一个同时覆盖两个协议的场景证明缺口，再修改公共类型，不把原生字段散进 Runtime。

**验收：**
- 同一个脚本化工具场景在两个协议中均两次请求完成。
- 多工具 ID、结果顺序及工具错误状态正确。
- agent 源码不新增对 Anthropic 或 Chat Completions 的判断。
- 模型截断时不运行工具，取消不会变成普通工具错误继续循环。

**对照：** [Pi Messages 消息/工具转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L1622)，原生格式以现有请求样本为准。

## T25：Messages 原生流转换成统一事件

**前置：T12、T22、T24。文件：ai/api/anthropic/stream.go、response.go。**

**需求：** 使用者消费同一 chat.Stream/agent 事件方式，不需要识别 Messages 事件名。

**字段与方案：** 按块索引保存文本/工具内容；原生消息开始、块增量、用量更新、终止和错误各自归一化。输入/输出计数可能分散于不同事件，应按字段更新并保留缺失，不用零值清空已有值。状态只属于当前请求。

**验收：**
- 文本流和交错工具参数流均合成正确结果。
- 不同事件分别提供的输入/输出 usage 最终均保留。
- 显式错误、无成功终止的 EOF、取消均返回已有部分结果与错误。
- T21/T22 的 Runtime 事件消费方式保持成立。

**对照：** [Pi Messages 响应处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L704)。思考与签名在 T29/T30 补齐；如果所选模型必需这些能力，应提前相应任务，不能把必须保留的块当普通未知字段丢掉。
