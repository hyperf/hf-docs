# 队列与可靠投递

[API 索引](README.md) · [开发手册](../../README.md)

[`queue`](#queue) · [`queue/redisjob`](#queueredisjob) · [`queue/reliable`](#queuereliable) · [`queue/outbox`](#queueoutbox) · [`async`](#async)

## queue

`github.com/hyperf/hf/queue` · [源码](https://github.com/hyperf/hf/tree/main/queue)

用 `NewMessage("refund-42", "refund", payload)` 把业务值编码成 JSON。用稳定的 `ID` 识别同一笔退款，按 `Name` 选择处理器。两者都要用非空 UTF-8 字符串，最多 255 字节，不带首尾空白、换行、回车或 NUL。`Validate` 检查消息及 JSON 载荷，`Encode` 编码整个信封，`Decode` 拒绝缺失、未知或重复的顶层字段。`generation` 可以省略，显式传 `null` 会得到 `ErrInvalid`。

| 调用 | 交付行为 |
| --- | --- |
| `Registry.Handle`、`Register[T]` | 注册表可并发使用，重名和保留前缀 `hf.trace.v1.` 会被拒绝。泛型版本每次尝试都重新解码，失败即标为永久错误。追踪信封先经过 `telemetry.JobHandler`。 |
| `NewWorker`、`Worker.Handle` | `Policy.Attempts` 包含首次调用，零值只执行一次。`Timeout` 是单次协作式时限，`Backoff` 是固定间隔。处理器明确返回成功时，即使刚好超时也允许确认。 |
| `Permanent`、`IsPermanent` | 永久错误停止重试。用 `IsPermanent` 判断业务结果，避免把资源清理错误当成业务拒绝。未知任务也按永久失败处理。 |
| `Policy.DeadLetter` | 永久失败或耗尽尝试后接收 `Failure`。只有保存成功并返回 `nil` 才允许确认，未配置或保存失败时保留可恢复的投递。 |
| `RunAttempt` | 由外层调度器管理重试、超时与死信。把传入的上下文传给下层，同一投递进入 `Worker` 只运行一次。作用域清理后 panic 继续传播。 |

`Publisher.Publish` 返回 `ErrPublishUnknown` 时，写入已经开始，重复发布可能产生两次投递。消费者应按业务键幂等处理。`Worker.Run` 借用驱动，每个驱动同时只运行一个 `Consume`。停机时取消上下文，等消费返回再由所有者调用 `Close`。

需要[按键串行处理](../../services/queue.md#按键分区处理同步任务)时，用 `NewPartitions` 创建 1 至 65536 个分区。`Do` 按键的哈希值选择分区，支持取消等待。回调应在确认消息后再返回，不能重入同一分区。互斥只在本进程内生效。

### 消息与投递

~~~text
var ErrClosed error
var ErrInvalid error
var ErrPublishUnknown error

func Decode(raw []byte) (Message, error)
func Encode(m Message) ([]byte, error)
func NewMessage(id string, name string, payload any) (Message, error)

type Driver interface{Close() error; Consume(context.Context, Handler) error; Publisher}

type Handler func(context.Context, Message) error

type Message struct
    field Message.Generation uint64 json:"generation,omitempty"
    field Message.ID string json:"id"
    field Message.Name string json:"name"
    field Message.Payload encoding/json.RawMessage json:"payload"
    func (Message).Validate() error

type Publisher interface{Publish(context.Context, Message) error}
~~~

### 消费、分区与重试

~~~text
var ErrPermanent error

func IsPermanent(err error) bool
func NewPartitions(count int) (*Partitions, error)
func NewWorker(r *Registry, p Policy) (*Worker, error)
func Permanent(err error) error
func Register[T any](r *Registry, name string, fn func(context.Context, string, T) error) error
func RunAttempt(ctx context.Context, m Message, h Handler) error

type Failure struct
    field Failure.Attempts int
    field Failure.Cause error
    field Failure.Message Message

type Partitions struct
    func (*Partitions).Do(ctx context.Context, key string, fn func(index int) error) error

type Policy struct
    field Policy.Attempts int
    field Policy.Backoff time.Duration
    field Policy.DeadLetter func(context.Context, Failure) error
    field Policy.Timeout time.Duration

type Registry struct
    func (*Registry).Handle(name string, fn Handler) error

type Worker struct
    func (*Worker).Handle(ctx context.Context, m Message) error
    func (*Worker).Run(ctx context.Context, d Driver) error
~~~

## queue/redisjob

`github.com/hyperf/hf/queue/redisjob` · [源码](https://github.com/hyperf/hf/tree/main/queue/redisjob)

需要在进程重启后继续执行延迟任务时，用 `redisjob.New(cfg)` 创建队列。`Config.Redis` 指定保存任务正文和执行状态的 Redis 客户端。`Config.Driver` 指定传递票据的驱动，可单独选择 [Redis Streams](brokers.md#queueredisstream) 或其他支持的驱动。为每个逻辑订阅者分配专用前缀和投递目标。

只登记任务的生产者可同时省略 `Driver` 和 `Handler`。负责投递和消费的进程需要同时配置两者。队列借用客户端和驱动，关闭资源由调用方负责。时间配置用整毫秒，满足 `0 < Timeout < Lease <= Retention`。超时需处理器配合，租约失效后提交结果会得到 `ErrLeaseLost`。

| 操作 | 返回值与边界 |
| --- | --- |
| `Publish`、`Dispatch` | 前者立即入队，后者接受非负整毫秒延时。新消息代次必须为零。记录仍在时，重复提交相同编码的信封不会改变原计划，同 ID 不同正文返回 `ErrConflict`。 |
| `PublishIfNoResult` | 传入同一 Redis 槽内该 ID 的独立非空结果键。若已有字符串，返回原值和 `found=true`，不刷新期限、不入队。缺失检查和立即投递使用同一原子操作。先检查错误，再判断是否找到结果。 |
| `Pump`、`Consume`、`Handle` | `Pump` 每批领取 1 至 1000 个候选任务，返回成功发布的票据数。`Consume` 只接收票据。`Handle` 按票据领取任务，已被替代的票据可直接确认。 |
| `Run` | 用正数间隔定时发布并同时消费。任一端退出即取消另一端，等两端都返回后再由调用方关闭驱动和 Redis 客户端。取消和清理失败并存时会保留失败原因。 |
| `Lookup`、`Stats`、`Dead` | 未知任务及已过保留期的成功任务返回 `ErrNotFound`。`Due` 是 `Outstanding` 的子集，含已过期的租约。死信持续保留，按最早进入死信的顺序列出，每次 1 至 1000 条。 |

`Attempts` 是总执行次数，范围为 1 至 10000。`cfg.WithHyperfRetries(2)` 返回新配置，允许首次加两次重试，未给延时列表时每次等 10 秒。`RetryDelays` 覆盖固定的 `Backoff`，用完后重复最后一项。首次入队时保存重试策略。`RetryAfter` 只可延长暂时失败的等待时间，无法绕过永久失败或次数限制。

`Replay` 先读取当前死信代次。人工审核时应保存 `Lookup` 返回的 `Message.Generation`，将它传给 `ReplayAt` 或带延时的 `ReplayAfter`。仅匹配的死信可递增代次并重置次数，过期请求返回 `ErrConflict`。参见[重试和死信重放](../../services/queue.md#重试和死信重放)。

~~~text
var ErrConflict error
var ErrLeaseLost error
var ErrNotFound error

func New(cfg Config) (*Queue, error)
func RetryAfter(err error, delay time.Duration) error

type Config = queue/reliable.Config
type Queue = queue/reliable.Queue
type Record = queue/reliable.Record
type Stats = queue/reliable.Stats
~~~

## queue/reliable

`github.com/hyperf/hf/queue/reliable` · [源码](https://github.com/hyperf/hf/tree/main/queue/reliable)

旧项目和固定到旧版依赖的模板可以继续使用 `queue/reliable`。[`queue/redisjob`](#queueredisjob) 中的四个类型均为原类型的别名，`*reliable.Queue` 可直接传给接收 `*redisjob.Queue` 的函数。两个入口共用相同的错误值。仅切换导入路径和调用名称时，保留 Redis 实例、前缀及投递目标，无需迁移任务或重放已有消息。

### 投递和重放

~~~text
var ErrConflict error
var ErrLeaseLost error
var ErrNotFound error

func New(cfg Config) (*Queue, error)
func RetryAfter(err error, delay time.Duration) error

type Config struct
    field Config.Attempts int
    field Config.Backoff time.Duration
    field Config.Driver queue.Driver
    field Config.Handler queue.Handler
    field Config.Lease time.Duration
    field Config.Prefix string
    field Config.Redis *github.com/redis/go-redis/v9.Client
    field Config.Retention time.Duration
    field Config.RetryDelays []time.Duration
    field Config.Timeout time.Duration
    func (Config).WithHyperfRetries(maxRetries int, delays ...time.Duration) Config

type Queue struct
    func (*Queue).Consume(ctx context.Context) error
    func (*Queue).Dead(ctx context.Context, limit int) ([]string, error)
    func (*Queue).Dispatch(ctx context.Context, m queue.Message, delay time.Duration) error
    func (*Queue).Handle(ctx context.Context, ticket queue.Message) error
    func (*Queue).Lookup(ctx context.Context, id string) (Record, error)
    func (*Queue).Publish(ctx context.Context, m queue.Message) error
    func (*Queue).PublishIfNoResult(ctx context.Context, m queue.Message, resultKey string) (value string, found bool, err error)
    func (*Queue).Pump(ctx context.Context, limit int) (int, error)
    func (*Queue).Replay(ctx context.Context, id string) error
    func (*Queue).ReplayAfter(ctx context.Context, id string, generation uint64, delay time.Duration) error
    func (*Queue).ReplayAt(ctx context.Context, id string, generation uint64) error
    func (*Queue).Run(ctx context.Context, interval time.Duration, limit int) error
    func (*Queue).Stats(ctx context.Context) (Stats, error)
~~~

### 任务记录和统计

~~~text
type Record struct
    field Record.Attempts int json:"attempts"
    field Record.Message queue.Message json:"message"
    field Record.NextAt time.Time json:"next_at"
    field Record.Reason string json:"reason,omitempty"
    field Record.State string json:"state"

type Stats struct
    field Stats.Dead int64 json:"dead"
    field Stats.Due int64 json:"due"
    field Stats.Outstanding int64 json:"outstanding"
~~~

## queue/outbox

`github.com/hyperf/hf/queue/outbox` · [源码](https://github.com/hyperf/hf/tree/main/queue/outbox)

要让退款和通知任务一同提交，先用 `Schema` 在 MySQL 建表，随后在退款事务中调用 `Enqueue`。新消息的 `Generation` 必须为零。`EnqueueAfter` 接受非负的整微秒延时，从数据库插入时间起算，提交前其他事务看不到任务。

| 调用 | 如何判断进度 |
| --- | --- |
| `Store.Relay` | 领取到期任务并发布。返回发布成功的条数，可能同时返回其他任务的错误。`Batch` 取 1 至 1000，`MaxSends` 取 1 至 100000，`ReceiptWait` 至少 1 毫秒。发布成功但到期仍无回执时会再次发送。 |
| `Store.Wrap` | 一个逻辑订阅者处理本库任务。用传入的 `*sql.Tx` 写业务数据，成功返回后由框架连同回执提交。信封不符返回 `ErrMismatch`，旧代次的匹配消息不会再次执行业务。 |
| `Store.DeadLetter` | 持久化终止失败。耗尽发送次数只停止自动发送，迟到的有效消息仍可完成。 |
| `Store.Replay` | 按 ID 重放执行时处于 `dead` 或 `exhausted` 的任务，不核对审批时的代次。找不到符合条件的记录时返回 `ErrNotReplayable`。 |
| `Store.ReplayAt` | 传入审批时保存的 ID 和 `uint64` 代次。在同一条更新语句中核对 ID、代次和状态。记录不存在、代次不符、已达代次上限或状态不允许重放时返回 `ErrReplayConflict`，不改动记录。 |

两种重放方法成功时都将任务重置为 `pending`，代次加一，发送次数和失败次数归零，中继可立即领取。已完成的任务不能重放。旧代投递和死信不能再改变新代任务。

需要按代次审批时，在应用根目录运行 `GOWORK=off go doc github.com/hyperf/hf/queue/outbox.Store.ReplayAt` 确认依赖提供该方法。审批期间不要删除记录再复用 ID。同代并发调用 `ReplayAt` 最多一次成功。冲突也匹配 `ErrNotReplayable`，先用 `errors.Is(err, outbox.ErrReplayConflict)` 判断并重新核查任务，不能自动改用 `Replay`。数据库或上下文错误须另行处理，回执不明时先查 MySQL 主库。

外部生产者没有本地任务行时，先用 `InboxSchema` 建表，再用 `Store.Inbox` 包装处理器。各副本共用订阅名，按订阅名和消息 ID 去重，各代次共用回执。保留回执直到重投及重放窗口结束。同库事务只能保护本地写入，调用支付接口仍需独立的幂等键。参见[事务 Outbox 示例](../../services/queue.md#用事务-outbox-补发通知)。

~~~text
var ErrMismatch error
var ErrNotReplayable error
var ErrReplayConflict error
var InboxSchema string
var Schema string

func Enqueue(ctx context.Context, tx Executor, m queue.Message) error
func EnqueueAfter(ctx context.Context, tx Executor, m queue.Message, delay time.Duration) error

type Config struct
    field Config.Batch int
    field Config.MaxSends int
    field Config.ReceiptWait time.Duration

type Executor interface{ExecContext(context.Context, string, ...any) (database/sql.Result, error)}

type Handler func(context.Context, *database/sql.Tx, queue.Message) error

type Store struct
    field Store.DB *database/sql.DB
    func (Store).DeadLetter(ctx context.Context, f queue.Failure) error
    func (Store).Inbox(subscriber string, fn Handler) (queue.Handler, error)
    func (Store).Relay(ctx context.Context, p queue.Publisher, c Config) (int, error)
    func (Store).Replay(ctx context.Context, id string) error
    func (Store).ReplayAt(ctx context.Context, id string, generation uint64) error
    func (Store).Wrap(fn Handler) queue.Handler
~~~

## async

`github.com/hyperf/hf/async` · [源码](https://github.com/hyperf/hf/tree/main/async)

这个订单互通示例只接受 `order.changed` v1 的完整快照，依赖固定的订单表和 Redis 键前缀。原生 PHP 序列化任务须使用独立通道。一般业务可参考[异步队列](../../services/queue.md)。

`Decode` 校验事件字段，例如订单 42 第 3 版的 `event_id` 必须为 `order:42:3`。`Token` 生成投递标识。`Relay` 从发件表投递，常规调用跳过已发布项，`repair` 可补发尚未登记回执的事件。`Apply` 在同一事务中核对原始数据、登记回执并更新投影。重复事件返回 `duplicate`，旧版本返回 `stale`，都不会覆盖较新的投影。

`Consume` 每次处理一条，依次调用 `Tick`、`Reserve`、`Handle`，无可用消息返回 `empty`。传入非空的 `checkpoint` 回调，`inject=true` 用于模拟处理失败。单独调用 `Reserve` 时租期按秒计，`Ack` 和 `Reject` 必须传入领取时的原始字节串，记录已移走则返回 `ErrLease`。普通失败最多延迟重试两次，格式错误直接进入失败列表。`Tick` 分别搬移到期的延迟项和超时的预留项。`Reload` 只接受 `failed` 或 `timeout`，每次最多恢复 100 条并更换投递标识。

### 领取与处理

~~~text
var ErrLease error

func Decode(buf string) (Event, error)
func Token() string

type Event struct
    field Event.Amount string json:"amount"
    field Event.Attempts int json:"attempts"
    field Event.Delivery string json:"delivery"
    field Event.ID string json:"event_id"
    field Event.Note *string json:"note"
    field Event.Order string json:"order_id"
    field Event.Tenant string json:"tenant"
    field Event.Type string json:"type"
    field Event.V int json:"v"
    field Event.Version int json:"version"

type Queue struct
    field Queue.DB *database/sql.DB
    field Queue.R *github.com/redis/go-redis/v9.Client
    func (Queue).Ack(c context.Context, raw string) error
    func (Queue).Apply(c context.Context, v Event, checkpoint func(string)) (string, error)
    func (Queue).Consume(c context.Context, inject bool, checkpoint func(string)) (string, error)
    func (Queue).Handle(c context.Context, raw string, inject bool, checkpoint func(string)) (string, error)
    func (Queue).Reject(c context.Context, raw string, v Event, poison bool) (string, error)
    func (Queue).Relay(c context.Context, id string, repair bool, checkpoint func(string)) (out string, err error)
    func (Queue).Reload(c context.Context, from string) (int, error)
    func (Queue).Reserve(c context.Context, lease int) (string, error)
    func (Queue).Tick(c context.Context) (map[string]int, error)
~~~

### 队列键名

~~~text
const Delayed untyped string = "m4:{orders}:delayed"
const Failed untyped string = "m4:{orders}:failed"
const Prefix untyped string = "m4:{orders}:"
const Reserved untyped string = "m4:{orders}:reserved"
const Timeout untyped string = "m4:{orders}:timeout"
const Waiting untyped string = "m4:{orders}:waiting"
~~~
