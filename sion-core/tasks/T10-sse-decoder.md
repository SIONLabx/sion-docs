<!-- T10：指导手写通用 SSE 帧解码器（ai/internal/sse/decoder.go），逐一说明每个结构体字段、状态位原因与方法步骤，不生成 Go 实现。 -->

# T10：从字节流读出完整 SSE 帧（第二阶段起点）

状态：功能验证已完成（`f16eb59`），理解核对待完成。更新于 2026-12-06。前置任务：[T08：adapter 完成一次 HTTP 调用](T08-openai-chat-adapter.md)（`b62ac32`）、[T09：通过 ai.Client 完成统一调用](T09-ai-client-chat.md)（`64787dd`）。所属阶段：[第二阶段：流式文本与工具历史，T10—T15](02-stream-tools.md)。

本卡开启第二阶段（流式响应与工具历史），在内部共享包 `ai/internal/sse/decoder.go` 实现一个与具体大模型协议无关的 **Server-Sent Events（SSE）字节帧解码器**。后续 Chat Completions（T12）、Anthropic Messages（T24/T25）、OpenAI Responses（T36）以及流式图片生成（T43/T44）都会共用这个解码器。本次不主动生成 Go 源码。

---

## 这次要解决什么问题

HTTP 流式响应到达客户端时，底层 `io.Reader`（即 `http.Response.Body`）按任意 TCP 包边界切分字节：可能一次 `Read` 塞进三四个事件，也可能把一个 UTF-8 汉字、一个 `\r\n` 换行符或者一段 120 KiB 的工具调用 JSON 参数劈成几十次 `Read` 返回。`ai/internal/sse` 只专心做好一件事——**把任意分段的字节流严格按 WHATWG SSE 规范还原成完整的 `Frame{Event, Data, ID}`**：

1. **分片无关性**：同一份字节流，无论是整块一次读完，还是每次只读 1 个字节（甚至 UTF-8 BOM 或 `\r\n` 被劈在多次 `Read` 之间），读出的帧序列必须分毫不差。
2. **完整覆盖 SSE 行语法且不篡改 `Data` 空白**：正确处理 `\n`、`\r\n` 与单独 `\r` 三种换行、流起始 UTF-8 BOM、`:` 注释心跳行、空行帧边界、多行 `data:` 以 `"\n"` 拼接，以及冒号后**仅剥离最多一个前导半角空格**（绝不能调 `strings.TrimSpace` 把模型生成的缩进或空格吃掉！）。
3. **规避 Go `bufio.Scanner` 64 KiB 隐式截断大坑，且注释心跳不撑爆帧限额**：标准库默认 `bufio.Scanner` 超过 64 KiB 会报错（`bufio.Reader.ReadLine` 忽略 `isPrefix` 更会静默截断工具参数）。本模块提供显式的 `Options{MaxFrameBytes}`（默认 16 MiB）和 `ErrFrameTooLarge`：既限制单行长度防无换行恶意流耗尽内存，又只在**非注释字段行**上累计帧大小，确保连续成千上万条不带空行的 `: keep-alive\n` 心跳绝不会误触发超限。
4. **严格遵守未完成帧与职责边界**：本包不解析 JSON、不认识 `[DONE]` 或 `message_stop`、不关闭 `http.Response.Body`。读到 `io.EOF` 时，若末尾残留了没有空行结尾的半截帧，按 WHATWG SSE 规范丢弃该未完成帧并返回 `io.EOF`，把“模型流是否正常终止”交给上层协议适配器（T12）判断。

---

## 先看全局：`decoder.go` 内部的数据流与函数调用树

```text
初始化：dec, err := sse.NewDecoder(body) / sse.NewDecoderWithOptions(body, opts)
          └── 构造期立即校验 r != nil 且 opts.MaxFrameBytes >= 0（不把参数错误混入运行期流读取）

流读取：上层循环调用 dec.Next() -> (Frame, error)                    [ai/internal/sse/decoder.go]
          │
          ├── 1. 若未初始化报错；若 d.err != nil -> 直接返回已锁定的粘滞错误（如 io.EOF 或 ErrFrameTooLarge）
          ├── 2. 若 !d.bomDone -> 调 d.consumeBOM() 在流起始最多 3 字节处一次性检查并剥离 UTF-8 BOM
          │
          └── 3. 局部变量 frameBytes := 0，循环调用 d.readLine() -> (line string, isBlank bool, err error)
                   │
                   ├── [readLine 内部]：基于固定读缓冲 scratch[rPos:wPos] + 行缓冲 lineBuf
                   │     ├── 单行累计长度超过 d.maxFrameBytes -> 立即报 ErrFrameTooLarge（防无换行超长注释/数据 OOM）
                   │     ├── 遇到 \r 时若缓冲已空则调 d.fill() 预看下一字节是否为 \n（防止跨包 \r\n 被劈成两行！）
                   │     └── 返回不可变 string（零切片别名覆盖风险；后续 parseField 子串切分零额外分配）
                   │
                   └── [回到 Next() 处理该行]：
                         ├── 空行 (isBlank == true)：
                         │     ├── 若 !hasData（连续空行、纯注释块、或无 data 的块）：清空暂存字段 + frameBytes = 0，继续读
                         │     └── 若 hasData：返回 Frame{Event, Data, ID}, nil
                         ├── 注释行 (line[0] == ':')：直接忽略（不计入 frameBytes！连续无空行的 : keep-alive\n 永不超限）
                         └── 字段行：
                               ├── frameBytes += len(line)；若 frameBytes > d.maxFrameBytes -> 锁定并报 ErrFrameTooLarge
                               └── parseField(line) 拆出 field 与 value（仅剥离冒号后第一个 ' '），更新 event / data / id
```

---

## 对照 Pi 与 DeepSeek Harness 是怎么设计的

### 1. Pi 的设计与避坑对照（版本 `d5b3de22d0e24a3e9c38a9410d3329b099717283`）
- **统一事件队列 vs 手写 SSE 切分**：
  - `references/pi/packages/ai/src/utils/event-stream.ts` 是上层统一事件队列（对应我们的 T11），OpenAI/Anthropic 协议本身依赖各自官方 TS SDK 的内置 SSE 解析器。
  - 但在 Pi 自带的手写 SSE 解析处（`references/pi/packages/ai/src/api/pi-messages.ts:285-330` `readPiMessagesEvents`）正好展示了 **手写 SSE 最容易踩的三个反面坑**：
    1. `line.slice(5).trim()`（327 行）：误用 `.trim()` 把合法数据里的前导/尾部空白删掉了；
    2. `.find((line) => line.startsWith("data:"))`（325 行）：只取第一行 `data:`，遇到多行 `data:` 直接丢数据；
    3. `if (buffer.trim()) { yield parsePiMessagesEvent(buffer) }`（311-316 行）：在连接异常断开触发 `EOF` 时，把**没有 `\n\n` 帧分隔符的半截残尾**也当成合法帧发了出去！

### 2. DeepSeek Harness 的设计与实现
- **严格遵守标准 SSE 帧边界与逐字节分片测试**（`references/deepseek-harness/packages/llm/llm-deepseek/src/sse.ts:8-27`、`tests/stream.spec.ts:108-118`）：
  - Harness 借助符合 WHATWG 标准的 `EventSourceParserStream` 做帧切分，第 8 行注释明确写出核心不变量：
    > `Decode complete SSE frames without treating an unterminated tail as an event.`（只解码完整 SSE 帧，绝不把没有结束空行的尾部残片当成事件！）
  - 在 `tests/stream.spec.ts:108-118` 中，Harness 专门用逐字节（`bytewise = true`）读取测试了**流开头 UTF-8 BOM（`\uFEFF`）+ `: heartbeat` 注释 + `\r\n` 换行 + 多字节中文字符切分**，以及截掉末尾换行时拒绝把残尾当成终止事件（`does not flush an unterminated terminal event`）。

### 3. sion-core 在 T10 的落地取舍
- 遵循 WHATWG SSE Section 9.2.6 与 Harness 的“无空行结尾残片不派发”原则。
- 采用 Go 标准库 `mime/multipart.Reader` 式的单消费者拉取接口 `Decoder.Next() (Frame, error)`，不启后台 goroutine，不绑业务协议。
- 采用 `scratch` 读游标 + `lineBuf` 行组装模型，零第三方依赖解决 64 KiB 限制、切片别名覆盖与心跳限额问题。

---

## 文件清单与边界

| 文件路径 | 包名 | 本卡要定义的全部内容 |
|---|---|---|
| [ai/internal/sse/decoder.go](../../../sion-core/ai/internal/sse/decoder.go) | `sse` | 导出常量与哨兵错误：`DefaultMaxFrameBytes`、`ErrFrameTooLarge`<br>导出结构体：`Frame`、`Options`、`Decoder`<br>导出构造与方法：`NewDecoder`、`NewDecoderWithOptions`、`(*Decoder).Next`<br>非导出方法/函数：`(*Decoder).fill`、`(*Decoder).consumeBOM`、`(*Decoder).readLine`、`parseField` |

依赖约束：**只依赖 Go 标准库**（`bytes`、`errors`、`fmt`、`io`、`strings`），不导入 `encoding/json`，也不导入任何 `ai/*` 子包。

---

## 第一部分：`decoder.go` 需要定义的常量、错误与结构体（逐字段说明）

### 1. 导出常量与错误
```go
// DefaultMaxFrameBytes 是默认允许的单行及单帧最大原始字节数（16 MiB）。
const DefaultMaxFrameBytes = 16 << 20

// ErrFrameTooLarge 表示单行长度或同一帧内非注释字段行的累计字节数超过了配置上限。
var ErrFrameTooLarge = errors.New("sse: frame exceeds max size limit")
```

### 2. `Frame`（导出的单个完整 SSE 帧）
```go
type Frame struct {
	Event string
	Data  string
	ID    string
}
```
| 字段 | 类型 | 目的与规范语义 |
|---|---|---|
| `Event` | `string` | 来自本帧 `event:` 行的值；未出现时为空串 `""`；同一帧出现多行 `event:` 时以最后一行覆盖为准。 |
| `Data` | `string` | 来自本帧一行或多行 `data:` 的内容；多行之间以单个 `"\n"` 连接；保留原始首尾空白（仅在单行解析时剥离 `data:` 冒号后的第一个 `' '`）。 |
| `ID` | `string` | 来自本帧 `id:` 行的值；若未提供或值中包含 NUL 字节（`\x00`，按 WHATWG 规范忽略含 NUL 的 `id`）则为空串 `""`。（注：SDK 不做浏览器 `EventSource` 自动重连，`ID` 只表达当前帧自身携带的标识，不跨帧继承。） |

### 3. `Options`（导出的解码器配置与精确计费口径）
```go
type Options struct {
	MaxFrameBytes int
}
```
- **`MaxFrameBytes` 的精确计费口径（唯一标准，方便单测精确卡边界）**：
  - `0` 表示使用 `DefaultMaxFrameBytes`（16 MiB）；`< 0` 在 `NewDecoderWithOptions` 构造时直接返回错误。
  - 同时约束两件事：
    1. **单行上限**：任意单行（含 `:` 注释行）在遇到行尾换行符（`\n` / `\r\n` / `\r`）之前的原始字节数必须 `<= MaxFrameBytes`；
    2. **单帧字段行累计上限**：同一帧内所有**非注释字段行**（不含行尾换行符、**不含 `:` 开头的注释行**）的原始字节长度 `len(line)` 总和必须 `<= MaxFrameBytes`。例如 `"event: msg\ndata: hello\n\n"` 中，`"event: msg"` 计 `10` 字节 + `"data: hello"` 计 `11` 字节 = 共计 `21` 字节；而夹在流中间或帧中间的 `: keep-alive\n` 计 `0` 帧字节。

### 4. `Decoder`（导出的拉取式流解码器）
```go
const scratchHeadroom = 3 // 预留 3 字节回退槽位，供起始 UTF-8 BOM 探测失败时无损退回已读字节

type Decoder struct {
	r             io.Reader
	maxFrameBytes int
	scratch       [scratchHeadroom + 4096]byte
	rPos          int
	wPos          int
	lineBuf       []byte
	readErr       error
	bomDone       bool
	eof           bool
	err           error
}
```
| 字段 | 类型（全部非导出） | 目的与为什么这样设计（对比直接向后切 `buf = buf[idx:]`） |
|---|---|---|
| `r` | `io.Reader` | 底层输入字节流（如 `http.Response.Body`）。`Decoder` **只读不关**，关闭所有权在上一层 `Stream.Close()`。 |
| `maxFrameBytes` | `int` | 实际生效的字节上限（`> 0`）。 |
| `scratch` + `rPos` / `wPos` | `[3 + 4096]byte` + `int` | 固定大小的读缓冲区与未消费区间 `scratch[rPos:wPos]`。每次缓冲耗尽时原地从 `scratch[3:]` 重新填满，**零堆内存抖动**；头部预留 3 字节槽位，供流开头探测非完整 BOM（如 `0xEF` 后跟普通字符和满 4096 字节块）时 \(O(1)\) 原地退回字节。 |
| `lineBuf` | `[]byte` | 仅用于拼接当前正在读取的那一行（`readLine` 开头 `d.lineBuf = d.lineBuf[:0]` 复用容量），读完一行即转为不可变 `string` 返回，**彻底杜绝切片别名覆盖 bug**。 |
| `readErr` | `error` | 处理 Go `io.Reader.Read` 同时返回 `n > 0` 与非 `EOF` 错误的边界：先让调用方消费完这 `n` 个字节，下一次 `fill()` 再上浮该错误（与标准库 `bufio.Reader` 行为一致）。 |
| `bomDone` | `bool` | 标记流起始的 UTF-8 BOM（`\xEF\xBB\xBF`）是否已检查完毕；与 `readLine` 解耦，只在首次读取流开头执行一次。 |
| `eof` | `bool` | 标记底层 `r` 已到达 `io.EOF`，供 `\r` 处于缓冲区末尾时判断是否还需要继续等待 `\n`。 |
| `err` | `error` | 锁定终止错误（`io.EOF`、`ErrFrameTooLarge` 或底层 I/O 错），确保后续重复调用 `Next()` 幂等返回同一结果。 |

---

## 第二部分：`decoder.go` 的每个函数与方法：作用、签名与逐步实现

### 函数（1）：`NewDecoder` 与 `NewDecoderWithOptions` —— 构造期校验与初始化
- **签名**：
  ```go
  func NewDecoder(r io.Reader) (*Decoder, error)
  func NewDecoderWithOptions(r io.Reader, opts Options) (*Decoder, error)
  ```
- **实现步骤**：
  1. `NewDecoder(r)` 直接返回 `NewDecoderWithOptions(r, Options{})`。
  2. `NewDecoderWithOptions(r, opts)`：
     - 若 `r == nil`：返回 `nil, errors.New("sse: reader must not be nil")`；
     - 若 `opts.MaxFrameBytes < 0`：返回 `nil, fmt.Errorf("sse: max frame bytes must be >= 0, got %d", opts.MaxFrameBytes)`；
     - `limit := opts.MaxFrameBytes`；若 `limit == 0` 则设为 `DefaultMaxFrameBytes`；
     - 返回 `&Decoder{r: r, maxFrameBytes: limit}, nil`。

### 方法（2）：`(*Decoder).fill` —— 安全填充底层读缓冲
- **签名**：`func (d *Decoder) fill() error`
- **实现步骤**：
  1. 若 `d.rPos < d.wPos`，说明还有未消费字节，直接返回 `nil`。
  2. 若 `d.readErr != nil`：取出 `err := d.readErr; d.readErr = nil`，返回 `err`。
  3. 若 `d.eof` 为 `true`：返回 `io.EOF`。
  4. 循环最多 `100` 次（防范违规实现连续返回 `0, nil` 死循环，超限返回 `io.ErrNoProgress`）：
     - 调用 `n, err := d.r.Read(d.scratch[scratchHeadroom:])`；
     - 若 `n > 0`：
       - `d.rPos = scratchHeadroom`，`d.wPos = scratchHeadroom + n`；
       - 若 `errors.Is(err, io.EOF)`，设 `d.eof = true`；否则若 `err != nil`，暂存 `d.readErr = err`；
       - 返回 `nil`。
     - 若 `err != nil`：
       - 若 `errors.Is(err, io.EOF)`，设 `d.eof = true` 并返回 `io.EOF`；
       - 否则返回 `err`。

### 方法（3）：`(*Decoder).consumeBOM` —— 在流起始处一次性剥离可选 UTF-8 BOM
- **签名**：`func (d *Decoder) consumeBOM() error`
- **实现步骤**：
  1. 若 `d.bomDone` 为 `true`，直接返回 `nil`。
  2. 准备栈数组 `var seen [3]byte`、`count := 0`，目标序列 `bom := [3]byte{0xEF, 0xBB, 0xBF}`。
  3. 当 `count < 3` 时循环：
     - 若 `d.rPos >= d.wPos`：调用 `err := d.fill()`；
       - 若 `errors.Is(err, io.EOF)`，跳出循环（流不足 3 字节即结束，不是完整 BOM）；
       - 若 `err != nil`，先把已取出的 `seen[:count]` 退回 `d.scratch[d.rPos-count : d.rPos]` 并调整 `d.rPos -= count`，再返回 `err`。
     - 若 `d.scratch[d.rPos] != bom[count]`：跳出循环（不匹配 BOM！）。
     - `seen[count] = d.scratch[d.rPos]`，`d.rPos++`，`count++`。
  4. `d.bomDone = true`；若 `count < 3` 且 `count > 0`（例如开头只有 `0xEF` 后跟其他字节或 `EOF`）：把这 `count` 个字节原样退回缓冲区头部（`d.rPos -= count; copy(d.scratch[d.rPos:d.rPos+count], seen[:count])`）。
  5. 返回 `nil`。

### 方法（4）：`(*Decoder).readLine` —— 跨分片读取单行并执行单行上限门禁
- **签名**：`func (d *Decoder) readLine() (line string, isBlank bool, err error)`
- **逐步实现**：
  1. `d.lineBuf = d.lineBuf[:0]`。
  2. 循环：
     - 若 `d.rPos >= d.wPos`：调用 `err := d.fill()`；
       - 若 `errors.Is(err, io.EOF)`：清空 `d.lineBuf = d.lineBuf[:0]`，返回 `"", false, io.EOF`（注意：即使 `d.lineBuf` 里有未换行的残留字节，因为没有行结束符更没有空行帧边界，按规范属于未完成尾帧，直接丢弃并返回 `io.EOF`）；
       - 若 `err != nil`：返回 `"", false, err`。
     - 取当前可读切片 `chunk := d.scratch[d.rPos:d.wPos]`，查找换行 `idx := bytes.IndexAny(chunk, "\r\n")`：
       - **未找到换行（`idx == -1`）**：
         - 若 `len(d.lineBuf)+len(chunk) > d.maxFrameBytes`：返回 `"", false, fmt.Errorf("%w: single line exceeds %d bytes", ErrFrameTooLarge, d.maxFrameBytes)`；
         - `d.lineBuf = append(d.lineBuf, chunk...)`，`d.rPos = d.wPos`，`continue` 继续读下一块。
       - **找到换行（`idx >= 0`）**：
         - `delim := chunk[idx]`；
         - 若 `len(d.lineBuf)+idx > d.maxFrameBytes`：返回 `"", false, fmt.Errorf("%w: single line exceeds %d bytes", ErrFrameTooLarge, d.maxFrameBytes)`；
         - `d.lineBuf = append(d.lineBuf, chunk[:idx]...)`，`d.rPos += idx + 1`；
         - **若 `delim == '\r'`（跨包 `\r\n` 识别关键点）**：
           - 若 `d.rPos >= d.wPos`：调用 `fillErr := d.fill()`；若 `fillErr != nil && !errors.Is(fillErr, io.EOF)`，返回 `"", false, fillErr`；
           - 若 `d.rPos < d.wPos && d.scratch[d.rPos] == '\n'`：`d.rPos++`（吞掉紧跟的 `\n`）；
         - 若 `len(d.lineBuf) == 0`：返回 `"", true, nil`（空行帧边界，零内存分配）；
         - 返回 `string(d.lineBuf), false, nil`。

### 函数（5）：`parseField` —— 拆解单行字段名与值（零额外拷贝）
- **签名**：`func parseField(line string) (field string, value string)`
- **实现步骤**：
  1. `idx := strings.IndexByte(line, ':')`；若 `idx == -1`，返回 `line, ""`。
  2. `rawVal := line[idx+1:]`；若 `len(rawVal) > 0 && rawVal[0] == ' '`（仅剥离紧随冒号的**第一个** ASCII 空格 `0x20`），令 `rawVal = rawVal[1:]`。
  3. 返回 `line[:idx], rawVal`。

### 方法（6）：`(*Decoder).Next` —— 组装并返回下一个完整 `Frame`
- **签名**：`func (d *Decoder) Next() (Frame, error)`
- **逐步实现**：
  1. 若 `d == nil || d.r == nil`：返回 `Frame{}, errors.New("sse: decoder is not initialized")`。
  2. 若 `d.err != nil`：直接返回 `Frame{}, d.err`。
  3. 若 `!d.bomDone`：若 `err := d.consumeBOM(); err != nil`，锁定 `d.err = err` 并返回 `Frame{}, err`。
  4. 声明帧局部状态：`var eventName, eventID string`、`var dataBuf strings.Builder`、`hasData := false`、`frameBytes := 0`。
  5. 循环调用 `line, isBlank, err := d.readLine()`：
     - 若 `err != nil`：锁定 `d.err = err` 并返回 `Frame{}, err`（即使 `hasData == true`，因未收到空行帧结束符，按 WHATWG 规范丢弃半截帧并返回该错误 / `io.EOF`）。
     - 若 `isBlank`：
       - 若 `!hasData`（连续空行、纯注释块、或按 WHATWG Section 9.2.6 无 `data:` 行的块）：重置 `eventName = ""`、`eventID = ""`、`frameBytes = 0`，`continue`；
       - 若 `hasData`：返回 `Frame{Event: eventName, Data: dataBuf.String(), ID: eventID}, nil`。
     - 若 `line[0] == ':'`（注释行）：`continue`（**不计入 `frameBytes`！**）。
     - 累加非注释字段行字节：`frameBytes += len(line)`；若 `frameBytes > d.maxFrameBytes`，设 `d.err = fmt.Errorf("%w: frame exceeds %d bytes", ErrFrameTooLarge, d.maxFrameBytes)` 并返回 `Frame{}, d.err`。
     - 调用 `field, value := parseField(line)`：
       - `case "event"`: `eventName = value`
       - `case "data"`: 若 `hasData` 先 `dataBuf.WriteByte('\n')`；再 `dataBuf.WriteString(value)`；设 `hasData = true`
       - `case "id"`: 若 `!strings.ContainsRune(value, '\x00')`，设 `eventID = value`
       - `default`: 忽略其他字段（如 `"retry"`）。

---

## 三个典型输入与期望输出对照

### 样例 A：连续无空行心跳注释、多行 `data:` 与内部空白保留
- **原始字节流**（设 `MaxFrameBytes = 40`）：
  ```text
  : keep-alive-1
  : keep-alive-2
  : keep-alive-3
  id: msg_1
  event: delta
  data:   hi  
  data: world

  ```
- **执行过程与输出**：
  - 前 3 行 `: keep-alive-*` 虽然总长 45 字节 `> 40`，但单行均只有 14 字节 `<= 40` 且属于注释行不计入 `frameBytes`，全部安全忽略；
  - 字段行累计字节 = `len("id: msg_1")` (`9`) + `len("event: delta")` (`12`) + `len("data:   hi  ")` (`12`) + `len("data: world")` (`11`) = `44 > 40` 时报 `ErrFrameTooLarge`；若 `MaxFrameBytes = 44`，则恰好成功返回 `Frame{Event: "delta", Data: "  hi  \nworld", ID: "msg_1"}`！

### 样例 B：OpenAI `[DONE]` 与断流未完成尾帧
- **原始字节流**：`"data: {\"v\":1}\r\n\r\ndata: [DONE]\r\n\r\ndata: {\"truncated\":"`（末尾无空行即 `EOF`）
- **连续调 `Next()`**：第 1 次得 `Frame{Data: `{"v":1}`}`；第 2 次得 `Frame{Data: "[DONE]"}`；第 3 次得 `Frame{}, io.EOF`（末尾残片不派发）。

### 样例 C：超过 64 KiB 的大工具参数帧
- 256 KiB 的单行 `data: {"content":"..."}` 在默认 `NewDecoder`（16 MiB）下完整无损读出；在 `Options{MaxFrameBytes: 1024}` 下立即返回 `errors.Is(err, sse.ErrFrameTooLarge) == true`。

---

## 怎样分两步完成

| 顺序 | 本步只做的事情 | 自检要点 |
|---|---|---|
| 1 | 写出结构体、`NewDecoder*`、`fill`、`consumeBOM` 与 `readLine` | 逐 1 字节读取 UTF-8 BOM 和 `\r\n` 均不拆错；单行超限立即报 `ErrFrameTooLarge` |
| 2 | 写出 `parseField` 与 `(*Decoder).Next` | 连续无空行的 `: comment\n` 不累加 `frameBytes`；一次读完与逐 1~3 字节读取得到的 `[]Frame` 完全一致 |

## 验收场景

1. **任意分片一致性**：包含 UTF-8 BOM、中文多字节字符、多帧、多行 `data`、注释与混合换行（`\n` / `\r\n` / `\r`）的同一份输入，整块读取、每次 1 字节读取、每次 3 字节读取得到的 `[]Frame` 完全一致。
2. **完整行语法与文本保真**：正确处理 `:` 注释行、连续空行、无冒号字段行（`data\n\n` → `Data: ""`）、`data:` 无空格 / 单空格 / 多空格前导空白保留、尾部空白保留、多行 `event:` 后者覆盖、含 `\x00` 的 `id` 忽略、以及无 `data:` 的块（如 `event: ping\n\n`）不派发。
3. **大帧读取、精确上限与心跳免计**：256 KiB 大事件在默认配置下完整读出；单行超限或同帧字段行总字节超限明确返回 `ErrFrameTooLarge`；连续成千上万行不带空行的 `: keep-alive\n` 注释永不累加触发 `ErrFrameTooLarge`；非法构造参数（`nil` reader 或负 `MaxFrameBytes`）在构造期直接报错。
4. **EOF、未完成尾帧与粘滞错误**：正常结束返回 `io.EOF`；末尾无空行分隔的半截帧在 `EOF` 时丢弃不派发；底层 `io.Reader` 报错（含同次返回 `n > 0` 与错误）准确传播且后续 `Next()` 幂等返回同一错误。

## 与后续任务的分工

| 任务 | 后续负责什么 |
|---|---|
| T11 | 在 `ai/chat/event.go` 与 `stream.go` 定义统一的流事件字段（`Kind`、`TextDelta`、`Usage` 等）与消费约定 |
| T12 | 在 `ai/api/openaichat/stream.go` 使用本卡 `sse.Decoder` 逐帧读取 OpenAI SSE，解析 JSON、识别 `[DONE]` 与 `finish_reason`、合并增量文本与 `Usage` 快照 |

## 理解核对（完成后审阅时交流）

1. 为什么连续不带空行的 `: keep-alive\n` 注释不能计入 `frameBytes`，但注释行本身在 `readLine` 里仍然要受单行 `maxFrameBytes` 限制？
2. 当某次 `Read()` 读到的缓冲区最后一个字节恰好是 `\r`（且还没到 `EOF`）时，为什么 `readLine` 必须再调一次 `fill()` 预看下一字节？
3. 为什么 `readLine` 返回不可变 `string` 配合 `scratch` 游标，比返回 `d.buf[:idx]` 切片更安全？
4. 遇到 `event: ping\n\n`（没有 `data:` 行）与 `data:\n\n`（有 `data:` 行但内容为空）时，`Next()` 行为有何不同？依据是什么？

完成标准是 `ai/internal/sse/decoder.go` 通过上述全部验收场景。理解问题保留为学习核对，不预先标记掌握。

## 本次实现与验收记录（2026-12-06）

- **代码提交**：`sion-core` 提交并推送为 `f16eb59`（`feat(sse): 实现协议无关的拉取式 SSE 字节帧解码器（T10）`）。
- **涉及文件**：`ai/internal/sse/decoder.go`。
- **验证证据**：
  1. 使用外部测试包 `package sse_test` 运行 `go test -v -race -coverprofile=... ./ai/internal/sse`，全部 7 个函数与方法（`NewDecoder`、`NewDecoderWithOptions`、`fill`、`consumeBOM`、`readLine`、`parseField`、`Next`）语句覆盖率均达 **100.0%**。
  2. 验证包含起始 UTF-8 BOM、`:` 注释、三种换行（`\n` / `\r\n` / 独立 `\r`）、中文与 Emoji 多字节字符、多行 `data`、无冒号字段行、含 NUL 的 `id` 忽略、无 `data` 块跳过及 `[DONE]` 帧的复合字节流，在整块读取与步长 `1/2/3/5/7/13/64/4096/4097` 字节分片读取下产出完全一致的 `[]sse.Frame`。
  3. 验证 2 字节非完整 BOM 前缀后接满 4096 字节数据块的原地无损退回、5000 行连续无空行 `: keep-alive\n` 心跳不消耗 `MaxFrameBytes`、256 KiB 大工具参数帧完整读取、单行/单帧精确字节上限报错与粘滞保持，以及末尾无空行残帧丢弃且不主动关闭底层 `io.ReadCloser`。
  4. 按约定移除临时单测 `ai/internal/sse/decoder_test.go` 后，复跑 `gofmt -l ai && go vet ./... && go test ./...` 全部通过。
- **尚未完成的边界**：本卡不解析 JSON、不解释具体协议终止标记（如 `[DONE]`）；理解核对问题保留待完成。下一项开发任务为 **[T11：约定调用方如何消费、结束和关闭对话流](T11-chat-stream-contract.md)**。
