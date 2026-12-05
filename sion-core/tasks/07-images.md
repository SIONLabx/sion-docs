<!-- 将独立图片生成操作拆为契约、非流调用、参考图和流生命周期。 -->

# 第七阶段：图片生成

全部任务待开始。图片理解仍然属于 chat；这里的 images 操作返回生成图片，使用独立请求、结果与流契约。所有文件路径相对源码仓库 sion-core。

## T38：定义图片生成请求、逐项结果与公开协议契约

**前置：T02、T04、T31。文件：ai/images/request.go、options.go、response.go；ai/api/images.go。共享用量复用 ai/usage/usage.go。**

**需求：** 调用方表达一次图片生成，能区分全部成功、部分成功和失败。

**字段与方案：** Request 包含 Model、可选 Provider、Prompt、References、Options。Options 从可选 Count、尺寸、Format、ReturnFormat 开始：数量必须为正；明确宽高与尺寸预设互斥；Format 表达 PNG/JPEG 等文件编码，ReturnFormat 表达 URL/数据载体，两者分开。具体目标支持范围由 adapter 决定。

Response 包含 Items、整体状态、可选 Usage、ResponseID/RequestID，以及选项调整的 Diagnostics。诊断在 images 定义，保持“请求值、实际应用值与原因”的语义，不依赖 chat。每项包含 Index、可选 content.Image、状态、错误说明及已知尺寸。items 的索引用于关联而非只依赖到达顺序；已有成功项不能因后续失败丢失。images 中的错误载体不导入 ai/api，避免循环依赖。

本卡复用 T02 已定义的 Usage.GeneratedImages，表示上游明确报告的生成图数量；缺失保持缺失，不能用返回项数冒充上游用量，更不能将图片个数加进 TotalTokens。其他计数与 Raw 同样沿用 T02 的定义；无法确认口径的原生计数保留到 Raw。具体上游计数的映射在 T39、T40 的图片 adapter 中实现。

仍采用普通数据结构和按操作划分的协议接口；chat 与 images 彼此不依赖。api/images 只定义契约，具体实现不在这里装配。

**验收：**
- 数量、尺寸互斥与空输入有清楚的校验结果。
- 一张成功、另一张失败可以完整表示。
- 缺失 usage 不补零，图片计数和 token 计数不混为同一单位。
- 只实现图片生成的自定义 adapter 不需要实现 chat 方法。

**对照：** [目录中的图片操作](../01-directory-structure.md)、[Pi ImagesContext/AssistantImages](https://github.com/earendil-works/pi/blob/d5b3de22d0e24a3e9c38a9410d3329b099717283/packages/ai/src/types.ts#L661)。字段是本项目建议，不直接复制 Pi 的结果类型。

## T39：通过 Client 生成一张 OpenAI Images 图片

**前置：T05、T09、T38。文件：ai/api/openaiimages/adapter.go、request.go、options.go、response.go；ai/images.go、builtins.go。**

**需求：** 调用方用一个 prompt 发起图片操作，获得图片及上游报告的用量和标识。

**字段与方案：** Provider 增加 images 操作路由，允许和 chat 指向不同协议；GenerateImages 使用相同目标解析方式。首个用例为文本生成单张图片，先映射已支持的数量/尺寸/格式。返回 URL 或解码后的内存数据，SDK 不自动保存文件。

采用独立图片 Adapter；HTTP 执行复用已有注入。上游未提供某种结果载体时，明确拒绝显式要求或返回允许的调整诊断，不能把不同参数混用。

**验收：**
- 一个 Client 的 chat/images 分派到不同测试端点。
- prompt 与明确的生成参数进入正确请求。
- URL、数据、非法图片数据、整体错误分别有可验证结果。
- Usage/响应标识按实际返回保留，未报告的字段保持缺失。

**对照：** [OpenAI Images 完整请求](../protocol-request-examples.md)。Pi 的 openrouter-images 使用另一种传输格式，仅参考操作分层，不能作为 OpenAI Images 原生格式依据。

## T40：接入方舟图片生成并保存多图部分成功

**前置：T38、T39。文件：ai/api/arkimages/adapter.go、request.go、options.go、response.go、compat.go；ai/builtins.go。**

**需求：** 相同图片生成契约可发送到方舟，并正确表达多张图片的结果。

**字段与方案：** adapter 将公共尺寸、文件格式、返回载体等映射为方舟实际字段；数量或其他选项无法表达时按严格规则反馈。解析结果时保持逐项索引、错误和整体状态。完整请求已结束但某项失败，与传输中断导致结果不完整分开表示。将方舟图片 adapter 加入内置装配，通过 Client 验收，不能仅直接实例化 adapter 后就认为普通调用入口已接通。

**验收：**
- 纯文本单图请求与已有官方文档样本一致。
- 多图全部成功、部分失败、全部失败分别保留正确状态。
- 一项失败不会清空其他已成功项。
- 同一入口配置不同 chat/images 路由后不会串用协议参数。

**对照：** [方舟图片请求与差异](../protocol-request-examples.md)。测试响应需要记录出处或标为人工测试样本，不能伪称生产抓包。

## T41：为受支持的图片操作加入参考图

**前置：T31、T39、T40。文件：ai/images/request.go；ai/provider/target.go；两个图片 adapter 的 request.go、options.go、compat.go。**

**需求：** 调用方能够给支持参考图的目标传入图像和 prompt。

**字段与方案：** 复用 References 中有序的 content.Image；明确目标支持哪些来源、数量和生成/编辑操作。OpenAI Images 的参考图路径应核对相应编辑端点和请求编码；方舟按自身的参考图字段实现。端点及编码选择留在 adapter，不把参考图塞入聊天 messages。

建议保留 Target.Endpoint 作为已解析的默认生成地址，同时在 Target 中保留有效 BaseURL（含 API 前缀）。需要独立编辑端点的 adapter 在自己的兼容配置中定义显式 EditPath，按 T04 的路径拼接约定解析；未配置必需的编辑路径时明确报错。参考图仍使用原生成端点的协议按自身规则使用 Target.Endpoint。不能通过替换 URL 中的 generations 字样猜编辑地址；provider 只承载配置材料，不导入图片 adapter。编辑路径沿用该入口的认证，需不同认证时使用另一个显式入口。

以现有 Image 与目标能力扩展，避免引入第二套图片表示。不隐式下载 URL；需二进制而只拿到 URL 时明确要求调用方提供数据。

**验收：**
- 两种 adapter 各有受支持参考图路径的请求验证。
- 图片顺序、MIME 和参数不丢失，Body/临时资源正确关闭。
- 不支持参考图、格式或来源的目标在发送前明确失败。
- 文生图与参考图路径不会误用彼此端点或编码。

**对照：** [现有图片生成文档](../protocol-request-examples.md)。进入本卡时补齐经过官方资料核对的参考图真实 JSON 或 multipart 字段样例；multipart 本身不能伪装成 JSON。这个补充属于你实现时的任务，目前不声称已有全部参考样例。

## T42：定义图片流事件与最终结果生命周期

**前置：T09、T11、T38、T39。文件：ai/images/event.go、stream.go；ai/api/images.go；ai/images.go。**

**需求：** 调用方能看到图片进度，同时在中断后保留已完成图片。

**字段与方案：** ImageEvent 包含事件类型、ImageIndex、进度/部分图数据（上游实际提供时）、完成项、错误、usage 快照。整体完成与逐项完成分开；进度不等于最终成功。Stream 采用 T11 的 Next/Event/Result/Close 语义，但使用 images 自身的类型。

图片流是可选扩展接口。只实现非流式的 adapter 不得假装支持流，也不应把定时输出虚假进度当原生流。

本卡同时建立 Client.StreamImages 的公开入口：复用目标解析，检查目标 adapter 的可选流能力，打开流后把消费与关闭责任交给调用方。先用假的图片流 adapter 验证分派；T43/T44 再分别接入原生流。

**验收：**
- 两张图片可以独立完成并关联到正确索引。
- 整体失败仍能取得之前完成的图片。
- 累计 usage 只保存最新值，缺失和中断明确标记。
- 提前 Close、取消，以及 Result 自己等到流结束的语义与 chat 一致。
- 从 Client.StreamImages 可以消费已注入的图片流；仅支持非流的 adapter 返回明确能力错误，不发网络请求。

**对照：** [本项目流契约约束](../01-directory-structure.md)。统一消费方式是设计选择，不能据此推断所有上游都提供相同图片流能力。

## T43：映射 OpenAI Images 的受支持流

**前置：T39、T41、T42。文件：ai/api/openaiimages/stream.go、response.go。**

**需求：** 对实际支持流的目标，将原生图片事件转换成 images.Stream。

**字段与方案：** 在开工时确认具体模型、端点和流能力，明确部分图、完成图、用量及错误的原生语义。局部状态按图片索引保存结果，成功终止后才给出整体完成。

**验收：**
- 已核对的流能力有事件回放和正确最终图片。
- 通过 Client.StreamImages 使用内置 OpenAI Images adapter，可以取得同样事件和结果。
- 中途错误/取消时保留已完成结果并释放连接。
- 不把每张部分图当成新的生成图片累加数量。
- 未提供流的目标明确返回不支持；不能把未验证模型标成支持。

**对照：** [协议文档入口](../protocol-request-examples.md)。本卡进入实施时补充相应官方流格式及样本；未找到目标流能力时记录不支持/未确认，而不是编造事件格式。

## T44：映射方舟的逐图流与整体终止

**前置：T40、T41、T42。文件：ai/api/arkimages/stream.go、response.go。**

**需求：** 方舟返回的逐图成功/失败和整体结束能够进入同一图片流契约。

**字段与方案：** 分别保存逐项状态、最终图片、整体终止证据和 usage。按原生语义更新，而不是按收到事件次数计算图片或用量。继续使用同一 SSE 帧解析与 HTTP 生命周期。

**验收：**
- 多图完成顺序不同，索引和原请求关联仍正确。
- 某图失败后其他成功图仍可消费。
- 整体终止前断流返回部分结果及错误。
- 同一消费流程可以更换两个图片 adapter，无需重新解释原生事件。
- 从 Client.StreamImages 选择方舟路由能够走到本实现，并维持同样的取消与关闭行为。

**对照：** [目录文档中的方舟流来源](../01-directory-structure.md)。根据实际入口已核对的支持范围实现，本卡不承诺所有第三方 Coding Plan 都转发图片流。
