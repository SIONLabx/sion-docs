# Pi 源码对照表

## 阅读基线

- 仓库：[earendil-works/pi](https://github.com/earendil-works/pi)。
- 本地位置：工作区 references/pi。
- 提交：`d5b3de22d0e24a3e9c38a9410d3329b099717283`。
- 核对日期：2026-10-29。

以下链接固定到该提交。后续 Pi 升级时，应先核对行为与位置，再更新基线；不要把当前版本的实现细节当作所有版本都必须遵循的规则。

先读 [Pi 怎样支持多协议模型](pi-protocol-flow.md) 理解调用链、消息转换、兼容配置与响应归一化，再用本表定位源码。推理开关、等级、预算和其他兼容项的详细索引见 [Pi 推理参数与兼容清单](pi-compatibility.md)。

## 建议阅读顺序

| 顺序 | 源码 | 先回答的问题 |
|---|---|---|
| 1 | [types.ts：Context、消息、SimpleStreamOptions、Model、AssistantMessageEvent](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts) | agent 与模型实现交换哪些统一数据？ |
| 2 | [models.ts：streamSimple、createProvider](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L929) | 如何找到 provider，并调用它的协议实现？ |
| 3 | [anthropic.ts：provider 工厂](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/anthropic.ts) | 一个入口如何组合配置、认证和 API 实现？ |
| 4 | [simple-options.ts：buildBaseOptions 与预算帮助函数](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/simple-options.ts) | 哪些参数逻辑可以由多种协议共享？ |
| 5 | [anthropic-messages.ts：streamSimple 与 buildParams](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L956) | 统一推理意图怎样转成原生请求？ |
| 6 | [anthropic-messages.ts：响应处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L730) | content_block 等原生事件怎样变成统一事件？ |
| 7 | [event-stream.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/event-stream.ts) | 增量事件与最终结果如何联系？ |
| 8 | [compat-schema.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/compat-schema.ts) | 哪些差异被表达成兼容配置，分别意味着什么？ |
| 9 | [openai-completions.ts：buildParams](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L785) | 为什么 OpenAI-compatible 还需要多种参数格式？ |
| 10 | [openai-completions.ts：detectCompat / getCompat](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1587) | 自动推断与显式覆盖如何配合？ |
| 11 | [transform-messages.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/transform-messages.ts#L91) | 换模型与不完整工具历史为什么需要转换？ |

表中的文件名和函数名是主要定位依据；行号用于当前基线的快速跳转。第一次不必读完全部文件，先沿一个可用入口的文本请求追踪，再看第二种协议与图片生成。

图片与用量的补充阅读：

| 源码 | 观察什么 |
|---|---|
| [types.ts：ProviderStreams 与 ProviderImages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L319) | 对话流与图片生成拥有独立的协议契约 |
| [types.ts：ImageContent、ToolCall、Usage](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L438) | 图片表示、工具调用及用量统计；注意推理 token 的包含关系 |
| [types.ts：UserMessage](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L579) | Pi 接受字符串或 Text/Image 内容块数组；Go 方案建议在构造后规范化为有序块列表 |
| [types.ts：ImagesContext 与 AssistantImages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L661) | 图片生成的输入、输出和可选 usage |
| [types.ts：Model 与 ImageModel](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L840) | 模型能力和不同操作的模型描述 |
| [models.ts：generateImages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L990) | 图片生成如何通过 provider 分派 |
| [openrouter-images.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openrouter-images.ts) | 图片生成操作也可以用 Chat Completions 传输，不据 URL 路径定义业务操作 |

OpenAI Responses 的补充阅读：

- [openai-responses.ts：stream、streamSimple、buildParams](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses.ts#L154)：独立的请求构造与调用路径。
- [openai-responses-shared.ts：convertResponsesMessages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses-shared.ts#L192)：历史消息和输入项转换。
- [openai-responses-shared.ts：processResponsesStream](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses-shared.ts#L503)：原生事件还原为统一流。

阅读时聚焦文本、图片输入、工具与 usage；本项目不搬运该文件中的全部供应商特例或认证流程。

## 用测试理解兼容行为

- [anthropic-temperature-compat.test.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/test/anthropic-temperature-compat.test.ts)：观察何时省略 temperature，以及如何在发送前捕获 payload。
- [anthropic-eager-tool-input-compat.test.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/test/anthropic-eager-tool-input-compat.test.ts)：观察工具流式选项如何改变请求体和 headers，以及本地 HTTP 服务器如何捕获请求。
- [openai-completions-thinking-token-budget.test.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/test/openai-completions-thinking-token-budget.test.ts)：后续预算章节的阅读材料。

## Go 的补充依据

- [Organizing a Go module](https://go.dev/doc/modules/layout)：根 package、多文件 package、公共子 package 与 internal 的组织规则。
- [Managing dependencies](https://go.dev/doc/modules/managing-dependencies)：module path、go.mod，以及以后从 SION 引用本地 sion-core 的依赖管理入口。

## Agent Runtime 的补充阅读

用户提出后续由 sion-core 负责循环调用，目录采用同一 module 下并列的 ai 与 agent，模型调用在 ai，循环在 agent。职责与验收见 [Agent Runtime 设计](agent-runtime.md)。以下均为同一源码基线，不表示要将 Pi 的全部 Agent 能力一次实现。

| Pi 源码 | 观察什么 |
|---|---|
| [agent/package.json](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/package.json) | Agent 层依赖模型调用层 |
| [agent-loop.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L172) | 模型调用、工具执行、历史追加、继续与停止 |
| [AgentTool](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/types.ts#L466) | 模型可见声明与 execute 函数的组合 |
| [Agent 事件与执行方式](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/README.md) | Run/Turn/Tool 事件、串行/并行结果顺序和上下文准备 |

## 当前 Go 目录中的落点

Go 按职责重新组织 package，不把 Pi 的每一个 TypeScript 文件变成目录。

| Pi 中的职责 | sion-core 目标位置 |
|---|---|
| 消息、工具声明、统一参数、对话响应、事件与流 | ai/chat/ |
| Agent 循环、注册工具执行与运行内状态 | 可选 agent/，通过最小调用接口接收 ai.Client |
| SimpleStreamOptions 与推理意图 | ai/chat/reasoning.go 定义开关、等级与预算；原生映射由各 adapter 的 options.go / compat.go 处理 |
| 图片生成输入与结果 | ai/images/；图片流按方舟接口单独设计 |
| 两类操作共享的图片表示 | ai/content/；增加 URL / 内存数据的明确表示 |
| Usage 与上游用量解析 | ai/usage/ 定义共享契约，adapter 负责映射 |
| Model 元数据、Provider 配置与目标准备 | ai/provider/；模型描述可选，普通调用无需注册模型 |
| 统一调用分派与入口装配 | ai package 中的 client.go、chat.go、images.go、presets.go、builtins.go |
| 对话与图片生成的协议契约 | ai/api/chat.go、ai/api/images.go，流式作为扩展接口 |
| Anthropic / Chat Completions / Responses 参数与消息转换 | ai/api/anthropic/、ai/api/openaichat/、ai/api/openairesponses/ |
| 协议特有兼容规则 | 各 adapter 内的 compat.go |
| SSE 字节流解码 | ai/internal/sse/ |

依赖图与调用路径见 [第 01 节](01-directory-structure.md)。ai/api/openaiimages 与 ai/api/arkimages 分别依据 OpenAI Images 和方舟官方接口设计。Pi 的 OpenRouter 图片实现用于理解职责划分，不能直接证明其他图片接口兼容其 payload。

## 阅读时保留的区分

Pi 的目录、内置模型目录、异步机制与费用估算是它的实现选择。sion-core 学习统一消息、协议分派、参数映射与响应归一化；公开 Go 接口、流关闭与错误终止、用量缺失、图片逐项失败需要单独设计。首版不搬运价格表、分类器或完整模型目录。

本期输入与输出范围为文本和图片，音频和视频暂不接入。具体网关能力仍须通过接口约定或验证得知；Pi 对原生供应商的兼容规则不能证明第三方网关也具有同样行为。
