# Pi 怎样支持多协议模型

核对日期：2026-10-29。源码基线：`d5b3de22d0e24a3e9c38a9410d3329b099717283`，对应工作区 references/pi。本节解释该版本的实现，不将它等同于 sion-core 已实现的能力。

Pi 先定义共同的消息、工具、调用选项、响应与事件，再为每种协议提供转换实现。Provider 将入口配置与协议实现装配起来，Model 携带具体目标和能力。调用方使用同一套数据，原生请求和响应的差异集中在协议实现内部。

## 一次请求的实际路径

```mermaid
flowchart TD
    A["调用方：Model、Context、统一选项"] --> B["Models：规范化输入、查找 Provider、解析认证"]
    B --> C["Provider：使用已装配的协议实现"]
    C --> D["openai-completions"]
    C --> E["openai-responses"]
    C --> F["anthropic-messages"]
    D --> G["统一事件流与 AssistantMessage"]
    E --> G
    F --> G
```

图中的每个协议实现都负责两端转换：发送前组装原生请求，接收后解释原生事件并更新统一结果。网络调用发生在各协议实现内部。

当前 `Models.streamSimple()` 先调用 `normalizeContext()`，再查找 Provider、应用认证，最后调用 Provider 的 `streamSimple()`。`completeSimple()` 直接等待同一条流的 `.result()`，所以普通结果与流式事件共用转换逻辑。依据：[Models 调用入口](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L929)、[统一流的 result()](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/event-stream.ts#L86)。

该版本还保留 `compat.ts`，用于旧的全局调用和 API registry。它的文件说明明确推荐新代码使用 `createModels()` 与 Provider 工厂；阅读旧教程时要区分这两条入口。依据：[兼容入口说明](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/compat.ts#L1)。

## 1. 先统一调用方表达的内容

`Context` 包含 `systemPrompt`、`messages` 和 `tools`。User 消息允许纯文本字符串，也允许 Text/Image 内容块数组；图片的公共表示是 Base64 数据与 MIME 类型。Assistant 消息则可以包含文本、推理块和工具调用。依据：[Context 与统一事件](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L782)、[内容块类型](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L422)、[消息类型](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L561)。

这个版本有一个容易漏掉的步骤：`normalizeContext()` 把顶层 `systemPrompt` 和 `tools` 放进开头的 System 消息，工具定义保存在其 `toolsAdded` 中。进入 Provider 的是 `TranscriptContext`，不再直接读取顶层的两个快捷字段。依据：[normalizeContext](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/transcript.ts#L10)。

后续 System 消息还能更新指令或工具集合。目标支持会话中的 System 消息时按能力发送；不支持时，`resolveTranscript()` 重放更新并合并成开头的 System 消息。这是对会话语义的处理，不只是换几个 JSON 字段名。依据：[系统消息重放与折叠](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/transcript.ts#L73)。

这与 sion-core 的推荐设计有区别：Pi 的 User 内容保留“字符串或块数组”两种形式；sion-core 当前建议由构造方法规范化为有序块列表。

## 2. 分开选择入口、模型与协议

| 信息 | Pi 中的字段或实现 | 用途 |
|---|---|---|
| 入口 | `model.provider` 与 Provider 工厂 | 确定服务入口和认证装配 |
| 模型 | `model.id` | 写入上游请求的 `model` |
| 协议 | `model.api` 与 Provider 装配的实现 | 确定消息、参数和事件的格式 |
| 连接 | `model.baseUrl`、headers、认证解析结果 | 决定实际发往哪里、使用何种凭证 |
| 能力与兼容 | `input`、`reasoning`、`compat` 等 | 调整图片、推理、工具与字段行为 |

`createProvider()` 接受单一协议实现或按协议名索引的映射。单一实现直接使用；多个实现时按 `model.api` 查表。没有对应实现会返回错误。这条分派路径不根据请求失败去轮流尝试其他协议。依据：[Model 定义](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L840)、[Provider 查找](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L843)、[createProvider 分派](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L1077)。

源码里有两个具体例子：

- DeepSeek 的内置 Provider 设置 DeepSeek 地址和认证后，直接复用 `openAICompletionsApi()`。因此新增采用相同协议的厂商，不必从头实现消息转换。依据：[deepseekProvider](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/deepseek.ts#L1)。
- OpenRouter 的一个 Provider 同时装配 `anthropic-messages` 与 `openai-completions`，通过模型的 `api` 区分。它还单独装配图片生成实现。依据：[openrouterProvider](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/openrouter.ts#L62)。

协议分派与兼容推断要分开看：分派由装配关系与 `model.api` 决定；具体协议内部的 `detectCompat()` 确实会检查厂商、URL，部分规则也检查模型 ID。这是 Pi 的实现选择，不能说它完全不依赖模型名称。

## 3. 每个协议实现负责原生请求转换

三个对话实现遵循共同的 `ProviderStreams` 契约，提供 `stream()` 和 `streamSimple()`。`streamSimple()` 接收通用推理等级、工具选择等选项；协议实现将其转换成自己支持的参数，再进入请求构造和发送。依据：[ProviderStreams](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L310)。

| 相同输入含义 | Chat Completions 实现 | Responses 实现 | Anthropic Messages 实现 |
|---|---|---|---|
| System Prompt | 生成 `system` 或 `developer` 消息 | 本版本通常生成 `input` 内的 `system` 或 `developer` 项 | 初始指令放顶层 `system` 文本块数组 |
| User 纯文本 | 允许 `content` 字符串 | 生成 `input_text` 内容块 | 允许 `content` 字符串 |
| User 图片 | `image_url.url` 中放 data URL | `input_image.image_url` 中放 data URL | `image.source` 中放 Base64 与 MIME 类型 |
| 普通函数工具声明 | `tools[].function.parameters` | `tools[].parameters` | `tools[].input_schema` |
| 工具结果历史 | `role: tool`，带 `tool_call_id` | `function_call_output`，带 `call_id` | User 内容里的 `tool_result`，带 `tool_use_id` |

这里描述的是本地 Pi 实现的选择。之前的 [协议请求 JSON 示例](protocol-request-examples.md) 展示协议允许的完整请求，例如 Responses 使用顶层 `instructions`；它们不是 Pi 实际生成请求的快照。协议允许多种写法，Pi 选择适合统一历史转换的写法。

对应源码：

- [Chat Completions：convertMessages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1178)、[convertTools](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1471)。
- [Responses：convertResponsesMessages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses-shared.ts#L192)、[convertResponsesTools](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses-shared.ts#L439)。
- [Anthropic：buildParams](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L1155)、[图片转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L138)、[工具转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L1622)。

例如同一张图片在 Pi 内部始终是 `data` 加 `mimeType`。Chat Completions 和 Responses 转换时拼成 data URL，Anthropic 转换时把两项分别放入 `source.data` 和 `source.media_type`。调用方不必维护三份图片消息。

## 4. 同一协议下的差异由 compat 控制

本节只列举关键字段。完整的推理等级映射、开关、预算、回退与其他兼容清单见 [Pi 推理参数与兼容清单](pi-compatibility.md)，其中包含完整原生请求 JSON 和当前六组 compat Schema 的 55 个字段条目。

即使都声称兼容 Chat Completions，入口也可能接受不同参数。Pi 在该协议的 `detectCompat()` 中生成默认配置，再由 `getCompat()` 用显式 `model.compat` 逐项覆盖。依据：[detectCompat / getCompat](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1587)。

| 兼容项 | 影响 |
|---|---|
| `maxTokensField` | 输出限制写成 `max_tokens` 或 `max_completion_tokens` |
| `supportsDeveloperRole` | 结合模型推理能力决定应用指令角色 |
| `supportsUsageInStreaming` | 是否发送 `stream_options.include_usage` |
| `supportsStrictMode` | 工具定义是否可以发送 `strict` |
| `thinkingFormat` | 推理选项编码为 `reasoning_effort`、`thinking`、`enable_thinking` 等形式 |
| `requiresReasoningContentOnAssistantMessages` | 重放 Assistant 历史时是否补充 `reasoning_content` |

以 DeepSeek 为例，该基线自动兼容规则会选择 `max_tokens`、`system` 指令角色和 DeepSeek 的推理参数格式。配置既参与请求构造，也参与历史重放；并不是只调整 base URL。依据：[请求参数构造](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L785)、[DeepSeek 推理参数分支](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L914)。

Anthropic 和 Responses 有各自的兼容类型与处理规则，不共用 Chat Completions 的全部选项。例如 Anthropic 的 `supportsTemperature` 控制是否发送温度，`forceAdaptiveThinking` 决定通用推理等级按 effort 还是预算方式转换。依据：[Anthropic 兼容项](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L223)、[通用推理选项转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L956)。

## 5. 换协议后的历史消息也需要处理

第一轮文本请求转换比较直接，多轮历史还包含前一个模型产生的工具调用、推理签名等数据。Pi 的 `transformMessages()` 处理这些跨模型问题：

- 调整工具调用 ID，并同步修正工具结果中的关联 ID。
- 更换模型时移除不能跨模型重放的推理内容及相应签名。
- 对缺少结果的工具调用补充标记为错误的 `No result provided` 工具结果。
- 不重放错误或取消产生的不完整 Assistant 回合。
- 当 `model.input` 不包含图片时，把 User 和 ToolResult 中的图片替换为文字说明。

依据：[transformMessages 完整实现](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/transform-messages.ts#L1)。这些是 Pi 为历史可继续使用采取的策略，不是所有 SDK 必须采用的协议要求。特别是图片降级，与 sion-core 当前建议的“已知不支持图片时明确拒绝”不同。

## 6. 接收端也做统一转换

| 原生文本增量 | Pi 输出的统一事件 |
|---|---|
| Chat Completions 的 `choices[].delta.content` | `text_delta` |
| Responses 的 `response.output_text.delta` | `text_delta` |
| Anthropic 的 `content_block_delta` / `text_delta` | `text_delta` |

工具输入的 JSON 增量也会被累积、解析，产生共同的 `toolcall_start`、`toolcall_delta`、`toolcall_end`。最后得到同一类 `AssistantMessage`，其中包含内容、工具调用、usage、结束原因和响应标识。依据：[Chat Completions 流处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L542)、[Responses 流处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses-shared.ts#L503)、[Anthropic 流处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L704)。

usage 的转换包含计数语义：

- Chat Completions 从输入 token 中扣除单列的缓存读写 token，分别存入 `input`、`cacheRead`、`cacheWrite`，保留输出和推理明细。
- Responses 从最终响应的 usage 提取并转换相关计数。
- Anthropic 先从 `message_start` 取得用量，之后按 `message_delta` 中实际出现的字段更新，而不是把每次累计值相加。
- Pi 的 `reasoning` 是 `output` 的子集，不能再额外加进总数。

依据：[Chat Completions usage](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1508)、[Responses usage](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses-shared.ts#L624)、[Anthropic usage 更新](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L851)、[Usage 类型](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L456)。

Pi 还会估算费用，部分基础计数在未返回时初始化或回退为零。sion-core 当前设计要求保留缺失状态、不维护价格表，这两点不应照搬。

## 7. 图片生成使用另一组契约

Pi 为图片生成定义 `ImageModel`、`ImagesContext`、`AssistantImages` 和 `ProviderImages.generateImages()`。Models 选择 Provider 后，再按图片模型的 `api` 分派到图片实现。图片理解仍走对话消息。依据：[ProviderImages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L334)、[Models.generateImages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L990)、[图片实现分派](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L1189)。

基线中的 OpenRouter 图片实现通过 Chat Completions 端点传输。可见“对外做什么操作”和“底层使用哪个端点”是两个维度，不能只按 URL 路径划分 SDK 职责。依据：[OpenRouter 图片实现](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openrouter-images.ts#L41)。

## 对 sion-core 的启发

| Pi 的做法 | sion-core 的推荐落点 |
|---|---|
| 统一消息、工具、事件与结果 | `ai/chat/`；共享图片与用量放 `ai/content/`、`ai/usage/` |
| Provider 装配与目标信息 | `ai/provider/` 与 ai 包中的 Client / presets / builtins |
| 每个协议提供独立转换实现 | `ai/api/openaichat/`、`ai/api/openairesponses/`、`ai/api/anthropic/` |
| 同协议的特殊字段和行为 | 每个 adapter 的 `compat.go` |
| 独立的图片生成契约 | `ai/images/` 及对应图片 adapter |

需要保留本项目的选择：模型 ID 原样传递，协议路由显式配置；能力与兼容规则不根据模型前缀猜测；已知不支持的显式请求报错；usage 缺失与零值分开。单次模型调用返回工具调用，后续可选的 agent 层负责执行已注册工具并循环，工具业务函数由应用提供。详见 [Agent Runtime 设计](agent-runtime.md)。以上仍是设计约定，当前仅已创建 Go 文件骨架，功能尚未实现。

## 阅读练习与验收

先跟踪一个 DeepSeek 纯文本调用，再对照 Anthropic 的同一输入，最后加入一张图片和一个工具声明。读完后应能指出：

1. 哪个函数决定选用哪个协议实现。
2. System Prompt、图片和工具 Schema 在哪里变成目标字段。
3. 为什么 `max_tokens`、推理参数和流式 usage 不能只凭“OpenAI-compatible”统一发送。
4. 返回内容、工具增量和 usage 在哪里还原成共同类型。

上述结论来自源码阅读；本次没有调用模型，也没有把练习标记为已完成。后续可参考 [通过 onPayload 捕获请求的现有测试](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/test/anthropic-temperature-compat.test.ts#L40)，在不发送网络请求的情况下检查转换后的 payload。
