# 上下文、事件与并行任务

[API 索引](README.md) · [开发手册](../../README.md)

[`invocation`](#invocation) · [`contextx`](#contextx) · [`event`](#event) · [`dag`](#dag) · [`pipeline`](#pipeline) · [`macro`](#macro) · [`macroable`](#macroable)

## invocation

`github.com/hyperf/hf/invocation` · [源码](https://github.com/hyperf/hf/tree/main/invocation)

用 `Run(parent, invocation.Job, name, handle)` 给一次消息处理分配独立的 `contextx` 数据区和 DI 作用域。业务返回后自动关闭作用域，业务错误和清理错误会合并。遇到 panic 先清理再向上传播。若需按协议处理关闭结果，用 `Begin` 并在所有使用者退出后自行调用 `scope.Close()`。

`Current` 返回最内层调用的元数据。`HTTP` 的名称是请求方法，`Command`、`RPC` 和 `Job` 分别记录命令名、RPC 方法名和消息名。仍能读到元数据时，调用也可能已取消，应另查 `ctx.Err()`。

`Parallel` 要求正的并发上限。每个任务沿用调用信息，但拥有独立的 DI 作用域，默认不复制业务键。传入 `[]string{"tenant"}` 可让各任务取得提交时的租户快照。[订单与库存示例](../../core/context.md#在并行任务中隔离实例)按任务传入顺序返回结果。任务出错、panic 或清理失败时会取消其他工作，等已启动的任务和清理都结束后，返回 `nil` 结果和合并的错误。不要把已关闭作用域中的资源作为结果返回。

~~~text
const Command Kind = "command"
const HTTP Kind = "http"
const Job Kind = "job"
const RPC Kind = "rpc"

func Begin(parent context.Context, kind Kind, name string) (context.Context, *di.Scope)
func Current(ctx context.Context) (Info, bool)
func Parallel[T any](parent context.Context, limit int, keys []string, tasks ...func(context.Context) (T, error)) ([]T, error)
func Run[T any](parent context.Context, kind Kind, name string, fn func(context.Context) (T, error)) (result T, err error)

type Info struct
    field Info.Kind Kind
    field Info.Name string

type Kind string
~~~

## contextx

`github.com/hyperf/hf/contextx` · [源码](https://github.com/hyperf/hf/tree/main/contextx)

`New(parent)` 创建空的数据区，保留父上下文的取消信号、截止时间和普通 Go 上下文值。`Set` 写入当前数据区，缺少数据区时返回 `ErrNoScope`。`Get` 在键不存在、值为 `nil`（包括带类型的空指针）或没有数据区时返回默认值。`Has` 仍能识别 `false`、`0` 和空字符串。`Destroy` 移除单个键。

`GetOrSet` 复用已有非空值。并发查询缺失的键时，锁外的回调可能执行多次，只保留最先写入的非空结果。只应打开一次的资源交给 `di.Scoped` 管理。

复制时尤其要留意[未指定键的含义](../../core/context.md#共享还是复制)。`Fork(parent)` 创建空数据区，`Fork(parent, "tenant")` 只复制租户。`Copy(dst, src)` 默认用全部源数据替换目标数据，源没有数据区时目标保持原样。两者都只做浅拷贝，指针指向的对象和切片底层数组仍可能共享。

~~~text
var ErrNoScope error

func Copy(dst context.Context, src context.Context, keys ...string) error
func Destroy(ctx context.Context, key string)
func Fork(parent context.Context, keys ...string) context.Context
func Get(ctx context.Context, key string, fallback any) any
func GetOrSet(ctx context.Context, key string, create func() any) (any, error)
func Has(ctx context.Context, key string) bool
func New(parent context.Context) context.Context
func Set(ctx context.Context, key string, value any) error
~~~

## event

`github.com/hyperf/hf/event` · [源码](https://github.com/hyperf/hf/tree/main/event)

`New` 创建按名称精确匹配的分发器。`NewNamed` 的映射以具体事件名为键，值列出该事件还匹配哪些名称。例如让 `OrderPaid` 匹配 `PaymentEvent`，注册在后者上的监听器也会收到前者。匹配不会自动传递，必须显式列出所有别名。

`On` 注册监听器，优先级高的先执行，同级按注册顺序执行。`Dispatch` 同步调用，首个错误会中断分发。负载实现 `Stoppable` 时，每次监听器成功返回后才检查是否停止，因此预先设置了停止标记也会执行第一个监听器。分发器支持并发调用，监听器和共享负载需自行同步。

[首次分发](../../core/events.md#选择首次发布的时机)会固定该名称的监听器队列。之后普通 `On` 即使成功返回，也不能改变已固定的队列。装配时可用 `BeginBinding` 禁止提前分发，若注册涉及任一已固定队列，整次注册失败。一次只能进行一轮绑定，成功开始后务必调用返回的 `finish`，重复结束是安全的。

要按需构造事件内容，可调用 `Dispatcher` 或 `NamedDispatcher` 的 `DispatchLazy(ctx, name, build)`。已有应用请先[核对依赖版本](README.md#确认应用实际使用的版本)。事件名为空、`build` 为 `nil` 或命名分发器仍在绑定监听器时，调用返回错误，不执行 `build`，也不会固定新的队列。

`DispatchLazy` 与 `Dispatch` 共用同一份监听器队列。没有监听器时，首次分发仍会固定空队列，随后直接返回 `nil`。有监听器时，分发器在释放注册锁后同步调用一次 `build`，同一次分发的监听器共享返回值。执行顺序、停止传播和错误处理与 `Dispatch` 一致。直接调用分发器时，构造函数和监听器的 panic 会向外传播。不要把必须执行的业务操作放进 `build`。

~~~text
func New() *Dispatcher
func NewNamed(matches map[string][]string) (*NamedDispatcher, error)

type Dispatcher struct
    func (*Dispatcher).Dispatch(ctx context.Context, name string, payload any) error
    func (*Dispatcher).DispatchLazy(ctx context.Context, name string, build func() any) error
    func (*Dispatcher).On(name string, priority int, listener Listener) error

type Listener func(context.Context, any) error

type NamedDispatcher struct
    func (*NamedDispatcher).BeginBinding() (finish func(), err error)
    func (*NamedDispatcher).Dispatch(ctx context.Context, name string, payload any) error
    func (*NamedDispatcher).DispatchLazy(ctx context.Context, name string, build func() any) error
    func (*NamedDispatcher).On(name string, priority int, listener Listener) error

type Stoppable interface{IsPropagationStopped() bool}
~~~

## dag

`github.com/hyperf/hf/dag` · [源码](https://github.com/hyperf/hf/tree/main/dag)

`New` 在执行前检查整张依赖图。并发上限必须大于零，至少有一个节点。每个节点需要唯一的非空白名称，且只能选择 `Run` 或 `Compute` 之一。缺失、重复、自身依赖和环路都会报错。

例如先并行查询价格和库存，再计算能否下单。把两个查询节点列入计算节点的 `DependsOn`，`Compute` 就能从独立的输入表按名称读取直接依赖的结果。表中的对象仍可能共享，修改时要自行同步。

`Graph.Run` 返回已成功完成的结果，纯 `Run` 节点的值为 `nil`。节点失败或父上下文取消时，停止接纳新任务，取消并等候已接纳的任务，回调应及时响应取消。可用 `errors.As` 取得 `*dag.PanicError` 中的原始值和栈，`Error()` 会包含原始值，记录日志前应检查是否敏感。若原值实现 `error`，还可用 `Unwrap` 取出。

~~~text
func New(limit int, nodes ...Node) (*Graph, error)

type Graph struct
    func (*Graph).Run(parent context.Context) (map[string]any, error)

type Node struct
    field Node.Compute func(context.Context, map[string]any) (any, error)
    field Node.DependsOn []string
    field Node.Name string
    field Node.Run func(context.Context) error

type PanicError struct
    field PanicError.Stack []byte
    field PanicError.Value any
    func (*PanicError).Error() string
    func (*PanicError).Unwrap() error
~~~

## pipeline

`github.com/hyperf/hf/pipeline` · [源码](https://github.com/hyperf/hf/tree/main/pipeline)

`Pipeline[T]` 把同步处理步骤串在一起。`Send` 更换输入，`Through` 替换整组处理步骤，`Finally` 替换收尾函数。零值可直接用，实例有可变状态，跨请求并发执行时应分别创建。

`Then` 从第一层开始执行，`ThenReturn` 直接返回最后传给它的值。每层可以短路，也可以多次调用 `next`，每次都会重跑后续步骤。如果末端会扣款，重试前必须考虑重复写入。

`Then(nil)` 直接报错。传入有效的目标后，即使中间短路、返回错误或发生 panic，收尾函数也会执行一次，收到的是 `Send` 存入的值。收尾报错会覆盖原结果和返回的错误，panic 仍向上传播。

~~~text
type Next[T any] func(T) (T, error)

type Pipe[T any] func(T, Next[T]) (T, error)

type Pipeline[T any] struct
    func (*Pipeline[T]).Finally(fn func(T) error) *Pipeline[T]
    func (*Pipeline[T]).Send(v T) *Pipeline[T]
    func (*Pipeline[T]).Then(destination Next[T]) (result T, err error)
    func (*Pipeline[T]).ThenReturn() (T, error)
    func (*Pipeline[T]).Through(pipes ...Pipe[T]) *Pipeline[T]
~~~

## macro

`github.com/hyperf/hf/macro` · [源码](https://github.com/hyperf/hf/tree/main/macro)

用 `macro.Registry[T, A, R]` 为当前应用按名称注册扩展函数，零值即可使用。`Call(name, receiver, arg)` 将类型为 `T` 的接收者和类型为 `A` 的参数交给函数，返回 `R` 和错误。可用 `Has` 查询名称，调用缺失的扩展时用 `errors.Is(err, macro.ErrMissing)` 判断。`Register` 拒绝空白名称和空函数。再次注册同名函数会替换原实现，已经取到旧函数的调用仍执行旧实现。

注册表按实例隔离。需要让多个处理器使用同一组扩展时，传递同一注册表的指针。不要复制已使用的注册表。

~~~text
var ErrMissing error

type Registry[T, A, R any] = macroable.Registry[T, A, R]
~~~

## macroable

`github.com/hyperf/hf/macroable` · [源码](https://github.com/hyperf/hf/tree/main/macroable)

旧项目可以继续使用 `macroable.Registry`。[`macro.Registry`](#macro) 是它的泛型别名，使用同一组类型参数时，两个入口的指针可以直接互传，无需重新注册函数。`macro.ErrMissing` 与 `macroable.ErrMissing` 对应同一个错误值。

~~~text
var ErrMissing error

type Registry[T any, A any, R any] struct
    func (*Registry[T, A, R]).Call(name string, receiver T, arg A) (R, error)
    func (*Registry[T, A, R]).Has(name string) bool
    func (*Registry[T, A, R]).Register(name string, fn func(T, A) (R, error)) error
~~~
