# 缓存与租约

[开发手册](../README.md) · [数据库与事务](database.md) · [ORM 模型](orm.md) · [数据库迁移](migrations.md)

只有一个进程需要缓存商品标题时，直接用 [`cache.Local`](#进程内-lru-缓存)。多个实例要共享数据、合并同一键的并发查询，或为独立任务申请短期租约时，用基于 Redis 的 `cache.Store`。两者都存取字节串。

设计缓存键时先想清楚谁能看到这份数据。比如同一商品在不同语言下有不同标题，键里就要包含语言。还要确定旧标题最多可保留多久，以及谁在商品改名后[删除旧缓存](#在事务提交后删除旧值)。

## 进程内 LRU 缓存

下面的程序最多缓存 2,000 个商品标题，有效期从最后一次写入算起，持续 7 天。在已引入 HF 的 Go 模块中保存为 `cmd/localcache/main.go`，运行 `go run ./cmd/localcache`，无需启动 Redis。

~~~go
package main

import (
    "fmt"
    "time"

    "github.com/hyperf/hf/cache"
)

func main() {
    titles, err := cache.NewLocal(2000, 7*24*time.Hour)
    if err != nil {
        panic(err)
    }
    const key = "product-title:v1:42"
    titles.Set(key, []byte("茶杯"))
    value, hit := titles.Get(key)
    fmt.Println(string(value), hit)
    titles.Delete(key)
    _, hit = titles.Get(key)
    fmt.Println(hit)
}
~~~

程序依次输出 `茶杯 true` 和 `false`。服务启动时创建一次缓存即可，多次请求可并发复用。删除只影响当前实例，重启进程后缓存清空。

容量按条目数计算，容量和有效期（TTL）都必须大于零。缓存已满时写入新键，会优先回收过期条目，否则淘汰最久未使用的条目。

读取命中只更新使用顺序，覆盖写入才会同时重置有效期。到期就算未命中，过期条目在访问或替换时回收。键可用任意字符串。`Set` 和 `Get` 都复制字节切片。`nil` 和空切片也可以命中，请用 `hit` 判断。

## 缓存 JSON 时保留大整数

用标准库 `encoding/json` 把商品编号读入 `map[string]any` 时，默认的 `float64` 无法精确表示 `9007199254740993`。用 [`codec/json`](../api/go/utilities.md#codecjson) 读写缓存字节串，动态字段里的数字会保留为标准库的 `json.Number`。如果商品字段固定，也可以直接解码到带 `uint64` 编号的结构体。

在包含 `codec/json` 的应用根目录保存为 `cached_json_test.go`。这个测试只检查写入前的编码和读出后的解码，无需启动 Redis。

~~~go
package main

import (
    "encoding/json"
    "testing"

    hfjson "github.com/hyperf/hf/codec/json"
)

func TestCachedProductID(t *testing.T) {
    raw, err := hfjson.Encode(map[string]uint64{"id": 9007199254740993})
    if err != nil {
        t.Fatal(err)
    }
    item, err := hfjson.Decode[map[string]any](raw)
    if err != nil {
        t.Fatal(err)
    }
    if item["id"] != json.Number("9007199254740993") {
        t.Fatalf("id = %v (%T)", item["id"], item["id"])
    }
}
~~~

运行 `go test -count=1 cached_json_test.go`，看到 `ok` 表示编号的类型和数值都保留了下来。

## 配置 Redis

用 `hf new --preset minimal --with cache` 创建的[商品应用](database.md#准备商品应用)已在 `modules/app/redis.go` 引入 Redis 组件并注册缓存。命令或路由处理函数需要 Redis 客户端时，在参数里写 `*redis.Client`，需要缓存时写 `*cache.Store`。

在环境配置中设置 `redis.addr`、`redis.password` 和 `redis.prefix`。缓存和队列用 `prefix` 构造键，直接调用 Redis 客户端时要自行拼好完整键。

主线和新建的 Redis 应用使用 go-redis v9.17.3，包含[拨号队列清理修复](https://github.com/redis/go-redis/pull/3680)。旧版 v9.17.2 在连接持续被拒时可能保留已完成的拨号请求。

已有应用请在项目目录运行 `GOWORK=off go list -m github.com/redis/go-redis/v9` 核对版本。随附框架的项目还要在 `framework/` 下检查。若仍为 v9.17.2，在直接依赖它的模块中更新 `go.mod` 和 `go.sum` 后重新构建。含该修复的后续版本无需降级。仅升级 `hf` 不会改写旧应用。

## 缓存商品标题

先按[模型示例](orm.md#创建带软删除的模型)写入商品 42，确认 MySQL 和 Redis 均可用。在 `modules/app/title.go` 中添加读取命令。这里只缓存单一语言、可见范围相同的公开标题。

~~~go
package app

import (
    "context"
    "database/sql"
    "fmt"
    "time"

    "github.com/hyperf/hf/cache"
)

func titleKey(id uint64) string {
    return fmt.Sprintf("product-title:v1:%d", id)
}

//hyperf:command products title
func ProductTitle(ctx context.Context, _ []string, db *sql.DB, store *cache.Store) (string, error) {
    products, err := productModel()
    if err != nil {
        return "", err
    }
    ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
    defer cancel()
    const id = 42
    raw, err := store.Remember(ctx, titleKey(id), time.Minute,
        func(ctx context.Context) ([]byte, error) {
            row, err := products.Find(ctx, db, id)
            if err != nil {
                return nil, err
            }
            return []byte(row.Title), nil
        })
    if err != nil {
        return "", err
    }
    return string(raw), nil
}
~~~

运行 `hf generate .` 和 `go run . products title`，应看到 `茶杯`。第一次读取时，`Remember` 在缓存未命中后查询数据库，写回标题。接下来一分钟内再读，命中就直接返回。

这里有三个不同的时间限制。

| 时长 | 控制什么 |
| --- | --- |
| 2 秒 | 示例给本次读取设置的时限，包括等待其他请求回填的时间 |
| 30 秒 | `Remember` 给加载器的回填租约。其他未命中的请求约每 20 毫秒检查一次 |
| 1 分钟 | 标题写入缓存后的有效期 |

加载函数应能安全地重复执行，不要递归等待同一个键。查询失败时不会缓存错误。查询太慢、其他请求删除缓存或覆盖旧值时，原来的加载器可能失去回填资格，得到 `cache.ErrLost`。

## 用切面缓存只读标题

在[组件示例](../quick-start/testing.md#运行组件示例)中，对照 [`ExplicitTitle` 和 `Title`](https://github.com/hyperf/hf/blob/main/.github/checks/application/testdata/explicit/modules/cacheonly/title.go)。前者直接调用 `Store.Remember`。后者用 `aop.Annotate[Lifetime]` 传入一分钟的有效期，只给 `Title` 绑定 `remember`，用 `aop.Require` 防止漏掉织入。两种写法都把租户和 SKU 计入键，更新提交后调用 `Catalog.Invalidate` 删除旧值。

准备独占 Redis 后，在 `demo` 中运行 `HF_EXAMPLES_REDIS=1 hf go test -race -count=1 -v ./modules/cacheonly`。`TestCachedTitle` 分别核对两条路径。同一键的 8 个并发请求都未命中时，加载函数只执行一次。空标题可以命中，加载失败或取消后返回的结果不会填入缓存。这个切面只处理返回 `([]byte, error)` 的公开标题查询，请勿用于个人数据或有写入副作用的方法。

## 提前刷新热门键

要在标题过期前的最后 10 秒刷新，把上例中的查询函数提取为 `load`，改用 `store.RememberAhead(ctx, titleKey(id), time.Minute, 10*time.Second, load)`。刷新窗口按整毫秒计算，至少 1 毫秒，且必须短于 TTL。

刷新由请求触发。窗口内第一个拿到租约的请求会同步等待查询，其他请求仍能读取未过期的值。若键已不存在，其他请求会等待回填或上下文取消。

刷新失败时，如果上下文仍有效，框架会重新读取 Redis。若仍有有效值，调用方会同时收到该值和加载错误。允许返回旧数据时，可记录错误并使用非 `nil` 的值。失败不会延长旧值的有效期。旧值已过期、已被删除或 Redis 读取失败时，都没有可用的回退值。

`RememberAhead` 与 `Remember` 共用 30 秒的回填租约，查询时限应短于租期。加载成功但租约已失效时返回 `cache.ErrLost`，由业务决定是否重新查询。普通写入和删除都会撤销正在进行的刷新。

## 在事务提交后删除旧值

假设商品 42 从「茶杯」改名为「青瓷杯」。如果在提交前就清掉缓存，另一个请求可能从数据库读到旧标题并写回缓存。把删除操作登记到 `tx.AfterCommit`，确认数据库提交后才删除，事务回滚则保留原缓存。

在 `modules/app/change_title.go` 中添加以下命令。

~~~go
package app

import (
    "context"
    "database/sql"
    "errors"
    "fmt"

    "github.com/hyperf/hf/cache"
    "github.com/hyperf/hf/data/transaction"
)

//hyperf:command products rename
func ChangeTitle(ctx context.Context, args []string, db *sql.DB, store *cache.Store) (string, error) {
    if len(args) != 1 || args[0] == "" {
        return "", errors.New("usage: products rename TITLE")
    }
    products, err := productModel()
    if err != nil {
        return "", err
    }
    const id = 42
    out := transaction.Within(ctx, db, func(tx *transaction.Scope) error {
        before, err := products.Find(ctx, tx, id)
        if err != nil {
            return err
        }
        next := before
        next.Title = args[0]
        if err := products.UpdateDirty(ctx, tx, before, next); err != nil {
            return err
        }
        tx.AfterCommit(func(ctx context.Context) error {
            return store.Delete(ctx, titleKey(id))
        })
        return nil
    })
    if out.Err != nil {
        return "", fmt.Errorf("rename (%s): %w", out.State, out.Err)
    }
    return "updated", nil
}
~~~

在项目根目录依次运行以下命令。第一次读取应返回 `茶杯`，改名后再读应返回 `青瓷杯`。

~~~bash
hf generate .
go run . products title
go run . products rename 青瓷杯
go run . products title
~~~

数据库提交和 Redis 删除之间，其他请求仍可能读到旧值。命令报错时先看[事务状态](database.md#显式事务)。`committed` 表示写入已生效，只需补做缓存删除。`unknown` 表示结果未定，要先向主库核实。

修改、软删除和恢复都可能使缓存过期。线上应用应统一处理这些写入路径，例如将删除逻辑集中到 `orm.Options.AfterCommit`。进程退出可能使回调丢失。需要可靠重试删除时，使用[持久化失效补偿](#持久化失效补偿)。必须读到最新数据时，直接查询已确认的主库。

## 缓存操作

已有同步 `go-redis/v9` 客户端时，调用 `store, err := cache.New(client, "inventory_local")` 即可创建缓存。客户端仍由创建者关闭。

命名空间只允许 1–64 个英文字母、数字、下划线或连字符。用命名空间区分应用和环境，用业务键区分租户、权限范围和数据版本。键不能为空。写入和回填的 TTL 至少为 1 毫秒，按整毫秒向下取整。缓存原样存储字节，使用 JSON 时由调用方负责[编码和解码](#缓存-json-时保留大整数)。

| 方法 | 行为 |
| --- | --- |
| `store.Get(ctx, key)` | 返回 `value, hit, err`。先检查 `err`，再检查 `hit`，空字节串也能命中 |
| `store.Set(ctx, key, value, ttl)` | 覆盖现有值，撤销旧加载器的回填资格 |
| `store.Delete(ctx, key)` | 删除值，阻止正在运行的旧加载器重新写回 |
| `store.Remember(ctx, key, ttl, load)` | 命中时返回已有值，未命中时竞争加载资格，成功后写回并返回 |
| `store.RememberAhead(ctx, key, ttl, ahead, load)` | 在过期前的指定时间内由一个请求同步刷新，其他请求仍可读未过期的值 |

## 需要缓存完整模型时

完整框架模块提供 `github.com/hyperf/hf/modelcache`，默认离线模板未内嵌该包。模型必须能无损地进行 JSON 编解码。调用 `modelcache.New` 时传入存储、有效期、主键提取函数和缓存键构造函数。

搭配[数据库会话](database.md#连接池和读写分离)时，普通会话缓存未命中，`Model.Find` 会从主库回填并核对主键。事务中的会话、提交后固定读主库的会话以及带 GTID 位置的会话会绕过共享缓存。`Model.AfterCommit` 可接到 ORM 的同名回调，`Forget` 可补做单条缓存删除。

## 持久化失效补偿

把待删除的键和业务数据写入同一事务。即使进程在提交后、删除缓存前退出，后台任务也能找到未完成的删除记录。

完整框架模块中，PostgreSQL 用 `modelcache.NewInvalidationsFor(database.PostgreSQL, db, "pending_cache", forget)` 创建失效队列 `q`，MySQL 用 `modelcache.NewInvalidations(db, "pending_cache", forget)`。每个缓存命名空间使用独立的表。

1. 把 `q.Migration(1)` 加入[迁移计划](migrations.md)，按实际顺序指定版本。为避免丢失待处理记录，这条迁移没有自动删表的 `Down` 语句。
2. 在业务写入的同一个 `transaction.Scope` 内调用 `q.Enqueue(ctx, tx, key)`。登记失败时把错误返回给事务。提交后立即尝试删除缓存，进程退出或删除失败时，未确认的记录仍在数据库里。
3. 后台定期运行 `q.Replay(ctx, 100)`，检查错误并记录成功确认数。多个进程可能重复调用 `forget`，因此回调必须幂等。每次确认只删除对应事件 ID 的记录，不影响同一业务键的其他事件。

### 补偿期间读取模型

商品改名已提交，缓存删除却失败时，其他进程仍可能命中旧标题。调用 `guarded, err := memo.WithInvalidations(q)`，检查错误后，让所有需要避开旧值的读路径使用 `guarded.Find`。原模型的读取策略不会改变。

`q` 和 `database.Router` 必须共用同一个主库连接池。每次写入都要在业务事务中登记与模型完全一致的键。删除回调使用同一命名空间的 `store.Delete`，同时撤销未完成的回填资格。

~~~text
普通会话读取模型 → 先查主库中这个键的待确认记录
                    ├─ 还有记录 → 直接读主库，不回填
                    ├─ 没有记录 → 查缓存，未命中再从主库回填
                    └─ 查询失败或主库连接池不匹配 → 返回错误
~~~

事务中的会话、写后固定读主库的会话和 GTID 定位会话仍绕过共享缓存。最后一条删除记录确认后，普通读取才能重新回填。迟到的旧加载器若已失去资格，会返回 `cache.ErrLost`。补偿时只重试删除缓存，不重做已提交的业务修改。

这项检查让每次普通读取多执行一条 SQL。应监控积压，表较大时可[为补偿键增加索引](#为补偿键增加索引)。检查与并发提交之间没有全局锁。如果某次写入漏登记，或切主后丢失已确认的删除，待处理表也无法识别。需要核实结果时直接查主库。

### 为补偿键增加索引

使用 `WithInvalidations` 且表内有大量不同键时，用实际参数分别查看命中与缺失时的查询计划。表很小或某一键占绝大多数时，扫描可能更合适。索引会增加写入和存储成本。

保留原有的 `q.Migration(1)` 和历史校验值。假设下一个未使用的版本号是 2，将以下调用返回的迁移追加到原计划，先检查返回的错误，再按[迁移流程](migrations.md)执行。

| 数据库 | 调用与前提 |
| --- | --- |
| MySQL | `q.CacheKeyIndexMigration(2, "")`，连接选择目标数据库 |
| PostgreSQL | `q.CacheKeyIndexMigration(2, "public")`，把 `public` 换成表所在的实际模式，运行时的搜索路径也要指向这张表 |

在维护窗口执行，先核对已有索引、可用空间和锁等待上限。PostgreSQL 的普通建索引会阻塞写入。需要并发建索引时单独规划非事务操作，确认索引有效再切换，避免和这条迁移重复执行。MySQL 的 DDL 可能单独提交。遇到未完成的历史记录时，应先核对实际表结构与迁移状态，切勿直接重试。

执行后再次检查查询计划，确认剩余事件仍可重放。回退时只回退新增的索引版本，保留待处理表和所有记录。先完成回退再恢复不含该版本的旧迁移计划。

## 独立任务租约

用 `lock, err := store.Acquire(ctx, "report:daily", 10*time.Second)` 为日报任务申请 10 秒租约。租约被占用时返回 `cache.ErrBusy`。

获得租约后可调用 `lock.Renew(ctx, ttl)` 续期、`lock.Release(ctx)` 释放。两者都校验当前令牌。遇到 `cache.ErrLost` 时停止需要独占执行的工作。

租约到期后，新持有者可以进入，旧进程却可能仍在运行。Redis 异步复制也可能丢失最近写入。因此外部写入仍需数据库约束、版本校验或业务幂等键。缓存值、回填租约和业务租约分开存储，删除同名缓存不会释放业务租约。

## Redis 客户端配置

### 控制重试与连接池

单机应用可在 `config/app.json` 的 `redis` 对象中合并以下字段，ACL 密码通过 `redis.password` 的密钥文件提供。只需关闭命令重试时，也可设置 `HF_CFG__REDIS__MAX_RETRIES=-1`。

~~~json
{
  "redis": {
    "username": "worker",
    "max_retries": -1,
    "dial_timeout": "2s",
    "read_timeout": "3s",
    "write_timeout": "3s",
    "pool_size": 16
  }
}
~~~

`max_retries` 缺省或为 0 时沿用驱动策略，单机默认最多重试 3 次。正数指定每个节点客户端的额外尝试次数，Cluster 路由层另有重定向和重试次数限制。`-1` 关闭自动重试命令，建连阶段的拨号尝试单独处理。

例如，客户端发送 `INCR` 后收到 EOF，Redis 可能已经执行了递增。直接重发可能多加一次，应先按业务凭据核对结果。

`dial_timeout` 必须大于零。读写超时和池大小为 0 时使用驱动默认值，调用方更早的截止时间仍然有效。池大小按节点计算。客户端按需建连，可调用 `Ping(ctx)` 主动检查。

已有应用更新框架后，运行 `hf generate .` 和 `hf check .` 以装配新增选项。原来的 `Open(*Options)`、`*Options` 和 `*redis.Client` 仍可使用。

### 使用 Redis Cluster

生成应用默认通过 `OpenClient` 提供单机 `*redis.Client`。直接给它配置集群模式会使启动失败。队列、缓存和就绪检查模板仍依赖单机客户端，可靠队列的多键 Lua 脚本还要求键位于同一槽。

如果只想把计数器放进 Redis Cluster，保留单机队列连接，另用 `github.com/hyperf/hf/components/redis` 的 `OpenUniversal` 管理集群客户端。下面的函数接收种子地址和部署方提供的 ACL 凭据。把返回的关闭回调交给应用生命周期管理，退出时调用一次。

~~~go
package app

import (
    "time"

    component "github.com/hyperf/hf/components/redis"
    "github.com/redis/go-redis/v9"
)

func OpenCounters(seeds, username, password string) (redis.UniversalClient, func() error, error) {
    return component.OpenUniversal(&component.ClientOptions{
        Mode: "cluster", Addrs: seeds, Username: username, Password: password,
        Prefix: "counters", DialTimeout: 2 * time.Second, MaxRetries: -1,
    })
}
~~~

`Addrs` 使用逗号分隔的 `host:port`，例如 `redis-a:6379,redis-b:6379`。即使只填一个种子地址，仍使用集群协议，`DB` 必须为 0。

通过返回的 `redis.UniversalClient` 接口发出请求。若用 `OpenUniversal` 连接单机，设置 `Mode: "standalone"`，地址填在 `Addr` 中。

关闭重试后，客户端仍会按明确的 `MOVED` 和 `ASK` 指令转发请求。丢失响应时，客户端不会重放单条命令或整个流水线，也不会因 `Watch` 回调返回 EOF 而再次执行回调。流水线出错时应逐条核对结果。
