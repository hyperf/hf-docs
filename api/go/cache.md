# 缓存与存储

[API 索引](README.md) · [开发手册](../../README.md)

[`components/redis`](#componentsredis) · [`cache`](#cache) · [`modelcache`](#modelcache) · [`counter`](#counter) · [`memory`](#memory) · [`filesystem`](#filesystem)

## components/redis

`github.com/hyperf/hf/components/redis` · [源码](https://github.com/hyperf/hf/tree/main/components/redis)

单机模式用 `OpenClient`，需要通过相同接口切换单机和集群时用 `OpenUniversal`。创建客户端时不主动连接，启动检查可另行调用 `Ping`。调用方负责执行随客户端返回的清理函数，集群模式下它会关闭各节点的连接池。

| 模式 | 地址与数据库 |
| --- | --- |
| `standalone` 或空字符串 | 设置 `Addr`，如 `127.0.0.1:6379`，保持 `Addrs` 为空，`DB` 为非负整数。 |
| `cluster` | 通过 `OpenUniversal` 创建。用 `Addrs` 填写逗号分隔的种子地址，即使只有一个节点也使用此字段。`DB` 必须为 0。 |

`ConfigProvider` 提供基础配置，默认前缀为 `app`、数据库为 0、建连超时为 2 秒。`HFConfigTemplate` 仅公开数据库编号和建连超时。`ClientDefaults` 增加模式、用户名、读写超时、连接池及重试设置。前缀不能为空白，需由应用用于构造键。旧版单机代码可继续用 `Open` 和 `Options`，`StandaloneOptions` 只提取旧结构支持的字段。

`MaxRetries` 为 0 时沿用驱动默认值，为 -1 时禁止因传输失败而重放命令，集群仍处理 `MOVED` 和 `ASK` 重定向。若写入后丢失回包，调用方仍需核对写入结果。参见[控制重试与连接池](../../data/cache.md#控制重试与连接池)。

~~~text
const HFConfigTemplate untyped string = "{\"db\":0,\"dial_timeout\":\"2s\"}"

func ClientDefaults() map[string]any
func ConfigProvider() map[string]any
func Open(opts *Options) (*github.com/redis/go-redis/v9.Client, func() error, error)
func OpenClient(opts *ClientOptions) (*github.com/redis/go-redis/v9.Client, func() error, error)
func OpenUniversal(opts *ClientOptions) (github.com/redis/go-redis/v9.UniversalClient, func() error, error)
func StandaloneOptions(o *ClientOptions) *Options

type ClientOptions struct
    field ClientOptions.Addr string config:"addr"
    field ClientOptions.Addrs string config:"addrs"
    field ClientOptions.DB int config:"db"
    field ClientOptions.DialTimeout time.Duration config:"dial_timeout"
    field ClientOptions.MaxRetries int config:"max_retries"
    field ClientOptions.Mode string config:"mode"
    field ClientOptions.Password string config:"password"
    field ClientOptions.PoolSize int config:"pool_size"
    field ClientOptions.Prefix string config:"prefix"
    field ClientOptions.ReadTimeout time.Duration config:"read_timeout"
    field ClientOptions.Username string config:"username"
    field ClientOptions.WriteTimeout time.Duration config:"write_timeout"

type Options struct
    field Options.Addr string config:"addr"
    field Options.DB int config:"db"
    field Options.DialTimeout time.Duration config:"dial_timeout"
    field Options.Password string config:"password"
    field Options.Prefix string config:"prefix"
~~~

## cache

`github.com/hyperf/hf/cache` · [源码](https://github.com/hyperf/hf/tree/main/cache)

只在单个进程内复用数据，选 `NewLocal(capacity, ttl)`，容量和有效期都必须为正。这个[本地 LRU 缓存](../../data/cache.md#进程内-lru-缓存)可并发使用。`Set` 保存副本并重置有效期，`Get` 返回副本并更新使用顺序，命中不会续期。空值也能命中，应检查布尔返回值。容量满时先淘汰已过期的条目，再淘汰最久未使用的条目。

跨进程共享缓存时，用 `New(client, namespace)` 创建 `Store`。应用负责关闭传入的同步 Redis 客户端，不能传入管道。命名空间限 1～64 个英文字母、数字、下划线或连字符。键不能为空，写入和租约的有效期至少为 1 毫秒。

| 操作 | 调用约定 |
| --- | --- |
| `Get`、`Set`、`Delete` | `Get` 返回值、命中标记和错误，未命中为 `nil, false, nil`。写入或删除会撤销正在加载旧值的任务的写入资格。 |
| `Remember` | 未命中时，持有 30 秒租约的调用方执行加载，竞争者每 20 毫秒重新检查。为请求设置截止时间，加载函数须可重复执行，避免等待同一个键。租约失效后再尝试写回会返回 `ErrLost`。 |
| `RememberAhead` | 剩余有效期不超过 `ahead` 时同步刷新，其余请求仍可读取未过期的值。刷新窗口按毫秒计算，至少 1 毫秒且小于总有效期。加载失败时，若上下文仍有效，会重读当前值并随错误返回，旧值不会续期。 |
| `Acquire`、`Renew`、`Release` | [任务租约](../../data/cache.md#独立任务租约)已被占用时返回 `ErrBusy`。续期或释放时校验持有者，失去租约返回 `ErrLost`。租约不能阻止外部数据库写入。 |
| `RateLimit` | 返回按主体共享的令牌桶函数。额度为正，周期为正整数毫秒。先检查错误，再看等待时间，零表示已放行，正值表示还要等待。每种策略独用命名空间，禁用客户端自动重放。 |

例如商品标题缓存 5 分钟、[提前 30 秒刷新](../../data/cache.md#提前刷新热门键)，只有请求落在最后 30 秒内才会触发提前加载，没有常驻刷新任务。

~~~text
var ErrBusy error
var ErrLost error

func New(client github.com/redis/go-redis/v9.Cmdable, namespace string) (*Store, error)
func NewLocal(capacity int, ttl time.Duration) (*Local, error)

type Local struct
    func (*Local).Delete(key string)
    func (*Local).Get(key string) ([]byte, bool)
    func (*Local).Set(key string, value []byte)

type Lock struct
    func (*Lock).Release(ctx context.Context) error
    func (*Lock).Renew(ctx context.Context, ttl time.Duration) error

type Store struct
    func (*Store).Acquire(ctx context.Context, key string, ttl time.Duration) (*Lock, error)
    func (*Store).Delete(ctx context.Context, key string) error
    func (*Store).Get(ctx context.Context, key string) ([]byte, bool, error)
    func (*Store).RateLimit(limit int, period time.Duration) (func(context.Context, string) (time.Duration, error), error)
    func (*Store).Remember(ctx context.Context, key string, ttl time.Duration, load func(context.Context) ([]byte, error)) ([]byte, error)
    func (*Store).RememberAhead(ctx context.Context, key string, ttl time.Duration, ahead time.Duration, load func(context.Context) ([]byte, error)) ([]byte, error)
    func (*Store).Set(ctx context.Context, key string, value []byte, ttl time.Duration) error
~~~

## modelcache

`github.com/hyperf/hf/modelcache` · [源码](https://github.com/hyperf/hf/tree/main/modelcache)

`New` 接收 Redis 缓存、至少 1 毫秒的有效期、从模型提取 ID 的函数和从 ID 生成缓存键的函数。模型必须能通过 JSON 无损还原所需字段。不同租户、字段投影和可见范围应使用不同的键或命名空间。

`Find` 命中时直接解码，未命中时只从主库加载并回填。若加载或解码得到的 ID 与请求不符，返回 `ErrIdentity`。事务内、已切回主库的会话及按 GTID 定位的会话会跳过 Redis，直接用会话的 `Reader()` 查询。`Forget` 按 ID 删除缓存，`AfterCommit` 可用作 ORM 的提交后回调。

如果进程可能在提交数据库后、删除缓存前退出，使用[持久化失效补偿](../../data/cache.md#持久化失效补偿)。

1. `NewInvalidations` 默认用 MySQL，`NewInvalidationsFor` 还支持 PostgreSQL。每个缓存命名空间使用独立的表，传入可重复执行的删除函数。`Migration` 返回建表计划，不自动执行，也不自动删表回退。
2. 每笔修改都在[同一事务](database.md#datatransaction)内用 `Enqueue` 写入与读取时相同的缓存键，长度为 1～512 字节。错误须返回给外层事务。提交成功后立即尝试删除缓存。
3. 使用 `WithInvalidations` 返回的新模型读取，保留原模型的读入口仍会绕过补偿检查。会话与补偿表必须共享同一个主库连接池。有待处理记录时直接读主库。
4. `Replay` 每批处理 1～1000 条，遇到单条失败会继续处理其他记录。返回本次成功确认的记录数及合并后的错误。并发执行或崩溃恢复可能重复调用删除函数。

若查询计划显示按缓存键检查待处理记录的代价过高，可用 `CacheKeyIndexMigration` [为补偿键增加非唯一索引](../../data/cache.md#为补偿键增加索引)。保留原建表迁移，用新版本号追加索引迁移。MySQL 的 `schema` 传空字符串，PostgreSQL 传表所在的实际模式名，最多 63 字节。先检查返回错误，再安排维护窗口执行。PostgreSQL 建索引会阻塞写入，MySQL 执行失败后须核对表结构和迁移历史。回退该版本只删除索引，待处理记录仍然保留。

~~~text
var ErrIdentity error

func NewInvalidations(writer *database/sql.DB, table string, forget func(context.Context, string) error) (*Invalidations, error)
func NewInvalidationsFor(dialect database.Dialect, writer *database/sql.DB, table string, forget func(context.Context, string) error) (*Invalidations, error)
func New[T any, K comparable](store *cache.Store, ttl time.Duration, identify func(T) K, key func(K) string) (*Model[T, K], error)

type Invalidations struct
    func (*Invalidations).CacheKeyIndexMigration(version uint64, schema string) (database.Migration, error)
    func (*Invalidations).Enqueue(ctx context.Context, tx *data/transaction.Scope, key string) error
    func (*Invalidations).Migration(version uint64) database.Migration
    func (*Invalidations).Replay(ctx context.Context, limit int) (int, error)

type Model[T any, K comparable] struct
    func (*Model[T, K]).AfterCommit(ctx context.Context, _ orm.Event, v T) error
    func (*Model[T, K]).Find(ctx context.Context, s *database.Session, id K, load func(context.Context, database.Executor, K) (T, error)) (T, error)
    func (*Model[T, K]).Forget(ctx context.Context, id K) error
    func (*Model[T, K]).WithInvalidations(q *Invalidations) (*Model[T, K], error)
~~~

## counter

`github.com/hyperf/hf/counter` · [源码](https://github.com/hyperf/hf/tree/main/counter)

在一个进程内计数，直接使用 `var hits counter.Local`，把 `&hits` 传给需要 `counter.Counter` 的函数。首次使用后不要复制 `Local`。需要多个实例共用计数时，改用 `counter.NewShared(client, key)`。三个类型都是 [`memory`](#memory) 中同名类型的别名，已有的 `*memory.Local` 和 `*memory.Shared` 可直接传入。

固定到当前主线提交的完整模块包含这两个包。随附运行时只在启用 Redis 时包含它们，即选择 `--preset service` 或用 `--with` 加入 `redis`、`cache`、`queue`、`schedule` 中的任一组件。使用 `Local` 无需连接 Redis。

~~~text
func NewShared(client github.com/redis/go-redis/v9.Cmdable, key string) (*Shared, error)

type Counter = memory.Counter
type Local = memory.Local
type Shared = memory.Shared
~~~

## memory

`github.com/hyperf/hf/memory` · [源码](https://github.com/hyperf/hf/tree/main/memory)

已有代码可继续使用 `memory`，也可逐个调用点切换到 [`counter`](#counter)。`Counter.Add` 返回累加后的值，`Load` 读取当前值。零值 `Local` 可用，用指针在 goroutine 间共享。调用 `Local.Add` 或 `Local.Load` 前上下文已经取消时，方法返回相应错误。

多个实例要统计同一项指标时，调用 `NewShared(client, key)`，传入由应用管理的 Redis 客户端和非空键。键不存在时 `Load` 返回 `0, nil`，`Add` 通过 `INCRBY` 原子更新，不主动设置过期时间。若写入后连接中断，服务器可能已计数，直接重试会有重复累加的风险。

~~~text
func NewShared(client github.com/redis/go-redis/v9.Cmdable, key string) (*Shared, error)

type Counter interface{Add(context.Context, int64) (int64, error); Load(context.Context) (int64, error)}

type Local struct
    func (*Local).Add(ctx context.Context, n int64) (int64, error)
    func (*Local).Load(ctx context.Context) (int64, error)

type Shared struct
    func (*Shared).Add(ctx context.Context, n int64) (int64, error)
    func (*Shared).Load(ctx context.Context) (int64, error)
~~~

## filesystem

`github.com/hyperf/hf/filesystem` · [源码](https://github.com/hyperf/hf/tree/main/filesystem)

本地文件和对象存储共用 `Storage`。用 `Put` 写入，`Open` 读取，`Remove` 删除。调用方负责关闭上传源和成功打开的读取流。键使用 `images/item.png` 这样的相对路径，不能含空路径段、`.`、`..`、反斜杠、冒号或 NUL，非法键返回 `fs.ErrInvalid`。

`NewLocal` 要求传入已存在、可信的应用数据目录。写入时先在目标目录中生成临时文件，复制失败不会截断原文件。`Open` 只读取普通文件，`Remove` 拒绝删除符号链接。停用时调用 `Close` 释放目录句柄。

`NewObjects` 要求 `Signer` 为指定方法、键和有效期生成可信 URL，无需额外请求头。常规操作使用 5 分钟签名，不跟随重定向，HTTP 404 映射为 `fs.ErrNotExist`。`SignedURL` 仅授权 GET 下载，时长必须为正。除回环地址 `127.0.0.1` 和 `::1` 外必须使用 HTTPS。签名 URL 自带访问权限，避免写入日志。

~~~text
func NewLocal(dir string) (*Local, error)
func NewObjects(sign Signer, transport net/http.RoundTripper) (*Objects, error)

type Local struct
    func (*Local).Close() error
    func (*Local).Open(ctx context.Context, key string) (io.ReadCloser, error)
    func (*Local).Put(ctx context.Context, key string, src io.Reader) error
    func (*Local).Remove(ctx context.Context, key string) error

type Objects struct
    func (*Objects).Open(ctx context.Context, key string) (io.ReadCloser, error)
    func (*Objects).Put(ctx context.Context, key string, src io.Reader) error
    func (*Objects).Remove(ctx context.Context, key string) error
    func (*Objects).SignedURL(ctx context.Context, key string, ttl time.Duration) (string, error)

type Signer func(ctx context.Context, method string, key string, ttl time.Duration) (string, error)

type Storage interface{Open(context.Context, string) (io.ReadCloser, error); Put(context.Context, string, io.Reader) error; Remove(context.Context, string) error}
~~~
