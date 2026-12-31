# RPC 与传输协议

[API 索引](README.md) · [开发手册](../../README.md)

[`rpc`](#rpc) · [`rpc/wire`](#rpcwire) · [`protocol`](#protocol) · [`grpc`](#grpc)

## rpc

`github.com/hyperf/hf/rpc` · [源码](https://github.com/hyperf/hf/tree/main/rpc)

在 HTTP 或顺序 TCP 上提供单次 JSON-RPC 2.0 调用，先用 `NewServer` 设置正数处理时限，再按方法名注册，重复注册会失败。请求及响应的大小上限 `MaxBytes` 为 1 MiB。

| 场景 | 使用方式 |
| --- | --- |
| 明确输入输出类型 | `Register[In, Out]` 要求结构体字段有唯一且显式的 JSON 标签，字段均必填。支持字符串、布尔值、数字和嵌套值结构体。PHP 按位置传参时，顶层字段顺序就是参数顺序。 |
| 自定义解码 | `Server.Handle` 接收原始参数，适合可空值和可变结构。`Object` 按原始大小写解析 JSON 对象，拒绝重复键。需要向客户端公开的错误用 `*rpc.Error` 返回，普通内部错误隐藏细节。 |
| 在已有入口分发 | `Dispatch` 返回 `Reply`，`Respond` 返回 JSON 字节，`RespondHTTP` 同时合并 HTTP 请求头和正文上下文。`Server.ServeHTTP` 实现了 `http.Handler`，可直接挂载到 HTTP 路由。 |
| 校验回包 | `DecodeReply` 要求字符串 ID 匹配请求 ID，且结果和错误只能出现一个。调用 ID 与追踪请求 ID 不同时用 `DecodeReplyFor`。协议不匹配返回 `ErrProtocol`。若对端返回合法的错误对象，`Reply.Failure` 和返回的错误指向同一个 `*rpc.Error`。 |

`Client.Call` 要求有效的追踪上下文和非空方法名，`Params` 要编码为 JSON 对象或数组。每次尝试都从 `Next` 取得含 RPC 路径的可信地址。`Invoke[In, Out]` 使用具名参数，返回值不符时得到零值和 `ErrProtocol`。`CallWithPool`、`InvokeWithPool` 改用传入的节点池逐次选址并报告结果。

`Client.Timeout` 必须为正，重试和退避共用时限，还会受父上下文及追踪期限约束。期限内收到非 200 响应时返回 `HTTPError`。总期限已到时，客户端返回 `context.DeadlineExceeded` 并丢弃迟到的结果。请按业务键[核对写入结果](../../services/governance.md#判断超时后的调用结果)。只有幂等调用才可能在传输错误或 HTTP 502、503、504 后重试，协议错误不会自动重试。参见[强类型调用切换节点](../../services/rpc.md#强类型调用切换节点)。

顺序 TCP 上，`Server.ServeTCP` 接管监听器，每条连接依次处理请求。`Exchange` 独占借入一条连接，出错后应关闭连接。对接 Hyperf 的 `multiplex.default` 时用 `NewMultiplexServer`，通过 `Handle` 注册精确路径。`MultiplexServer.ServeTCP` 分别限制连接数和每条连接的并发数。处理器可以并发运行，只把可公开的信息放进 `MultiplexResult.Context`。需要兼容缺失 ID、空上下文、缺少前导斜杠或映射错误码时，用 `NewMultiplexServerWithOptions` 逐项开启。

[停止接收新调用](../../services/rpc.md#rpc-服务摘流)时，HTTP、顺序 TCP 和多路复用分别调用 `BeginHTTPDrain`、`BeginTCPDrain`、`BeginDrain`。三者独立且不可逆。在处理器外限时等待返回的通道关闭，再关闭 HTTP 服务或取消 TCP 服务。通道关闭只表示已接纳的响应写完或放弃，不能证明对端已收到。

### 服务端与分发

~~~text
const MaxBytes untyped int = 1048576

func NewServer(timeout time.Duration, r *telemetry.Recorder) (*Server, error)
func Object(b []byte) (map[string]encoding/json.RawMessage, error)
func Register[In, Out any](s *Server, method string, handler func(context.Context, In) (Out, error)) error

type Call struct
    field Call.Idempotent bool
    field Call.Method string
    field Call.Params any

type Handler func(context.Context, encoding/json.RawMessage) (any, error)

type Server struct
    func (*Server).BeginHTTPDrain() <-chan struct{}
    func (*Server).BeginTCPDrain() <-chan struct{}
    func (*Server).Dispatch(parent context.Context, body []byte) (res Reply)
    func (*Server).Handle(method string, h Handler) error
    func (*Server).Respond(ctx context.Context, body []byte) []byte
    func (*Server).RespondHTTP(r *net/http.Request, body []byte) []byte
    func (*Server).ServeHTTP(w net/http.ResponseWriter, r *net/http.Request)
    func (*Server).ServeTCP(parent context.Context, ln net.Listener, limit int, idle time.Duration) error
~~~

### 客户端与回包

~~~text
func DecodeReply(raw []byte, expected telemetry.Meta) (Reply, error)
func DecodeReplyFor(raw []byte, callID string, expected telemetry.Meta) (Reply, error)
func Exchange(ctx context.Context, conn net.Conn, b []byte) ([]byte, error)
func InvokeWithPool[In, Out any](ctx context.Context, client *Client, method string, input In, idempotent bool, pool *discovery.Pool, backoff func(int) time.Duration) (Out, error)
func Invoke[In, Out any](ctx context.Context, client *Client, method string, input In, idempotent bool) (Out, error)

type Client struct
    field Client.Next func() (string, error)
    field Client.Policy governance.Policy
    field Client.Recorder *telemetry.Recorder
    field Client.Timeout time.Duration
    field Client.Transport net/http.RoundTripper
    func (*Client).Call(ctx context.Context, call Call) (reply Reply, err error)
    func (*Client).CallWithPool(ctx context.Context, call Call, pool *discovery.Pool, backoff func(int) time.Duration) (Reply, error)

type Reply struct
    field Reply.Failure *Error json:"error,omitempty"
    field Reply.ID encoding/json.RawMessage json:"id"
    field Reply.Meta telemetry.Meta json:"context"
    field Reply.Result encoding/json.RawMessage json:"result,omitempty"
    field Reply.Version string json:"jsonrpc"
~~~

### 多路复用

~~~text
func NewMultiplexServer(timeout time.Duration) (*MultiplexServer, error)
func NewMultiplexServerWithOptions(timeout time.Duration, opts MultiplexOptions) (*MultiplexServer, error)

type MultiplexHandler func(context.Context, MultiplexRequest) (MultiplexResult, error)

type MultiplexOptions struct
    field MultiplexOptions.AddLeadingSlash bool
    field MultiplexOptions.AllowMissingID bool
    field MultiplexOptions.AllowNullContext bool
    field MultiplexOptions.ProtocolErrors map[int]Error

type MultiplexRequest struct
    field MultiplexRequest.Context encoding/json.RawMessage
    field MultiplexRequest.Data encoding/json.RawMessage
    field MultiplexRequest.Extra encoding/json.RawMessage
    field MultiplexRequest.ID encoding/json.RawMessage
    field MultiplexRequest.Path string

type MultiplexResult struct
    field MultiplexResult.Context encoding/json.RawMessage
    field MultiplexResult.Value any

type MultiplexServer struct
    func (*MultiplexServer).BeginDrain() <-chan struct{}
    func (*MultiplexServer).Handle(path string, h MultiplexHandler) error
    func (*MultiplexServer).ServeTCP(ctx context.Context, ln net.Listener, maxConns int, maxInFlight int, idle time.Duration) error
~~~

### 错误与状态码

~~~text
const InternalError untyped int = -32603
const InvalidParams untyped int = -32602
const InvalidRequest untyped int = -32600
const MethodNotFound untyped int = -32601
const ParseError untyped int = -32700
const Timeout untyped int = -32001

var ErrProtocol error

type Error struct
    field Error.Code int json:"code"
    field Error.Data encoding/json.RawMessage json:"data,omitempty"
    field Error.Message string json:"message"
    func (*Error).Error() string

type HTTPError int
    func (HTTPError).Error() string
~~~

## rpc/wire

`github.com/hyperf/hf/rpc/wire` · [源码](https://github.com/hyperf/hf/tree/main/rpc/wire)

顺序 TCP 使用 `Write` 和 `Read`，在原始数据前加 4 字节大端长度。数据长度为 1 字节至 2 MiB，越界返回 `ErrFrame`。多路复用使用 `WritePacket` 和 `ReadPacket`，帧内前 4 字节放通道 ID，因此正文最多 `MaxFrame-4` 字节。帧函数不解析 JSON。

`wire.NewMux(conn, limit)` 需要非空连接和正数并发上限。成功后由 `Mux` 接管连接，创建失败时仍由调用方关闭连接。`Call` 用不同通道并发等待响应，迟到的结果不会交给后续调用。`Ping` 独占通道 0，期望收到 `pong`。达到并发上限或已有心跳在等待时，再申请相应通道会得到 `ErrBusy`。

连接读写失败时，所有在途请求都会失败。调用方负责重新建连和判断能否重发。`Close` 关闭底层连接，可重复调用。参见[从 Go 调用 PHP 服务](../../services/rpc.md#go-调用-php-hyperf-服务)。

~~~text
const MaxFrame untyped int = 2097152

var ErrBusy error
var ErrFrame error

func NewMux(conn net.Conn, limit int) (*Mux, error)
func Read(r io.Reader) ([]byte, error)
func ReadPacket(r io.Reader) (uint32, []byte, error)
func Write(w io.Writer, b []byte) error
func WritePacket(w io.Writer, id uint32, body []byte) error

type Mux = protocol.Mux
~~~

## protocol

`github.com/hyperf/hf/protocol` · [源码](https://github.com/hyperf/hf/tree/main/protocol)

旧调用可继续使用。新代码使用 [`rpc/wire`](#rpcwire)，例如将 `protocol.NewMux` 改为 `wire.NewMux`。`wire.Mux` 是 `protocol.Mux` 的类型别名，已有 `*protocol.Mux` 可以直接传给接收 `*wire.Mux` 的函数。两个包沿用同一帧格式和相同的 `ErrBusy`、`ErrFrame` 错误值。

~~~text
const MaxFrame untyped int = 2097152

var ErrBusy error
var ErrFrame error

func NewMux(conn net.Conn, limit int) (*Mux, error)
func Read(r io.Reader) ([]byte, error)
func ReadPacket(r io.Reader) (uint32, []byte, error)
func Write(w io.Writer, b []byte) error
func WritePacket(w io.Writer, id uint32, body []byte) error

type Mux struct
    func (*Mux).Call(ctx context.Context, body []byte) ([]byte, error)
    func (*Mux).Close() error
    func (*Mux).Ping(ctx context.Context) error
~~~

## grpc

`github.com/hyperf/hf/grpc` · [源码](https://github.com/hyperf/hf/tree/main/grpc)

使用生成的 grpc-go 服务代码时，`NewClient` 返回延迟建连、可复用的原生连接。必须设置目标和传输凭据，使用完由调用方关闭连接。`NewServer` 要求提供凭据，或显式选择受信测试环境中的明文传输，两者互斥。两端的单次一元调用默认超时 3 秒，收发消息默认上限各 4 MiB。

| 使用场景 | API 与约束 |
| --- | --- |
| 传递请求 ID | `WithRequestID` 替换出站的 `x-request-id`，`RequestID` 读取入站值，缺失或不合法时返回空串。拦截器拒绝重复或非法值。有效 ID 长 1 至 128 个字符，可用英文字母、数字及 `_.:-`。 |
| 流式调用 | 显式安装 `StreamClient` 和 `StreamServer(maxLifetime)`。调用方设置传输截止时间，读完或主动取消。未设期限或剩余时间超过上限会收到 `InvalidArgument`。 |
| 运行服务 | `Serve` 接管监听器。取消上下文后先等待已有调用，超过正数宽限期则中断传输。处理器仍要响应取消。公开业务错误请返回明确的 gRPC 状态，意外错误和 panic 对外报告 `Internal`。 |
| 转换数据 | `MapResource` 按 protobuf JSON 规则转换，拒绝未知字段，出错时保留目标原值。跨 JSON 传递 64 位 ID 宜用十进制字符串。 |

仅在直接处理 HTTP/2 字节流时使用 `Pack`、`Unpack`。grpc-go 已自行封帧。`Unpack` 要求恰好一帧未压缩消息，超限、截断或多余字节返回 `ErrFrame`，无效的目标消息返回 `ErrMessage`。读取 HTTP 请求体时需另行限长。参见 [gRPC 服务](../../services/rpc.md#grpc-服务)。

~~~text
var ErrFrame error
var ErrMessage error

func MapResource(src any, dst google.golang.org/protobuf/proto.Message) error
func NewClient(target string, c ClientConfig, opts ...google.golang.org/grpc.DialOption) (*google.golang.org/grpc.ClientConn, error)
func NewServer(c ServerConfig, opts ...google.golang.org/grpc.ServerOption) (*google.golang.org/grpc.Server, error)
func Pack(m google.golang.org/protobuf/proto.Message) ([]byte, error)
func RequestID(ctx context.Context) string
func Serve(ctx context.Context, server *google.golang.org/grpc.Server, listener net.Listener, grace time.Duration) error
func StreamClient(ctx context.Context, desc *google.golang.org/grpc.StreamDesc, cc *google.golang.org/grpc.ClientConn, method string, open google.golang.org/grpc.Streamer, opts ...google.golang.org/grpc.CallOption) (google.golang.org/grpc.ClientStream, error)
func StreamServer(maxLifetime time.Duration) google.golang.org/grpc.StreamServerInterceptor
func Unpack(p []byte, dst google.golang.org/protobuf/proto.Message, maxBytes int) error
func WithRequestID(ctx context.Context, id string) context.Context

type ClientConfig struct
    field ClientConfig.Credentials google.golang.org/grpc/credentials.TransportCredentials
    field ClientConfig.MaxBytes int
    field ClientConfig.Timeout time.Duration

type ServerConfig struct
    field ServerConfig.Credentials google.golang.org/grpc/credentials.TransportCredentials
    field ServerConfig.MaxBytes int
    field ServerConfig.Plaintext bool
    field ServerConfig.Timeout time.Duration
~~~
