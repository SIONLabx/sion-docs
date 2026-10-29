# 协议请求格式：真实 JSON 与差异

核对日期：2026-10-29。

本文记录实际 HTTP 接口接受的请求格式。每个例子都是完整的 JSON 请求体，使用具体提示词、模型 ID 和图片地址；没有省略号、变量占位或伪代码。示例依据官方接口文档编写，不是线上调用的抓包记录。

阅读顺序：先比较同一个场景的三份请求，再看差异表，最后回到 [sion-core 目录与职责](01-directory-structure.md) 确定转换逻辑放在哪里。

思考开关、强度与预算的差异，以及另外 4 份完整请求 JSON，见 [Pi 推理参数与兼容清单](pi-compatibility.md#4-对照原生请求的完整-json)。本文的 12 份示例继续集中于消息与操作格式。

## 接口地址、请求头与版本

以下请求均使用 HTTP POST，发送 `Content-Type: application/json`。JSON 文件只保存请求体，鉴权放在 HTTP 请求头中。

| 接口 | 请求地址 | 本文使用的鉴权与版本 |
|---|---|---|
| OpenAI Chat Completions | `https://api.openai.com/v1/chat/completions` | `Authorization` 使用 Bearer API Key |
| OpenAI Responses | `https://api.openai.com/v1/responses` | 同上 |
| Anthropic Messages | `https://api.anthropic.com/v1/messages` | `Authorization` 使用 Bearer API Key；`anthropic-version: 2026-10-21` |
| OpenAI Images | `https://api.openai.com/v1/images/generations` | `Authorization` 使用 Bearer API Key |
| 方舟图片生成 | `https://ark.cn-beijing.volces.com/api/v3/images/generations` | `Authorization` 使用 Bearer ARK API Key |
| DeepSeek Chat Completions | `https://api.deepseek.com/chat/completions` | `Authorization` 使用 Bearer DeepSeek API Key |

`Authorization` 的值由 `Bearer ` 与调用方自己的密钥拼接，注意中间的空格。本文不在 JSON 中放置密钥。Anthropic 当前文档推荐 Bearer 鉴权，仍支持旧的 `x-api-key`；本文假设使用绑定单个 Workspace 的密钥，未绑定 Workspace 的密钥还需要 `anthropic-workspace-id`。第三方兼容入口的鉴权和版本支持必须单独配置。[Anthropic API 总览](https://platform.claude.com/docs/en/api/overview)、[2026-10-21 版本迁移说明](https://platform.claude.com/docs/en/api/migration-2026-10-21)。

下面的模型 ID 取自核对当日的官方文档，只用于让请求具体可读，不是 SDK 内置模型清单，也不表示每个账号或兼容网关都能调用这些模型。[OpenAI 图片理解示例](https://developers.openai.com/api/docs/guides/images-vision?api-mode=responses)、[Anthropic Messages 参考](https://platform.claude.com/docs/en/api/messages/create)。

## 场景一：System Prompt 加一条纯文本消息

三个请求表达相同意图：要求简短中文回答，再询问 SDK 的含义。OpenAI 当前模型示例用 `developer` 承载应用指令；兼容入口可能要求 `system`，后面的 DeepSeek 示例展示了这种差异。[Chat Completions 角色定义](https://developers.openai.com/api/reference/resources/chat)。

### OpenAI Chat Completions

请求：`POST https://api.openai.com/v1/chat/completions`。文件：[openai-chat-text.json](examples/requests/openai-chat-text.json)。

```json
{
  "model": "gpt-6-astra",
  "messages": [
    {
      "role": "developer",
      "content": "请用简短的中文回答。"
    },
    {
      "role": "user",
      "content": "用一句话解释什么是 SDK。"
    }
  ]
}
```

### OpenAI Responses

请求：`POST https://api.openai.com/v1/responses`。文件：[openai-responses-text.json](examples/requests/openai-responses-text.json)。

```json
{
  "model": "gpt-6-astra",
  "instructions": "请用简短的中文回答。",
  "input": "用一句话解释什么是 SDK。"
}
```

### Anthropic Messages

请求：`POST https://api.anthropic.com/v1/messages`。文件：[anthropic-messages-text.json](examples/requests/anthropic-messages-text.json)。

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 1024,
  "system": "请用简短的中文回答。",
  "messages": [
    {
      "role": "user",
      "content": "用一句话解释什么是 SDK。"
    }
  ]
}
```

### 这三份请求的区别

| 比较项 | Chat Completions | Responses | Anthropic Messages |
|---|---|---|---|
| 对话输入字段 | `messages` | `input` | `messages` |
| 本例应用指令的位置 | 一条 `role: developer` 消息 | 顶层 `instructions` | 顶层 `system` |
| 本例用户文本的位置 | `messages[1].content` 字符串 | `input` 字符串 | `messages[0].content` 字符串 |
| 是否必须提供输出上限 | 本例可省略 | 本例可省略 | 必须提供 `max_tokens` |
| 本例之外的合法写法 | User 的 `content` 也可使用文本块数组 | `input` 也可使用消息/输入项数组 | User 的 `content` 也可使用文本块数组 |

这里比较的是示例采用的写法，不是穷举各版本允许的全部角色。Responses 的 `input` 字符串是简单文本请求的简写；需要多轮历史或图片时使用数组。输出上限也不能统一为一个原生字段名：Chat Completions 使用 `max_completion_tokens`，Responses 使用 `max_output_tokens`，Messages 使用 `max_tokens`；适配时还要核对目标模型的支持情况和计数语义。[Chat Completions 参考](https://developers.openai.com/api/reference/resources/chat)、[Responses 参考](https://developers.openai.com/api/reference/resources/responses/methods/create)、[Messages 参考](https://platform.claude.com/docs/en/api/messages/create)。

## 场景二：同一条消息包含文字和图片

三个请求使用同一张实际图片、同一句问题，并保持“文字 → 图片”的块顺序。图片地址来自 Anthropic 官方示例，核对时 HTTP HEAD 返回 200，Content-Type 为 `image/jpeg`；这只验证地址当时可访问，不代表已执行模型调用。[Anthropic 图片输入](https://platform.claude.com/docs/en/build-with-claude/vision)。

### OpenAI Chat Completions

请求：`POST https://api.openai.com/v1/chat/completions`。文件：[openai-chat-vision.json](examples/requests/openai-chat-vision.json)。

```json
{
  "model": "gpt-6-astra",
  "messages": [
    {
      "role": "developer",
      "content": "请用简短的中文回答。"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "请用一句话描述这张图片。"
        },
        {
          "type": "image_url",
          "image_url": {
            "url": "https://platform.claude.com/docs/images/vision-example.jpg"
          }
        }
      ]
    }
  ]
}
```

### OpenAI Responses

请求：`POST https://api.openai.com/v1/responses`。文件：[openai-responses-vision.json](examples/requests/openai-responses-vision.json)。

```json
{
  "model": "gpt-6-astra",
  "instructions": "请用简短的中文回答。",
  "input": [
    {
      "role": "user",
      "content": [
        {
          "type": "input_text",
          "text": "请用一句话描述这张图片。"
        },
        {
          "type": "input_image",
          "image_url": "https://platform.claude.com/docs/images/vision-example.jpg"
        }
      ]
    }
  ]
}
```

### Anthropic Messages

请求：`POST https://api.anthropic.com/v1/messages`。文件：[anthropic-messages-vision.json](examples/requests/anthropic-messages-vision.json)。

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 1024,
  "system": "请用简短的中文回答。",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "请用一句话描述这张图片。"
        },
        {
          "type": "image",
          "source": {
            "type": "url",
            "url": "https://platform.claude.com/docs/images/vision-example.jpg"
          }
        }
      ]
    }
  ]
}
```

### 图片字段不能直接互换

| 比较项 | Chat Completions | Responses | Anthropic Messages |
|---|---|---|---|
| 消息数组 | `messages` | `input` | `messages` |
| 文字块的 `type` | `text` | `input_text` | `text` |
| 图片块的 `type` | `image_url` | `input_image` | `image` |
| URL 的位置 | `image_url.url` | `image_url` | `source.url`，同时声明 `source.type: url` |
| 图片 URL 的字段类型 | `image_url` 是对象 | `image_url` 是字符串 | `source` 是对象 |
| 内存图片的编码方式 | `image_url.url` 中放完整 data URL | `image_url` 中放完整 data URL | `source.type` 为 `base64`，另传 `media_type` 与纯 Base64 的 `data` |

含图片时，上述请求使用有序的内容块数组。不能把 Chat Completions 的 `image_url` 对象直接复制到 Responses，也不能给 Anthropic 的 `source.data` 加上 data URL 前缀。多图输入是在同一 `content` 数组中继续添加图片块与相关文字，保留原本顺序。[OpenAI 图片输入格式](https://developers.openai.com/api/docs/guides/images-vision?api-mode=responses)、[Anthropic 图片输入格式](https://platform.claude.com/docs/en/build-with-claude/vision)。

**消息格式由实际内容和所选协议决定。** 支持图片输入的模型也能接收纯文本消息；发送纯文本时不需要虚构图片块。相反，给只支持文本的目标拼出合法图文 JSON，也不会让它获得图片能力。sion-core 应分别检查请求结构与已知目标能力。

## 场景三：声明一个函数工具

三个请求都声明 `get_weather`，参数是城市名称。它们是第一轮工具请求：告诉模型有哪些工具可选，没有发送工具实现，也没有执行天气查询。`auto` 允许模型自行决定是否调用工具。

### OpenAI Chat Completions

请求：`POST https://api.openai.com/v1/chat/completions`。文件：[openai-chat-tools.json](examples/requests/openai-chat-tools.json)。

```json
{
  "model": "gpt-6-astra",
  "messages": [
    {
      "role": "developer",
      "content": "请根据工具结果回答，不要编造天气。"
    },
    {
      "role": "user",
      "content": "查询杭州现在的天气。"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "查询指定城市当前的天气。",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {
              "type": "string",
              "description": "城市名称，例如杭州。"
            }
          },
          "required": [
            "city"
          ],
          "additionalProperties": false
        },
        "strict": true
      }
    }
  ],
  "tool_choice": "auto"
}
```

### OpenAI Responses

请求：`POST https://api.openai.com/v1/responses`。文件：[openai-responses-tools.json](examples/requests/openai-responses-tools.json)。

```json
{
  "model": "gpt-6-astra",
  "instructions": "请根据工具结果回答，不要编造天气。",
  "input": "查询杭州现在的天气。",
  "tools": [
    {
      "type": "function",
      "name": "get_weather",
      "description": "查询指定城市当前的天气。",
      "parameters": {
        "type": "object",
        "properties": {
          "city": {
            "type": "string",
            "description": "城市名称，例如杭州。"
          }
        },
        "required": [
          "city"
        ],
        "additionalProperties": false
      },
      "strict": true
    }
  ],
  "tool_choice": "auto"
}
```

### Anthropic Messages

请求：`POST https://api.anthropic.com/v1/messages`。文件：[anthropic-messages-tools.json](examples/requests/anthropic-messages-tools.json)。

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 1024,
  "system": "请根据工具结果回答，不要编造天气。",
  "messages": [
    {
      "role": "user",
      "content": "查询杭州现在的天气。"
    }
  ],
  "tools": [
    {
      "name": "get_weather",
      "description": "查询指定城市当前的天气。",
      "input_schema": {
        "type": "object",
        "properties": {
          "city": {
            "type": "string",
            "description": "城市名称，例如杭州。"
          }
        },
        "required": [
          "city"
        ],
        "additionalProperties": false
      }
    }
  ],
  "tool_choice": {
    "type": "auto"
  }
}
```

### 工具定义的层级不同

| 比较项 | Chat Completions | Responses | Anthropic Messages |
|---|---|---|---|
| 工具名称 | `tools[0].function.name` | `tools[0].name` | `tools[0].name` |
| 参数 JSON Schema | `tools[0].function.parameters` | `tools[0].parameters` | `tools[0].input_schema` |
| `function` 包装层 | 有 | 无 | 无 |
| 本例工具类型 | `type: function` | `type: function` | 自定义工具可省略 `type` |
| 自动选择工具 | `tool_choice` 是字符串 `auto` | `tool_choice` 是字符串 `auto` | `tool_choice` 是含 `type: auto` 的对象 |

两个 OpenAI 示例显式使用 `strict: true`，并在参数 Schema 中设置 `required` 与 `additionalProperties: false`。Anthropic 示例只展示基础工具声明，不因此承诺相同的严格校验模式。共同使用 JSON Schema，不代表工具外层结构、默认行为和支持的 Schema 子集完全相同。[OpenAI Function calling](https://developers.openai.com/api/docs/guides/function-calling)、[Anthropic 工具定义](https://platform.claude.com/docs/en/api/messages/create)、[Anthropic ToolChoice](https://platform.claude.com/docs/en/api/typescript/messages)。

返回的工具调用需要执行后再按目标协议回传工具结果。单次模型调用层负责工具声明、调用信息和结果历史的编码；后续可选的 Agent Runtime 负责调度调用方注册的工具函数、回传结果并继续调用模型。工具业务代码由应用提供，详见 [Agent Runtime 设计](agent-runtime.md)。这些 JSON 展示的是模型协议请求，工具函数本身不会发送给模型。

## 场景四：文字生成图片

这两个请求直接调用图片生成端点，顶层使用 `prompt`。它们与上面“图片作为对话输入”的图文请求属于不同操作。

### OpenAI Images

请求：`POST https://api.openai.com/v1/images/generations`。文件：[openai-images-generate.json](examples/requests/openai-images-generate.json)。

```json
{
  "model": "gpt-image-2.5-sunburst",
  "prompt": "一只橘猫坐在窗台上看雨，水彩插画，正方形构图。",
  "size": "1024x1024",
  "output_format": "png"
}
```

### 火山方舟图片生成

请求：`POST https://ark.cn-beijing.volces.com/api/v3/images/generations`。文件：[ark-images-generate.json](examples/requests/ark-images-generate.json)。

```json
{
  "model": "doubao-seedream-5-0-pro-260628",
  "prompt": "一只橘猫坐在窗台上看雨，水彩插画，正方形构图。",
  "size": "2K",
  "output_format": "png",
  "response_format": "url",
  "watermark": true
}
```

### 图片生成接口的区别

| 比较项 | 本文 OpenAI Images 示例 | 本文方舟图片生成示例 |
|---|---|---|
| 模型 ID | `gpt-image-2.5-sunburst` | `doubao-seedream-5-0-pro-260628` |
| 提示词 | 顶层 `prompt` | 顶层 `prompt` |
| 本例尺寸 | `1024x1024`，明确宽高 | `2K`，分辨率档位；不等于固定的 1024 方图 |
| 文件编码 | `output_format: png` | `output_format: png` |
| 返回图片的载体 | GPT Image 返回 Base64 图片数据 | 本例以 `response_format: url` 请求图片 URL |
| 水印选项 | 本例未传 | `watermark: true` |

`output_format` 指 PNG/JPEG 等图片文件编码；方舟的 `response_format` 指 URL/Base64 等返回载体，它们不是同一含义。不能给本文的 GPT Image 请求照搬 `response_format: url`；OpenAI 文档说明 GPT Image 不支持这一 URL 返回参数。[OpenAI 图片生成](https://developers.openai.com/api/docs/guides/image-generation)、[OpenAI Images 返回字段](https://developers.openai.com/api/reference/resources/images)、[方舟 Seedream 5.0 Pro 文档](https://docs.volcengine.com/docs/ark/seedream-5-0-pro?lang=en)。

这里的两个尺寸并非要求生成相同分辨率，而是展示各自接受的具体写法。加入参考图时还需要核对目标操作：OpenAI 的编辑端点与纯文生图端点不同，方舟支持的参考图参数也不能直接当作对话 `messages` 发送。[OpenAI 图片接口](https://developers.openai.com/api/docs/guides/image-generation)、[方舟图片生成 API](https://docs.volcengine.com/docs/ark/image-generation-api?lang=zh&redirect=1)。

## 场景五：同一种协议，换成 DeepSeek 官方入口

这个例子使用 DeepSeek 官方文档当前列出的 `deepseek-flash`，地址与模型 ID 都属于 DeepSeek 官方入口。它用于展示 Chat Completions 的复用，不代表第三方网关也使用同一地址或模型名称。[DeepSeek 首次调用](https://api-docs.deepseek.com/)。

### DeepSeek 官方的 Chat Completions 入口

请求：`POST https://api.deepseek.com/chat/completions`。文件：[deepseek-chat-text.json](examples/requests/deepseek-chat-text.json)。

```json
{
  "model": "deepseek-flash",
  "messages": [
    {
      "role": "system",
      "content": "请用简短的中文回答。"
    },
    {
      "role": "user",
      "content": "用一句话解释什么是 SDK。"
    }
  ],
  "stream": false
}
```

与场景一的 OpenAI Chat Completions 相比，请求仍然使用 `messages`、`role` 与 `content`，但地址、密钥、模型 ID 变了，本例的应用指令角色使用 `system`。DeepSeek 的推理等扩展参数需要按其官方定义处理，不能因为兼容 Chat Completions 就假定所有字段都与 OpenAI 相同。[DeepSeek Chat Completions](https://api-docs.deepseek.com/api/create-chat-completion/)。

第三方 Coding Plan 的具体服务地址和协议文档尚未提供，因此这里不虚构其请求地址或宣称某个模型已验证可用。用户给出的 `deepseek/deepseek-v4-pro`、`ali/qwen3.7-max`、`azure/gpt-5.6-sol` 等字符串保留为调用方提供的模型 ID；实际请求应原样发送给配置的第三方入口，而不是根据前缀改写到厂商官方地址。

## 这些差异怎样落实到 sion-core 目录

| 需要处理的事实 | 负责位置（推荐结构） |
|---|---|
| 同一意图可以表示为文字、图片、工具声明 | `chat/` 与共享 `content/` 提供输入类型和构造帮助 |
| 地址、密钥、版本头、模型 ID 来自入口配置 | `provider/` 解析目标；具体 adapter 解释协议版本和兼容项 |
| `messages` / `input`、System Prompt 位置、图片块格式不同 | 各 adapter 的 `request.go` / `messages.go` |
| 工具包装层、Schema 字段与工具历史不同 | 各 adapter 的 `tools.go` |
| 直接文生图的参数与对话不同 | `images/`，以及 `api/openaiimages/`、`api/arkimages/` |

上表是本项目设计选择；前面的 JSON 是原生协议请求。不要把 SDK 内部类型直接当成线上 JSON，也不要让调用方为每个协议重新拼装一套请求。

## 核对范围

- 已按上述官方资料核对地址、模型示例、字段位置和类型，并记录 Anthropic 版本。
- 所有内嵌 JSON 与 [独立请求文件目录](examples/requests/) 一一对应，已做严格 JSON 解析和内容一致性检查。
- 本次未发送付费模型请求，也未生成或伪造成功响应；JSON 解析通过不等于账号权限、模型能力和第三方兼容性已经实测。

后续更新例子时，同时更新内嵌 JSON、对应文件、资料依据与核对日期。目录方案继续见 [第 01 节](01-directory-structure.md)，Pi 实现参考见 [源码对照表](pi-source-map.md)。
