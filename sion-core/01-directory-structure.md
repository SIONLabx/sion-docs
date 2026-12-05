# 01：SDK 职责、文件目录与依赖方向

更新于 2026-10-29。本节采用 ai / agent 两个顶层功能目录：ai 收拢模型调用能力，agent 管理工具循环。一个 Go module，入口分别为 ai.Client 与 agent.Agent；根目录保留模块配置与文档。已按用户要求创建下列源码骨架与 go.mod；Go 文件仅包含首行职责注释和 package 声明，具体 Go 签名尚未冻结，功能尚未实现。

## 已确认的定位与范围

**sion-core 规划为可供 SION 或其他 Go 应用使用的模型调用与 Agent Runtime SDK。模型调用层处理协议交互，返回生成内容、工具调用、usage 和元信息；后续可选的 agent 层负责模型与工具之间的自动循环。**

| 项目 | 已确认范围 |
|---|---|
| 接入入口 | DeepSeek、火山方舟、第三方 Coding Plan 等网关 |
| 协议兼容 | 明确支持 OpenAI、Anthropic 协议；按对话与图片生成细分具体协议 |
| 对话 | 纯文本对话；文字与图片作为输入的图片理解 |
| 图片生成 | 图片生成模型；设计容纳文本提示词和可选参考图，实际能力由入口与模型决定 |
| 调用内容 | System Prompt、历史消息、工具声明和生成参数 |
| Agent Runtime | 后续增加可选 agent 层，负责循环、注册工具执行、运行状态、事件、停止条件和用量汇总 |
| 返回内容 | 完整结果或受支持的流式事件、工具调用、结束状态、usage、响应标识等 |
| 模型名称 | 保持开放、可配置，使用实际入口接受的模型 ID，不固定旧版本清单 |
| 本期模态 | 文本与图片；音频、视频暂不接入 |
| 协作方式 | 用户手写 Go 实现，助手维护设计、源码对照和验收说明 |

模型调用层负责工具声明与工具调用结果的表达。Agent Runtime 调度调用方提供的工具函数，并管理自动循环和运行内状态。工具业务实现、长期会话保存、上下文裁剪/压缩策略、提示词内容和配置文件读取由应用提供或注入。接收 System Prompt 与决定应该写什么 System Prompt 是两项不同职责。

支持范围并不意味着每个入口和模型都提供全部能力。

## 基于 Pi 分析的目录结论

项目式介绍与完整模块概览见 [sion-core README](../../sion-core/README.md)。本节进一步解释这些目录如何协作、依赖如何组织，以及实现时需要满足的语义约束。

模型调用层放入 ai/，由 ai.Client 围绕 chat 与 images 两种操作提供调用入口；连接入口与模型配置放 ai/provider，原生协议转换集中在 ai/api 下的具体实现。在此之上新增可选 agent package，复用同一个 Client 完成通用执行循环。

核心调用过程是：调用方用 SDK 组织 System Prompt、消息、图片、工具和参数；模型调用层选择显式配置的协议，校验并编码请求，解析完整响应或流，返回内容、工具调用、usage 与相关元信息。直接使用 Client 时由调用方决定下一次调用；使用 Agent Runtime 时由 Runtime 调度工具并继续循环。

| 组织决定 | 原因与调用方得到的能力 |
|---|---|
| ai 入口包提供 Client、入口预设和默认协议装配 | 普通调用只需配置入口、组织请求并调用，无需手动管理 adapter |
| 可选 agent package 复用模型调用层 | 多个应用共享工具循环、停止条件和运行事件，单次调用仍可独立使用 |
| chat 与 images 分开 | 图片理解仍是对话；图片生成的参数、逐项结果与流有独立语义 |
| content 与 usage 保持共享 | 同一图片表示和缺失用量规则可供两类操作复用 |
| provider 表达入口与目标 | 同一模型可经不同网关调用，同一入口也可提供多种协议 |
| api 按交互格式拆分 | 多个供应商和第三方入口能够复用同一个协议实现 |
| ai/chat/reasoning.go 表达推理意图 | 统一处理未指定、关闭、开启、等级与预算，原生字段留在 adapter |
| 各 adapter 内分别组织 compat、options、messages、response 与 stream | 兼容涉及配置、请求、历史与返回值，规则与执行位置需要清楚 |
| 请求快照与响应回放跟随 adapter | 增加某个入口差异时，可直接验证它改变的原生请求和统一结果 |

DeepSeek、火山方舟、Coding Plan 在首版主要体现为入口配置与兼容配置。只有出现现有实现不能表达的独立交互格式时，才增加协议实现。模型名字不决定文件位置，也不决定协议选择。

Pi 的 55 个兼容字段条目用于检查遗漏，按当前接入需要逐项实现；首版不承诺覆盖 Pi 的全部能力。具体证据见 [调用链说明](pi-protocol-flow.md) 与 [兼容清单](pi-compatibility.md)。

## 对调用方承诺什么

ai.Client 按模型操作提供少量方法；可选 Agent Runtime 提供独立的运行入口。下表名称是表达设计意图的候选名称，不是已发布的方法签名。

| 候选调用 | 输入 | 返回 |
|---|---|---|
| Chat | 模型 ID、System/User/Assistant/Tool 消息、工具声明、生成参数 | 完整对话响应与 usage。它消费 adapter 的流，再取最终结果 |
| StreamChat | 同一套对话请求 | 同一条流上的增量事件与最终响应 |
| GenerateImages | 模型 ID、提示词、可选参考图、尺寸等生成参数 | 图片集合、逐项状态、元信息与 usage |
| StreamImages | 同一套图片请求，在目标支持时使用 | 图片生成进展、逐项结果与最终响应 |
| Agent.Run | 输入与历史、模型目标、可执行工具、运行选项及注入的 Client | 运行事件、最终/部分结果、停止原因、逐次与累计已知 usage |

图片理解属于对话：User 消息可以同时包含文字和图片，不额外建立 vision 调用入口。

chat 提供消息、内容块与工具声明的构造帮助；images 提供图片生成请求的构造帮助。普通调用方使用入口预设或显式连接配置，再直接传入模型 ID。Client 默认装配内置协议，自定义实现通过公开接口注入。

“扁平化”体现在使用过程：配置入口 → 组织请求 → 调用 → 消费结果。调用方不必先维护模型目录，也不必手动组装内置协议。内部 package 集中维护不同规则。

## 文本与图片消息怎样组装

先看 [协议请求格式：真实 JSON 与差异](protocol-request-examples.md)。其中按相同场景给出 Chat Completions、Responses、Anthropic Messages 的完整纯文本、图文和工具请求，再对照 OpenAI / 方舟图片生成与 DeepSeek 官方请求；每份 JSON 都有独立文件、请求地址和官方依据。

本节只记录由这些协议差异推导出的 SDK 设计。消息组装分成两步：调用方用 SDK 构造有语义的消息，adapter 再把消息编码成目标协议格式。消息内容决定要编码哪些内容块，目标能力决定是否允许发送这些内容。

建议将 User 消息规范化为角色与有序的内容块列表。首版输入块包括 Text 和 Image；纯文本快捷构造最终也产生一个 Text 块。这是内部表示的设计建议，不是任何厂商的 JSON 格式。

SDK 提供纯文本消息的快捷构造，以及接收多个内容块的消息构造方式。两者生成相同的规范化消息结构，供同一条对话调用路径使用。块必须带有明确类型，不让调用方手工拼装各协议的原始 JSON。

用户消息的内容不能分成相互独立的 texts 和 images 数组再重新拼接，否则会丢失原本的交错顺序。消息列表的顺序、消息内内容块的顺序都应保留。

| SDK 内容 | Chat Completions 的典型编码 | Responses 的典型编码 | Anthropic Messages 的典型编码 |
|---|---|---|---|
| 单个 Text 块 | 接口允许时使用 content 字符串，或 text 内容块 | input_text 内容块 | 接口允许时使用字符串，或 text 内容块 |
| Text 与 Image 混合 | text 与 image_url 内容块数组 | input_text 与 input_image 内容块数组 | text 与 image 内容块数组 |
| 内存图片数据 | 带 MIME 类型的 data URL | 带 MIME 类型的 data URL | source 中的 base64 数据和 media_type |
| 图片 URL | image_url 对象中的 url | input_image 的 image_url | image.source 的 URL 来源 |

典型编码依据：[OpenAI 图片输入](https://developers.openai.com/api/docs/guides/images-vision?api-mode=responses)、[Anthropic 图片输入](https://platform.claude.com/docs/en/build-with-claude/vision)。具体网关是否接受某种表示仍以其协议与配置为准。

只有单个纯文本块且不携带会丢失的附加信息时，adapter 才可按协议使用字符串简写。含图片时按顺序编码内容块；多文本块或带元信息的内容也不随意合并。多模态模型收到纯文本消息时，仍可走纯文本的编码分支。

校验分为两层：SDK 检查内容块类型、图片来源是否互斥、内存图片是否具有 MIME 类型等结构条件；adapter 结合目标配置检查角色、图片来源类型、格式、数量和已知大小限制。未知能力不等于明确不支持；协议能表达时允许上游验证。已知不支持图片或无法表达请求时，明确报错，不丢弃图片后继续发送文字。

角色也有约束：首版 System Prompt 使用文本，User 接受文字与图片；Assistant 的推理、工具调用等块由响应契约定义，ToolResult 中的图片支持按目标协议处理。一个角色能够携带图片，不代表所有角色都能携带图片。

ai/chat/content.go 维护对话内容块及角色约束，ai/content/image.go 维护可复用的图片数据表示；各 adapter 的 messages.go 负责原生消息组装，compat.go 只记录该协议下的格式差异。图片生成仍使用 images.Request，与图片理解共用图片表示。

Pi 基线中的 UserMessage 同时接受字符串和 TextContent / ImageContent 数组；本方案建议在 SDK 构造后统一成内容块列表，避免后续每个 adapter 都重复处理字符串与数组两套内部表示。这是 Go 设计选择，不是 Pi 的原有约束。

## 目标文件目录

一个 Go module，ai/ 与 agent/ 并列。原先根目录的 Client、配置和协议装配归入 ai package；原来的 chat、images、content、usage、provider、api 与私有实现也归入 ai/。项目根目录不再定义第二套 SDK 入口。下列文件骨架已建立，具体实现留待后续手写。

~~~text
sion-core/
├── AGENTS.md                         # 协作方式与架构约定
├── README.md                         # 项目介绍、模块职责与目录入口
├── go.mod                            # 模块路径、Go 版本与依赖声明
│
├── ai/                               # 统一模型调用 SDK，package ai
│   ├── client.go                     # Client 构造、目标解析与调用分派
│   ├── config.go                     # 默认入口、HTTP 客户端与扩展注入
│   ├── presets.go                    # DeepSeek、火山等入口便利配置
│   ├── builtins.go                   # 默认装配内置协议
│   ├── chat.go                       # 单次对话与流式对话调用
│   ├── images.go                     # 图片生成与受支持的图片流调用
│   │
│   ├── chat/                         # 对话公共契约
│   │   ├── message.go                # 消息构造、历史、工具结果与重放信息
│   │   ├── content.go                # 有序的文本、图片、推理与工具内容块
│   │   ├── tool.go                   # 工具名称、描述与参数 Schema
│   │   ├── reasoning.go              # 推理开关、等级、预算及相互约束
│   │   ├── options.go                # 采样、输出限制、工具选择与兼容策略
│   │   ├── request.go                # 模型 ID、入口选择、消息、工具与参数
│   │   ├── response.go               # 完整结果、usage、元信息与转换诊断
│   │   ├── event.go                  # 文本、推理、工具、用量与终止事件
│   │   └── stream.go                 # 消费事件、最终结果、取消与关闭
│   │
│   ├── images/                       # 图片生成公共契约
│   │   ├── request.go                # 模型 ID、入口选择、提示词与参考图
│   │   ├── options.go                # 尺寸、数量、输出格式等选项
│   │   ├── response.go               # 图片集合、逐项状态与 usage
│   │   ├── event.go                  # 图片进展、完成、失败与整体结束
│   │   └── stream.go                 # 受支持的图片流消费与关闭
│   │
│   ├── content/
│   │   └── image.go                  # 共享图片表示：URL、内存数据、MIME
│   ├── usage/
│   │   └── usage.go                  # 可选计数、缓存/推理明细与原始用量
│   │
│   ├── provider/                     # 调用入口与目标配置
│   │   ├── provider.go               # 地址、认证、请求头、按操作配置的路由
│   │   ├── model.go                  # 可选模型描述与模型级覆盖
│   │   ├── capabilities.go           # 支持、不支持、未知及已知限制
│   │   └── target.go                 # 合并配置，得到一次调用的目标
│   │
│   ├── api/                          # 公开协议接口及实现
│   │   ├── chat.go                   # 对话接口与流式扩展接口
│   │   ├── images.go                 # 图片接口与流式扩展接口
│   │   ├── errors.go                 # 调用错误、上游状态与原因
│   │   ├── transport.go              # 可注入的 HTTP 执行契约
│   │   ├── openaichat/               # OpenAI Chat Completions
│   │   ├── openairesponses/          # OpenAI Responses
│   │   ├── anthropic/                # Anthropic Messages
│   │   ├── openaiimages/             # OpenAI Images
│   │   └── arkimages/                # 方舟图片生成
│   │
│   └── internal/                     # 仅供 ai 内部实现使用
│       ├── sse/                      # SSE 帧解码，不解释模型内容
│       │   └── decoder.go            # SSE 帧解码入口
│       └── httpx/                    # 共用 HTTP 执行与资源清理
│           └── client.go             # 共用 HTTP 执行入口
│
├── agent/                            # Agent Runtime，package agent
│   ├── agent.go                      # 构造、运行配置与 Run 入口
│   ├── client.go                     # Runtime 需要的最小模型调用接口
│   ├── loop.go                       # 模型 → 工具 → 模型循环及终止判断
│   ├── tool.go                       # chat.Tool 声明与执行函数绑定
│   ├── executor.go                   # 参数校验、执行调度与结果收集
│   ├── state.go                      # 每次运行独立的消息、回合与工具状态
│   ├── options.go                    # 调用次数、超时、执行及上下文策略
│   ├── event.go                      # Run/Turn/Tool 事件，关联 chat 流事件
│   └── result.go                     # 停止原因、完整/部分结果与逐次/累计用量
│
└── examples/                         # 后续最小可运行使用示例
    ├── chat/                         # 文本调用与 usage
    ├── stream/                       # 消费事件、取消与最终结果
    ├── vision/                       # 文字与图片混合输入
    ├── tools/                        # 单次调用的工具声明与两轮历史
    ├── images/                       # 图片生成与逐项结果
    └── agent/                        # 注册工具后自动完成多轮调用
~~~

对话协议可按下面的职责组织文件，以 ai/api/openaichat 为例。其他协议采用相同职责划分，文件按实际复杂度合并或拆分；图片协议只保留自身需要的部分。

~~~text
ai/api/openaichat/
├── adapter.go                        # 实现公开协议接口，组织调用
├── compat.go                         # 类型化兼容配置、默认值与校验
├── options.go                        # 推理、预算、采样、缓存和输出限制转换
├── messages.go                       # 角色、图文、工具历史与状态重放
├── tools.go                          # 工具 Schema、选择与约束支持
├── request.go                        # 原生请求、端点、请求头
├── response.go                       # 完整结果、usage、结束原因与原生错误
├── stream.go                         # 原生增量事件与最终结果汇总
├── adapter_test.go                   # 从公开协议接口验证行为
└── testdata/
    ├── requests/                     # 完整请求 JSON 快照
    └── responses/                    # 完整响应、SSE、错误和中断回放
~~~

compat.go 定义并解析规则，options.go、messages.go、tools.go、response.go、stream.go 在对应位置应用规则。例如 DeepSeek 的 thinking.type 由参数转换处理，reasoning_content 历史由消息转换处理，响应中的推理增量别名由流处理。ai.Client 只负责分派，不解释这些原生字段。

不要求为每个文件再建立接口。真正需要替换的是整个协议实现和 HTTP 执行能力；普通数据转换可以是协议 package 内的函数。ai/internal/sse 只负责 SSE 帧格式，内容块、usage 和结束事件仍由 adapter 解释。

上述源码骨架已按用户要求创建。三个对话 adapter 使用上面的文件划分；两个图片 adapter 仅保留 adapter、compat、options、request、response、stream 和 adapter_test 文件。当前测试文件尚无测试用例；examples 各子目录及 testdata 的 requests / responses 目录先用 README.md 记录职责，后续补充可运行示例和测试样本。

现有文档请求样例继续保存在知识库 examples/requests；实现某个 adapter 时，再建立与其输出对应的测试快照，不能将官方协议示例自动当作 SDK 的逐字输出。

测试与对应 package 放在一起，上表未逐一展开。文件很短时可以合并，职责不因文件数量改变。

content 与 usage 被 chat 和 images 两组真实接口共同使用，所以单独放置。它们是调用方和自定义 adapter 都能导入的公共契约，不能藏在 internal 中。

## Agent Runtime 的职责

agent 负责接收一次运行输入、调用模型、执行已注册工具、追加结果、决定继续或停止；同时管理运行内状态、事件、限制和 usage 汇总。工具的业务函数由应用注入，Runtime 实际调用这些函数并管理执行流程。

chat.Tool 保持模型可见的工具声明；agent.Tool 在声明之外绑定执行函数。协议 adapter 只编码声明，不能序列化业务函数，也不能自行运行工具。

Client.Chat 保持一次模型调用的语义；Agent.Run 可以包含多个模型请求和工具执行。agent 通过最小模型调用接口接收 Client，不导入 ai 入口包或具体协议实现，因此普通 SDK 使用者和 Runtime 使用者可以分别选择入口。

最小版本先完成顺序执行、完整参数校验、模型调用次数限制、超时/取消、明确停止原因、运行事件及逐次/累计已知用量；并发工具、持久化恢复等在实际需要时扩展。运行内历史由 agent 管理，长期存储和上下文裁剪/压缩策略由应用提供或通过后续扩展接入。

图片理解继续使用 chat；图片生成可以由应用注册为工具，内部调用 Client 的 images 操作，agent 核心不强制依赖 images。

Pi 源码依据、建议目录、循环过程与验收条件见 [Agent Runtime 设计](agent-runtime.md)。这一规划替代此前将整个 Agent 循环和工具执行都划归调用方的设计。

## 入口、协议、模型与操作

| 概念 | 含义 | 例子 |
|---|---|---|
| Provider | 一套已配置的调用入口 | 用户自定义的 codingplan，包括地址和凭证 |
| Protocol | 请求与响应的交互格式 | OpenAI Chat Completions / Responses / Images、Anthropic Messages、方舟图片生成 |
| Model ID | 该入口接受的模型标识 | deepseek/deepseek-v4-pro |
| Operation | 本次要执行的操作 | 对话、图片生成；各自可具有流式能力 |

调用方给出的第三方模型 ID 包括：

~~~text
deepseek/deepseek-v4-pro
ali/qwen3.7-max
zhipu/glm-5
deepseek/deepseek-v4-flash-0731
deepseek/deepseek-v4.1-flash
xiaomi/mimo-v2.6-flash
azure/gpt-5.6-sol
~~~

这些字符串作为调用方提供的例子保留，不构成 SDK 的内置支持清单，也未在此验证其可用性和能力。SDK 原样传递模型 ID；不根据斜杠前缀改写名称、选择官方厂商地址或推断协议。官方入口的模型 ID 也由调用方提供。

Provider 的默认地址、认证和请求头可以复用；路由按操作配置，并允许模型级覆盖。例如同一个方舟入口的对话和图片生成可以使用不同协议。目标解析至少确定入口、模型 ID、操作、协议及有效连接配置，不能只用一个全局 api 字段覆盖所有操作。

普通调用不要求 Model 已注册：没有可选模型描述时，使用 Provider 的操作路由直接发送该模型 ID。没有相应操作路由、没有对应 adapter 或已知能力不支持时，明确返回错误。

原 catalog 的连接与模型描述职责移到 provider。首版不建立强制模型注册表；以后确实需要模型搜索或目录查询时，再设计可选能力。SDK 不读取 .sion、models.json 或 auth.json，应用读取后通过配置接口传入。

## 协议兼容范围

兼容协议是 SDK 的核心职责。用户已明确要求兼容 OpenAI 与 Anthropic；本方案把它们细化为下列协议实现，并保留方舟图片生成的独立实现。这是首版目标，当前仅有 Go 文件骨架，尚无协议功能实现或兼容性测试结果。

| 协议 | 对应 SDK 操作 | 实现位置 |
|---|---|---|
| OpenAI Chat Completions | 对话、图片理解、工具调用、受支持的流式响应 | ai/api/openaichat/ |
| OpenAI Responses | 同样的 chat 操作，映射独立的输入项、输出项和事件格式 | ai/api/openairesponses/ |
| Anthropic Messages | 同样的 chat 操作，转换 System Prompt、内容块与工具历史 | ai/api/anthropic/ |
| OpenAI Images | 文本或受支持参考图驱动的图片生成、对应结果与图片流 | ai/api/openaiimages/ |
| 方舟图片生成 | 方舟的图片请求、逐项结果和流式事件 | ai/api/arkimages/ |

“OpenAI-compatible”必须具体到协议；一个入口支持 Chat Completions，不代表同时支持 Responses 或 Images。协议实现处理请求格式和响应语义，provider 配置决定实际请求地址、认证与模型。兼容 OpenAI 协议也可以用于第三方网关；兼容 Anthropic Messages 也可以用于该网关提供的 DeepSeek 等模型。

以上操作中的具体能力仍取决于入口和模型。本轮范围是 SDK 已定义的文本、图片、工具声明和生成结果，不将某个厂商的全部管理端点、内置工具或服务端会话功能一并纳入。

协议兼容应覆盖：

1. 连接与认证：地址和路径组合、认证方式、协议版本头及用户配置的额外 headers。
2. 请求转换：System Prompt、消息角色、文字与图片内容、工具 schema、工具调用与工具结果历史。
3. 参数适配：采样、推理、工具选择、输出限制以及图片尺寸等；不支持的显式要求要反馈给调用方。
4. 结果转换：完整响应、增量事件、工具参数拼接、结束原因、上游错误与请求标识。
5. 用量转换：输入/输出 token、缓存/推理明细、图片计数，保留缺失与计数包含关系。

每种协议的 compat.go 处理该协议下的入口差异，例如是否接受某字段、某参数应使用哪个名字、usage 在何种事件中出现。兼容配置按目标协议解释，不增加一个到处判断模型名或厂商品牌的全局兼容模块。

例如某 Coding Plan 网关同时提供 Chat Completions 与 Messages 入口时，可以为相同模型 ID 显式选择其中一个路由，调用方继续使用相同的 chat 请求。是否实际提供两种入口由网关文档和验证确定。SDK 不根据模型前缀猜测协议，也不在请求失败后自动切换另一种协议。

兼容性通过每个 adapter 的请求快照和响应回放验证，覆盖文本、图片、工具、正常流结束、流中断及 usage。单个模型的文本请求成功，不代表该入口的全部协议能力已经通过验证。

## 模型能力与参数适配

能力描述绑定“入口 + 模型 + 操作”，包括文本/图片输入与输出、工具调用、推理、流式输出及已知限制。支持、明确不支持和未知必须能区分；模型 ID 的前缀不参与推断。

对于未知能力，只执行 SDK 可以确定的格式检查，并允许目标协议能够表达的请求发送到上游，由真实结果确认。协议本身无法表达的显式要求应返回错误；不能因为声明未知就丢掉图片、工具或参数。

provider 承载通用配置与协议专有配置材料，具体 adapter 拥有专有配置类型、默认值、覆盖规则和原生参数转换。可用 json.RawMessage 承载材料，由目标 adapter 解码并校验；provider 不导入具体协议 package。

常用入口通过 ai/presets.go 中的预设提供配置。高级调用方可使用 adapter 提供的类型化配置构造帮助，将配置封装为 provider 可以承载的材料；这不要求普通调用方手写各协议的请求 JSON。provider 的能力描述保持独立，推理等级到原生值的具体映射由对应 adapter 的配置类型解释。

覆盖顺序为协议默认规则 → 显式选用的入口预设 → 入口配置 → 模型级配置 → 本次请求中允许覆盖的选项。不同协议的兼容材料不得交叉合并。未设置、显式关闭和显式零值应保留区别。

presets.go 提供 DeepSeek、方舟等入口的便利配置和适用的兼容规则；第三方网关使用自己的显式配置。调用 DeepSeek 品牌的模型不等于使用 DeepSeek 官方入口的预设。

### 推理兼容怎样落入这些文件

ai/chat/reasoning.go 表达调用方意图，至少区分未指定、关闭与开启，并承载可选等级和预算。它检查意图内部是否矛盾，例如显式关闭时同时要求高强度；具体公开字段名与等级集合在手写时确定。

adapter 的 compat.go 确定支持哪些控制方式、原生值及已知限制；options.go 把统一意图转为 reasoning_effort、thinking.type、output_config.effort、budget_tokens 等原生字段。通用请求不携带这些原生字段名称。消息历史中的签名、加密推理数据等由 message.go 保留带来源的不透明信息，adapter 的 messages.go 决定能否在当前目标重放。

推荐默认拒绝已知无法满足的显式要求。允许调整等级或省略参数时，由调用方选择相应策略，response.go 所在的结果契约提供诊断。诊断应区分请求意图、SDK 实际发送的控制值和上游明确返回的信息；发出了 high 不代表 SDK 可以证明模型内部实际消耗了多少思考预算。

输出额度也需要统一语义。建议把通用 token 输出上限定义为包含推理的总输出额度，把数值推理预算视为其中的分配约束；SDK 不为迁就某个协议自动扩大调用方明确给出的总上限。具体协议无法表达时按能力规则反馈。这是 sion-core 的设计建议，与 Pi 部分预算路径会增加原生 max_tokens 的做法有区别。

此处只增加 chat 内的文件职责，无需建立全局 thinking、reasoning 或兼容 package。图片生成的能力与参数仍由 images 和相应图片 adapter 解释。

## 返回结果、usage 与流的约束

- 对话返回完整生成内容、工具调用、结束原因、响应标识与实际可获得的元信息；工具参数增量在结束时形成完整工具调用。直接调用 Client 时由使用者处理工具调用；使用 Agent Runtime 时由 Runtime 执行注册工具并继续循环。
- 图片生成返回 URL 或图片数据及对应格式、尺寸等已知信息，保留逐项失败与整体完成状态。多图请求部分失败时，已有成功结果仍可交给调用方。
- content.Image 表达 URL 或带 MIME 类型的内存数据，由 adapter 转为目标格式。首版图片 URL 直接传递或返回；文件读取、结果保存由调用方决定。如果目标不接受 URL，显式要求数据输入，不隐式下载转换。
- usage 中输入、输出、总 token 数与缓存、推理等明细保留“缺失”状态，不能把缺失补成零。统一计数需说明包含关系；推理和缓存明细可能是其他计数的子集，不能重复相加。
- 回答可用而仅 usage 异常时，保留正常内容、合法计数与原始用量，将不可用计数保持为 nil，并通过响应诊断交给调用方处理；不单独因此令模型调用失败。校验方法只报告问题，日志记录由调用方决定。
- 图片计数与上游特有用量通过可选字段和原始用量明细保留。首版不维护价格表或替上游计算账单。
- 流中出现的累计 usage 不逐事件相加；adapter 根据上游语义更新快照，最终响应保留最后已知用量。流中断时不宣称统计完整。
- Stream 采用单消费者语义，区分正常完成、取消和错误终止；调用方可关闭流并通过 context 取消。提前退出消费必须关闭，底层连接和读取任务随之释放。
- 开流前的失败直接返回调用错误；开流后的失败结束事件流，并在最终取结果时保留错误及可用的部分结果。无终止证据的 EOF 不能当作成功。
- 协议接口按操作拆分。对话 adapter 只实现流，完整结果由消费这条流得到；图片生成是另一组接口。只做对话的 adapter 不必实现图片。上游一次 JSON 响应也可以装进这条流，再由消费方取最终结果。
- Agent 的用量按实际模型请求汇总，每次请求只计入一次；保留逐次结果、缺失标记及不完整的小计。Runtime 事件区分运行、模型回合和工具调用，模型流事件继续复用 chat 契约。
- 错误保留分类、上游状态码、错误码、请求标识和原因，调用方可通过 Go 的错误机制检查。adapter 解析原生错误，Client 将目标解析等调用前错误归一化。首版不自动重试可能已被上游接受的生成，也不在流中断后自动重放请求。

具体字段及方法签名在手写相应模块时细化，上述语义约束应保持一致。

2026-11-08 新增 [统一错误处理参考与推荐方案](error-handling.md)：建议将字段校验集合与调用错误契约放在公共基础 package ai/aierr，供 provider、chat 等模块复用，避免它们反向依赖 api。2026-12-05，[E01](tasks/E01-unified-errors.md) 已创建该 package，`provider.Resolve` 改为依赖它。下面的依赖图若仍把 provider 写成只依赖标准库，以这次实现为准。

## 依赖方向

下图描述 import 关系，不是运行时数据流。ai 入口包导入内置协议以完成默认装配；具体实现依赖公开契约，不反向导入 ai 入口包。

~~~mermaid
flowchart TD
    App["调用方"] --> Client["ai：Client 与配置预设"]
    App --> Agent["agent：可选运行时"]
    Agent --> Chat
    Agent --> Usage
    App --> Chat["ai/chat"]
    App --> Images["ai/images"]
    Client --> API["ai/api：协议接口与调用错误"]
    Client --> Provider["ai/provider：配置与目标解析"]
    Client --> Chat
    Client --> Images
    Client --> Adapters["ai/api 下的各个协议实现"]
    API --> Provider
    API --> Chat
    API --> Images
    Adapters --> API
    Adapters --> Provider
    Adapters --> Chat
    Adapters --> Images
    Adapters --> Private["ai/internal/sse、httpx"]
    Chat --> Content["ai/content"]
    Images --> Content
    Chat --> Usage["ai/usage"]
    Images --> Usage
~~~

图中 adapter 节点合并表示多个实现；每个实现只导入自己使用的数据契约。按需使用 content、usage 的 adapter 也可直接导入它们。自定义 adapter 实现同样的 api 接口，由调用方注入 Client。

依赖规则：

1. ai/content、ai/usage、ai/provider 是基础 package，不依赖 ai 入口包、agent、ai/chat、ai/images 或 ai/api。
2. ai/chat 与 ai/images 可依赖 ai/content 和 ai/usage，彼此独立，不依赖 agent、ai/provider、ai/api 或 ai 入口包。请求只保存模型 ID 和可选入口标识，不嵌入完整配置。
3. ai/api 定义协议接口，依赖 ai/provider、ai/chat 和 ai/images；不导入任何具体实现。
4. 具体 adapter 不导入 ai 入口包或其他具体 adapter。协议间共用代码在真实重复出现后再提取。
5. ai 入口包负责公共调用与默认装配；自定义 adapter 所需契约必须是公共 package。
6. agent 依赖 ai/chat、ai/usage 等公共契约，通过本 package 声明的最小调用接口接收 ai.Client；ai 不依赖 agent，agent 也不导入 ai 入口包或具体协议实现。上图表示 import 关系，运行时调用 Client 通过注入完成。

模型调用与运行时的职责分别落在 ai 和 agent。ai 内的公共数据契约供应用及自定义 adapter 导入，默认协议由 ai 入口包 装配；ai/internal 只服务 ai 内部实现，agent 不依赖它。

## 一次调用怎样穿过目录

以第三方 Coding Plan 上的图片理解请求为例：

1. 调用方配置入口，用 chat 与 content 的构造帮助组织 System Prompt、文字、图片和工具声明。
2. Client 根据入口选择、模型 ID 与对话操作，使用 provider 解析 Target；可选模型描述参与校验与覆盖。
3. Client 找到目标协议的 adapter，由其检查参数和图片表示，构造原生请求。
4. adapter 使用注入的 HTTP 客户端发起请求；流式响应通过 ai/internal/sse 解码，再由协议实现解释内容。
5. adapter 返回 chat 的事件、完整结果及 usage；直接调用 Client 的应用自行决定后续操作，Agent Runtime 则消费这些结果、调度注册工具并发起下一次模型调用。

如果改成生成图片，Client 使用图片生成操作对应的路由，输入输出换为 images 契约。图片表示与用量契约仍可复用。此例只说明调用路径，不声称具体网关已支持图片输入。

## 接入与源码依据

现有 [models.md](../models.md) 是旧的应用侧配置示例，记录了一个 KSO Anthropic 入口；它不构成最新模型能力声明，也不是 SDK 的固定配置文件格式。

完整请求体与字段差异已整理到 [协议请求示例](protocol-request-examples.md)；以下是本轮核对的官方资料，供追溯接口依据。

- [OpenAI Chat Completions](https://developers.openai.com/api/reference/resources/chat)：Chat Completions 的请求与结果契约。
- [OpenAI Responses](https://developers.openai.com/api/reference/responses/overview)：Responses 独立的接口形态；消息与事件转换另行实现。
- [OpenAI Images](https://developers.openai.com/api/reference/resources/images)：文本/图片输入对应的图片生成接口与结果。
- [Anthropic Messages](https://platform.claude.com/docs/en/api/messages/create)：System Prompt、消息内容块、工具与响应结构。
- [Anthropic 流式响应](https://platform.claude.com/docs/en/build-with-claude/streaming)：增量事件、结束与累计 usage 的语义。
- [DeepSeek Chat Completions](https://api-docs.deepseek.com/api/create-chat-completion/)：官方入口的请求、工具、响应与 usage 依据。
- [DeepSeek Responses](https://api-docs.deepseek.com/guides/responses_api/)：同一厂商可以提供多种协议，具体使用哪种由入口配置决定。
- [方舟 Chat API](https://docs.volcengine.com/docs/ark/chat-api?lang=zh&redirect=1)：本期关注文本和图片输入，其他模态不纳入首版。
- [方舟图片生成 API](https://docs.volcengine.com/docs/ark/image-generation-api?lang=zh&redirect=1)：图片参数、结果与用量的依据。
- [方舟图片生成流式事件](https://console.volcengine.com/ark/region%3Acn-beijing/docs/image-generation-streaming-responses)：逐项结果、结束与 usage 的依据。

这些是 2026-10-29 本轮查看的在线接口资料，实际实现时仍应核对文档及目标入口行为。第三方网关能力以其文档和验证为准，不能从官方接口直接推定。

Pi 阅读基线为 `d5b3de22d0e24a3e9c38a9410d3329b099717283`，详见 [源码对照表](pi-source-map.md)。该基线区分 ProviderStreams 与 ProviderImages，提供 ImagesContext、AssistantImages、ImageModel；其 OpenRouter 图片实现通过 Chat Completions 传输，说明业务操作与线上的接口路径不必一一对应。

sion-core 的 provider 配置、公开 Go 接口、图片流与 usage 缺失语义是本项目的设计选择，不逐项照搬 Pi。Go package 组织依据见 [Go 官方模块组织指南](https://go.dev/doc/modules/layout)。

## 手写任务与验收

主线实现已拆成 [8 个阶段、47 张任务卡](tasks/README.md)，另有独立任务 E01 处理统一错误契约，从 [T01：统一文本消息](tasks/T01-text-messages.md) 开始。每张卡给出字段建议、实现方案、前置条件和验收场景；下面保留整体架构验收标准。

建议先实现一次文本对话及 usage，再覆盖流、工具、图片理解，逐步完成 Chat Completions、Messages、Responses 三种对话协议，随后实现 OpenAI Images 与方舟图片生成。真实模型在实现时根据调用方可用配置确认。

单一协议的流和工具历史打通后即可实现最小 Agent Runtime，不必等待所有协议完成。先使用模拟模型调用器和工具函数验证循环，再替换为实际 Client。

目录设计应能通过以下检查：

1. 为已有网关增加新模型 ID，不必修改 SDK 源码或内置模型清单。
2. 一个 Client 能调用文本对话、带图片的对话和图片生成，结果具有明确类型。
3. 同一个 Provider 的对话与图片生成能分派到不同协议实现。
4. 更换协议时，System Prompt、图片、工具与参数被明确转换或拒绝，不被静默丢弃。
5. 正常响应、缺失 usage、累计 usage、流中断和图片部分失败均能明确表达。
6. 自定义 adapter 只需 SDK 的公共 package；普通用户可以直接使用内置实现。
7. 本地 HTTP 请求快照和响应回放能验证协议转换；取消验证能证明读取任务和连接被释放。
8. 同一组 chat 请求可经过 Chat Completions、Responses、Messages 三种 adapter 转换，并明确处理各协议的能力差异。
9. 更换第三方网关的地址、认证或兼容配置时，协议选择保持显式，模型 ID 不被自动改写。
10. 纯文本、单图和多图交错消息经过各 adapter 后保持角色与内容顺序；已知不支持图片的目标明确拒绝请求，图片不会被静默丢弃。
11. 未指定推理、显式关闭、启用等级及数值预算经过各 adapter 时具有可解释的映射；已知无法满足的要求报错，允许的调整返回诊断。
12. 同一入口增加模型级兼容覆盖时，变更集中在配置及目标协议实现；不需要在 Client 中增加模型名分支。
13. 工具调用、签名或加密状态随完整 Assistant 历史保留来源，下一轮由 adapter 校验重放条件；调用方不必手工拼原生历史 JSON。
14. 注入 Client 和工具函数后，Agent Runtime 可完成模型 → 工具 → 模型的闭环，并返回停止原因、运行事件和逐次/累计已知 usage。
15. 不使用 agent 的应用继续得到单次模型调用语义；更换协议无需修改 Runtime 循环。

这些是后续实现与验收目标，当前尚未编写或验证 Go 实现，也不代表已完成对应练习。
