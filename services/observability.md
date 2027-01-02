# 指标、日志与链路追踪

[开发手册](../README.md) · [RPC 服务](rpc.md) · [异步队列](queue.md) · [部署与停机](deployment.md)

排查一次慢请求时，先看指标，确定耗时集中在哪类操作。再用 `request_id` 查找这次请求的日志，通过 `trace_id` 和父子跨度还原上下游调用。

启用 `metrics` 后，HTTP 进程在 `/metrics` 提供 Prometheus 文本指标，各进程把已完成操作的结构化日志写入标准错误。

## 查看一次请求

~~~bash
hf new --with metrics,rpc monitor example.org/monitor
cd monitor
hf build .
./dist/app serve 127.0.0.1:19506 2>operations.log
~~~

另一终端进入 `monitor` 目录，发起一次 HTTP 请求和一次 RPC 调用。

~~~bash
curl -fsS -H 'X-Request-ID: demo-42' http://127.0.0.1:19506/healthz
curl -fsS http://127.0.0.1:19506/rpc \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":"ping-1","method":"/app/ping","params":{}}'
curl -fsS http://127.0.0.1:19506/metrics | grep '^hf_operations_total'
grep '"request_id":"demo-42"' operations.log
~~~

如果新进程只收到上面的两次调用，第一次抓取时会看到 `role="http"` 和 `role="server"` 各计一次。前者是 `GET /healthz`，后者是 `POST /rpc`。HTTP 中间件会跳过 RPC 入口，由 RPC 服务器单独计数。最后一条命令可查到带有 `demo-42` 的健康检查日志。

抓取 `/metrics` 本身也是一次 HTTP 调用，要到下一次抓取时才能看到它的计数。探针和其他请求也会增加计数。

## 接入 Prometheus

将下面的抓取任务加入 Prometheus 配置的 `scrape_configs`。示例假定采集器与服务在同一网络环境中，可通过回环地址访问。跨容器部署时请换成采集器可达的地址，限制外部对指标端点的访问。

~~~yaml
scrape_configs:
  - job_name: hyperf-api
    metrics_path: /metrics
    static_configs:
      - targets: ["127.0.0.1:19506"]
~~~

| 指标 | 用途 |
| --- | --- |
| `hf_operations_total` | 已完成的操作总数，按 `role` 区分 |
| `hf_operation_errors_total` | 其中失败的操作数 |
| `hf_operation_duration_seconds` | 操作耗时直方图，桶上限为 1 毫秒、10 毫秒、100 毫秒、1 秒和无穷大 |

以下 PromQL 计算最近 5 分钟 RPC 服务端的错误比例。没有请求时比例没有意义，设置告警时应同时检查请求量。

~~~promql
sum(rate(hf_operation_errors_total{job="hyperf-api",role="server"}[5m]))
/
sum(rate(hf_operations_total{job="hyperf-api",role="server"}[5m]))
~~~

判断重试是否增加了下游负担时，比较 `client` 和 `attempt`。前者统计逻辑 RPC 调用，后者统计实际尝试。例如一笔查询在第二次尝试时成功，会让 `client` 增加 1、`attempt` 增加 2。若两者持续拉开差距，检查重试策略、超时和下游节点。

只有接入录制器的操作才会计数。其他角色包括 `sql`、`redis`、`producer`、`consumer` 和 `config`，自定义角色统一归入 `other`。请求 ID、URL、用户和业务参数不会成为指标标签。

计数器在进程重启时重置。独立的 `worker`、`schedule` 及命令进程各有自己的内存与日志。HTTP 的 `/metrics` 无法读取其他进程的计数。如需采集后台进程，可在该进程单独挂载 `signals.Prometheus()` 并管理监听器和退出流程。

## 核对 HTTP 告警与失败数

先区分操作是否成功与是否需要排查异常。以下计数仅涵盖进入观测中间件的普通 HTTP 请求。使用 metrics 模板时可以核对操作数和失败数。异常统计需要接入报告型 Signals 和 `web.ReportFailures`，启用 Sentry 的应用已经包含这层保护。

| 业务结果 | 操作失败数 | 异常事件 |
| --- | --- | --- |
| 正常返回 200 | 不增加 | 无 |
| 直接响应 403、返回 403 错误、鉴权拒绝、校验 422 或映射到自定义 4xx | 加 1 | 无 |
| 截止期限已过，默认响应 408 | 加 1 | timeout |
| 主动取消，默认响应 408 | 加 1 | 无 |
| 未处理的服务端错误，或直接返回 5xx | 加 1 | error |
| 向外传播的 panic | 加 1 | panic |
| 路由前解析 JSON 失败，默认响应 400 | 不增加 | 无 |

异常映射器仍然可以为解析失败生成响应。它发生在全局中间件和三个请求事件之前。要统计这部分流量，需在 HTTP 适配器外层另计。写响应失败可从 `http.RequestTerminated` 的错误判断。

在 `web.App` 中，`web.ReportFailures` 作为全局中间件、路由中间件或直接包裹处理器时，都会按应用映射后的响应判断返回错误。脱离应用单独调用时，没有最终映射结果，只能依据显式 HTTP 错误和原始返回值判断。

原有指标名和标签保留。升级后，Sentry 启用时直接返回 4xx 也会计入操作失败，直接返回 5xx 会生成异常。异常映射器把普通业务错误转成 4xx 后，告警数量可能下降。新旧实例混跑期间按部署版本分别观察操作失败率和 `hf_exceptions_total`，避免把校验失败率当作服务故障率。到期、取消和 panic 仍按原始原因识别。

## 在业务代码中记录耗时

在 `modules/app/preview.go` 添加一个预览接口。`telemetry.Measure` 创建子操作，回调返回错误或抛出 panic 时将该次操作标记为失败。把回调收到的 `ctx` 传给下游，保留请求与父子链路关系。

~~~go
package app

import (
	"context"
	"net/http"

	"github.com/hyperf/hf/telemetry"
	"github.com/hyperf/hf/web"
)

//hyperf:route GET /preview
func Preview(r *http.Request, rec *telemetry.Recorder) (web.Response, error) {
	value, err := telemetry.Measure(r.Context(), rec, "preview", "build", func(ctx context.Context) (string, error) {
		return "ready", ctx.Err()
	})
	if err != nil {
		return web.Response{}, err
	}
	return web.Text(200, value), nil
}
~~~

停止旧服务后，在应用根目录运行以下命令。

~~~bash
hf generate .
go run . serve 127.0.0.1:19506
~~~

在另一个终端执行 `curl -fsS -H 'X-Request-ID: demo-43' http://127.0.0.1:19506/preview`，预期返回 `ready`。回到服务终端，找到 `other` 和 `http` 两条日志。它们的 `request_id` 和 `trace_id` 相同，`other` 的 `parent_span_id` 等于 `http` 的 `span_id`，说明预览操作是这次 HTTP 请求的子操作。

## 关联日志与跨服务追踪

普通 HTTP 入口会校验以下两个关联头。重复或格式不合法时返回 400。关联标识不能用作身份凭证。

| 请求头 | 可接受的值 |
| --- | --- |
| `X-Request-ID` | 1 至 128 个 ASCII 字母、数字或 `_.:-` |
| `traceparent` | W3C 版本 `00`，小写十六进制，Trace ID 和 Span ID 均非零，采样标志为 `00` 或 `01` |

即使 `sampled=false`，操作也会计入指标并写入结构化日志。比较两者时注意单位，日志 `duration_us` 用微秒，Prometheus 直方图用秒。框架日志只记录限定字段。记录业务原因时，可用 `telemetry.Current(ctx).RequestID` 取得请求编号，或用 `telemetry.Correlate(ctx, log)` 创建仅供当前请求使用的日志实例。正文和自定义属性要自行脱敏，避免记录原始负载、口令或数据库连接串。

使用 `github.com/hyperf/hf/errors` 时，`*errors.Error`、`*errors.PanicError`、`errors.Wrap` 与 `errors.Expose` 原生实现 `slog.LogValuer`，传入 `slog` 或 `hf/logger` 后直接输出结构化 `code`、`reason`、`domain`、`message` 和 `meta` 分组；若经标准库 `fmt.Errorf("%w", err)` 或 `errors.Join` 包装，使用 `errors.LogAttr(err)`。主字段取最终分类对应的分支，其他分支仍可在 `errors` 中查看，恢复的 panic 统一记为 `Internal`。配合 `hf/logger` 的 `Channel.Redact` 或 `slog.HandlerOptions.ReplaceAttr` 按键脱敏敏感字段。详见 [结构化日志与字段脱敏](../api/go/errors.md#6-结构化日志与字段脱敏)。

将链路导出到 OpenTelemetry Collector 时，需要引用含 `telemetry/otel` 和 `telemetry/otlp` 的完整框架模块。默认骨架随附的精简运行时不含这两个包。

1. 用 `otlp.New` 创建导出器，填写含完整路径的接收地址，例如 `http://127.0.0.1:4318/v1/traces`。只有数字回环 IP 可以使用明文 HTTP，其他地址须用 HTTPS。
2. 将导出器传给 `otel.NewProvider`，用 `otel.NewRecorder(provider, signals.Observe)` 替换原录制器。OTLP 导出器只发送链路，保留 `signals.Observe` 可继续记录日志和指标。
3. 等请求和后台任务全部退出，在独立的超时上下文中依次调用 `provider.ForceFlush` 和 `provider.Shutdown`。批量导出队列容量有限，采集器长期不可用时可能丢失部分链路。

## 队列与异常关联

跨进程追踪任务时，生产端用 `telemetry.Job` 构造消息，消费端用 `rec.JobHandler` 包装处理器。两端必须使用相同的消息格式。模板的字符串任务已接入，普通注册任务需单独配置。

需要区分异常类型时，调用 `telemetry.NewReportingSignals(log, report)`，把 `signals.Observe` 传给录制器，在进程内复用同一份 `signals`。回调同步执行，应尽快返回。只需日志和指标时，`report` 可传 `nil`。原有 `NewSignals` 的指标输出不变。

| 位置 | 如何接入 | 注意事项 |
| --- | --- | --- |
| HTTP 入口 | 在已写入追踪上下文的中间件内安装 `web.ReportFailures(signals)` | 按[映射后的状态](#核对-http-告警与失败数)区分业务拒绝与服务端故障。保留真实到期与 panic 的分类 |
| 普通任务 | 首次发送用 `rec.PublishJob(ctx, publisher, message)`，消费端用 `rec.JobHandler(signals.GuardJob(handle))` | 保留采样决定和请求编号，不传递原请求的截止时间 |
| 业务操作 | 在需要捕获失败的边界调用 `signals.Guard(ctx, "sql", run)` | 原样返回错误，继续传播 panic。同一处错误只包装一次，避免重复统计 |

若存储按消息内容去重，重投时复用首次构造的完整信封。重新调用 `PublishJob` 会生成新的跨度 ID。

### 升级和回退任务追踪

例如业务任务名为 `title.index.v1`，追踪生产者写入的消息名称为 `hf.trace.v1.title.index.v1`。消费端先还原业务名称和负载，再按普通任务绑定。追踪使用保留前缀 `hf.trace.v1.`，包含前缀在内的名称最多 255 字节。检查按名称路由的适配器、过滤器和监控。这个名称不负责创建新的交换机或 Redis 流，混用格式时按用途分开投递和订阅。

| 生产端 | 普通强类型消费者 | 使用 `JobHandler` 的消费者 |
| --- | --- | --- |
| 普通业务消息 | 原值交付 | 永久失败 |
| 带版本的追踪消息 | 永久失败 | 还原业务值 |
| 旧版追踪积压 | 永久失败 | 还原业务值 |

旧信封没有独立标识。恰好只有 `context` 对象和 `body` 的 JSON 对象作为旧信封保留。请先迁移恰好使用这个形状的业务类型。普通业务值增加其他字段仍按原有 JSON 规则解码。自定义 `Registry.Handle` 接收原始消息，应自行校验格式，或使用 `queue.Register` 绑定类型。

1. 先升级消费者。按普通与追踪格式分开消费，核对实际索引值。历史普通消费者可能误读旧版追踪积压，升级前先暂停混用的消费组。
2. 再升级生产者。核对任务名称和业务键。保留首次写入的原始信封，不能以相同 ID 重新构造追踪信息并覆盖旧信封。
3. 可靠队列将错配记作 `dead/permanent`。核对死信数量、已确认票据和业务状态。处理器配置改正后，按观察到的代次重放原消息。普通驱动若无死信存储，失败会保留未确认消息。
4. 回退时先暂停新版生产者，先用支持新格式的消费者排空新版积压，再回退消费者。旧 Worker 对未注册的新版名称会拒绝，不能靠回退解包。不要在旧版和新版之间反复重投。

### 核对异常计数

异常计数器 `hf_exceptions_total` 按 `role` 和 `kind` 分类，`kind` 可取 `error`、`timeout`、`permanent` 或 `panic`。未采样的操作也参与统计。用 `sum by (role, kind) (rate(hf_exceptions_total[5m]))` 查看各角色的异常速率。需要错误归组、性能事务或定时任务监控时，可接入 [Sentry 独立组件](sentry.md)。
