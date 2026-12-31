# 数据库与事务

[API 索引](README.md) · [开发手册](../../README.md)

[`components/database`](#componentsdatabase) · [`database`](#database) · [`data/transaction`](#datatransaction) · [`data`](#data) · [`poolguard/mysqlsession`](#poolguardmysqlsession) · [`poolguard`](#poolguard)

## components/database

`github.com/hyperf/hf/components/database` · [源码](https://github.com/hyperf/hf/tree/main/components/database)

需要框架管理 MySQL 连接池时，使用这个组件。单个 DSN 可传给 `Open`，配置读写节点时用 `OpenWriter` 和 `OpenRouter`。它们按需建连，创建成功后仍需用 `PingContext` 验证数据库可达性。`OpenRouter` 借用写池，返回的清理函数只负责逆序关闭读池。先清理读池，再调用写池的清理函数。

`ConfigProvider` 提供基础配置，每池默认最多打开 16 个连接、保留 4 个空闲连接，连接寿命 3 分钟，空闲超时为 0。`HFConfigTemplate` 仅包含可公开编辑的池参数。`ConnectionDefaults` 另行提供多地址和超时配置。`PoolOptions` 可把 `ConnectionOptions` 中的 DSN、池参数转换为旧版 `Options`。

[配置读写池](../../data/database.md#配置读写池和建连回退)时，`WriteAddrs` 中的逗号分隔同一写池的候选地址，`ReadAddrs` 中的逗号分隔不同读池。同一读池内用竖线分隔候选地址，例如 `round_robin(a:3306|b:3306)` 按新建物理连接轮换首选地址。节点切换仅发生在建连期间，组件不会重放 SQL 或事务。

建连、读取、写入超时依次优先采用对应的非空配置、DSN 显式值、默认值（2 秒、5 秒、5 秒）。填 `0s` 可关闭相应驱动超时。因网络等原因用尽候选地址会返回 `ErrConnect`，配置错误或认证失败应单独处理。

~~~text
const HFConfigTemplate untyped string = "{\"max_open\":16,\"max_idle\":4,\"lifetime\":\"3m\",\"idle_timeout\":\"0s\"}"

var ErrConnect error

func ConfigProvider() map[string]any
func ConnectionDefaults() map[string]any
func Open(opts *Options) (*database/sql.DB, func() error, error)
func OpenRouter(writer *database/sql.DB, opts *ConnectionOptions) (*database.Router, func() error, error)
func OpenWriter(opts *ConnectionOptions) (*database/sql.DB, func() error, error)
func PoolOptions(o *ConnectionOptions) *Options

type ConnectionOptions struct
    field ConnectionOptions.DSN string config:"dsn"
    field ConnectionOptions.DialTimeout string config:"dial_timeout"
    field ConnectionOptions.IdleTimeout time.Duration config:"idle_timeout"
    field ConnectionOptions.Lifetime time.Duration config:"lifetime"
    field ConnectionOptions.MaxIdle int config:"max_idle"
    field ConnectionOptions.MaxOpen int config:"max_open"
    field ConnectionOptions.ReadAddrs string config:"read_addrs"
    field ConnectionOptions.ReadTimeout string config:"read_timeout"
    field ConnectionOptions.WriteAddrs string config:"write_addrs"
    field ConnectionOptions.WriteTimeout string config:"write_timeout"

type Options struct
    field Options.DSN string config:"dsn"
    field Options.IdleTimeout time.Duration config:"idle_timeout"
    field Options.Lifetime time.Duration config:"lifetime"
    field Options.MaxIdle int config:"max_idle"
    field Options.MaxOpen int config:"max_open"
~~~

## database

`github.com/hyperf/hf/database` · [源码](https://github.com/hyperf/hf/tree/main/database)

使用 `NewRepository` 建立 MySQL 仓储，使用 `NewRepositoryFor` 显式选定 MySQL、PostgreSQL、SQLite 或 SQL Server。方言决定 SQL 生成方式，应用提供匹配的驱动和连接。每次操作传入 `Executor`，可用连接池、单独连接、SQL 事务或 [`*transaction.Scope`](#datatransaction)。

`Model[T]` 单独声明一个主键。`Columns` 至少包含一个非主键列，`Values` 依次返回这些列的值，`Dest` 先返回主键的扫描目标，再按同样顺序返回其他列的目标。多个 goroutine 共享仓储时，映射函数也要能安全并发执行。`Dialect()` 返回方言，`Source()` 提供只读映射，可用 `PrimaryKey` 和 `HasColumn` 查询主键与可用列。

| 仓储操作 | 参数、结果与限制 |
| --- | --- |
| `Find`、`FindForUpdate` | 主键不存在时返回 `sql.ErrNoRows`。要锁定记录再修改，在显式事务中用 `FindForUpdate`。SQLite 不支持此方法。 |
| `Insert`、`InsertAffected` | 单独传入主键。`Insert` 只返回错误，`InsertAffected` 还返回驱动报告的插入行数。若冲突策略忽略了本次插入，结果可能是 `0, nil`。要确认新建成功，应同时检查错误和行数。 |
| `Update`、`Delete` | 主键单独传入。`Update` 会写入所有非主键列，含零值。`Delete` 物理删除。两者都返回驱动报告的受影响行数。 |
| `Diff`、`UpdateColumns` | 前者比较两份独立快照转换后的 SQL 值，返回变更列。后者按映射顺序更新非空的非主键列集合，不触发 ORM 事件。 |
| `UpdateColumnsWhere` | 在同一条 UPDATE 中同时检查主键和至少一个 `Where` 或 `WhereIn` 条件。调用方提供版本条件和新版本值。例如要求当前版本为 8，写入 `enabled=false` 和版本 9。若未递增版本，同值写入也可能返回 0 行。参见[带条件的局部更新](../../data/database.md#带条件的局部更新)。 |

从零值 `Query{}` 开始，保留每次调用返回的新查询。多个条件用 AND 连接。`Where` 支持 `=`、`!=`、`<`、`<=`、`>` 和 `>=`，与 `nil` 比较时只接受等于和不等于。`WhereIn` 不传候选值时不匹配任何行。`WhereInQuery` 选择子查询中的一列，不接受子查询排序或分页。`Join` 和 `LeftJoin` 按列相等连接同方言的数据源，仍只返回主表映射的列。可先用 `SelectSQL` 查看 SQL 和参数，不执行查询。

| 读法 | 何时使用 |
| --- | --- |
| `List`、`Paginate` | 默认按主键升序最多返回 100 行。`OrderBy` 指定排序列，`Page(limit, offset)` 限制每页 1～1000 行，偏移量从 0 开始。`Paginate` 先取总数再取当页，要求结果一致时使用快照事务。 |
| `Count`、`Aggregate` | 对排序和分页前的全部匹配行计算。支持 COUNT、SUM、AVG、MIN、MAX。除 COUNT 外，空集结果应使用可接收 NULL 的目标。 |
| `Source.GroupKeysSQL` | 生成分组查询，可附带每组数量。仅支持单表 `Where`、`WhereIn` 筛选，不加默认行数限制。 |
| [`CursorPage`](../../data/database.md#双向游标分页) | 读取 1～1000 行，布尔结果表示请求方向上是否还有数据。下一页传末行边界，上一页传首行边界并设 `before=true`。边界行本身不返回。按主键排序只需 `Key`，按其他列排序还须提供非空的 `Value`。查询会自动排除排序值为 NULL 的行。不接受连接或偏移分页。 |
| [`ChunkByID`](../../data/database.md#按主键分批处理) | 单表按主键升序遍历，每批 1～1000 行，仅接受 `Where` 和 `WhereIn` 筛选。进入回调前已保存下一批边界，可以删除处理过的行，遍历中应保持主键不变。回调返回 `false, nil` 提前停止，报错则中止。 |

`ConfigurePool` 在修改连接池前检查 `MaxOpen >= 1`、`0 <= MaxIdle <= MaxOpen` 和非负的连接寿命、空闲时限。两个时限填零表示禁用相应的过期策略。`New` 借用一个连接池，`Database.Within` 复用 [`transaction.Within`](#datatransaction) 的事务语义。`NewRouter` 则借用一个写池和可选的多个读池。池的关闭由调用方负责。

每个请求创建一个 `Router.Session()`，在读池间轮换分配，单个会话只供一个 goroutine 使用。`Primary` 取当前事务或写池，`Reader` 通常选定一个读池，无读池时使用写池。通过 `Session.Within` 写入后，提交成功或结果未知时，本会话后续查询都走写池。事务内、回主后及按 GTID 定位的会话，`BypassCache` 返回真。不要跨操作保存执行器。

需要跨请求读到刚提交的结果时，在确认提交后调用 `MySQLPosition`，再把位置传给同一进程、同一个路由器的 `SessionAfterMySQL`。要求各连接池对应同一未过滤复制拓扑中的稳定节点并开启 GTID。创建会话时若副本落后则直接回主，探测失败则返回错误，不重放 SQL。详见 [MySQL GTID 检查](../../data/database.md#用-mysql-gtid-检查副本是否追上主库)。

[数据库迁移](../../data/migrations.md)使用完整、按正版本号递增的可信计划。`Migrate` 和 `Rollback` 面向 MySQL，`MigrateFor`、`RollbackFor` 还支持 PostgreSQL 和 SQLite。前进时补齐未执行版本，回退时只撤销最后一个版本。`MigrationCommand` 以 `migrate status` 只读查询状态，`migrate` 和 `migrate rollback` 要求传入 `--confirm`。遇到 `ErrDirty` 先核对未完成的操作，`ErrDrift` 表示历史与计划不一致，`ErrIrreversible` 表示缺少回退语句，`ErrMigrationBusy` 表示未获得迁移锁。

### 仓储与查询

~~~text
func NewRepositoryFor[T any](dialect Dialect, m Model[T]) (Repository[T], error)
func NewRepository[T any](m Model[T]) (Repository[T], error)

type Cursor struct
    field Cursor.Key any
    field Cursor.Value any

type Executor interface{ExecContext(context.Context, string, ...any) (database/sql.Result, error); QueryContext(context.Context, string, ...any) (*database/sql.Rows, error); QueryRowContext(context.Context, string, ...any) *database/sql.Row}

type Model[T any] struct
    field Model.Columns []string
    field Model.Dest func(*T) []any
    field Model.Key string
    field Model.Table string
    field Model.Values func(T) []any

type Query struct
    func (Query).Join(other Source, left string, right string) Query
    func (Query).LeftJoin(other Source, left string, right string) Query
    func (Query).OrderBy(column string, descending bool) Query
    func (Query).Page(limit int, offset int) Query
    func (Query).Where(column string, operator string, value any) Query
    func (Query).WhereIn(column string, values ...any) Query
    func (Query).WhereInQuery(column string, other Source, selected string, sub Query) Query

type Repository[T any] struct
    func (Repository[T]).Aggregate(ctx context.Context, db Executor, q Query, op string, column string, dest any) error
    func (Repository[T]).ChunkByID(ctx context.Context, db Executor, q Query, size int, visit func([]T) (bool, error)) error
    func (Repository[T]).Count(ctx context.Context, db Executor, q Query) (int64, error)
    func (Repository[T]).CursorPage(ctx context.Context, db Executor, q Query, boundary *Cursor, before bool, limit int) ([]T, bool, error)
    func (Repository[T]).Delete(ctx context.Context, db Executor, id any) (int64, error)
    func (Repository[T]).Dialect() Dialect
    func (Repository[T]).Diff(original T, current T) (map[string]any, error)
    func (Repository[T]).Find(ctx context.Context, db Executor, id any) (T, error)
    func (Repository[T]).FindForUpdate(ctx context.Context, db Executor, id any) (T, error)
    func (Repository[T]).Insert(ctx context.Context, db Executor, id any, v T) error
    func (Repository[T]).InsertAffected(ctx context.Context, db Executor, id any, v T) (int64, error)
    func (Repository[T]).List(ctx context.Context, db Executor, q Query) (items []T, err error)
    func (Repository[T]).Paginate(ctx context.Context, db Executor, q Query) ([]T, int64, error)
    func (Repository[T]).SelectSQL(q Query) (string, []any, error)
    func (Repository[T]).Source() Source
    func (Repository[T]).Update(ctx context.Context, db Executor, id any, v T) (int64, error)
    func (Repository[T]).UpdateColumns(ctx context.Context, db Executor, id any, changes map[string]any) (int64, error)
    func (Repository[T]).UpdateColumnsWhere(ctx context.Context, db Executor, id any, where Query, changes map[string]any) (int64, error)

type Source struct
    func (Source).GroupKeysSQL(q Query, column string, withCount bool) (string, []any, error)
    func (Source).HasColumn(name string) bool
    func (Source).PrimaryKey() string
~~~

### 连接池和读写路由

~~~text
func ConfigurePool(db *database/sql.DB, o PoolOptions) error
func NewRouter(writer *database/sql.DB, readers ...*database/sql.DB) (*Router, error)

type MySQLPosition struct

type PoolOptions struct
    field PoolOptions.IdleTimeout time.Duration
    field PoolOptions.Lifetime time.Duration
    field PoolOptions.MaxIdle int
    field PoolOptions.MaxOpen int

type Router struct
    func (*Router).MySQLPosition(ctx context.Context) (MySQLPosition, error)
    func (*Router).Session() *Session
    func (*Router).SessionAfterMySQL(ctx context.Context, pos MySQLPosition) (*Session, error)

type Session struct
    func (*Session).BypassCache() bool
    func (*Session).Primary() Executor
    func (*Session).Reader() Executor
    func (*Session).Within(ctx context.Context, fn func(*data/transaction.Scope) error) data/transaction.Outcome
~~~

### 数据库与迁移

~~~text
const MySQL Dialect = "mysql"
const PostgreSQL Dialect = "postgres"
const SQLServer Dialect = "sqlserver"
const SQLite Dialect = "sqlite"

var ErrDirty error
var ErrDrift error
var ErrIrreversible error
var ErrMigrationBusy error

func New(db *database/sql.DB) (*Database, error)

type Database struct
    field Database.DB *database/sql.DB embedded
    func (*Database).Migrate(ctx context.Context, history string, plan []Migration) error
    func (*Database).MigrateFor(ctx context.Context, dialect Dialect, history string, plan []Migration) error
    func (*Database).MigrationCommand(ctx context.Context, dialect Dialect, history string, plan []Migration, command string, args []string) (string, error)
    func (*Database).Rollback(ctx context.Context, history string, plan []Migration) error
    func (*Database).RollbackFor(ctx context.Context, dialect Dialect, history string, plan []Migration) error
    func (*Database).Within(ctx context.Context, fn func(*data/transaction.Scope) error) data/transaction.Outcome

type Dialect string

type Migration struct
    field Migration.Down string
    field Migration.Up string
    field Migration.Version uint64
~~~

## data/transaction

`github.com/hyperf/hf/data/transaction` · [源码](https://github.com/hyperf/hf/tree/main/data/transaction)

需要事务、保存点和提交后回调时，导入此包。它借用调用方提供的 `*sql.DB`，不注册数据库驱动，也不引入 Redis 客户端。连接池由调用方关闭。

### 驱动与版本

先在应用模块中检查实际依赖。下面的命令分别查询事务入口、保存点和[旧包的类型别名](#data)。

~~~sh
go doc github.com/hyperf/hf/data/transaction.Within
go doc github.com/hyperf/hf/data/transaction.Scope.Nested
go doc github.com/hyperf/hf/data.Scope
~~~

若当前固定版本或随附源码还没有 `data/transaction`，继续用 `data.Within`，或先[升级应用依赖](../../quick-start/install.md#升级和回退)。单独升级 CLI 不会替换应用依赖。

应用自行调用 `sql.Open("mysql", dsn)` 时，要确保驱动已注册。若过去靠导入 `database` 或 `orm` 间接注册，升级时显式导入 `_ "github.com/go-sql-driver/mysql"`，或使用[数据库组件](#componentsdatabase)。仅用 SQLite 的程序可只引入对应驱动。用 `go list -deps .` 核对编译依赖，用 `sql.Drivers()` 核对进程实际注册的驱动。

### 事务与结果

用 `Within(ctx, db, fn)` 执行[显式事务](../../data/database.md#显式事务)。回调收到的 `*Scope` 只供当前 goroutine 在回调内使用。通过它的 `ExecContext`、`QueryContext`、`QueryRowContext` 访问同一事务，及时关闭结果集，检查 `Scan` 和 `Rows.Err()` 的错误。要中止事务，须把错误返回给 `Within`。事务回调发生 panic 时会尝试回滚，panic 继续向外传播。请求被取消时不要依赖回调主动结束，仍需将上下文传入数据库操作。

判断订单是否已经入账，先看 `Outcome.State`，再看 `Outcome.Err`。只有 `Conn.BeginTx` 返回 `driver.ErrBadConn` 时，框架才会额外尝试最多两次，不重放业务回调和提交。

| 状态 | 如何处理 |
| --- | --- |
| `NotStarted` | 事务未开始，业务回调尚未执行。检查连接池与请求时限。 |
| `RolledBack` | 已确认回滚。检查业务错误和保存点错误，确认是否适合重新发起请求。 |
| `Committed` | 已确认提交。若仍有错误，检查提交后回调。例如只补发失败的通知，避免再次扣款。 |
| `Unknown` | 提交或回滚结果无法确认。先按业务唯一键到主库核对状态，再决定如何处理。 |

`Nested` 建立保存点，SQL Server 用 `NestedSQLServer`。子回调返回错误时回滚到保存点，丢弃该层新增的提交后回调。保存点本身失败或检测到服务器已回滚整个事务时，即使上层忽略错误也不能继续提交。参见[区分局部回滚与事务失效](../../data/database.md#区分局部回滚与事务失效)。

`AfterCommit` 按登记顺序执行，只有最外层明确提交成功才触发。框架先归还连接，再用脱离原请求取消信号的上下文执行回调，共享 3 秒超时。回调应主动检查上下文。某个回调返回错误或 panic 后，其余回调仍会执行，错误汇总在 `Outcome.Err` 中。

遇到 MySQL 死锁时，应保留 `github.com/go-sql-driver/mysql` 返回的 `*mysql.MySQLError`。事务包沿错误链检查该类型的 `Number` 字段是否为 1213，不能仅凭错误文本判断。普通的 1062 重复键错误不会单独使整个事务失效。使用 `github.com/mattn/go-sqlite3` 时，事务包会通过连接的 `AutoCommit()` 检查事务是否已结束。其他驱动不一定提供同样的信号。

保存点建立、回退或释放失败，或检测到整笔事务已失效时，框架立即尝试回滚。此后通过该作用域执行的 SQL 会失败，`QueryRowContext` 的返回值在 `Scan` 时报告 `sql.ErrTxDone`。若回滚本身报错，结果为 `Unknown`。不要忽略延迟到 `Scan` 或遍历结果集时才出现的错误，应从事务回调返回这些错误。

~~~text
const Committed State = "committed"
const NotStarted State = "not_started"
const RolledBack State = "rolled_back"
const Unknown State = "unknown"

func Within(c context.Context, db *database/sql.DB, fn func(*Scope) error) Outcome

type Hook func(context.Context) error

type Outcome struct
    field Outcome.Err error json:"-"
    field Outcome.State State json:"state"

type Scope struct
    func (*Scope).AfterCommit(f Hook)
    func (*Scope).ExecContext(c context.Context, q string, a ...any) (database/sql.Result, error)
    func (*Scope).Nested(c context.Context, fn func(*Scope) error) (err error)
    func (*Scope).NestedSQLServer(c context.Context, fn func(*Scope) error) error
    func (*Scope).QueryContext(c context.Context, q string, a ...any) (*database/sql.Rows, error)
    func (*Scope).QueryRowContext(c context.Context, q string, a ...any) *database/sql.Row

type State string
~~~

## data

`github.com/hyperf/hf/data` · [源码](https://github.com/hyperf/hf/tree/main/data)

已有代码仍可使用 `data.Within` 和四个状态常量。`State`、`Outcome`、`Scope`、`Hook` 是 [`data/transaction`](#datatransaction) 的类型别名。旧回调和新接口可互用，不需要转换。字段和方法见[事务与结果](#事务与结果)。依赖反射包路径或 `%T` 输出时，需核对实际声明包的变化。

完整模块中的 `data` 还包含本地订单示例，导入时会注册 MySQL 驱动并引入 Redis 客户端。随附运行时的 `data` 只提供事务兼容入口。若需回退到没有 `data/transaction` 的版本，先把新包的调用改回旧入口。

### 兼容事务接口

~~~text
const Committed data/transaction.State = "committed"
const NotStarted data/transaction.State = "not_started"
const RolledBack data/transaction.State = "rolled_back"
const Unknown data/transaction.State = "unknown"
func Within(c context.Context, db *database/sql.DB, fn func(*Scope) error) Outcome
type Hook = data/transaction.Hook
type Outcome = data/transaction.Outcome
type Scope = data/transaction.Scope
type State = data/transaction.State
~~~

### 订单示例接口

完整模块保留一组仅供本地订单示例使用的接口。`Open` 只连接回环地址上的专用 MySQL 测试库，`Cache` 连接本地 Redis，使用后调用相应清理函数。`CacheKey` 拼出订单键。`Record.Valid` 检查主键、租户、版本、四位小数金额、按 `Clock` 格式填写的时间、备注及 JSON，`Same` 解码 JSON 后比较记录。`Insert` 先校验再写入，`Read` 找不到记录时返回 `nil, nil`。`Filter.Build` 要求每页 1～100 条且偏移量非负，`List` 按租户读取订单和对应 SKU，返回带 SQL、绑定值及总数的 `Page`。

~~~text
const Clock untyped string = "2006-01-02 15:04:05.000000"

func Cache() (*github.com/redis/go-redis/v9.Client, func() error, error)
func CacheKey(tenant string, id string) string
func Insert(c context.Context, q Writer, r Record) error
func List(c context.Context, db *database/sql.DB, f Filter) (Page, error)
func Open() (*database/sql.DB, func() error, error)
func Read(c context.Context, q Reader, id string) (*Record, error)

type Filter struct
    field Filter.Limit int json:"limit"
    field Filter.Offset int json:"offset"
    field Filter.Tenant string json:"tenant"
    func (Filter).Build() (string, []string, error)

type Item struct
    field Item.ID string json:"id"
    field Item.Skus []string json:"skus"
    field Item.Version int json:"version"

type Page struct
    field Page.Bindings []string json:"bindings"
    field Page.Items []Item json:"items"
    field Page.SQL string json:"sql"
    field Page.Total int json:"total"

type Reader interface{QueryRowContext(context.Context, string, ...any) *database/sql.Row}

type Record struct
    field Record.Amount string json:"amount"
    field Record.ID string json:"id"
    field Record.Note *string json:"note"
    field Record.Payload encoding/json.RawMessage json:"payload"
    field Record.PlacedAt string json:"placed_at"
    field Record.Tenant string json:"tenant"
    field Record.Version int json:"version"
    func (Record).Same(b Record) bool
    func (Record).Valid() bool

type Writer interface{ExecContext(context.Context, string, ...any) (database/sql.Result, error)}
~~~

## poolguard/mysqlsession

`github.com/hyperf/hf/poolguard/mysqlsession` · [源码](https://github.com/hyperf/hf/tree/main/poolguard/mysqlsession)

要在同一个 MySQL 连接上按租户执行多条语句，调用 `mysqlsession.WithTenant(ctx, db, tenant, fn)`，传入应用管理的连接池、非空租户名和回调。当前主线的所有随附运行时都包含此包。导入它不会注册 MySQL 驱动，应用需自行选用并注册驱动。

`WithTenant` 借出一个连接，设置 `@tenant` 后调用 `fn`。只用回调收到的 `mysqlsession.Session` 执行这些语句，返回前关闭所有结果集，不要留存会话。直接通过 `db` 查询可能用到另一个连接。`@tenant` 只是一项会话变量，访问控制和 SQL 租户条件由应用负责。不要在回调中更改其他会话状态或自行控制事务。

回调成功后，框架检查上下文，再用独立的 2 秒超时清空 `@tenant`，成功后归还连接。设置或清理失败、回调返回错误或发生 panic、检查到上下文取消时，框架会尝试丢弃连接。panic 继续向上传播。已经完成的写入可能仍然生效，重试前先核对业务结果。

~~~text
func WithTenant(ctx context.Context, db *database/sql.DB, tenant string, fn func(Session) error) (err error)

type Session interface{ExecContext(context.Context, string, ...any) (database/sql.Result, error); QueryContext(context.Context, string, ...any) (*database/sql.Rows, error); QueryRowContext(context.Context, string, ...any) *database/sql.Row}
~~~

## poolguard

`github.com/hyperf/hf/poolguard` · [源码](https://github.com/hyperf/hf/tree/main/poolguard)

完整模块保留 `poolguard.WithTenant` 和连接池诊断工具 `Probe`。导入此包会注册 MySQL 驱动。随附运行时只包含子包 [`poolguard/mysqlsession`](#poolguardmysqlsession)。

连接复用时的会话隔离也适用于其他数据库。这里的两个公开函数目前仅支持 MySQL。`WithTenant` 虽接收 `*sql.DB`，但直接执行 `SET @tenant = ?` 和 `SET @tenant = NULL`，不会自动选择方言。PostgreSQL、SQL Server 和 SQLite 应按各自的会话或事务语义处理，通用事务入口见 [`data/transaction`](#datatransaction)。仓库中的 `poolguard/cmd/redisprobe` 是独立的 Redis 实验命令，不提供租户回调。

两个包的 `WithTenant` 使用相同的 `@tenant` 设置和清理流程。`poolguard.Session` 和 `mysqlsession.Session` 的方法相同，但它们是两个独立定义的接口。迁移时要把回调签名一并改成 `func(mysqlsession.Session) error`。如果原先靠导入 `poolguard` 注册驱动，还要补上驱动注册。

`Probe` 用于复现连接复用和取消问题，必须提供带截止时间的上下文。仅接受本地隔离测试库 `m3test`，用户为 `m3`，TCP 地址为 `127.0.0.1:13306` 或 `127.0.0.1:14000`。检查会创建并清理测试表。出错时通过 `Report.Cases` 和 `Passed` 查看中断位置，全部检查及清理结束后再核对 `OK` 和返回错误。

~~~text
func Probe(ctx context.Context, dsn string) (r Report, err error)
func WithTenant(ctx context.Context, db *database/sql.DB, tenant string, fn func(Session) error) (err error)

type Report struct
    field Report.Cases map[string]any json:"cases"
    field Report.MaxOpen int json:"max_open_per_pool"
    field Report.OK bool json:"ok"
    field Report.Passed int json:"passed"
    field Report.Version string json:"server"

type Session interface{ExecContext(context.Context, string, ...any) (database/sql.Result, error); QueryContext(context.Context, string, ...any) (*database/sql.Rows, error); QueryRowContext(context.Context, string, ...any) *database/sql.Row}
~~~
