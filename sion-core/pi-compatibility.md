# Pi 的推理参数与兼容处理清单

核对日期：2026-10-29。源码基线：`d5b3de22d0e24a3e9c38a9410d3329b099717283`。

此前的 [调用链文档](pi-protocol-flow.md) 只介绍了部分 `compat` 字段，没有完整记录思考开关、等级映射、预算以及转换失败时的行为。本文补充这些内容，并列出其他此前没有展开的兼容处理。

范围：重点核对 sion-core 需要的 Chat Completions、Responses、Anthropic Messages；补充 Pi 其他协议的相关做法。附录逐项覆盖该基线 `compat-schema.ts` 的六组基础 Schema，共 **55 个字段条目**，同名字段在不同协议中分别计数。兼容逻辑也存在于普通代码中，因此附录不是 Pi 所有服务、认证方式、图片生成实现和 CLI 行为的穷尽清单。

本文区分三类证据：Pi 当前源码行为、官方协议允许的请求、sion-core 的设计建议。没有执行真实模型调用；引用现有测试用于定位设计意图，不表示本次运行过测试。

## 1. 思考能力、开关、强度和预算是四件事

| 概念 | Pi 中的表示 | 不能混同的含义 |
|---|---|---|
| 模型具有推理能力 | `Model.reasoning` | 是模型元数据，不是本次请求的开关 |
| 本次请求的推理意图 | `SimpleStreamOptions.reasoning` | 通用调用接受 `minimal / low / medium / high / xhigh / max`；这个类型不接受字符串 `off` |
| 各等级支持情况与原生值 | `Model.thinkingLevelMap` | 区分原生字符串、`null` 和未配置，不能只用一个布尔值表达 |
| 推理 token 预算 | `thinkingBudgets` | 供预算型实现使用；不是所有协议都会发送的通用字段 |
| 是否返回可见思考内容 | 原生选项中的 summary / display 等 | 控制展示或返回内容，不等同于关闭模型内部推理 |

通用调用省略 `reasoning` 后，adapter 可能显式关闭、只省略控制字段，或者选择最低可用等级。Pi 的界面/模型层可以讨论 `off`，但不能由此把 `reasoning: "off"` 当作该通用调用类型的合法参数。

依据：[推理等级与映射 Schema](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/model-schema.ts#L3)、[通用调用选项](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L377)、[模型元数据](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L840)。

## 2. Pi 怎样从一个等级得到原生参数

通常需要连续完成三件事：确定模型支持哪些等级，选择可用等级，再由协议实现生成原生字段。它不是把统一字段名直接改名，也没有一个覆盖所有 adapter 的通用严格校验器。

### 2.1 等级映射与回退

`thinkingLevelMap` 中，一个等级映射到字符串时表示使用该原生值；映射到 `null` 时表示该等级不受支持。未配置的等级通过 `high` 使用协议默认行为，`xhigh`、`max` 则需要显式映射才会被通用能力查询视为支持。模型没有推理能力时，能力查询只返回 `off`。

`clampThinkingLevel()` 的算法是：

1. 请求等级受支持，原样保留。
2. 否则先向更高等级查找。
3. 没有更高可用等级，才向更低等级查找。

因此，它不只是“降级”。例如 `xhigh` 不受支持而 `max` 受支持时，会选 `max`；未声明扩展等级的模型请求 `max`，通常会退到 `high`。这可能改变耗时和用量。

Chat Completions、Responses、Azure Responses、Codex、Google、Mistral 的通用入口使用该帮助函数。Anthropic 的 effort 转换有自己的映射逻辑：优先使用字符串映射；没有映射时，minimal/low 转 low、medium 转 medium、其余走 high。它没有把该帮助函数统一用于最终 effort 校验。直接使用原生协议选项，也不能假定经过了通用入口的等级处理。

依据：[支持等级查询与 clampThinkingLevel](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/models.ts#L1259)、[Chat 通用入口](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L718)、[Anthropic 等级转换与通用入口](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L936)、[max/xhigh 行为测试](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/test/max-thinking.test.ts)。

### 2.2 同为 Chat Completions，也有 11 种推理格式

以下是该基线 `thinkingFormat` 的全部枚举。表中的“关闭”指没有请求推理等级时该分支构造的字段；模型通常还须声明 `reasoning: true`。最终请求仍可能被 `samplingParams` 或 `onPayload` 改写。

| thinkingFormat | 启用时的主要原生字段 | 关闭或未指定等级时 |
|---|---|---|
| `openai` | `reasoning_effort`，需要 `supportsReasoningEffort` | 只有 `thinkingLevelMap.off` 是字符串才发送关闭值；否则省略 |
| `openrouter` | `reasoning.effort` | 发送 off 的映射值，默认 `none`；off 为 null 时省略 |
| `deepseek` | `thinking.type=enabled`；支持时附加 `reasoning_effort` | `thinking.type=disabled`；off 为 null 时省略关闭字段 |
| `zai` | `thinking.type=enabled`、`clear_thinking=false`；支持时附加 effort | `thinking.type=disabled` |
| `qwen` | 顶层 `enable_thinking=true`；支持时附加 effort | `enable_thinking=false` |
| `qwen-chat-template` | `chat_template_kwargs.enable_thinking=true`，并设置 `preserve_thinking=true` | enable_thinking 变 false，preserve_thinking 仍为 true |
| `chat-template` | 根据配置生成 `chat_template_kwargs` | 由模板值与 `omitWhenOff` 决定 |
| `baseten` | 根据配置生成 `chat_template_args`；支持时附加 effort | 由模板决定；只有显式字符串 off 映射才附加关闭 effort |
| `together` | `reasoning.enabled=true`；支持时附加 effort | `reasoning.enabled=false` |
| `string-thinking` | 顶层 `thinking` 是等级字符串 | 使用 off 映射值，默认 `none`；off 为 null 时省略 |
| `ant-ling` | 请求等级映射为字符串时发送 `reasoning.effort` | 没有专用关闭分支；仍可能进入通用 effort 回退逻辑 |

模板配置中的 `$var` 可以引用 `thinking.enabled`、`thinking.effort`、`thinking.budget`。它们是 Pi 的配置表达式，发送前会被替换为具体值，不能把这些配置对象直接当作服务器请求体。

不要把 `off: null` 理解为所有分支都严格执行的规则：例如 zai、qwen、together 的布尔/开关构造没有直接检查该标记。默认值与实际行为必须结合具体 adapter 阅读。

依据：[全部 thinkingFormat 分支与模板展开](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L862)、[兼容 Schema](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/compat-schema.ts#L188)。这里的名称代表 Pi 的适配分支，不保证所有同名厂商或网关都接受同一格式。

### 2.3 Responses 与 Anthropic 使用另外的转换

| 路径 | Pi 的主要处理 |
|---|---|
| OpenAI Responses | 转为 `reasoning.effort`；启用推理时通常附加 `summary: auto`，并请求 `reasoning.encrypted_content` 供历史重放 |
| Responses 关闭路径 | 默认发送 `reasoning.effort=none`，可由 off 映射覆盖；off 为 null 或特定 GitHub Copilot 路径会省略 |
| Responses 只指定原生 reasoningSummary | 没有 reasoningEffort 时，构造逻辑默认采用 medium；summary 参数不等于关闭推理 |
| Anthropic 预算型 | `thinking.type=enabled` 加 `budget_tokens` |
| Anthropic adaptive | `forceAdaptiveThinking=true` 时，将通用等级转成 `thinking.type=adaptive` 与 `output_config.effort` |
| Anthropic 关闭路径 | 通用入口没有 reasoning 时设置 thinkingEnabled=false；支持关闭时发送 `thinking.type=disabled`，off 为 null 时不发送该关闭值 |
| Anthropic 展示选项 | 启用时默认 `display=summarized`；这不是是否思考的开关 |

还有一种此前没有记录的兼容：**在会话中修改强度，同时尽量保留前缀缓存**。

- Responses 开启 `supportsMidConvoEffort` 后，将当前等级写入 `configuration_update` 输入项，顶层 effort 固定为 medium。该机制不用于 openai provider 的 ChatGPT 登录路径。
- Anthropic 开启相应能力后，用会话内的 effort 系统消息表达实际等级；顶层采用 adaptive、effort 固定为 low，并设置思考块前缀不匹配时丢弃该块。
- 这意味着抓包只看顶层 effort，可能看不到本轮实际等级。该能力依赖精确的模型/传输配置，不是任意兼容网关都支持。

依据：[Responses 构造逻辑](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses.ts#L339)、[Anthropic 构造逻辑](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L1155)、[关闭思考测试](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/test/anthropic-thinking-disable.test.ts)、[adaptive 覆盖测试](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/test/anthropic-force-adaptive-thinking.test.ts)。

## 3. “high”不代表各模型使用相同的 token 预算

Pi 的通用预算默认值如下，仅用于采用该预算帮助函数的路径：

| 等级 | 默认推理 token 预算 |
|---|---:|
| minimal | 1024 |
| low | 2048 |
| medium | 8192 |
| high | 16384 |
| xhigh / max | 在该预算路径中按 high 处理 |

调用方可以覆盖 minimal/low/medium/high 的预算。离散 effort 模型不因此变成可精确控制 token 数的模型。

预算与输出限制也不是统一的：

- **Anthropic 预算路径**：先在基础输出额度上加思考预算，再受模型最大输出和剩余上下文限制，最后压缩预算以留出最多所需的 1024 token 回答空间。例如基础输出额度为 4096、等级 high、模型及上下文额度足够时，原生 `max_tokens` 会成为 20480，`budget_tokens` 为 16384。
- **Chat Completions 可配置预算路径**：可以选择顶层 `thinking_token_budget`、`thinking_budget`、`thinking_budget_tokens`。预算受已有输出总额度减 1024 的限制，不采用上述“自动把预算加进总额度”的规则；算出的预算不大于零时省略。
- **通用上下文估计**：`buildBaseOptions()` 估算已有输入 token，从模型上下文窗口扣除它们，再留 4096 token 安全余量，约束输出额度。它不是精确 tokenizer，也不是自动对话压缩。
- **Responses**：在发送 `max_output_tokens` 的路径上至少取 16；部分兼容配置或登录路径会省略该字段。因此不能把所有 adapter 的 maxTokens 当成同一个绝对语义。

这些限制不保证上游一定留下可见答案；尤其极小额度、估算误差和上游自己的推理策略仍可能影响结果。

依据：[预算与上下文帮助函数](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/simple-options.ts)、[Anthropic 预算使用点](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L986)、[Chat 预算字段与额度计算](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L997)、[Responses 输出限制](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-responses.ts#L339)。

## 4. 对照原生请求的完整 JSON

这四份请求展示服务器接受的原生格式，使用具体模型 ID 和提示词。它们依据官方文档编写，**不是 Pi 逐字生成的 payload 快照**；Pi 还可能添加 stream、缓存、重放信息等字段。

均为 HTTP POST，发送 `Content-Type: application/json`。OpenAI、DeepSeek 使用各自 API Key 的 Bearer 鉴权；Anthropic 使用 Bearer API Key 与 `anthropic-version: 2026-10-21`，密钥绑定情况及其他请求头见 [协议请求格式文档](protocol-request-examples.md#接口地址请求头与版本)。

官方依据：[DeepSeek 思考模式](https://api-docs.deepseek.com/guides/thinking_mode/)、[OpenAI 推理模型](https://developers.openai.com/api/docs/guides/reasoning)、[Claude 思考控制](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost)、[Anthropic Messages 参考](https://platform.claude.com/docs/en/api/messages/create)。核对日期同本文；这些模型名不是 sion-core 的固定枚举，也不证明第三方网关具有相同能力。

### DeepSeek：启用思考并指定 high

请求：`POST https://api.deepseek.com/chat/completions`。文件：[deepseek-thinking-high.json](examples/requests/deepseek-thinking-high.json)。

```json
{
  "model": "deepseek-flash",
  "messages": [
    {
      "role": "user",
      "content": "一个长方形的周长是30厘米，长比宽多3厘米。求它的面积，并简要说明计算过程。"
    }
  ],
  "thinking": {
    "type": "enabled"
  },
  "reasoning_effort": "high",
  "max_tokens": 8192
}
```

### DeepSeek：显式关闭思考

请求：`POST https://api.deepseek.com/chat/completions`。文件：[deepseek-thinking-disabled.json](examples/requests/deepseek-thinking-disabled.json)。

```json
{
  "model": "deepseek-flash",
  "messages": [
    {
      "role": "user",
      "content": "请用一句话解释什么是SDK。"
    }
  ],
  "thinking": {
    "type": "disabled"
  },
  "max_tokens": 1024
}
```

### OpenAI Responses：指定 high

请求：`POST https://api.openai.com/v1/responses`。文件：[openai-responses-reasoning-high.json](examples/requests/openai-responses-reasoning-high.json)。

```json
{
  "model": "gpt-6-astra",
  "input": [
    {
      "role": "user",
      "content": [
        {
          "type": "input_text",
          "text": "一个长方形的周长是30厘米，长比宽多3厘米。求它的面积，并简要说明计算过程。"
        }
      ]
    }
  ],
  "reasoning": {
    "effort": "high"
  },
  "max_output_tokens": 8192
}
```

### Anthropic：adaptive thinking 与 high

请求：`POST https://api.anthropic.com/v1/messages`。文件：[anthropic-thinking-adaptive-high.json](examples/requests/anthropic-thinking-adaptive-high.json)。

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 8192,
  "thinking": {
    "type": "adaptive"
  },
  "output_config": {
    "effort": "high"
  },
  "messages": [
    {
      "role": "user",
      "content": "一个长方形的周长是30厘米，长比宽多3厘米。求它的面积，并简要说明计算过程。"
    }
  ]
}
```

DeepSeek 两个请求的差异是显式的开关，而不只是省略 effort。Responses 使用嵌套 effort；Anthropic 将 adaptive 开关和 effort 放在两个位置。相同 high 只是 SDK 统一的意图，不能推导相同推理长度、速度或费用。

## 5. 此前文档还漏讲了哪些兼容处理

下面补齐此前未展开的类别；消息组装、历史转换和 usage 原本已有概述，这里补充其边界。

| 类别 | Pi 已有的具体处理 | 需要知道的限制或代价 |
|---|---|---|
| 输出额度与上下文 | 字段名选择、上下文估计、推理预算与回答额度协调 | 可能调整额度；不等于执行精确输入长度校验或对话压缩 |
| 采样参数 | 模型默认值 → 当前思考等级默认值 → 单次请求，逐键覆盖 | 任意 samplingParams 仅由 Chat Completions、Responses、Azure Responses 应用；其他 API 忽略 |
| 温度与推理冲突 | Anthropic 根据 supportsTemperature、thinkingEnabled、会话内 effort 等条件省略 temperature | 传入温度不保证发给服务器；这是省略，不是等价转换 |
| Strict 工具 Schema | 将可选字段转为允许 null 的必填字段，禁止额外属性，检查不支持的 Schema 特性 | prefer 可以退回普通工具；require 不满足时在发送前报错；并非完整 JSON Schema 编译器 |
| Grammar 工具 | 支持时发送 OpenAI custom tool 的 Lark/regex 格式，并还原统一工具参数 | 不支持时退回普通 function 工具，约束能力会丢失；工具结构有额外限制 |
| 工具选择与流输入 | 通用 toolChoice 仅 auto/none；原生选项更丰富；Anthropic 支持 eager_input_streaming 或旧 beta header | 通用接口不保证“必须调用工具”或“强制指定工具”跨协议等价 |
| 工具历史结构 | ID 规范化、补 tool result 的 name、必要时插入 assistant、为缺失结果补错误结果 | Pi 有修复策略；sion-core 是否允许修复必须独立决定 |
| 会话中修改指令和工具 | 支持时发送原生中途 system/tool 变更；否则折叠为当前可用状态 | 会改变消息布局与缓存前缀；不是所有协议都原生保留变更位置 |
| 思考历史重放 | 保留同模型的签名/不透明状态，跨模型时清除不能复用的部分；部分入口需 thinking-as-text 或 reasoning_content | 不能假设可见思考文字足以恢复原生推理状态 |
| 图片输入 | data URL/Base64 映射；某些工具结果图片转到额外 user 消息；非图片模型可被替换成文字说明 | 不等于模型获得视觉能力；inputLimits 元数据不代表 pi-ai 所有 adapter 都执行缩放和尺寸校验 |
| 缓存 | none/short/long 映射为 marker、TTL、prompt_cache_key、显式缓存模式或会话亲和请求头 | TTL 与字段支持因入口而异；sessionId 不是所有协议统一的服务端会话 ID |
| 网关路由与调度 | OpenRouter provider 路由、Vercel gateway only/order、vLLM priority | 是特定服务器能力，不是 LLM 协议共同字段 |
| usage 与结束原因 | 缓存读写拆分、推理为输出子集、累计 usage 按字段更新、finish reason 归一化 | 缺失计数有零值回退；未知结束原因可能转 error；禁用 finish reason 支持时才允许特定推断 |
| 错误、重试、传输 | 请求阶段重试、可取消等待、部分 Codex WebSocket→SSE 回退 | 不能概括为“任何失败都重试”；已开始的流不会通用地无损重放 |
| 认证、请求头与端点 | provider 处理 API Key/OAuth/特定服务头；Azure 处理部署/版本；Bedrock 处理签名要求 | 不是只换 base URL；同一模型经不同入口仍可能需要不同配置 |
| 扩展与观测 | onPayload 查看或替换请求，onResponse 查看响应，部分 adapter 暴露原生流事件 | 支持范围不一；onPayload 可以改变此前兼容逻辑生成的结果 |

这张表不意味着 sion-core 应全部照搬。尤其静默丢弃/转换图片、自动修补历史、等级调整、忽略参数与缺失 usage 归零，需要明确产品选择。

接收端也兼容不同字段：Chat Completions 从 reasoning_content、reasoning、reasoning_text 中选取可用的推理增量，避免重复累加；某些入口的 reasoning_details 则作为重放状态保留。缓存 token 还会从 prompt_tokens_details.cached_tokens、prompt_cache_hit_tokens 等不同位置提取。统一发送字段并不足以完成这种双向兼容。依据：[Chat 响应处理](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L542)。

### 5.1 Strict 与 grammar 并非“所有 Schema 都兼容”

公共 strict 转换会拒绝一些无法处理的结构，例如 `$ref`、`$defs`、`allOf`、`oneOf`、`patternProperties`、条件 Schema 等。它复制 Schema 后再规范化，不直接修改调用方对象。

`strict: prefer` 在不支持时回退；`strict: require` 会报错。Anthropic 另有一次针对特定 strict 编译/复杂度 HTTP 400 的重试：仅降级 prefer 工具，附加诊断；不是任意 400 都去掉 strict 再试。

Grammar 能力关闭时会退回普通函数工具；开启时只接受适配器可以表达的结构，并从 Lark/regex 变体中选择，缺少可用变体会报错。普通 JSON 工具、strict JSON 工具、grammar 工具的保证不同。

依据：[约束采样转换与失败策略](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/constrained-sampling.ts)、[Anthropic strict 重试](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L647)、[Anthropic 工具 Schema 转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/anthropic-messages.ts#L1622)。

### 5.2 参数存在于类型里，不表示所有 adapter 都支持

`samplingParams` 在受支持的实现里最后合入请求体，能够覆盖之前生成的同名字段，包括专门选项产生的值。`metadata`、`transport` 和原生流事件回调也具有 adapter 范围。例如 Anthropic 对 metadata 主要取字符串 user_id，不原样转发任意对象。

Pi 的 `Model.inputLimits` 包含图片数量、缩放及请求字节元数据，但此次检查的 pi-ai 协议转换没有提供一套所有 adapter 都调用的统一图片缩放/限额执行器。不能只看到类型，就声称调用底层 SDK 会自动完成预处理。

依据：[公共请求选项与支持范围](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L160)、[采样合并顺序](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/simple-options.ts#L24)、[图片限制元数据](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/model-schema.ts#L54)。

### 5.3 关闭、回退、忽略和失败要分别记录

| 情况 | 本基线行为 |
|---|---|
| 请求不受支持的推理等级 | 使用 clamp 的路径选择其他等级，可能提高；不保证统一报错 |
| 目标模型不能关闭推理 | 部分路径省略关闭值，Google 部分等级型路径选择最低可用等级；不能承诺完全不思考 |
| 用错原生字段或配置了错误网关能力 | Pi 不会理解并自动修复所有未知协议；可能得到服务器错误 |
| 入口不支持 strict，调用要求 require | 本地报错 |
| 入口不支持 strict，调用选择 prefer | 可以退回不受 strict 约束的工具 |
| 不支持 grammar 工具 | 可以退回普通 function 工具 |
| 不支持任意 samplingParams 的 adapter | 忽略这些参数，而不是跨协议翻译 |
| 已知模型不支持图片 | 公共历史转换采用文字说明替换图片 |
| 流缺少结束依据 | 通常作为错误；Chat 的 supportsFinishReason=false 是显式例外 |
| 想用同一个模型 ID 自动识别任意第三方协议 | 没有这样的保证；Pi 仍依赖 api、provider、baseUrl、模型元数据和 compat |

重试同样有边界：`retryProviderRequest()` 本身默认 maxRetries 为 0；开启重试后，它处理符合条件的连接/HTTP 错误及 Retry-After，并允许取消等待，默认不接受超过 60 秒的服务器重试延迟。其他 adapter 有独立逻辑，不应把这个默认值或策略扩展到整个 Pi。

Codex 的 WebSocket 回退到 SSE 也限制在响应尚未开始等条件下，不能推导为用户收到部分内容后会自动无损切换。

依据：[公共历史转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/transform-messages.ts)、[Chat 结束判断](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-completions.ts#L681)、[请求重试实现](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/utils/provider-retry.ts)、[Codex 传输逻辑](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-codex-responses.ts#L310)。

## 6. 其他协议也有推理适配，但不是本期接入要求

| 协议 | 已核对的推理适配概要 |
|---|---|
| Google Generative AI / Vertex | 部分模型发送离散 thinkingLevel，其他模型发送 thinkingBudget；选择还涉及模型 ID 判断。预算型关闭发送 0；等级型不能关闭时可能选最低可用等级。其预算默认值另有模型族规则，并非统一预算表 |
| Mistral | 有等级映射时发送 reasoning_effort；没有映射的部分推理模型使用 prompt_mode=reasoning |
| Bedrock Converse | 根据模型族选择 Anthropic adaptive/预算、嵌套 reasoning.effort 或顶层 reasoning_effort 等；不是把 Anthropic Messages payload 原样发送 |
| Azure Responses | 共享 Responses 的一部分转换，并另外处理服务端点、部署和 API 版本 |
| OpenAI Codex Responses | 有独立请求、认证及传输逻辑，仍进行等级映射；共享 Schema 不等于每个 Responses 参数都被同样消费 |

依据：[Google 思考模式选择](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/google-shared.ts#L47)、[Google 通用入口](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/google-generative-ai.ts#L299)、[Mistral 通用入口](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/mistral-conversations.ts#L187)、[Bedrock 参数转换](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/bedrock-converse-stream.ts#L1245)、[Azure Responses](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/azure-openai-responses.ts)、[Codex 请求构造](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/api/openai-codex-responses.ts#L542)。

## 7. compat 字段完整索引

以下覆盖该提交六组基础 Schema 声明的所有顶层字段。此处列的是 Pi 配置名称，不是让调用方直接发送的 HTTP JSON 字段。默认值以 adapter 的实际实现、模型元数据和显式覆盖为准；共享 Schema、允许扩展属性，都不表示每个 adapter 消费全部字段。

### Chat Completions：27 项

| 字段 | 处理什么差异 |
|---|---|
| `supportsStore` | 是否发送 store |
| `supportsDeveloperRole` | developer/system 指令角色 |
| `supportsReasoningEffort` | 是否发送适用分支的 reasoning_effort |
| `supportsUsageInStreaming` | stream_options.include_usage |
| `supportsFinishReason` | 是否要求原生 finish_reason |
| `maxTokensField` | max_tokens/max_completion_tokens |
| `requiresToolResultName` | 工具结果是否附带 name |
| `requiresAssistantAfterToolResult` | 工具结果后接 user 时插入 assistant 等布局处理 |
| `requiresThinkingAsText` | 思考块转带分隔标记的普通文本 |
| `requiresReasoningContentOnAssistantMessages` | 推理开启时为重放的 assistant 补 reasoning_content |
| `thinkingFormat` | 第 2 节的 11 种推理格式 |
| `chatTemplateKwargs` | chat-template 的可配置字段和值 |
| `chatTemplateArgs` | baseten 的可配置字段和值 |
| `openRouterRouting` | 写入 OpenRouter 的 provider 路由对象 |
| `vercelGatewayRouting` | 写入 providerOptions.gateway |
| `zaiToolStream` | 工具场景的 tool_stream |
| `thinkingTokenBudgetField` | 三种顶层思考预算字段名 |
| `supportsThinkingTokenBudget` | 旧布尔配置，未指定字段名时选择 thinking_token_budget |
| `supportsOpenAIGrammarTools` | 原生 custom/grammar 工具能力 |
| `supportsMidConvoSystemMessages` | 会话中新增 system/developer |
| `supportsMidConvoToolAdditions` | 会话中新增工具，依赖相应 system 能力 |
| `supportsStrictMode` | strict 函数工具 |
| `cacheControlFormat` | Anthropic 风格缓存标记 |
| `sendSessionAffinityHeaders` | 是否发送会话亲和数据 |
| `sessionAffinityFormat` | openai/openai-nosession/openrouter 等请求头约定 |
| `supportsLongCacheRetention` | 长缓存 TTL 或 retention 字段 |
| `vllmPriority` | vLLM priority 调度字段 |

### Responses：11 项

Azure Responses 与 Codex Responses 也引用这组 Schema，但消费范围不完全相同。

| 字段 | 处理什么差异 |
|---|---|
| `supportsDeveloperRole` | developer/system 角色 |
| `supportsMidConvoSystemMessages` | 保留会话内指令，或折叠到前置指令 |
| `sessionAffinityFormat` | 会话亲和请求头格式 |
| `supportsLongCacheRetention` | 是否使用支持的长缓存设置 |
| `supportsStrictMode` | strict 函数工具 |
| `supportsOpenAIGrammarTools` | 原生 grammar 工具 |
| `supportsAdditionalTools` | input 内 additional_tools 项 |
| `supportsToolSearch` | 客户端执行的工具搜索及延迟工具声明 |
| `supportsExplicitPromptCacheMode` | 是否接受 prompt_cache_options |
| `supportsMidConvoEffort` | 用 configuration_update 调整强度 |
| `supportsMaxOutputTokens` | 是否发送 max_output_tokens |

### Anthropic Messages：13 项

| 字段 | 处理什么差异 |
|---|---|
| `supportsEagerToolInputStreaming` | per-tool eager_input_streaming 与旧 beta header |
| `supportsLongCacheRetention` | cache_control.ttl |
| `sendSessionAffinityHeaders` | 会话亲和请求头开关 |
| `sessionAffinityFormat` | OpenRouter 的会话头格式 |
| `supportsCacheControlOnTools` | 工具定义能否携带 cache_control |
| `supportsTemperature` | 是否发送 temperature |
| `forceAdaptiveThinking` | 选择 adaptive/effort 路径，而非旧预算路径 |
| `allowEmptySignature` | 空思考签名能否原样重放，否则转文字 |
| `supportsStrictTools` | strict 工具能力 |
| `supportsMidConvoEffort` | 会话内 effort 与思考块绑定控制 |
| `supportsMidConvoSystemMessages` | 会话内 system 消息 |
| `supportsMidConvoToolChanges` | tool_addition/tool_removal，依赖 system 能力 |
| `allowedFallbackModels` | 允许的服务端拒答回退目标，最多三个；不是客户端跨协议重试 |

### 其他基础 Schema：4 项

| Schema | 字段 | 含义 |
|---|---|---|
| Bedrock | `supportsStrictMode` | strict 工具能力 |
| Mistral | `supportsMidConvoSystemMessages` | 会话内 system 支持 |
| System One | `imageInput` | 分类器图片采用 assets、images 或 state-image-urls |
| System One | `sendImageOptInHeader` | 特定分类器实验图片请求头 |

System One 是 Pi 的分类器能力，列出仅为使 Schema 索引完整，不属于本期 sion-core 的接入要求。

### 复合配置中的成员

- `openRouterRouting`：allow_fallbacks、require_parameters、data_collection、zdr、enforce_distillable_text、order、only、ignore、quantizations、sort、max_price、preferred_min_throughput、preferred_max_latency。排序、价格与延迟对象还有自己的子结构；这些是路由偏好，不是推理参数。
- `vercelGatewayRouting`：only、order。
- `chatTemplateKwargs / chatTemplateArgs`：每项支持字面值，或含 `$var` 与可选 `omitWhenOff` 的模板值。
- `allowedFallbackModels`：每项 provider、model、cost；请求构造提取模型名，价格信息用于本地用量费用处理。

完整类型与约束见 [compat-schema.ts](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/providers/compat-schema.ts)。图像生成接口的原生参数差异另见 [协议 JSON 文档](protocol-request-examples.md)；不能用这里的聊天兼容开关推导图片生成能力。

## 8. 对 sion-core 设计的影响

建议在现有目录上增加明确职责，不为每个字段创建一个 package：

| 位置 | 应承担的职责 |
|---|---|
| `ai/chat/reasoning.go` | 统一推理意图；明确未指定、关闭、开启、等级与预算的关系 |
| `ai/provider/` | 可选能力、入口与模型配置、协议配置材料；原生等级映射由对应 adapter 的配置类型解释 |
| ai/api 下各协议的 `options.go / compat.go` | 开关、等级、预算、采样、缓存与工具能力的原生转换 |
| `ai/chat/` 结果及诊断设计 | 区分调用方意图、SDK 发送的控制值、上游确认的信息和回退/省略原因；具体字段尚未定稿 |
| 协议请求样例与回放数据 | 保存真实 JSON，验证配置变化究竟改变哪些请求字段 |

需要明确的推荐策略：

1. “未指定”与“显式关闭”保留区别，避免只能靠省略一个等级表达两种意图。
2. 已知不支持的显式要求默认报错；如果允许等级调整或丢弃参数，应让调用方明确选择并能看见结果。
3. 把配置挂在实际入口与目标能力上。不能由 `deepseek/...`、`azure/...` 等第三方模型前缀推断协议或所有能力。
4. 同时保留请求映射与响应/重放映射，不能只记录请求字段改名。
5. 继续保持 usage 缺失与零的区别；单次调用返回工具调用，可选 Agent Runtime 负责调度注册工具并循环，应用提供工具业务函数，详见 [运行时设计](agent-runtime.md)。

以上建议已纳入 [目录与职责方案](01-directory-structure.md)，尚未冻结 Go 方法或字段，没有生成 Go 实现。Pi 中出现的兼容能力，也不自动成为 sion-core 首版需求。

## 9. 阅读练习与验收

先从同一个 high 请求出发，分别追踪 Chat 的 deepseek 分支、Responses、Anthropic adaptive 与预算路径。完成后应能解释：

- 为什么未指定 reasoning 不保证关闭推理。
- 哪些路径会提高等级，哪些路径把等级转换为预算。
- 原生 max_tokens 为什么可能大于通用调用给出的额度。
- 哪些工具约束不满足时回退，哪些会报错。
- 如何用 onPayload 检查最终完整请求，而不必真正请求付费模型。

后续实现验证应使用完整请求快照与响应回放，专门覆盖转换、明确失败和允许回退三类行为。本文仅完成源码核对、文档整理与 JSON 静态检查，不把这些练习或网络验证标为已完成。
