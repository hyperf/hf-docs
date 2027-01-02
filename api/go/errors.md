# 错误处理与跨协议传播

[API 索引](README.md) · [开发手册](../../README.md)

核心包：[`errors`](#errors)

协议适配：[`errors/http`](#errorshttp) · [`errors/grpc`](#errorsgrpc) · [`errors/rpc`](#errorsrpc)

## 设计理念与边界

微服务里最常见的错误痛点有四类：只靠字符串拼接导致下游无法按错误语义分支；每层 `Wrap` 重复抓取调用栈拖慢热路径；下游服务的 4xx 或内部 SQL 细节直接透传给外部客户端造成信息泄露；同一份错误要在 HTTP、gRPC、JSON-RPC、熔断器和 `slog` 日志之间反复手工翻译。

HF 的错误处理包组按以下原则设计：

- **标准库超集与零迁移成本**：`github.com/hyperf/hf/errors` 完整导出了 Go 1.26 标准库 `errors` 的全部符号（`New`、`Is`、`As`、`AsType`、`Unwrap`、`Join`、`ErrUnsupported`），直接替换导入即可使用。`errors`、`errors/http` 与 `errors/rpc` 零第三方依赖，随离线运行时打包；`errors/grpc` 依赖 `grpc-go` 和 `protobuf`，属于完整模块可选包。
- **按需抓栈**　`errors.New` 沿用标准库实现。`Define` 声明的哨兵不抓栈，本地服务端故障哨兵首次附加缺少堆栈的非空原因时才抓栈。`Code.New`、`Code.Wrap` 等构造器仅为服务端故障自动抓栈。`Errorf`、`Wrap`、`Wrapf`、`WithStack` 也会补齐缺失的栈。`FromPanic` 始终记录恢复现场，`StackFrames` 可展开内联帧。
- **统一错码和写时复制**　`Code` 的零值是 `Unknown`。包级哨兵可并发派生，内置详情按值保存。业务自定义的指针、切片或映射仍由调用者管理，添加后请勿并发修改。
- **Fail-Closed 远端错误脱敏**：所有客户端解码函数（`http.FromResponse`、`http.FromProblem`、`grpc.FromStatus`、`grpc.FromError`、`rpc.FromError`）产出的 `*errors.Error` 都带有远端标记（`IsRemote(err) == true`）。当本服务把未显式放行的远端错误写回调用方时，按 fail-closed 脱敏并清除 Reason、Domain、Metadata、FieldViolation、RetryInfo 与自定义详情：
  - 下游错码为 `Unavailable`、`DeadlineExceeded` 或 `ResourceExhausted` 时，脱敏为 **`Unavailable`**（HTTP 503 / gRPC `Unavailable` / RPC `-32011`，消息 `"upstream service unavailable"`）；
  - 其余远端错码统一脱敏为 **`Internal`**（HTTP 500 / gRPC `Internal` / RPC `-32603`，消息 `"upstream request failed"`）。
  - 确需跨跳透传时，由业务层显式调用 `errors.Expose(err)` 或开启对应协议包的 `WithRemotePassthrough()`。
- **多错误树与 panic**　`CodeOf`、协议输出与结构化日志对多分支错误优先选取不可重试的服务端故障，其次是 `Unavailable`，最后是客户端拒绝。`FromPanic` 恢复的异常即使被 `NotFound.Wrap` 或 `WithCause` 包裹，也按 `Internal` 处理并隐藏外层业务字段。可沿原始错误链排查原因。用 `WithCause` 换回普通原因后，派生值恢复业务分类。
- **空错误**　`Code.Wrap`、`Code.Wrapf` 和 `rpcerr.ToError` 接收 `nil` 或带类型的空 `*errors.Error`、`*errors.PanicError` 时都返回空 `error`。要读取 RPC 字段，请先对 `rpcerr.ToRPCError` 返回的指针判空。
- **原生 `slog` 与 `hf/logger` 脱敏日志**：`*Error`、`*PanicError`、`Wrap`/`WithMessage` 与 `Expose` 均实现 `slog.LogValuer`，传入 `slog` 或 `hf/logger` 直接输出结构化分组；经标准库 `fmt.Errorf("%w", err)` 或 `errors.Join` 包装时，使用 `errors.LogAttr(err)` 保留结构化字段与脱敏。

各协议的载荷限制与使用边界：

| 包 | 随附离线运行时 | 出站消息上限 | 出站详情/载荷上限 | 入站读取上限 |
| --- | --- | --- | --- | --- |
| `errors` | 是（严格仅标准库） | 无 | 无 | — |
| `errors/http` | 是（0 第三方依赖） | 计入正文 | `Write` 和 `ExceptionHandler` 输出的 JSON 最多 64 KiB | 处理前 64 KiB，额外探读 1 字节判断超限 |
| `errors/grpc` | 否（需完整模块） | 默认 512 字节（`WithMaxMessageBytes` 可调） | 默认 4096 字节（`WithMaxDetailBytes` 可调） | 由 gRPC 消息上限控制 |
| `errors/rpc` | 是（0 第三方依赖） | 固定 1024 字节 | 默认 8192 字节（`WithMaxDataBytes` 可调） | 由 RPC 帧上限控制 |

- `WithDetail` 会自动将 `*FieldViolation`、`*RetryInfo`、`*RawDetail` 指针规范化为值类型，跳过 `nil` 与 typed-nil 指针，并对 `RawDetail.Value` 在写入和读取时做防御性克隆。
- 自定义详情结构可在进程内通过 `Detail[T]` / `Details[T]` / `AsDetail` 提取；跨网络传输仅编码内置 AIP-193 详情及（在 gRPC 中）经 `grpc.WithProtoDetail` 封装的 protobuf 消息。

---

## errors

`github.com/hyperf/hf/errors` · [源码](https://github.com/hyperf/hf/tree/main/errors)

核心包严格只依赖 Go 标准库，包含于随附运行时。

### 1. 标准库兼容接口

~~~text
var ErrUnsupported error

func As(err error, target any) bool
func AsType[E error](err error) (E, bool)
func Is(err error, target error) bool
func Join(errs ...error) error
func New(text string) error
func Unwrap(err error) error
~~~

| 符号 | 语义与使用说明 |
| --- | --- |
| `ErrUnsupported` | 透传标准库 `errors.ErrUnsupported`，表示不支持的操作，用 `errors.Is(err, errors.ErrUnsupported)` 匹配。 |
| `New(text)` | 直接透传标准库 `errors.New`，每次调用返回独立实例，不抓栈、零额外分配。 |
| `Is(err, target)` | 沿 `Unwrap()` / `Unwrap() []error` 树匹配目标错误；遇到 `*Error` 时调用其 `(*Error).Is`，遇到 `Opaque` 时阻断匹配。 |
| `As(err, target)` | 非泛型提取错误树中首个可赋值给 `*target` 的节点；`target` 非合法指针时会 panic（日常优先用 `AsType[E]` 或 `AsError`）。 |
| `AsType[E](err)` | Go 1.26 泛型版 `As`，类型安全且无需预先声明目标变量。 |
| `Unwrap(err)` | 解包单层 `Unwrap() error`；对 `Join`（`Unwrap() []error`）节点返回 `nil`。 |
| `Join(errs...)` | 聚合多个非 `nil` 错误，全为 `nil` 时返回 `nil`。`defer` 清理收口推荐使用零分配快路径的 `JoinInto`。 |

示例（对应 `errors/example_test.go` 的 `ExampleNew`）：

~~~go
base := errors.New("connection closed")
wrapped := errors.Errorf("query users: %w", base)
joined := errors.Join(wrapped, errors.ErrUnsupported)

fmt.Println("Is base:", errors.Is(joined, base))                      // true
fmt.Println("Is ErrUnsupported:", errors.Is(joined, errors.ErrUnsupported)) // true
fmt.Println("Unwrap wrapped != nil:", errors.Unwrap(wrapped) != nil)  // true

var ae *errors.Error
err := errors.NotFound.New("USER_MISSING", "user not found")
fmt.Println("As:", errors.As(err, &ae), ae.Code()) // true NOT_FOUND
if typed, ok := errors.AsType[*errors.Error](err); ok {
	fmt.Println("AsType:", typed.Reason()) // USER_MISSING
}
~~~

### 2. 调用栈包装与格式化

~~~text
func Cause(err error) error
func Errorf(format string, args ...any) error
func StackFrames(err error) iter.Seq[Frame]
func WithMessage(err error, msg string) error
func WithMessagef(err error, format string, args ...any) error
func WithStack(err error) error
func Wrap(err error, msg string) error
func Wrapf(err error, format string, args ...any) error

type Frame struct
    field Frame.File string
    field Frame.Function string
    field Frame.Line int
~~~

| 符号 | 语义与边界 |
| --- | --- |
| `Errorf(format, args...)` | 支持单个或多个 `%w`，在调用点捕获一次去重堆栈，并保留 `slog.LogValuer`（区别于标准库 `fmt.Errorf` 会遮蔽 `LogValuer`）。 |
| `Wrap(err, msg)` / `Wrapf(err, format, args...)` | 为 `err` 附加说明文字并仅在尚无堆栈时抓一次栈；`err` 为 `nil` 或 typed-nil `*Error`/`*PanicError` 时返回 `nil`（`Wrapf` 跳过格式化）。 |
| `WithStack(err)` | 仅在错误树尚未携带堆栈时抓一次栈；若 `err` 已有栈且实现 `fmt.Formatter`，直接零分配返回原 `err`。 |
| `WithMessage(err, msg)` / `WithMessagef(err, format, args...)` | 仅附加说明文字，不抓栈；`err` 为 `nil` 返回 `nil`，`msg == ""` 原样返回 `err`。 |
| `Cause(err)` | 沿单父链 `Unwrap()` / `Cause()` 提取最内层根因（最多 256 层防环），遇到多分支 `Unwrap() []error` 节点时立即停止并返回该节点。 |
| `StackFrames(err)` / `Frame` | 返回惰性 `iter.Seq[Frame]`，提取错误树中首个堆栈并展开内联帧（最多 32 帧），每帧包含 `Function`（完整函数名）、`File`（源码路径）与 `Line`（行号）。 |

格式化动词（`*Error`、`*PanicError`、`Wrap`/`WithMessage`/`Expose` 包装器统一支持）：

- `%v` / `%s`：单行文本；`%q`：带引号文本；`%x` / `%X`：十六进制文本；`%p`：指针地址；均完整支持宽度、精度与左对齐（如 `%20s`、`%.5v`、`%-30v`）。
- `%+v` 保留多 `%w` 的外层文字。要打印 `errors.Join` 的各分支堆栈，先用 `errors.WithStack(joined)` 或 `errors.Wrap(joined, msg)` 包装。直接格式化 `Join` 结果沿用标准库行为。
- `%#v`（含 `%+#v`）：输出真实 Go 结构体类型名与字段。

示例（对应 `errors/example_test.go` 的 `ExampleWrap`）：

~~~go
root := errors.New("dial tcp: connection refused")
stacked := errors.WithStack(root)
repoErr := errors.Wrap(stacked, "load user")
svcErr := errors.Wrapf(repoErr, "profile %d", 42)
msg1 := errors.WithMessage(svcErr, "service")
msg2 := errors.WithMessagef(msg1, "req %s", "r1")

fmt.Println("text:", msg2)
// text: req r1: service: profile 42: load user: dial tcp: connection refused
fmt.Println("cause:", errors.Cause(msg2))
// cause: dial tcp: connection refused
for f := range errors.StackFrames(msg2) {
	fmt.Printf("%s (%s:%d)\n", f.Function, f.File, f.Line)
	break
}
~~~

### 3. AIP-193 错码体系（17 个常量与方法）

~~~text
type Code uint8
    const Unknown Code = 0
    const Canceled Code = 1
    const InvalidArgument Code = 2
    const DeadlineExceeded Code = 3
    const NotFound Code = 4
    const AlreadyExists Code = 5
    const PermissionDenied Code = 6
    const ResourceExhausted Code = 7
    const FailedPrecondition Code = 8
    const Aborted Code = 9
    const OutOfRange Code = 10
    const Unimplemented Code = 11
    const Internal Code = 12
    const Unavailable Code = 13
    const DataLoss Code = 14
    const Unauthenticated Code = 15
    const OK Code = 16

    func (Code).Errorf(reason string, format string, args ...any) *Error
    func (Code).Is(err error) bool
    func (Code).IsServerFault() bool
    func (Code).New(reason string, message string) *Error
    func (Code).String() string
    func (Code).Wrap(cause error, reason string, message string) error
    func (Code).Wrapf(cause error, reason string, format string, args ...any) error
~~~

全部 17 个 `Code` 语义、服务端故障归类与默认抓栈行为：

| `Code` | 数值 | `IsServerFault()` | 默认抓栈 | 本地 `CircuitNeutral()` | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| `Unknown` | 0 | **是** | 是 | 否 | 零值与未分类的普通 Go 错误 |
| `Canceled` | 1 | 否 | 否 | 是 | 调用方主动取消（`context.Canceled`） |
| `InvalidArgument` | 2 | 否 | 否 | 是 | 参数格式/内容本身非法（不管系统状态如何都非法） |
| `DeadlineExceeded` | 3 | **是** | 是 | 否 | 超时（`context.DeadlineExceeded`），**不自动重试** |
| `NotFound` | 4 | 否 | 否 | 是 | 请求的目标资源不存在 |
| `AlreadyExists` | 5 | 否 | 否 | 是 | 创建的资源已存在（唯一键冲突） |
| `PermissionDenied` | 6 | 否 | 否 | 是 | 已认证但无操作权限 |
| `ResourceExhausted` | 7 | 否 | 否 | 是 | 限流、配额耗尽或并发槽位满（远端跨跳脱敏为 `Unavailable`） |
| `FailedPrecondition` | 8 | 否 | 否 | 是 | 系统当前状态拒绝执行（如库存不足、订单已关闭；HTTP 映射为 400） |
| `Aborted` | 9 | 否 | 否 | 是 | 乐观锁/事务并发冲突，适合由上层整笔重试 |
| `OutOfRange` | 10 | 否 | 否 | 是 | 数值越界（如分页偏移超出范围） |
| `Unimplemented` | 11 | **是** | 是 | 否 | 接口未实现（HTTP 501），计入依赖故障，不自动重试 |
| `Internal` | 12 | **是** | 是 | 否 | 服务端内部 bug、不变式破坏、已恢复的 panic |
| `Unavailable` | 13 | **是** | 是 | 否 | 服务暂时不可用、节点摘流（瞬时故障，幂等可重试） |
| `DataLoss` | 14 | **是** | 是 | 否 | 不可恢复的数据损坏或丢失 |
| `Unauthenticated` | 15 | 否 | 否 | 是 | 缺少凭证或凭证无效/过期 |
| `OK` | 16 | 否 | — | 否 | 仅由 `CodeOf(nil)` 与 `((*Error)(nil)).Code()` 返回；用来构造 `*Error` 时会被规范化为 `Unknown` |

方法说明：

- `Code.String()`：返回大写 AIP-193 名称，越界值返回 `"UNKNOWN"`。
- `Code.IsServerFault()` 对 `Internal`、`Unknown`、`DataLoss`、`Unimplemented`、`Unavailable`、`DeadlineExceeded` 及越界值返回 `true`。
- `Code.New(reason, message)` / `Code.Errorf(reason, format, args...)`：构造 `*Error`（`Code.Errorf` 仅格式化公开消息，**不解析 `%w`**，包装内部错误请用 `Code.Wrap`/`Code.Wrapf`）。
- `Code.Wrap(cause, reason, message)` / `Code.Wrapf(cause, reason, format, args...)`：把内部 `cause` 包进 `*Error`；当 `cause` 为 `nil` 或 typed-nil `*Error`/`*PanicError` 时返回无类型 `nil`。
- `Code.Is(err)`：等价于 `CodeOf(err) == c`，按错码分支的首选写法。

示例（对应 `errors/example_test.go` 的 `ExampleCode_Wrap`）：

~~~go
// cause == nil 时返回无类型 nil
fmt.Println("wrap nil:", errors.Internal.Wrap(nil, "DB_ERR", "db error") == nil) // true
fmt.Println("wrapf nil:", errors.Internal.Wrapf(nil, "DB_ERR", "id %d", 1) == nil) // true

// Code.Errorf 格式化公开消息
e1 := errors.OutOfRange.Errorf("PAGE_TOO_LARGE", "page %d exceeds max %d", 99, 50)
fmt.Println("errorf:", e1.Code(), e1.Message()) // OUT_OF_RANGE page 99 exceeds max 50

// Code.Wrapf 保留内部 cause，对外仅暴露公开消息
raw := errors.New("tcp timeout")
e2 := errors.Unavailable.Wrapf(raw, "DB_UNAVAILABLE", "shard %d unavailable", 3)
fmt.Println("matches raw:", errors.Is(e2, raw), "code:", errors.CodeOf(e2)) // true UNAVAILABLE
~~~

### 4. 结构化错误 `*Error`、哨兵定义与跨跳控制

~~~text
func AsError(err error) (*Error, bool)
func CodeOf(err error) Code
func Define(code Code, reason string, message string) *Error
func Expose(err error) error
func IsRemote(err error) bool
func LogAttr(err error) log/slog.Attr

type Error struct
    func (*Error).CircuitNeutral() bool
    func (*Error).CloneMetadata() map[string]string
    func (*Error).Code() Code
    func (*Error).Details() iter.Seq[any]
    func (*Error).Domain() string
    func (*Error).Error() string
    func (*Error).Format(s fmt.State, verb rune)
    func (*Error).Is(target error) bool
    func (*Error).IsRemote() bool
    func (*Error).LogValue() log/slog.Value
    func (*Error).Message() string
    func (*Error).Meta(key string) (string, bool)
    func (*Error).Metadata() iter.Seq2[string, string]
    func (*Error).Reason() string
    func (*Error).Unwrap() error
    func (*Error).WithCause(cause error) *Error
    func (*Error).WithDetail(details ...any) *Error
    func (*Error).WithDomain(domain string) *Error
    func (*Error).WithMessage(msg string) *Error
    func (*Error).WithMessagef(format string, args ...any) *Error
    func (*Error).WithMeta(key string, val string) *Error
    func (*Error).WithMetadata(kv map[string]string) *Error
    func (*Error).WithRemote() *Error
    func (*Error).WithStack() *Error
~~~

核心语义与容易踩坑的点：

- **`Define(code, reason, message)`**：声明包级哨兵（永不抓栈，即使是 5xx）。请务必给哨兵填写非空 `reason`；若 `reason == ""`，派生的克隆体无法通过 `errors.Is` 匹配。
- **`(*Error).Is(target)`**：
  - 同一指针（`e == target`）直接返回 `true`；
  - 不同指针时，若 `target.Reason() == ""` **一律返回 `false`**（不会退化为仅按 `Code` 匹配；只按错码匹配请用 `errors.NotFound.Is(err)`）；
  - 当 `target.Reason() != ""` 时，要求 `Code` 与 `Reason` 均相同，且若 `target.Domain() != ""` 则 `Domain` 也必须相同。
- **读方法（全部对 `nil` 接收者安全）**：
  - `Code()`（`nil` 返回 `OK`）、`Reason()`、`Domain()`、`Message()`、`Unwrap()`（返回内部 `cause`）、`Error()`（格式 `CODE (domain/reason): message: cause`，`nil` 返回 `"<nil>"`）；
  - `Meta(key)` 查单个键；`Metadata()` 按键字典序输出 `iter.Seq2[string, string]`；`CloneMetadata()` 返回可安全修改的 map 副本（空时返回 `nil`）；`Details()` 按序输出当前节点挂载的详情（自动克隆 `RawDetail.Value`）；
  - `CircuitNeutral()` 仅对本地、非空、非服务端故障的拒绝返回 `true`。远端业务响应说明依赖已应答，可清除连续失败并恢复半开探测。
  - **`(*Error).IsRemote()` 与 `errors.IsRemote(err)` 的区别**：方法 `e.IsRemote()` 只看当前单个 `*Error` 节点的标志位；而包级函数 `errors.IsRemote(err)` 会做有界 DFS 并识别 `Expose`（耗尽预算 fail-closed 返回 `true`，遇到 `*PanicError` 返回 `false`）。业务判断与出站编码一律用 `errors.IsRemote(err)`。
- **写时复制（COW）派生方法**（全部不修改原接收者，在 `nil` 上调用则从 `Unknown` 起步）：
  - `WithCause(cause)`：附加内部原因（`nil` 或 typed-nil 会被归为 `nil`；本地 5xx `Define` 哨兵首次绑定非空 `cause` 时惰性抓栈）；
  - `WithMessage(msg)` / `WithMessagef(format, args...)`：替换对外公开消息；
  - `WithDomain(domain)`：设置业务域（参与 `Is` 匹配）；
  - `WithMeta(k, v)` / `WithMetadata(kv)`：设置/合并**可对外透传**的元数据（**切勿把密码、Token、DSN 放进客户端可见响应的元数据**；若日志需记录敏感键，请按[日志脱敏](#6-结构化日志与字段脱敏)处理）；
  - `WithDetail(details...)`：追加非空详情，自动把 `*FieldViolation`/`*RetryInfo`/`*RawDetail` 转为值类型；
  - `WithStack()`：为 4xx 等默认不抓栈的错误显式补抓一次栈（已有栈时原样返回 `e`）；
  - `WithRemote()`：标记远端来源（协议解码器专用）。
- **`AsError(err)` / `CodeOf(err)` / `Expose(err)`**：
  - `AsError(err)`：提取错误树中首个非 `nil` `*Error`（自动跳过 typed-nil）；
  - `CodeOf(err)`：`nil`/typed-nil → `OK`，`*PanicError` → `Internal`，`context.Canceled`/`DeadlineExceeded` 自动映射，普通错误 → `Unknown`，`Join` 树按 fail-closed 归约；
  - `Expose(err)`：清除远端标记以便网关/BFF 显式透传受信任下游错误（重复调用幂等，不重复包装）。

示例（对应 `errors/example_test.go` 的 `ExampleCode_New`、`ExampleDefine`、`ExampleExpose`）：

~~~go
// 1. 构造、COW 派生与元数据读取
err := errors.NotFound.New("ORDER_NOT_FOUND", "order not found").
	WithDomain("orders.hf").
	WithMeta("order_id", "ord_42").
	WithMetadata(map[string]string{"region": "cn-sz"}).
	WithMessage("order #42 not found").
	WithStack()

fmt.Println("is NotFound:", errors.NotFound.Is(err)) // true
if ae, ok := errors.AsError(err); ok {
	fmt.Println(ae.Code(), ae.Reason(), ae.Domain(), ae.Message())
	if id, ok := ae.Meta("order_id"); ok {
		fmt.Println("order_id:", id)
	}
	fmt.Println("cloned keys:", len(ae.CloneMetadata()))
	for k, v := range ae.Metadata() {
		fmt.Printf("meta %s=%s\n", k, v)
	}
}

// 2. 包级哨兵定义与并发安全派生
var ErrInsufficientStock = errors.Define(
	errors.FailedPrecondition, "INSUFFICIENT_STOCK", "insufficient stock",
).WithDomain("inventory.hf")

dbErr := errors.New("row lock conflict")
derived := ErrInsufficientStock.
	WithCause(dbErr).
	WithMessagef("sku %s out of stock", "A1").
	WithMeta("sku", "A1")
fmt.Println("matches sentinel:", errors.Is(derived, ErrInsufficientStock)) // true
fmt.Println("unwrap == dbErr:", derived.Unwrap() == dbErr)                 // true

// 3. 远端标记与 Expose 放行
downstream := errors.InvalidArgument.New("CARD_DECLINED", "card declined").WithRemote()
fmt.Println("remote:", errors.IsRemote(downstream), "circuitNeutral:", downstream.CircuitNeutral()) // true false
forwarded := errors.Expose(downstream)
fmt.Println("after expose remote:", errors.IsRemote(forwarded)) // false
~~~

### 5. 详情类型、错误树遍历、`Opaque` 与 `PanicError`

~~~text
func AsDetail(err error, dst any) bool
func Detail[T any](err error) (T, bool)
func Details[T any](err error) iter.Seq[T]

func Each(err error) iter.Seq[error]
func EachType[E error](err error) iter.Seq[E]
func FromPanic(v any) error
func IsType[E error](err error) bool
func JoinInto(dst *error, errs ...error)
func Opaque(err error) error

type FieldViolation struct
    field FieldViolation.Description string json:"description,omitempty"
    field FieldViolation.Field string json:"field,omitempty"
    field FieldViolation.Reason string json:"reason,omitempty"

type RetryInfo struct
    field RetryInfo.RetryDelay time.Duration

type RawDetail struct
    field RawDetail.TypeURL string
    field RawDetail.Value []byte

type PanicError struct
    field PanicError.Value any
    func (*PanicError).Error() string
    func (*PanicError).Format(s fmt.State, verb rune)
    func (*PanicError).LogValue() log/slog.Value
    func (*PanicError).Unwrap() error
~~~

| 符号 | 语义与边界 |
| --- | --- |
| `Detail[T](err)` / `Details[T](err)` | 泛型提取首个 / 遍历全部类型为 `T` 的附加详情（跨错误树所有 `*Error` 节点）。 |
| `AsDetail(err, dst)` | 非泛型版 `Detail`，支持将具体详情赋值给接口目标 `*dst`；`dst` 为 `nil` 或非指针时安全返回 `false`（不会像 `errors.As` 那样 panic）。 |
| `FieldViolation` | 字段校验错误（`Field` 字段路径、`Reason` 机器可读规则名、`Description` 人类可读说明）。 |
| `RetryInfo` | 重试等待提示（`RetryDelay <= 0` 在跨协议编码时会被忽略）。 |
| `RawDetail` | 不透明二进制详情（`TypeURL` + `Value`），用于承载自定义 protobuf `Any` 等扩展负载。 |
| `Each(err)` / `EachType[E](err)` / `IsType[E](err)` | 有界防环前序遍历错误树（深度上限 256、节点上限 4096）；`EachType[E]` 遍历所有匹配 `E` 的节点；`IsType[E]` 为 `_, ok := AsType[E](err)` 的简写。 |
| `JoinInto(dst, errs...)` | 专为 `defer` 清理收口设计：0/1 个非空错误时零分配；**注意 `dst == nil` 会 panic**。 |
| `Opaque(err)` | 用 `New(err.Error())` 剥离类型、解包链和堆栈，对外阻断 `errors.Is`/`As` 探测（`nil` 返回 `nil`）。 |
| `FromPanic(v)` / `PanicError` | 把 `recover()` 返回值包装为 `*PanicError`（`v == nil` 返回 `nil`），始终捕获 recover 堆栈；`Value` 保存原值，`Unwrap()` 若原值实现 `error` 则返回它供内部排查，但 `CodeOf`/`LogValue`/协议编码永远将其归类为 `Internal`。 |

示例（对应 `errors/example_test.go` 的 `ExampleDetail` 与 `ExampleJoinInto`）：

~~~go
// 1. 详情写入、泛型/非泛型读取
err := errors.InvalidArgument.New("VALIDATION_FAILED", "invalid request").
	WithDetail(
		errors.FieldViolation{Field: "email", Reason: "FORMAT", Description: "must be a valid email"},
		errors.FieldViolation{Field: "age", Reason: "MIN", Description: "must be >= 18"},
		errors.RetryInfo{RetryDelay: 3 * time.Second},
		errors.RawDetail{TypeURL: "type.googleapis.com/demo.v1.Audit", Value: []byte("raw")},
	)

fmt.Println("total details:", len(slices.Collect(err.Details()))) // 4
if ri, ok := errors.Detail[errors.RetryInfo](err); ok {
	fmt.Println("retry:", ri.RetryDelay) // 3s
}
for fv := range errors.Details[errors.FieldViolation](err) {
	fmt.Printf("field %s (%s): %s\n", fv.Field, fv.Reason, fv.Description)
}
var raw errors.RawDetail
if errors.AsDetail(err, &raw) {
	fmt.Println("raw:", raw.TypeURL, string(raw.Value))
}

// 2. defer 清理合并（JoinInto）、有界遍历（Each/EachType）、Opaque 与 FromPanic
var all error
errors.JoinInto(&all,
	errors.NotFound.New("MISSING", "missing"),
	nil,
	errors.Unavailable.New("DB_DOWN", "db down"),
)
fmt.Println("joined code:", errors.CodeOf(all)) // UNAVAILABLE
fmt.Println("all nodes:", len(slices.Collect(errors.Each(all))))
fmt.Println("structured nodes:", len(slices.Collect(errors.EachType[*errors.Error](all))))

secret := errors.New("internal token mismatch")
hidden := errors.Opaque(secret)
fmt.Println("opaque hides sentinel:", errors.Is(hidden, secret)) // false

var recovered error
func() {
	defer func() { recovered = errors.FromPanic(recover()) }()
	panic(errors.NotFound.New("IGNORED", "must not downgrade panic"))
}()
pe, _ := errors.AsType[*errors.PanicError](recovered)
fmt.Println("is PanicError:", errors.IsType[*errors.PanicError](recovered), "code:", errors.CodeOf(recovered), "value!=nil:", pe.Value != nil)
~~~

### 6. 结构化日志与字段脱敏

`*Error`、`*PanicError`、`Wrap`/`WithMessage` 与 `Expose` 均实现 `slog.LogValuer`。直接写入 `slog` 时，按固定字段顺序输出结构化分组：

1. `code`（始终输出）
2. `reason`（非空时）
3. `domain`（非空时）
4. `message`（非空时）
5. `text`（经外层包装如 `Wrap`/`fmt.Errorf` 时输出完整错误文本）
6. `remote`（未放行的远端错误时输出 `true`）
7. `meta`（按键排序的 `slog.GroupAttrs`，非空时）
8. `cause`（递归展开内部原因，受有界深度/节点预算保护）

`errors.LogAttr(err)` 遇到 `Join` 时根据 `CodeOf` 的最终分类输出主字段，并在 `errors` 分组保留各个分支。即使外层有 `fmt.Errorf`，也可以按键处理分支的 `meta`。恢复的 panic 按 `Internal` 记录，原始错误可在 `cause` 中查看。`nil` 或空 `*Error` 会生成可省略的空属性。

脱敏推荐两种做法：

- **使用 `hf/logger`（开箱即用）**：`logger.Channel.Redact` 大小写不敏感地穿透 `slog.Group`，将命中键统一替换为 `"[redacted]"`，无需手写 `ReplaceAttr` 或硬编码 `"meta"` 组名。
- **使用标准库 `slog`（自定义掩码格式）**：通过 `slog.HandlerOptions.ReplaceAttr` 按键名自定义掩码（如手机号脱敏为 `138****8000`）。

以下示例对应 `errors/testdata/examples/slog_e2e_test.go`：

~~~go
// 1. hf/logger.Channel.Redact 开箱脱敏（穿透 slog.Group）
var hfBuf bytes.Buffer
factory, _ := logger.New(map[string]logger.Channel{
	"app": {
		Writer: &hfBuf,
		Level:  slog.LevelInfo,
		Redact: []string{"token", "password"},
	},
})
hfLog, _ := factory.Get("auth", "app")

base := errors.Unauthenticated.New("BAD_TOKEN", "invalid token").
	WithDomain("auth.hf").
	WithMeta("token", "jwt-secret-999").
	WithMeta("phone", "13800138000").
	WithMeta("user_id", "u42")

hfLog.Error("login failed", "error", base)
hfLog.Error("gateway failed", errors.LogAttr(fmt.Errorf("gateway: %w", base)))
// 输出中 "token":"[redacted]"

// 2. 标准库 slog.HandlerOptions.ReplaceAttr 自定义掩码格式
var stdBuf bytes.Buffer
stdLog := slog.New(slog.NewJSONHandler(&stdBuf, &slog.HandlerOptions{
	ReplaceAttr: func(_ []string, a slog.Attr) slog.Attr {
		if a.Key == slog.TimeKey {
			return slog.Attr{}
		}
		switch a.Key {
		case "token", "secret":
			return slog.String(a.Key, "[REDACTED]")
		case "phone":
			if s := a.Value.String(); len(s) == 11 {
				return slog.String(a.Key, s[:3]+"****"+s[7:])
			}
		}
		return a
	},
}))

stdLog.Error("direct", "error", base)
stdLog.Error("wrapped-hf", "error", errors.Wrap(base, "verify"))
stdLog.Error("wrapped-fmt", errors.LogAttr(fmt.Errorf("gateway: %w", base)))
// 输出中 "token":"[REDACTED]", "phone":"138****8000", "user_id":"u42"
~~~

---

## errors/http

`github.com/hyperf/hf/errors/http` · [源码](https://github.com/hyperf/hf/tree/main/errors/http)

零第三方依赖，包含于随附运行时。将 `*errors.Error`、`*validation.Errors` 与 `*web.HTTPError` 渲染为 RFC 9457 `application/problem+json` 响应，并提供标准库 `net/http` 写出与客户端解码。

### 1. 状态码双向映射（`ToStatus` / `FromStatus`）

| `errors.Code` | `ToStatus` 输出 | `FromStatus` 反向映射规则 |
| --- | --- | --- |
| `OK` | 200 | `200..299` → `OK` |
| `InvalidArgument` / `OutOfRange` | 400 | `400`、`422` → `InvalidArgument` |
| `FailedPrecondition` | **400**（AIP-193 规范） | 其余未特指 `4xx`（如 405、412、413、415） → `FailedPrecondition` |
| `Unauthenticated` | 401 | `401` → `Unauthenticated` |
| `PermissionDenied` | 403 | `403` → `PermissionDenied` |
| `NotFound` | 404 | `404` → `NotFound` |
| `AlreadyExists` / `Aborted` | 409 | `409` → `AlreadyExists` |
| `ResourceExhausted` | 429 | `429` → `ResourceExhausted` |
| `Canceled` | 499（`StatusClientClosedRequest`） | `408`、`499` → `Canceled` |
| `Internal` / `DataLoss` / `Unknown` | 500 | `500` 及其余 `5xx` → `Internal` |
| `Unimplemented` | 501 | `501` → `Unimplemented` |
| `Unavailable` | 503 | `502`、`503` → `Unavailable` |
| `DeadlineExceeded` | 504 | `504` → `DeadlineExceeded` |
| 其他（`<200`、`3xx`、`>=600`） | — | `Unknown` |

说明：HTTP **422** 仅当归约胜出分支是 `*validation.Errors`（或显式 `*web.HTTPError{Status: 422}`）时使用；直接返回带 `FieldViolation` 详情的 `errors.InvalidArgument.New(...)` 时状态码为 **400**。

### 2. 公开声明与逐项说明

~~~text
const ContentType untyped string = "application/problem+json"
const StatusClientClosedRequest untyped int = 499

func DecodeResponse(resp *net/http.Response) ([]byte, *errors.Error, bool)
func ExceptionHandler(opts ...Option) web.ExceptionHandler
func FromProblem(p Problem) (*errors.Error, bool)
func FromResponse(resp *net/http.Response) (*errors.Error, bool)
func FromStatus(status int) errors.Code
func RetryAfter(err error) (string, bool)
func StatusCode(err error) int
func ToProblem(err error, opts ...Option) Problem
func ToStatus(c errors.Code) int
func Write(w net/http.ResponseWriter, err error, opts ...Option) error

type Option func(*config)
func WithInstance(instance string) Option
func WithRemotePassthrough() Option
func WithTypeBase(base string) Option

type Problem struct
    field Problem.Code string json:"code,omitempty"
    field Problem.Detail string json:"detail,omitempty"
    field Problem.Domain string json:"domain,omitempty"
    field Problem.Errors []errors.FieldViolation json:"errors,omitempty"
    field Problem.Instance string json:"instance,omitempty"
    field Problem.Metadata map[string]string json:"metadata,omitempty"
    field Problem.Reason string json:"reason,omitempty"
    field Problem.Status int json:"status"
    field Problem.Title string json:"title"
    field Problem.Type string json:"type,omitempty"
~~~

| 符号 | 语义与边界 |
| --- | --- |
| `ContentType` / `StatusClientClosedRequest` | `"application/problem+json"` 与 `499`（标题 `"Client Closed Request"`）。 |
| `Problem` | RFC 9457 标准字段（`Type`/`Title`/`Status`/`Detail`/`Instance`）+ AIP-193 扩展字段（`Code`/`Reason`/`Domain`/`Metadata`/`Errors`）。 |
| `StatusCode(err)` | 解析最终安全 HTTP 状态码：`nil`/typed-nil → 200；保留合法 400..599 `*web.HTTPError`、422 `*validation.Errors` 与 403 `validation.ErrUnauthorized`；多错 `Join` 保持 fail-closed，未放行远端错误脱敏为 503/500。 |
| `RetryAfter(err)` | 仅当最终状态为 **429 或 503**、未被脱敏且携带正值 `errors.RetryInfo` 时返回向上取整的整秒字符串（防溢出，如 `2500ms → "3"`、`1ns → "1"`）。 |
| `ToProblem(err, opts...)` | 构造 `Problem`（`nil` 生成 200 OK）；`WithTypeBase` 自动去除末尾 `/` 并对小写 `Reason`（回退 `Code`）做 RFC 3986 路径转义（同时转义 `.`/`..`）；`WithInstance` 指定实例路径（切勿拼入含密钥的查询串）；`WithRemotePassthrough` 关闭远端脱敏（仅网关/BFF 使用）。 |
| `Write(w, err, opts...)` | 脱离 `hf/web` 在标准库 `net/http` 中直接写出 `Problem+JSON`；设置 `Content-Type`，若响应头尚未设置 `Retry-After` 且 `RetryAfter` 命中则自动写入。 |
| `ExceptionHandler(opts...)` | 返回 `web.ExceptionHandler`，默认以 `r.URL.EscapedPath()`（不含查询参数）作为 `Instance`；遇到 `nil`/typed-nil 返回 `(zero, false)`。 |
| `FromProblem(p)` | 将 `Problem` 还原为带远端标记的 `*errors.Error`；2xx 且 `Code` 为空或 `"OK"` 返回 `(nil, false)`；`Code` 无效时回退 `FromStatus(p.Status)`，消息按 `Detail → Title → Code` 回退。 |
| `FromResponse(resp)` | 仅处理 HTTP 400 及以上的响应。无法严格解码时按实际 HTTP 状态兜底，忽略正文内容。429 和 503 还会解析 `Retry-After` 为 `errors.RetryInfo`，支持延迟秒数或 HTTP 日期。 |
| `DecodeResponse(resp)` | 仅处理 HTTP 400 及以上的响应，返回原始正文前 64 KiB。仅接受 `application/problem+json` 对象。普通 JSON、`null`、读取失败、超限或状态冲突返回 `(raw, nil, false)`。不处理 `Retry-After`。 |

两个入口均由调用方关闭 `resp.Body`。空响应或状态码小于 400 时不会读取正文。读取时会额外探读 1 字节判断是否超过 64 KiB。正文的 `status` 可省略，指定后必须与 HTTP 状态一致。已知的 `code` 必须能映射到该状态，或能从该状态反向映射。比如 400 可携带 `FAILED_PRECONDITION`，422 可携带 `INVALID_ARGUMENT`，而 503 携带 `NOT_FOUND` 时，`FromResponse` 按 `Unavailable` 处理。

`Write` 和 `ExceptionHandler` 以转义后的 JSON 字节数为准。超过 64 KiB 时先移除 `metadata`，再保留放得下的完整字段错误前缀。仍然超限时依次省略 `instance`、`type`、`detail`、`domain`，最后才舍弃 `reason`。`status` 和 `code` 始终保留。`ToProblem` 返回结构体，调用方自行序列化时需另行控制大小。

### 3. `ToProblem` / `FromProblem` / `RetryAfter` 与选项示例

以下示例对应 `errors/http/example_test.go` 的 `ExampleToProblem`：

~~~go
err := errors.ResourceExhausted.New("RATE_LIMITED", "too many requests").
	WithDomain("gateway.hf").
	WithMeta("bucket", "login").
	WithDetail(errors.RetryInfo{RetryDelay: 2500 * time.Millisecond})

p := httperror.ToProblem(err,
	httperror.WithTypeBase("https://api.example.com/errors"),
	httperror.WithInstance("/v1/login"),
)
retryAfter, hasRetry := httperror.RetryAfter(err)

fmt.Println("content-type:", httperror.ContentType) // application/problem+json
fmt.Println("status:", httperror.StatusCode(err), "fromStatus:", httperror.FromStatus(p.Status)) // 429 RESOURCE_EXHAUSTED
fmt.Println("type:", p.Type, "title:", p.Title) // https://api.example.com/errors/rate_limited Too Many Requests
fmt.Println("retry-after:", retryAfter, hasRetry) // 3 true

if remote, ok := httperror.FromProblem(p); ok {
	fmt.Println("decoded remote:", errors.IsRemote(remote), remote.Code(), remote.Reason())
}

// 远端错误默认脱敏（NotFound -> 500），仅显式开启 WithRemotePassthrough 才保留 404
rem := errors.NotFound.New("UPSTREAM_MISSING", "missing").WithRemote()
fmt.Println("remote default:", httperror.ToProblem(rem).Status)                                   // 500
fmt.Println("remote passthrough:", httperror.ToProblem(rem, httperror.WithRemotePassthrough()).Status) // 404
~~~

### 4. HTTP 服务端与客户端端到端示例

以下示例对应 `errors/testdata/examples/http_e2e_test.go` 与 `errors/http/example_test.go`：

~~~go
app, err := web.New(
	event.New(),
	[]web.Route{
		{
			Method:  http.MethodGet,
			Pattern: "/validate",
			Handle: func(*http.Request) (web.Response, error) {
				// *validation.Errors 自动映射为 422 + FieldViolation 列表
				return web.Response{}, &validation.Errors{
					Fields: map[string][]string{"email": {"email"}, "sku": {"required"}},
					Order:  []string{"email", "sku"},
				}
			},
		},
		{
			Method:  http.MethodGet,
			Pattern: "/rate-limit",
			Handle: func(*http.Request) (web.Response, error) {
				return web.Response{}, errors.ResourceExhausted.New("RATE_LIMIT", "slow down").
					WithMeta("bucket", "checkout").
					WithDetail(errors.RetryInfo{RetryDelay: 3 * time.Second})
			},
		},
		{
			Method:  http.MethodGet,
			Pattern: "/downstream-hidden",
			Handle: func(*http.Request) (web.Response, error) {
				// 未显式 Expose 的远端 4xx 自动脱敏为 500，不泄露 shard 元数据
				downstream := errors.InvalidArgument.New("UPSTREAM_BAD", "internal shard detail").
					WithMeta("shard", "db-03").
					WithRemote()
				return web.Response{}, errors.Wrap(downstream, "call billing")
			},
		},
		{
			Method:  http.MethodGet,
			Pattern: "/downstream-exposed",
			Handle: func(*http.Request) (web.Response, error) {
				downstream := errors.NotFound.New("COUPON_EXPIRED", "coupon expired").WithRemote()
				return web.Response{}, errors.Expose(downstream)
			},
		},
	},
	nil,
	httperror.ExceptionHandler(httperror.WithTypeBase("https://api.example.com/errors")),
	web.JSONExceptions(nil),
)
if err != nil {
	panic(err)
}

mux := http.NewServeMux()
mux.Handle("/", app)
mux.HandleFunc("/direct", func(w http.ResponseWriter, _ *http.Request) {
	// 脱离 hf/web 直接用标准库 net/http 写出 Problem+JSON
	_ = httperror.Write(w, errors.NotFound.New("ITEM_MISSING", "item missing"))
})
mux.HandleFunc("/gateway-502", func(w http.ResponseWriter, _ *http.Request) {
	w.Header().Set("Content-Type", "text/html")
	w.WriteHeader(http.StatusBadGateway)
	_, _ = w.Write([]byte("<html>502 Bad Gateway</html>"))
})

// 客户端 1：FromResponse 解码 Problem+JSON 与 Retry-After
srv := httptest.NewServer(mux)
defer srv.Close()
client, baseURL := srv.Client(), srv.URL
resp, err := client.Get(baseURL + "/rate-limit")
if err != nil {
	panic(err)
}
defer resp.Body.Close()
if ae, ok := httperror.FromResponse(resp); ok {
	ri, _ := errors.Detail[errors.RetryInfo](ae)
	fmt.Println(ae.Code(), ae.Reason(), ri.RetryDelay) // RESOURCE_EXHAUSTED RATE_LIMIT 3s
}

// 客户端 2：DecodeResponse 对非 Problem 响应保留原始正文（不自动合成错误）
rawResp, err := client.Get(baseURL + "/gateway-502")
if err != nil {
	panic(err)
}
defer rawResp.Body.Close()
body, ae, isProblem := httperror.DecodeResponse(rawResp)
fmt.Println(isProblem, ae == nil, string(body)) // false true <html>502 Bad Gateway</html>
~~~

---

## errors/grpc

`github.com/hyperf/hf/errors/grpc` · [源码](https://github.com/hyperf/hf/tree/main/errors/grpc)

需要完整模块。可在 gRPC 状态中传递 `ErrorInfo`、`BadRequest`、`RetryInfo` 与自定义 protobuf 详情。转发远端详情前需明确放行，最终结果还受字节上限约束。

`hf/grpc.NewServer` 与 `hf/grpc.StreamServer` 已经默认接入了 `errors/grpc` 的安全状态转换（其中隐式未分类 `codes.Unknown` 会统一收口为 `codes.Internal("handler failed")`）；当你需要自定义 `WithPanicHandler`、自定义字节上限、开启 `WithRemotePassthrough` 或客户端自动解码时，按需安装本包的 4 个拦截器。

### 1. 公开声明与逐项说明

~~~text
func AsDetail(err error, dst google.golang.org/protobuf/proto.Message) bool
func Detail[T google.golang.org/protobuf/proto.Message](err error) (T, bool)
func FromCode(c google.golang.org/grpc/codes.Code) errors.Code
func FromError(err error) (*errors.Error, bool)
func FromStatus(st *google.golang.org/grpc/status.Status) (*errors.Error, bool)
func StreamClientInterceptor() google.golang.org/grpc.StreamClientInterceptor
func StreamServerInterceptor(opts ...Option) google.golang.org/grpc.StreamServerInterceptor
func ToCode(c errors.Code) google.golang.org/grpc/codes.Code
func ToError(err error, opts ...Option) error
func ToStatus(err error, opts ...Option) *google.golang.org/grpc/status.Status
func UnaryClientInterceptor() google.golang.org/grpc.UnaryClientInterceptor
func UnaryServerInterceptor(opts ...Option) google.golang.org/grpc.UnaryServerInterceptor
func WithProtoDetail(err *errors.Error, msgs ...google.golang.org/protobuf/proto.Message) (*errors.Error, error)

type Option func(*config)
func WithMaxDetailBytes(n int) Option
func WithMaxMessageBytes(n int) Option
func WithPanicHandler(fn func(ctx context.Context, err error)) Option
func WithRemotePassthrough() Option
~~~

| 符号 | 语义与边界 |
| --- | --- |
| `ToCode(c)` / `FromCode(c)` | 1:1 双向映射全部 16 个 AIP-193 错码与 `OK`；越界（含 32 位下的负数线缆状态码）统一安全回退为 `Unknown`。 |
| `ToStatus(err, opts...)` / `ToError(err, opts...)` | 编码为 `*status.Status` / `error`（`nil` 或 typed-nil 返回 `OK` / `nil`）。默认消息上限 **512 字节**（UTF-8 rune 安全裁剪）、详情上限 **4096 字节**；按四级优先级打包详情：(1) `ErrorInfo`（最多 16 键、每项上限 256B，超预算先按字典序逆序原地裁元数据再保留 Reason/Domain）→ (2) `RetryInfo` → (3) `BadRequest`（二分查找可装下的最大 `FieldViolation` 前缀）→ (4) 剩余自定义 `RawDetail` protobuf。 |
| `FromStatus(st)` / `FromError(err)` | `nil`/`OK` 返回 `(nil, false)`；解析 `ErrorInfo`、`BadRequest`、`RetryInfo`，其余 `Any` 保存为 `errors.RawDetail`。解码结果带远端标记。`FromError` 在错误树中查找首个非 OK 的 `GRPCStatus()` 并解码。 |
| `WithProtoDetail(err, msgs...)` | 将任意 `proto.Message` 序列化为 `errors.RawDetail` 挂载到 `*errors.Error`（`err == nil` 返回错误，跳过 `nil` 消息）。 |
| `Detail[T](err)` / `AsDetail(err, dst)` | 提取自定义 protobuf 详情，并对 `*errdetails.ErrorInfo` / `*errdetails.BadRequest` / `*errdetails.RetryInfo` 支持从核心 `*errors.Error` 字段按需合成；`AsDetail` 原子反序列化（失败不污染 `dst`）。 |
| `UnaryServerInterceptor` / `StreamServerInterceptor` | 默认和显式拦截器对空错误保留响应。入站上下文已结束时，超时或取消会取代成功或服务端故障，保留本地业务拒绝。未分类错误和 panic 返回 `Internal("handler failed")`。`WithPanicHandler` 可记录恢复现场。叠加 HF 拦截器时用最内层的预算编码一次，直接返回的原生状态也受预算约束。 |
| `UnaryClientInterceptor` / `StreamClientInterceptor` | 自动将 gRPC 状态错误解码为远端 `*errors.Error`；流式拦截器覆盖建流、`Header`、`CloseSend`、`SendMsg` 与 `RecvMsg` 且严格保留 `io.EOF`。 |
| `WithMaxDetailBytes(n)` / `WithMaxMessageBytes(n)` | `WithMaxDetailBytes(<=0)` 关闭所有详情；`WithMaxMessageBytes(<=0)` 忽略并沿用默认 512 字节。 |
| `WithPanicHandler(fn)` / `WithRemotePassthrough()` | `fn` 接收带调用栈的 `*errors.PanicError`（即使 `fn` 自身 panic 也不会击穿服务端）；`WithRemotePassthrough` 关闭远端脱敏。 |

同一状态按 AIP-193 每种标准详情各携带一份。若无需裁剪，`Detail[*errdetails.BadRequest]` 可读出字段的 `LocalizedMessage`，`Detail[*errdetails.RetryInfo]` 可区分显式零延迟与缺少详情。用 `errors.Expose` 转发后这些信息仍会保留。`WithMaxDetailBytes` 核算包含错码和消息的整个序列化状态，超限时先减少详情，消息本身另受 `WithMaxMessageBytes` 控制。

### 2. 状态编解码与自定义 Protobuf 详情示例

以下示例对应 `errors/grpc/example_test.go` 的 `ExampleToStatus`：

~~~go
base := errors.InvalidArgument.New("INVALID_ORDER", "order fields invalid").
	WithDomain("orders.hf").
	WithMeta("order_id", "ord_9").
	WithDetail(
		errors.FieldViolation{Field: "qty", Reason: "POSITIVE", Description: "must be > 0"},
		errors.RetryInfo{RetryDelay: 2 * time.Second},
	)

// 附着任意自定义 protobuf 消息
rich, err := grpcerr.WithProtoDetail(base, wrapperspb.String("trace-ctx-9"))
if err != nil {
	panic(err)
}

st := grpcerr.ToStatus(rich,
	grpcerr.WithMaxDetailBytes(4096),
	grpcerr.WithMaxMessageBytes(512),
)
fmt.Println("grpc code:", st.Code(), "toCode:", grpcerr.ToCode(errors.InvalidArgument), "fromCode:", grpcerr.FromCode(codes.InvalidArgument))

// ToError / FromError 经 error 接口往返
rpcErr := grpcerr.ToError(rich)
if fromErr, ok := grpcerr.FromError(rpcErr); ok {
	fmt.Println("fromError:", fromErr.Code(), fromErr.Reason()) // INVALID_ARGUMENT INVALID_ORDER
}

// FromStatus + 泛型/非泛型提取自定义 protobuf 详情
if remote, ok := grpcerr.FromStatus(st); ok {
	fv, _ := errors.Detail[errors.FieldViolation](remote)
	sv, _ := grpcerr.Detail[*wrapperspb.StringValue](remote)
	var svOut wrapperspb.StringValue
	hasAs := grpcerr.AsDetail(remote, &svOut)
	fmt.Println("remote:", errors.IsRemote(remote), remote.Reason(), fv.Field, sv.GetValue(), hasAs)
}
~~~

### 3. 与 `hf/grpc` 一元/流式拦截器端到端示例

以下示例用本机临时端口演示，明文连接仅供本地测试。业务项目可使用生成的服务描述和客户端。完整断言见 `errors/testdata/examples/grpc_e2e_test.go`。

~~~go
srv, err := hfgrpc.NewServer(
	hfgrpc.ServerConfig{Plaintext: true, Timeout: 5 * time.Second},
	grpc.ChainUnaryInterceptor(grpcerr.UnaryServerInterceptor(
		grpcerr.WithPanicHandler(func(ctx context.Context, err error) {
			slog.ErrorContext(ctx, "grpc panic recovered", errors.LogAttr(err))
		}),
	)),
	grpc.ChainStreamInterceptor(hfgrpc.StreamServer(10*time.Second), grpcerr.StreamServerInterceptor()),
)
if err != nil {
	panic(err)
}
check := func(context.Context, any) (any, error) {
	base := errors.InvalidArgument.New("INVALID_SKU", "invalid sku").
		WithDetail(errors.FieldViolation{Field: "sku", Reason: "FORMAT"})
	rich, err := grpcerr.WithProtoDetail(base, wrapperspb.String("audit-9"))
	if err != nil {
		return nil, err
	}
	return nil, rich
}
desc := &grpc.ServiceDesc{
	ServiceName: "example.Catalog",
	HandlerType: (*any)(nil),
	Methods: []grpc.MethodDesc{{
		MethodName: "Check",
		Handler: func(_ any, ctx context.Context, dec func(any) error, ic grpc.UnaryServerInterceptor) (any, error) {
			req := new(emptypb.Empty)
			if err := dec(req); err != nil {
				return nil, err
			}
			return ic(ctx, req, &grpc.UnaryServerInfo{FullMethod: "/example.Catalog/Check"}, check)
		},
	}},
	Streams: []grpc.StreamDesc{{
		StreamName: "Watch",
		ServerStreams: true,
		Handler: func(_ any, stream grpc.ServerStream) error {
			if err := stream.RecvMsg(&emptypb.Empty{}); err != nil {
				return err
			}
			return stream.SendMsg(&emptypb.Empty{})
		},
	}},
}
srv.RegisterService(desc, struct{}{})
lis, err := net.Listen("tcp", "127.0.0.1:0")
if err != nil {
	panic(err)
}
go func() { _ = srv.Serve(lis) }()
defer srv.Stop()

conn, err := hfgrpc.NewClient(
	lis.Addr().String(),
	hfgrpc.ClientConfig{Credentials: insecure.NewCredentials(), Timeout: 5 * time.Second},
	grpc.WithChainUnaryInterceptor(grpcerr.UnaryClientInterceptor()),
	grpc.WithChainStreamInterceptor(grpcerr.StreamClientInterceptor()),
)
if err != nil {
	panic(err)
}
defer conn.Close()
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
callErr := conn.Invoke(ctx, "/example.Catalog/Check", &emptypb.Empty{}, &emptypb.Empty{})
if ae, ok := errors.AsError(callErr); ok {
	fv, _ := errors.Detail[errors.FieldViolation](callErr)
	sv, _ := grpcerr.Detail[*wrapperspb.StringValue](callErr)
	fmt.Println(ae.Code(), ae.Reason(), fv.Field, sv.GetValue(), errors.IsRemote(callErr))
	// INVALID_ARGUMENT INVALID_SKU sku audit-9 true
}

cs, err := conn.NewStream(ctx, &desc.Streams[0], "/example.Catalog/Watch")
if err != nil {
	panic(err)
}
if err := cs.SendMsg(&emptypb.Empty{}); err != nil {
	panic(err)
}
if err := cs.CloseSend(); err != nil {
	panic(err)
}
for {
	err := cs.RecvMsg(&emptypb.Empty{})
	if err == io.EOF {
		fmt.Println("stream complete")
		break
	}
	if err != nil {
		panic(err)
	}
}
~~~

---

## errors/rpc

`github.com/hyperf/hf/errors/rpc` · [源码](https://github.com/hyperf/hf/tree/main/errors/rpc)

零第三方依赖，包含于随附运行时。桥接 `*errors.Error`、HF JSON-RPC 2.0（`*rpc.Error`）、PHP Hyperf 遗留异常响应，以及 `governance.Policy` 的熔断和重试分类器。

### 1. JSON-RPC 2.0 与 PHP Hyperf 错码映射

| `errors.Code` | `ToCode` 输出 | `FromCode` 反向映射（含摘流与 PHP Hyperf 兼容） |
| --- | --- | --- |
| `InvalidArgument` / `OutOfRange` | `-32602`（`rpc.InvalidParams`） | `-32700`、`-32600`、`-32602`、PHP `400`/`422` → `InvalidArgument` |
| `Unimplemented` | `-32601`（`rpc.MethodNotFound`） | `-32601`、PHP `501` → `Unimplemented` |
| `Internal` / `DataLoss` / `Unknown` / `OK` | `-32603`（`rpc.InternalError`） | `-32603`、PHP `500` 及其他 `5xx` → `Internal` |
| `DeadlineExceeded` | `-32001`（`CodeTimeout`） | `-32001`、PHP `504` → `DeadlineExceeded` |
| `Unavailable` | `-32011`（`CodeUnavailable`） | `-32011`、**`-32002`（`hf/rpc` 服务端摘流）**、PHP `502`/`503` → `Unavailable` |
| `Canceled` | `-32003`（`CodeCanceled`） | `-32003`、PHP `408`/`499` → `Canceled` |
| `FailedPrecondition` | `-32004`（`CodeFailedPrecondition`） | `-32004`、其余 PHP `4xx` → `FailedPrecondition` |
| `Unauthenticated` | `-32005`（`CodeUnauthenticated`） | `-32005`、PHP `401` → `Unauthenticated` |
| `PermissionDenied` | `-32006`（`CodePermissionDenied`） | `-32006`、PHP `403` → `PermissionDenied` |
| `NotFound` | `-32007`（`CodeNotFound`） | `-32007`、PHP `404` → `NotFound` |
| `AlreadyExists` | `-32008`（`CodeAlreadyExists`） | `-32008`、PHP `409` → `AlreadyExists` |
| `Aborted` | `-32009`（`CodeAborted`） | `-32009` → `Aborted` |
| `ResourceExhausted` | `-32010`（`CodeResourceExhausted`） | `-32010`、PHP `429` → `ResourceExhausted` |
| 其他未定义码（如 PHP JSON-RPC `-32000`） | — | `Unknown` |

### 2. 公开声明与逐项说明

~~~text
const CodeTimeout untyped int = -32001
const CodeCanceled untyped int = -32003
const CodeFailedPrecondition untyped int = -32004
const CodeUnauthenticated untyped int = -32005
const CodePermissionDenied untyped int = -32006
const CodeNotFound untyped int = -32007
const CodeAlreadyExists untyped int = -32008
const CodeAborted untyped int = -32009
const CodeResourceExhausted untyped int = -32010
const CodeUnavailable untyped int = -32011

func CountsFailure(err error) bool
func FromCode(code int) errors.Code
func FromError(e *rpc.Error) (*errors.Error, bool)
func ToCode(c errors.Code) int
func ToError(err error, opts ...Option) error
func ToRPCError(err error, opts ...Option) *rpc.Error
func Transient(err error) bool

type Option func(*config)
func WithMaxDataBytes(n int) Option
func WithRemotePassthrough() Option
~~~

| 符号 | 语义与边界 |
| --- | --- |
| `ToCode` / `FromCode` | 双向映射 AIP-193 与 JSON-RPC 2.0 错码；`OK` 与非法值映射为 `rpc.InternalError`（`-32603`）；`-32002`（`hf/rpc` 摘流码）归为 `Unavailable`，仅在策略允许且调用幂等时可重试，避免与 `CodeCanceled`（`-32003`）冲突。 |
| `ToError(err, opts...)` | 返回 `error`，可直接在 `rpc.Register` 和 `Server.Handle` 中写 `return result, rpcerr.ToError(err)`。成功时返回空接口，保留原结果。 |
| `ToRPCError(err, opts...)` | 同一编码器的具体指针入口，读取 `Code`、`Message` 和 `Data` 前先判空。消息上限 1024 字节，`Data` 默认上限 8192 字节。超限时依次省略元数据、裁剪字段列表、只保留错码和重试提示，最后省略 `Data`。`WithMaxDataBytes(0)` 关闭 `Data`。 |
| `FromError(e)` | 空指针返回 `(nil, false)`。可识别的字符串 `code` 和类型正确的扩展字段会还原为远端错误。若 `metadata` 等字段类型错误，`FromError`、`CountsFailure` 和 `Transient` 一致回退到外层数字码。 |
| `CountsFailure(err)` | 供 `governance.Policy.CountsFailure` 使用；按 `remotePassthrough=true` 归约（远端 4xx 业务错不触熔断），兼容 `*errors.Error`、`*rpc.Error`（含 PHP 4xx 不触熔断）、`rpc.HTTPError`（4xx=false、5xx/其他=true）、`rpc.ErrProtocol`（true）与 `Join` fail-closed。 |
| `Transient(err)` | 仅当归约结果为 `Unavailable`（包括 `-32002` 摘流、`-32011`、`rpc.HTTPError` 502/503/504）时返回 `true`；`Unimplemented`/`DeadlineExceeded`/`ResourceExhausted`/`Internal`/`ErrProtocol` 均为 `false`，与非瞬时故障 `Join` 时 fail-closed 返回 `false`。 |

### 3. Go 互通与 PHP Hyperf 遗留响应兼容示例

PHP Hyperf 3.x 的 JSON-RPC 2.0 与 `multiplex.default` 服务抛出异常时，`error.data` 通常携带 `{"class":"...","code":404,"message":"..."}`（`code` 为整数而非 AIP-193 字符串），顶层 `error.code` 可能是 `-32000`、`400`、`404`、`500` 或 `-32601`。

PHP 的 `data.code` 常为整数。分类以外层数字码为准。例如外层 `-32000` 配合内部 `404` 仍为 `Unknown`，外层 `404` 才是 `NotFound`。若需识别异常类与业务码，从原始 `*rpc.Error.Data` 取值。

以下片段对应 `errors/testdata/examples/rpc_php_e2e_test.go` 与 `errors/rpc/example_test.go`。JSON-RPC 2.0 交给 `DecodeReply` 校验版本和请求 ID。Multiplex 的帧正文没有 `jsonrpc`，应按它自己的外层格式解包。两条路径取得 `*rpc.Error` 后都可调用 `rpcerr.FromError`。

~~~go
type quoteReq struct {
	OrderID string `json:"order_id"`
}

type quoteRes struct {
	Price int `json:"price"`
}

// phpExceptionData 对应 PHP Hyperf JSON-RPC / Multiplex 默认异常 data 结构
type phpExceptionData struct {
	Class   string `json:"class"`
	Code    int    `json:"code"`
	Message string `json:"message"`
}

// 1. Go 服务端编码结构化错误并在 Go 客户端还原
rpcServer, _ := hfrpc.NewServer(3*time.Second, nil)
_ = hfrpc.Register(rpcServer, "/pricing/quote", func(_ context.Context, in quoteReq) (quoteRes, error) {
	switch in.OrderID {
	case "missing":
		return quoteRes{}, rpcerr.ToError(
			errors.NotFound.New("ORDER_MISSING", "order not found").
				WithDomain("pricing.hf").
				WithMeta("order_id", in.OrderID),
			rpcerr.WithMaxDataBytes(4096),
		)
	case "busy":
		return quoteRes{}, rpcerr.ToError(
			errors.Unavailable.New("PRICING_BUSY", "pricing node busy").
				WithDetail(errors.RetryInfo{RetryDelay: 2 * time.Second}),
		)
	default:
		return quoteRes{Price: 9900}, nil
	}
})

// 2. 解码真实 PHP Hyperf JSON-RPC 2.0 响应（DomainException）
rawPHP := []byte(`{"jsonrpc":"2.0","id":"go-A-2","error":{"code":-32000,"message":"Order missing","data":{"class":"DomainException","code":404,"message":"Order missing"}}}`)
_, decErr := hfrpc.DecodeReply(rawPHP, telemetry.Meta{RequestID: "go-A-2"})
if rawRPC, ok := errors.AsType[*hfrpc.Error](decErr); ok {
	remote, _ := rpcerr.FromError(rawRPC)
	fmt.Println(remote.Code(), remote.Message(), errors.IsRemote(remote)) // UNKNOWN Order missing true

	// 迁移过渡期如需识别 PHP 原始异常类与业务码，直接反序列化 rawRPC.Data
	var phpMeta phpExceptionData
	if json.Unmarshal(rawRPC.Data, &phpMeta) == nil {
		fmt.Println(phpMeta.Class, phpMeta.Code) // DomainException 404
	}
}

// 3. 从 Multiplex 帧正文取得业务错误
rawMux := []byte(`{"id":"failure","error":{"code":500,"message":"业务拒绝","data":{"class":"RuntimeException","code":409,"message":"业务拒绝"}},"context":{"key":"error"}}`)
var frame struct {
	ID      string       `json:"id"`
	Failure *hfrpc.Error `json:"error"`
}
if err := json.Unmarshal(rawMux, &frame); err != nil || frame.ID != "failure" || frame.Failure == nil {
	panic("unexpected Multiplex reply")
}
remote, _ := rpcerr.FromError(frame.Failure)
fmt.Println(remote.Code(), rpcerr.CountsFailure(frame.Failure)) // INTERNAL true

// 4. 建议只在需要直接访问字段时使用具体类型入口
if encoded := rpcerr.ToRPCError(errors.NotFound.New("MISSING", "order missing")); encoded != nil {
	fmt.Println(encoded.Code) // -32007
}
~~~

### 4. 配合 `governance.Policy` 熔断与瞬时重试

以下示例对应 `errors/rpc/example_test.go` 的 `ExampleCountsFailure`：

~~~go
ctx := context.Background()
breaker, _ := governance.NewBreaker(2, time.Hour)
policy := governance.Policy{
	Breaker:       breaker,
	Attempts:      3,
	CountsFailure: rpcerr.CountsFailure,
}

// 4xx 业务错误（如 NotFound）连续发生多次也不会触发熔断
for range 4 {
	_ = policy.Do(ctx, true, rpcerr.Transient, func(context.Context, int) error {
		return errors.NotFound.New("ORDER_MISSING", "order missing")
	})
}

// 5xx Unavailable（含 hf/rpc 摘流码 -32002）在幂等读调用中自动重试直到成功或耗尽 Attempts
attempts := 0
err := policy.Do(ctx, true, rpcerr.Transient, func(context.Context, int) error {
	attempts++
	if attempts < 3 {
		return &hfrpc.Error{Code: -32002, Message: "Server draining"}
	}
	return nil
})
fmt.Println(attempts, err) // 3 <nil>
~~~
