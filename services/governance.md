# 限流、重试与节点恢复

[开发手册](../README.md) · [HTTP 中间件](../web/middleware.md) · [RPC](rpc.md) · [注册与发现](discovery.md)

## 多个 HTTP 实例共用额度

假设订单查询服务有三个副本，同一用户瞬间发来的请求合计最多放行 8 次。用 `web.SharedRateLimit` 把三个副本的扣减都交给 Redis。只需限制单个进程时用 `web.RateLimit`。

启动时创建专用的 Redis 客户端，设置连接和读写超时，用 `MaxRetries: -1` 禁止自动重放扣减命令。Redis 需要允许执行 Lua 脚本和读取服务器时间。将客户端传给下面的函数，相关路由共用返回的中间件。应用退出时关闭客户端。

~~~go
func orderLimit(client *redis.Client) (web.Middleware, error) {
    store, err := cache.New(client, "orders_read_v1")
    if err != nil {
        return nil, err
    }
    admit, err := store.RateLimit(8, time.Minute)
    if err != nil {
        return nil, err
    }
    return web.SharedRateLimit(admit)
}
~~~

按 Bearer 认证、权限检查、限流的顺序安装中间件。限流使用认证结果中的 `Principal.Subject`，多租户系统要保证它跨租户唯一。

使用同一 Redis 和命名空间时，同一身份的请求共用一个令牌桶。上例的桶最多容纳 8 个令牌，每 7.5 秒补充一个。每次扣减成功后，键的有效期重置为 1 分钟。设置其他周期时，时长须为整毫秒。

| 场景 | HTTP 行为 |
| --- | --- |
| 缺少认证身份 | 401 |
| 额度不足 | 429，Retry-After 向上取整到秒 |
| 存储出错、时钟倒退或同一活跃桶的配置冲突 | 503，下游处理器不会执行 |

每套策略使用独立的命名空间。切换命名空间、丢失键或 Redis 驱逐键都会重置额度。同一命名空间下的键落在同一个 Redis 哈希槽。发生超时时，Redis 可能已经扣减了额度。

## 核对限流、熔断和重试顺序

[库存示例](https://github.com/hyperf/hf/blob/main/.github/checks/application/testdata/explicit/modules/admission/admission.go)在测试中显式挂载 `Routes`。库存查询和预留共用一个 RPC 客户端。请求先通过 Bearer 认证，再由 `web.RateLimit` 按身份限流，每个身份每分钟可以请求一次。放行后，RPC 客户端先检查熔断器，再决定是否发送请求和重试。

| 现象 | 如何判断在哪一层停止 |
| --- | --- |
| 401 或 429 | 缺少身份或该身份额度已用完，均未调用 RPC |
| 503 且有 `Retry-After` | 本例最多跟踪两个身份，第三个身份暂时没有可用位置，未调用 RPC |
| 503 且没有 `Retry-After` | 核对实际发送次数。熔断时没有发送，库存预留收到上游 503 后只发送了一次 |

在[组件示例](../quick-start/testing.md#运行组件示例)的 `demo` 目录运行 `hf go test -race -count=1 -v ./modules/admission`。测试模拟 HTTP 传输，用虚拟时钟控制退避。查询首次收到 503 时，等 50 毫秒再试一次，两次尝试共用 1 秒时限。等待期间取消会阻止第二次发送。预留不允许重放，不要在 RPC 外再套一层重试。

熔断器按逻辑调用计数。连续失败两次后熔断 5 秒，恢复时只允许一个请求探测，探测成功后才重新放行。

### 判断超时后的调用结果

库存预留超时后，先按预留单号查账。调用方收到 `context.DeadlineExceeded` 时，服务端可能已经扣减库存。用请求 ID 对齐网关记录、服务端实收和提交记录。只有确认操作可以安全重放时才重试。

HTTP JSON-RPC 的选址、发送、读取响应和重试共用总期限。假设预算为 200 毫秒，第一次尝试在第 185 毫秒返回 503，退避为 50 毫秒。客户端只等剩余的 15 毫秒，截止后不再发送。即使取消通知还没传到，迟到的成功响应也不能恢复节点或关闭熔断器。发送前过期和传输中超时对熔断的影响见下表。

自定义传输要响应请求上下文，观察回调也要尽快返回。期限限制可接受的结果，无法中断任意阻塞代码。如果响应已按时完成，只有同步的尝试观察回调耗尽了预算，节点仍按实际传输结果计数，整次调用可能因超时失败。

### 判断半开探测是否有效

HTTP JSON-RPC 客户端共用的熔断器在冷却后只放行一个探测。连续失败和时间窗口两种策略都遵循下面的规则。

| 这次调用发生了什么 | 默认处理 |
| --- | --- |
| `Next` 选址失败、没有节点、地址无效、请求体超限 | 保留原状态，释放名额给下一次有效探测 |
| 在本地选址时超时，或调用方主动取消 | 保留原状态，不追加重试 |
| 传输中超时或最终返回 HTTP 503 | 重新进入冷却期 |
| 成功，或收到不计作依赖故障的业务响应 | 恢复放行 |

例如，第一次请求以 503 触发熔断。冷却后本地拒绝一份超大参数，此时服务端仍只收到一次请求。随后发送合法探测，在它完成前并发请求会收到 `governance.ErrOpen`。服务端此时累计收到两次请求。可用这个计数区分实际探测与本地校验。

自定义 `Policy.CountsFailure` 仍接收原始错误。在上下文有效时，对本地选址错误返回 `true` 会主动记一次失败，返回 `false` 保持中立。这个设置不授予重试。升级时请检查 `Next` 内的故障处理，即使它自行返回 `rpc.HTTPError(503)`，客户端也不会据此自动重试。传输阶段从调用 `RoundTrip` 开始，无法据此断定请求已送达对端。

## RPC 失败后切换节点

一次库存查询先访问 A，收到 503 后改向 B，最终成功。节点池会给 A 记一次故障，服务熔断器看到的是一次成功调用。两个计数都只在进程内生效。为每个服务建一个节点池和一个熔断器，让后续请求共用。

| 控制范围 | 示例配置 | 生效条件 |
| --- | --- | --- |
| 单个节点 | `discovery.NewResilient(2, 10*time.Second)` | 同一 URL 连续发生两次依赖故障，摘除 10 秒 |
| 整个服务 | `governance.NewWindowBreaker(5, time.Minute, 15*time.Second)` | 1 分钟内 5 次逻辑调用失败即熔断，中间的成功不会清除失败记录。15 秒后放行一次探测，成功则清空历史，失败则重新冷却 |
| 一次调用 | `client.Timeout = 2*time.Second`，`client.Policy.Attempts = 3` | 含首次在内最多尝试 3 次，所有尝试和等待共用 2 秒 |
| 两次尝试之间 | `governance.ExponentialBackoff(50*time.Millisecond, 200*time.Millisecond)` | 第一次重试前等 50 毫秒，第二次等 100 毫秒，单次等待上限 200 毫秒 |

检查各构造函数返回的错误，将熔断器赋给 `client.Policy.Breaker`。用 `pool.Replace` 或[服务发现](discovery.md)更新节点列表，URL 要包含完整的 RPC 路径。默认使用平滑加权轮询，也可调用 `pool.UseWeightedRandom(seed)` 改用加权随机，各进程分别选取种子。

把带有效请求元数据的上下文传给 `client.CallWithPool(ctx, call, pool, backoff)`。最后一个参数传 `nil` 沿用固定退避。自定义退避函数接收从 1 开始的重试序号，返回负值时停止重试。

只有能安全重放的操作才声明 `Idempotent`。传输故障和 HTTP 502、503、504 可触发重试。协议错误、远端内部错误或超时也会影响节点健康，但不会因此自动重试。调用方取消不计节点故障。

默认每次尝试都独立选址。可以让重试优先[避开上一次的地址](rpc.md#幂等-rpc-重试换址)或[选择本次调用尚未尝试的地址](rpc.md#重试优先未尝试的节点)。两项设置都不会增加尝试次数或延长总超时。

`CallWithPool` 和 [`rpc.InvokeWithPool`](rpc.md#强类型调用切换节点) 会记录本次调用尝试过的 URL，逐次报告结果。自行选址时，根据掌握的历史选择入口。

| 选址入口 | 首次传入 | 重试时传入 |
| --- | --- | --- |
| `pool.Acquire()` | 无参数 | 无参数，忽略重试偏好 |
| `pool.AcquireForRetry(previousURL)` | 空串 | 上一次选中的 URL。开启任一偏好都只能避让此地址 |
| `pool.AcquireWithHistory(attemptedURLs)` | `nil` | 每次选址成功后，将 `node.URL` 追加到本次调用的切片，按尝试顺序传入 |

节点池只在选址时读取切片，不保存它。若只要求避让上次地址，就只看最后一项。两种偏好都关闭时，三个入口行为相同。

三个入口都能在冷却结束后触发一次探测。每次选址成功都要调用返回的回调，成功传 `nil`，放弃传 `context.Canceled`，依赖失败传错误。`Next` 会跳过已摘除的节点，无法触发恢复。`Len` 仍计入暂时摘除或已过期的节点。

遇到以下情况时，可根据错误判断请求是否真正到达了下游。

- `discovery.ErrNoNodes` 表示空池或没有可选节点。服务熔断器若处于半开状态，会继续等待一次真正的探测。
- 非空列表达到[快照时限](discovery.md#限制旧地址的使用时间)时，优先返回 `discovery.ErrStaleSnapshot`，不发起探测。自定义 `Policy.CountsFailure` 若对此返回 `true`，熔断器会记一次失败。
- 设置进程内的 `Policy.Bucket` 后，首次和每次重试选址前都要扣减令牌，额度耗尽时返回 `governance.ErrLimited`。

如果退避期间调用方取消、下一次尝试被本地令牌桶拒绝，或选址时快照过期，之前的节点故障仍计入对应节点。默认情况下，服务熔断器的状态保持不变。

### 配合 `errors/rpc` 区分业务错误与依赖故障

调用方同时处理 `*errors.Error`、`*rpc.Error` 和 `rpc.HTTPError` 时，可直接把 `errors/rpc` 提供的 `CountsFailure` 赋给 `Policy.CountsFailure`，并将 `Transient` 传入 `Policy.Do`：

- 本地 `NotFound`、`InvalidArgument` 等拒绝保持熔断状态，释放半开探测名额。收到远端业务响应会清除连续失败计数，半开时恢复放行。传入原始 `*rpc.Error` 和解码后的远端错误结果一致。窗口熔断器在正常放行期间仍按窗口累计故障。
- `Unimplemented`（HTTP 501 或 RPC `-32601`）会计入依赖故障，不自动重试。取消码 `-32003` 不计入故障。摘流码 `-32002` 对应 `Unavailable`，仅在幂等且有剩余预算时才会重试。
- `Unavailable`、解码为 `Unavailable` 的 `*rpc.Error` 及传输层 `rpc.HTTPError` 502/503/504 归类为可重试瞬时故障，多错误 `Join` 树按 fail-closed 判定。

完整用法见 [配合 `governance.Policy` 熔断与瞬时重试](../api/go/errors.md#4-配合-governancepolicy-熔断与瞬时重试)。

## 一组服务共同启动和退出

所有监听器就绪后，调用 `discovery.RegisterGroup(ctx, registry, instances)`。每个实例使用不同的 ID，URL 显式写出端口。假设按 A、B、C 的顺序注册，C 注册失败，客户端会先撤回 B，再撤回 A。若已经全部注册成功，任一心跳失败都会停止同组心跳并撤回全组。

退出时调用 `Close()`，或等 `Done()` 关闭后再调用 `Close()` 读取合并错误。重复调用不会再次注销。只有一个实例且也需要核实注册归属时，用 `discovery.VerifyOwnership.RegisterScoped`。切换前请[核对丢失的注册回执](discovery.md#核对丢失的注册回执)。

在包级 `RegisterGroup` 直接传入 `*discovery.Consul` 或 `*discovery.Nacos` 时，客户端在注册每个实例前检查其是否被占用，发现冲突便回滚。写入时会在元数据中加入本组的 `hf_group_owner` 标记。因此，即使 C 只是丢了写入回执，客户端也能先查 C、B、A，只删除仍属于本组的记录。包级函数收到自定义 `Registry` 或包装过的客户端时只回滚已确认成功的 A 和 B，C 需要调用方核对。

两种策略都需要独占注册键。选择 `VerifyOwnership` 时，还要确认客户端有完整的目录读取权限。

- Consul 按同一代理上的服务 ID 查询 `/v1/agent/service/{ID}`，检查范围包括健康检查失败的实例。
- Nacos HTTP v1 要能读取服务与实例目录。命名空间、分组、服务、默认集群和 IP 端口共同确定实例。禁用实例仍可能占用地址，改元数据 ID 也不能复用地址。目录每页最多 1,000 条，若响应截断或满页且未命中，客户端会报错，以免新增后无法核对。

整组撤回共用独立的 3 秒超时。权限不足、响应不完整或注册中心失联时，检查合并错误，待恢复后核对实际登记。查询和删除之间没有原子锁，仍可能发生并发抢占或服务端迟到的写入。确认旧记录已清理后再复用注册键。
