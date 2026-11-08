# Agent Runtime：职责与目录建议

更新于 2026-10-29。sion-core 采用 ai / agent 两个顶层功能目录，仍是一个 Go module。agent 负责循环调用，并复用 ai 的模型调用契约，调用方可选择是否使用 Runtime。当前已创建带首行职责注释和 package 声明的 Go 文件骨架，Runtime 功能尚未实现。

## 1. 定位调整

sion-core 的规划从模型调用 SDK 扩展为两层：

- **模型调用层**：处理一次对话或图片生成操作的协议转换、流、响应与 usage。
- **Agent Runtime 层**：组织多次模型调用，执行已注册工具，追加工具结果，管理运行状态、事件、停止条件与用量汇总。

两层都属于 sion-core。普通调用者可以直接使用 ai.Client；需要自动循环的调用者使用 agent，并将同一个 ai.Client 注入其中。

这修正了此前“Agent 循环与工具执行全部由调用方负责”的划分。新的分工是：调用方提供工具业务函数和应用策略，Runtime 调度并执行这些函数，处理循环和结果回传。接收一个工具 Schema 与拥有一个可执行工具必须继续区分。

## 2. 为什么建议纳入

工具调用循环需要一致处理完整工具参数、调用 ID、工具结果顺序、多轮历史、模型流中断、取消和 usage。将这些通用流程集中在 sion-core，可以让多个应用复用同一套经过验证的实现，也使不同协议共享相同的运行逻辑。

同时保留单次调用语义：ai.Client.Chat 返回一次模型响应，包含模型提出的工具调用；Agent.Run 才代表可能执行多个模型请求和工具。本文名称表达候选职责，具体 Go 签名未冻结。

不建议将自动循环隐藏在 ai.Client.Chat 内部。否则单次调用的延迟、用量、工具执行和停止条件都会改变，直接使用 SDK 的应用很难掌握一次调用究竟做了什么。

## 3. Pi 的源码依据

核对基线：`d5b3de22d0e24a3e9c38a9410d3329b099717283`。

| Pi 位置 | 已核对的行为 | 对 sion-core 的启发 |
|---|---|---|
| [packages/ai](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L310) | 提供统一模型请求、消息、工具声明与流 | 保持独立的模型调用层 |
| [packages/agent/package.json](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/package.json) | pi-agent-core 依赖 pi-ai | agent 使用模型调用能力，协议实现不依赖 agent |
| [agent-loop.ts：循环](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L172) | 调用模型，查找工具调用，执行工具，追加结果后继续；错误与取消可结束运行 | 将通用循环和状态转换集中在 agent |
| [types.ts：AgentTool](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/types.ts#L466) | 在模型可见的工具声明之上增加 execute、执行方式等运行能力 | chat.Tool 保持声明，agent.Tool 绑定执行函数 |
| [agent-loop.ts：请求准备](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/src/agent-loop.ts#L390) | transformContext、convertToLlm 后调用注入的 streamFunction | 上下文策略可以注入，Runtime 复用协议无关的调用接口 |
| [agent README](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/agent/README.md) | 定义运行、回合、消息、工具事件，以及串行/并行执行规则 | 运行事件覆盖多个模型回合，不能只返回最后一次文本 |

Pi 的 Agent 还支持 steering、follow-up、准备请求和回合结束控制等机制。它们是可参考的扩展，不自动成为 sion-core 最小 Runtime 的要求。

Pi 另有 [pi-durable](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/durable/README.md)，处理持久化及进程中断后的恢复。本文不把“内存中管理一个运行”与“可靠持久化执行”合并承诺，也不将 durable 简化为 agent-loop 外面存一份 JSON。

## 4. 谁负责什么

| 职责 | 推荐归属 |
|---|---|
| 消息、图文内容、工具声明、推理参数、协议兼容 | 模型调用层的 chat、provider、api |
| 模型与工具之间的自动循环 | agent |
| 工具名称查找、参数校验、执行调度、结果回传 | agent；调用方提供可执行函数 |
| 工具的业务逻辑、外部系统连接与业务凭证 | 调用方注入的工具实现 |
| 本次运行的消息、回合、工具状态 | agent 的内存状态 |
| 最大模型调用次数、工具调用限制、超时、取消和停止原因 | agent |
| Run/Turn/Tool 事件与模型流事件关联 | agent，复用 chat.Event |
| 每次模型调用的 usage 与已知累计值 | agent 汇总，保留原始每次结果与完整性标记 |
| 上下文准备、裁剪/压缩的具体规则 | Runtime 提供调用时机，应用注入策略；后续可增加通用策略实现 |
| 长期会话存储、跨进程恢复、UI 展示、配置文件读取 | 由应用或后续独立扩展负责 |
| 图片生成 | 继续使用 ai.Client 的 images 操作；可通过注册工具接入运行循环 |

“工具执行归 Runtime”指 Runtime 确实调用执行函数并管理其生命周期，业务方无需再写一次执行循环。工具函数自身做什么，仍由业务方定义。声明了一个工具但没有注册实现时，Runtime 不能假定它可执行。

## 5. 目录与依赖

在现有目录上增加 agent，不重排底层协议 package：

~~~text
sion-core/
├── ai/                         # 模型调用层
│   ├── client.go               # ai.Client，供应用或 Runtime 使用
│   ├── chat/                   # 统一对话契约
│   ├── images/                 # 图片生成契约
│   ├── content/                # 共享图片表示
│   ├── usage/                  # 用量契约
│   ├── provider/               # 入口与目标配置
│   ├── api/                    # 协议接口与实现
│   └── internal/               # ai 内部传输实现
├── agent/                      # Agent Runtime
│   ├── agent.go                # Agent 构造、Run 入口和运行配置
│   ├── client.go               # Runtime 需要的最小模型调用接口
│   ├── loop.go                 # 模型 → 工具 → 模型循环及终止判断
│   ├── tool.go                 # chat 工具声明与执行函数绑定
│   ├── executor.go             # 参数校验、执行调度与结果收集
│   ├── state.go                # 每次运行独立的消息、回合和工具状态
│   ├── options.go              # 调用次数、超时、执行策略及上下文准备
│   ├── event.go                # Run/Turn/Tool 事件，包装 chat 流事件
│   └── result.go               # 停止原因、部分结果、逐次与累计 usage
└── examples/
    └── agent/                  # 注册工具后自动完成多轮调用
~~~

这里展示运行时职责，其余目录见 [完整目录方案](01-directory-structure.md)。现已创建文件骨架，具体实现按 [T16–T22 任务卡](tasks/03-agent-runtime.md) 逐项完成；文件可以随实际复杂度合并。

依赖规则：

1. agent 依赖 ai/chat、ai/usage 等公共数据契约，通过自己声明的最小模型调用接口接收 ai.Client。Go 接口由 ai.Client 的方法隐式满足，具体签名在实现时统一。
2. agent 不直接依赖 ai 入口包或具体协议实现，只使用公共契约与注入的调用接口；ai 不导入 agent。两者由应用组合，避免循环 import。
3. chat.Tool 只表达模型可见的声明；agent.Tool 增加 handler 等执行信息。ai/chat 不反向依赖 agent。
4. 模型协议、推理等级映射和消息 JSON 转换继续在 ai/api 下完成；agent 处理统一结果，不判断原生字段或模型名前缀。
5. agent 的核心模型调用接口无需包含图片生成方法。应用可以将图片生成函数包装为工具，复用现有 ai.Client。

运行状态属于每次 Run，不能写入共享 ai.Client。多个运行可以复用连接与协议配置，但各自的消息、工具状态和 usage 必须独立。

运行时调用方向是 agent → 注入的 ai.Client → 协议实现；这是运行时调用关系；Go 中 agent 只需导入公共数据契约，无需导入 ai 入口包。

## 6. 最小 Runtime 应完成的闭环

1. 接收输入消息、模型目标、System Prompt、工具实现及运行限制。
2. 建立本次运行状态，按需调用上下文准备策略，然后发起一次模型调用。
3. 转发流式消息，取得完整响应与该次 usage；保存必要的推理和工具重放数据。
4. 只有完整、可执行的工具调用才进入调度，参数增量或被截断的参数不能直接执行。
5. 查找已注册工具、校验参数、执行并生成关联 tool_call_id 的结果；第一阶段采用顺序执行，后续再加入受控并发。并发模式也要保留工具结果与原调用的关联及稳定历史顺序。
6. 把完整 Assistant 消息和工具结果追加到历史，检查限制，再调用模型。
7. 正常模型响应没有待执行工具时结束；错误、取消、达到限制或显式停止采用各自终止状态。

未知工具、参数不符合 Schema、业务工具失败等，应形成明确的错误结果或终止状态，策略可配置。工具业务失败与 Runtime/模型传输失败分别处理；不能把所有异常都当作正常答案，也不能自动重做结果不明的外部操作。

最小版本不需要先实现多 Agent、队列调度或跨进程恢复。最大回合数应明确按模型调用次数计算，避免一次循环包含多个工具时计数含糊；默认上限在具体接口设计时确定。

## 7. 结果、用量和取消

一次 Run 的结果至少应说明：为什么停止、最后的 Assistant 响应、已产生的完整历史或增量、工具结果、各次模型请求的 usage，以及可用的部分结果。达到限制不能标记为任务正常完成；用户取消也不应伪装成普通工具失败后继续循环。

用量按每次实际模型请求汇总一次，不累加该请求流中的累计快照。某次 usage 缺失或流中断时，保留已知小计并标记不完整，不能宣称得到了准确总量。图片生成等工具内部另外发起的模型请求，只有工具明确上报时才能计入扩展统计，不能自动被主循环重复计数。

若配置总 token 预算，可以在回合之间根据已知用量阻止新请求，并在可表达时限制下一次输出；上游未完整报告用量时，不能保证精确硬上限。模型调用次数和 context 截止时间仍提供独立停止条件。

取消信号需要传到模型请求和工具 handler，关闭正在消费的流并停止调度后续操作。Go 工具函数需要配合 context 取消，Runtime 不能承诺强制终止任意不响应取消的函数。工具已经完成的外部效果也不会因为 Run 取消而自动撤销。

## 8. 实现顺序与验收

先完成一个协议的单次对话、流和工具历史，再实现最小 Agent Runtime；其余协议和图片能力按原路线扩展。最小循环不必等全部五个协议实现后才验证。

建议验收：

- 没有工具调用时，只请求模型一次并正常结束。
- 一次工具调用能执行注入函数，回传正确关联的结果，并完成第二次模型请求。
- 缺少工具实现、参数无效、模型输出截断时，不错误执行工具。
- 达到模型调用次数限制时停止，返回限制原因和已有结果。
- 流中断及取消能保留部分结果，且不再调度新的模型或工具调用。
- 多次请求的 usage 正确汇总，缺失用量不会变成零，也不会把流式累计值重复相加。
- 换成另一种协议的 ai.Client 或模拟调用器，不需要修改循环。
- 只使用 ai.Client 的应用保持原有单次调用语义。

以上是推荐的实现目标，未执行对应测试，也未验证 Go 实现。
