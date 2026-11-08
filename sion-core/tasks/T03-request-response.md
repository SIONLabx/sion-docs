<!-- T03：指导手写一次对话的请求、响应、结束原因与非致命诊断契约，不提供 Go 实现。 -->

# T03：表达一次请求和完整结果

状态：实现已通过本地功能验证；临时测试按用户要求在验证通过后删除，学习核对问题仍保留。Request、Response 的实现已提交并推送为 `5fae0a6`。前置任务：[T01：统一文本消息](T01-text-messages.md)、[T02：统一用量](T02-usage.md)。T02 实现已提交为 `21a7df5`，完整行为验证仍待补充。所属阶段：[第一条文本调用，T01—T09](01-first-chat.md)。更新于 2026-10-30。

本任务把已有 Message 和 Usage 组合起来：调用方用 Request 表达一次调用，用 Response 接收回答、用量、结束原因、响应标识和诊断。完成后得到可被 Client 与不同 adapter 共用的数据契约；联网调用由后续任务实现。

## 需求与完成后的体验

调用方可以表达：使用某个入口的模型，基于按顺序排列的系统、用户和助手消息生成回答。模型 ID 可以是 `deepseek/deepseek-v4-pro` 这样的完整字符串，SDK 保留它的原值。

调用方拿到结果后，可以显示助手回答，把回答继续放进历史，也可以单独读取 usage、结束原因和请求标识。即使 usage 缺失或异常，正常可用的回答仍然能够返回。

## 文件与职责

| 文件 | 本次负责的内容 |
|---|---|
| [ai/chat/request.go](../../../sion-core/ai/chat/request.go) | Request 的字段和请求结构校验 |
| [ai/chat/response.go](../../../sion-core/ai/chat/response.go) | Response、FinishReason、Diagnostic 的数据定义 |
| [ai/chat/message.go](../../../sion-core/ai/chat/message.go) | 复用已有消息与校验，不重新定义一套消息 |
| [ai/usage/usage.go](../../../sion-core/ai/usage/usage.go) | 复用已有用量与校验，不把用量字段复制进 Message |

Request 和 Response 使用普通结构体即可。T03 不要求 Builder、NewRequest、NewResponse 或通用 Optional，也不需要为每个数据结构再加 interface。

## 第一步：定义并校验 Request

| 字段 | 建议类型 | 用途与约束 |
|---|---|---|
| `Model` | string | 必填，表示请求的模型 ID；空字符串和纯空白非法，其他值原样保留 |
| `Provider` | string | 可省略，表示本地配置的入口标识；空字符串表示使用 Client 显式配置的默认入口 |
| `Messages` | `[]Message` | 按顺序保存本次调用的全部消息，至少一条；每条都复用已有 Message.Validate |

Provider 表示“从哪个配置入口调用”，不等于厂商品牌，也不从 Model 的前缀推断。T03 只判断数据结构；入口是否存在、默认入口如何选择由 T09 的 Client 处理，T04 负责解析已经选定的入口。只有空字符串表示省略，不把其他入口标识悄悄改成默认入口。

System Prompt 继续使用 Messages 中的 system 消息表达，本次不再增加第二个 SystemPrompt 字段。历史由调用方显式传入；Request 不读取全局会话，也不自动追加以前的响应。

### Request.Validate 的检查顺序

1. 检查 Model 是否为空或纯空白。可以用去除空白后的结果做判断，但不能把处理后的结果写回 Model。
2. 检查 Messages 是否没有任何元素；nil 和长度为零都应报告内容缺失。
3. 逐条调用 Message.Validate，收集每条消息的问题，并附上消息下标。
4. 所有能独立完成的检查结束后统一返回错误；没有问题返回 nil。

例如，第 2 条消息出错时，错误位置可以表示为 `request.messages[1]`。原有内容块错误会继续保留在内层，通过 `%w` 包装后汇总，调用方能同时看到请求、消息和块的位置。

Model 非法与消息非法应能够一起返回。不要只检查第一条消息，也不要通过重新构造消息来执行 trim、合并块或重排历史。校验不访问网络、不检查模型是否注册、不判断图片或工具能力，也不在错误中输出整段提示词。

## 第二步：定义 Response

| 字段 | 建议类型 | 用途与约束 |
|---|---|---|
| `Message` | `*Message` | 本次生成的 Assistant 消息；有内容时完整保留，可加入下一轮历史；上游明确没有内容时允许 nil |
| `Usage` | `*usage.Usage` | 本次调用的用量；nil 表示整个 usage 未报告，内部计数仍各自可选 |
| `FinishReason` | `FinishReason` | 统一的模型结束原因，便于调用方判断正常结束、截断、过滤或无法归类 |
| `RawFinishReason` | string | 原生结束原因；与规范化值分别保存，未提供时为空 |
| `ID` | string | 上游返回的响应对象 ID，未提供时为空 |
| `RequestID` | string | 上游返回的请求追踪 ID，未提供时为空；不与响应 ID 相互代替 |
| `Model` | string | 上游实际报告的模型标识，未报告时为空；不自动用 Request.Model 填充 |
| `Diagnostics` | `[]Diagnostic` | 不阻断正常结果的提示，例如某个 usage 计数不可用；nil 或空列表表示没有这类提示 |

Message 与 Usage 使用指针是为了表达“整个对象缺失”。NewMessage 返回结构体值与这里不冲突：已有消息值可以被 Response 引用，调用方确认 Message 非 nil 后，再将消息值加入历史。

不要为了满足 T01 的消息非空规则而伪造一条空 Assistant 消息。过滤等明确的上游状态即使没有 Message，也可能仍有结束原因、usage 和响应标识；这些信息都要能保存。

### FinishReason 的最小定义

建议使用以 string 为底层类型的 FinishReason，并先定义以下四个值。常量名称可以调整，含义需要稳定。

| 建议常量名 | 值 | 含义 |
|---|---|---|
| `FinishReasonStop` | `stop` | 模型正常结束本次生成 |
| `FinishReasonLength` | `length` | 生成被输出额度等长度限制截断，已有内容仍应保留 |
| `FinishReasonContentFilter` | `content_filter` | 上游明确报告内容过滤 |
| `FinishReasonUnknown` | `unknown` | 已报告的结束原因当前无法归类，或不能确认其具体含义 |

空值与 unknown 都不能自动视为 stop。未知的原生原因保存在 RawFinishReason；具体映射在 T07 等协议任务中实现，不能为凑齐枚举而把未知原因改成正常结束。

Go error 与 FinishReason 表达不同的信息：前者用于调用或解析故障，后者说明模型如何结束。收到一个可读取的截断结果，不等于生成已经正常完成；未知原因也不能单独作为成功终止的证据。

T03 不要求统一的 Response.Validate。先定义能够表达这些状态的数据；响应转换时如何检查协议的完成证据、构造 Assistant 消息，由 T07 实现。

## 第三步：定义非致命诊断

Diagnostic 先放在 response.go，保持三个简单字段：

| 字段 | 建议类型 | 用途与例子 |
|---|---|---|
| `Code` | string | 稳定的问题分类，方便程序判断，例如 `usage.invalid_count` |
| `Field` | string | 问题涉及的统一字段，例如 `usage.OutputTokens`；只知道整体问题时可以写 `usage` |
| `Reason` | string | 人能理解的原因，例如该计数必须非负，但上游报告为 -1 |

Code 用来分类，Field 用来定位，Reason 用来说明。这里先服务于响应中的非致命问题；T28 再为参数调整诊断补充 Requested、Applied 等字段。不要现在就引入诊断框架或固定日志库。

### usage 异常怎样与回答分开处理

以下是响应契约需要支持的行为，实际解析与诊断生成放在 T07 等 adapter 任务中：

1. 回答和结束状态可以正常解析时，保留可用的回答与元信息。
2. 合法计数保留；无法解析、超出范围或为负数的计数视为不可用，在统一字段中保持 nil。
3. 保留原生 usage 数据到 Raw，并在 Diagnostics 中说明异常。若整个 usage 字段不可转换但原始 JSON 片段可保留，可以返回计数均缺失、带 Raw 的 Usage 和相应诊断。
4. 仅有 usage 异常时，不把它升级为整次模型调用失败；调用方可以根据 Diagnostics 记录日志或展示统计不完整。

例如，上游给出回答「你好」、输入计数 120、输出计数 -1。统一结果应能表达：Message 保留「你好」，InputTokens 为 120，OutputTokens 为 nil，Raw 保留原始负数，Diagnostics 包含对应字段的问题。

Usage.Validate 仍然返回校验错误，它本身不修改计数、不记录日志。adapter 在知道具体字段的位置处理这些问题；本任务只定义诊断的载体，不要求从聚合错误的字符串中解析字段。

| 情况 | 约定 |
|---|---|
| usage 没有返回或只有部分计数 | 正常保留缺失，不额外记录异常 |
| 回答可用，仅 usage 中存在异常 | 保留回答、合法计数、Raw 和诊断；不因此令调用失败 |
| 网络失败、鉴权失败或整份响应无法解析 | 仍通过 Go error 表达调用故障；有可用部分结果时按后续错误契约保留 |

## 分步实现与验收

| 步骤 | 交付内容 | 重点自查 |
|---|---|---|
| 第一步 | Request 与 Request.Validate | 必填字段、消息逐条校验、下标定位、多个问题汇总、不修改输入 |
| 第二步 | Response 与 FinishReason | 消息和用量是否可缺失？原始结束原因与元信息是否保留？ |
| 第三步 | Diagnostic 与响应状态样例 | 是否能表达 usage 异常与正常回答共存？是否与调用故障区分？ |

先完成一步再继续下一步即可；不需要同时实现 Client 或真实模型调用。

| 场景 | 应观察到的行为 |
|---|---|
| 模型 ID 含斜杠 | `deepseek/deepseek-v4-pro` 通过结构校验并保持原样，不据此前缀选择入口 |
| Model 为空或纯空白 | Request.Validate 返回模型字段问题 |
| 非空模型 ID 与原始消息包含空格 | 校验不修改原值，不裁剪消息文本 |
| Messages 为 nil 或空列表 | 返回消息列表缺失的问题 |
| 多条有序消息 | 每条都校验，角色与内容块顺序保持不变 |
| Model 与多条消息同时非法 | 汇总返回模型及各条消息的问题，消息位置可定位 |
| Provider 留空或显式指定 | 两种意图都能表达；是否存在默认入口交给后续目标解析 |
| 响应未报告 usage、model 或请求标识 | 相应字段保持缺失，不用请求值伪装成上游报告值 |
| 有 Assistant 回答 | 调用方可读取消息值，并作为下一轮历史保存 |
| 过滤且没有消息 | 能保留 nil Message、过滤原因和已有 usage，不伪造空消息 |
| 长度截断或未知结束原因 | 已有内容与 RawFinishReason 可保留，FinishReason 不变成 stop |
| usage 异常但回答正常 | 响应类型能承载有效回答、缺失的异常计数、Raw 与诊断 |

请求校验的行为测试放在 ai/chat，例如 request_test.go。响应部分先准备供调用方消费的状态样例；真正的原生响应映射及 usage 降级行为，在 T07 通过响应回放验证，不因字段能够赋值就宣称协议转换已通过。

实现后的检查命令：

```sh
go test ./ai/chat ./ai/usage
go test ./...
```

记录哪些行为有测试、哪些只是结构与编译验证；T02 的行为验收仍需补充。

## 与后续任务的边界

| 任务 | 后续负责的内容 |
|---|---|
| T04、T09 | T04 解析选定入口的调用目标；T09 选择入口、处理显式默认值并提供 Client 调用入口 |
| T05、T08 | 调用错误分类、HTTP 执行与资源关闭 |
| T06、T07 | 原生请求转换、响应转换、结束原因映射及 usage 异常诊断 |
| T13、T14 | 工具声明、完整工具调用与结果历史；已有 RoleTool 常量不等于完整工具能力已实现 |
| T26、T28 | 采样与思考参数，以及参数调整所需的诊断扩展 |

本次的输入以文本消息为主；温度等采样字段不在 T03 预填。公共结构也不直接加一套厂商 JSON 标签来充当协议请求，实际编码由 adapter 完成。chat 可以依赖 usage，不依赖 provider、api、ai 入口包或 agent。

## 对照 Pi 阅读

本地核对的源码版本为 `d5b3de22d0e24a3e9c38a9410d3329b099717283`。下表区分 Pi 的具体实现与 sion-core 的选择。

| 阅读入口 | 观察点与本项目取舍 |
|---|---|
| [Context，types.ts:786](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L786) | Pi 接受 systemPrompt、messages、tools，并在进入 provider 前规范化；本任务先用 system 消息表达系统提示，保持一个消息来源 |
| [AssistantMessage，types.ts:585](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L585) | Pi 的助手结果带内容、模型信息、用量、结束状态及诊断；本项目将本次调用元信息放在独立 Response 中，消息继续用于历史 |
| [mapStopReason，openai-completions.ts:1556](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L1556) | 该 Pi 路径将过滤和未知原因归为 error，将 null 归为 stop；本项目显式保存过滤、未知与原始原因，具体协议完成证据在 T07 核对 |
| [AssistantMessageDiagnostic，diagnostics.ts:10](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/diagnostics.ts#L10) | Pi 保存 type、timestamp、error、details；本任务先用 Code、Field、Reason 表达可定位的非致命提示，不照搬其完整诊断结构 |

## 交付与完成条件

交付你手写的 Request、Request.Validate、Response、FinishReason、Diagnostic，以及请求校验的行为验证和响应状态样例。本任务文档不提供 Go 实现，也不自动创建源码或测试文件。

审阅时重点说明：请求与消息为什么分开；Response.Message、Response.Usage 为什么可为 nil；结束原因为什么保留两份；usage 校验错误与模型调用失败如何区分。

## 本次验证记录（2026-10-30）

验证对象为 Request、Request.Validate、Response、FinishReason 和 Diagnostic，实现随后已提交并推送为 `5fae0a6`。测试期间未修改用户的 Go 实现；提交前核对了源文件快照，与通过验证的版本一致。

经用户明确授权，在 ai/chat 临时新增 request_t03_verification_test.go、response_t03_verification_test.go，验证通过后删除这两个文件；原有协议 adapter 测试骨架保留。

| 验证内容 | 结果与边界 |
|---|---|
| 请求表格测试，18 个场景 | 全部通过；覆盖空模型、各种纯空白模型、nil/空消息列表、未注册模型、有斜杠的模型 ID、入口标识原样保留、消息与内容块顺序、非法角色、空消息、非法内容类型及后续消息错误定位 |
| 请求错误汇总，1 个场景 | 通过；Model 与三条消息的问题同时返回，消息错误保留可解包的原因，错误中不包含提示词正文 |
| 输入保留 | 上述请求场景逐个比较校验前后的独立快照，模型、入口、消息与块内容均保持原样 |
| 响应契约，6 个可执行样例 | 全部通过；演示缺失元信息、将 Assistant 消息加入下一轮历史、过滤且无消息、截断但保留内容、未知原生结束原因、正常回答与 usage 诊断共存 |
| 覆盖率 | Request.Validate 的语句覆盖率为 100%；本轮 ai/chat 总语句覆盖率为 76.5%，未重测 T01 的两个构造函数 |
| 全仓检查 | 保留临时测试时执行 `go test ./... -count=1`，通过；删除两个临时测试后再次执行 `go test ./...`，编译检查通过，源码与文档的 `git diff --check` 也通过 |

响应样例验证公共结构能表达调用方需要的状态，没有实现或验证原生响应解码、结束原因映射或异常 usage 自动降级；这些仍由 T07 负责。示例中对 Usage.Validate 的调用也不代表 T02 全部计数校验已完成验收。

本记录说明本次实现和验证结果，不表示后续编辑自动继承这些验证结论，也不将学习问题标为已掌握。下一步可阅读 [T04：从入口配置解析一次调用目标](T04-provider-target.md)，T02 完整行为验收继续保留为待办。
