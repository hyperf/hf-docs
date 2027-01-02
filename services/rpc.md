# RPC 服务与客户端

[开发手册](../README.md) · [服务注册与发现](discovery.md) · [指标与追踪](observability.md)

在已有 HTTP 应用里提供跨服务接口，最直接的做法是把方法注册到 `POST /rpc`。服务端按请求体中的 `method` 选择要执行的函数。两端都是 Go 时，可以共用请求和响应类型。

如果要对接已有服务，先确认对方使用的协议。同样是 JSON，HTTP 请求、顺序 TCP 帧和多路复用帧也需要不同的入口。

| 现有接口 | 从这里开始 |
| --- | --- |
| HTTP JSON-RPC | [创建服务](#创建服务) · [按类型定义方法](#定义类型化方法) · [重试时切换节点](#强类型调用切换节点) |
| PHP Hyperf `multiplex.default` | [PHP 调 Go](#php-hyperf-调用-go-服务) · [Go 调 PHP](#go-调用-php-hyperf-服务) · [双向联调](#在本机验证双向互通) |
| PHP Hyperf `jsonrpc-tcp-length-check` | [顺序 TCP 的分帧配置](#tcp-与-grpc) |
| 已有 Protobuf 契约 | [gRPC 服务](#grpc-服务) |

## 创建服务

~~~bash
hf new --with rpc,metrics api example.org/api
cd api
hf make service greeting
hf make rpc billing
hf check .
hf build .
./dist/app serve 127.0.0.1:19504
~~~

`--with rpc` 提供 JSON-RPC 服务器、`/rpc` 路由和 `/app/ping` 方法。`metrics` 启用[指标和追踪](observability.md)。两个生成命令都复用同一个 `*rpc.Server`，用途不同。

| 命令 | 新增 RPC 方法 | 适用场景 |
| --- | --- | --- |
| `hf make service greeting` | `/greeting/run` | 同一段业务逻辑还要供 HTTP、命令或任务调用 |
| `hf make rpc billing` | `/billing/echo` | 单独提供一个 RPC 方法和配套客户端 |

在另一个终端进入 `api` 目录。先用生成的客户端调用 `billing`，再用 `curl` 查看怎样直接请求 `greeting`。

~~~bash
./dist/app rpc billing http://127.0.0.1:19504/rpc '深圳 42'
curl -sS http://127.0.0.1:19504/rpc \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"/greeting/run","id":1,"params":{"text":"你好"}}'
~~~

第一条命令输出 `{"service":"billing","text":"深圳 42"}`。第二条响应的 `result.value` 为 `rpc:greeting:你好`，`id` 与请求一致，`context` 包含关联信息。

两条命令都发往同一个地址。URL 要写到 `/rpc`，具体方法放在请求体里。示例没有身份认证，部署前请为 RPC 入口配置鉴权，并按方法授权。

## 定义类型化方法

下面实现一个库存查询。客户端传入商品编号 `A1`，服务端返回可用库存 12。换成其他编号，服务端返回业务错误 `-32004`。将以下代码写入 `modules/app/quote.go`。

~~~go
package app

import (
	"context"
	"github.com/hyperf/hf/rpc"
)

type StockRequest struct {
	SKU string `json:"sku"`
}

type StockResult struct {
	Available int `json:"available"`
}

//hyperf:rpc /stock/find
func FindStock(ctx context.Context, in StockRequest) (StockResult, error) {
	if err := ctx.Err(); err != nil {
		return StockResult{}, err
	}
	if in.SKU != "A1" {
		return StockResult{}, &rpc.Error{Code: -32004, Message: "Unknown SKU"}
	}
	return StockResult{Available: 12}, nil
}

func QueryStock(ctx context.Context, client *rpc.Client, sku string) (StockResult, error) {
	return rpc.Invoke[StockRequest, StockResult](
		ctx, client, "/stock/find", StockRequest{SKU: sku}, true,
	)
}
~~~

停止旧服务，在项目目录执行 `hf generate .`，然后用 `go run . serve 127.0.0.1:19504` 启动更新后的服务。用位置参数调用，预期 `result.available` 为 12。

~~~bash
curl -sS http://127.0.0.1:19504/rpc \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":"req-1","method":"/stock/find","params":["A1"]}'
~~~

`//hyperf:rpc` 让装配器注册方法。手工装配时，在启动期间调用 `rpc.Register(server, "/stock/find", FindStock)`。两种方式选一种，避免重复注册同名方法。

上例用位置参数 `["A1"]`，改成命名参数 `{"sku":"A1"}` 也能得到相同的结果。写契约时要注意以下约束。

- 请求和响应都用结构体。字段须导出、不能嵌入，逐个写明唯一的 `json` 字段名。支持字符串、布尔、数值和嵌套值结构体。
- 所有参数都必填。命名参数区分大小写，位置参数按字段声明顺序匹配。嵌套结构体始终用 JSON 对象。缺失、额外、重复或值为 `null` 的字段都会被拒绝。

若需要可空字段、自定义编码或动态 JSON 结构，用 `Server.Handle` 接收原始参数并自行验证。该入口只处理带字符串或整数 `id` 的单次请求，不支持批量请求和通知。

## 超时与错误

本地拒绝不会提前结束熔断。可按[半开探测示例](governance.md#判断半开探测是否有效)核对实际发出的请求数和调用方的错误。

生成的 `rpc billing` 客户端默认只尝试一次，超时为 2 秒。使用 `rpc.Invoke` 时，最后一个参数表示操作是否幂等。只有能够安全重放的操作才传 `true`。`client.Policy.Attempts` 包含首次尝试，所有尝试和退避共用同一时间预算。

`rpc.Client.Next` 在每次尝试时都要返回可信的完整端点，可接入[动态节点池](discovery.md)。排查失败时先看 HTTP 状态。即使 HTTP 返回 200，也要检查响应体中的 `error`。

| 看到的结果 | 应检查的内容 |
| --- | --- |
| HTTP 413 或 415 | 检查请求大小及 `Content-Type`。RPC 消息上限为 1 MiB，Web 层还可能设置更小的限制 |
| HTTP 200 且有 `error` | 读取 RPC 错误。未知方法为 `-32601`，参数错误为 `-32602`，超时为 `-32001` |
| `errors.As(err, &remote)`，其中 `remote` 为 `*rpc.Error` | 根据 `remote.Code` 分支处理。只将允许公开的错误信息放入 `rpc.Error` |
| `errors.Is(err, rpc.ErrProtocol)` | 核对响应 ID、版本和字段类型，检查两端契约是否一致 |

客户端对标记为幂等的操作，可在策略允许时重试部分传输错误及 HTTP 502、503、504。业务错误和契约不匹配应直接处理。调用方取消不会撤销下游已提交的操作。即使响应中的业务值正确，超过总期限也不能作为调用成功的依据。写入超时后请先[核对服务端是否已经提交](governance.md#判断超时后的调用结果)。

## 强类型调用切换节点

库存查询可以安全重试。假设有两个库存服务，A 暂时不可用，B 正常。下面的测试让第一次尝试命中 A，收到 503 后摘除 A，再向 B 查询。

继续使用上面的 `StockRequest` 和 `StockResult`。`rpc.InvokeWithPool` 每次尝试都从同一节点池选址，检查响应类型后才向池报告结果。客户端无需设置 `Next`。在实际应用中，启动时建好节点池与熔断器，供后续调用复用。

将测试保存为 `modules/app/quote_test.go`。两个端点都用 `httptest` 在本机启动。

~~~go
package app

import (
	"net/http"
	"net/http/httptest"
	"testing"
	"time"

	"github.com/hyperf/hf/discovery"
	"github.com/hyperf/hf/governance"
	"github.com/hyperf/hf/rpc"
)

func TestStockFailover(t *testing.T) {
	a := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusServiceUnavailable)
	}))
	defer a.Close()
	server, err := rpc.NewServer(time.Second, nil)
	if err != nil {
		t.Fatal(err)
	}
	if err := rpc.Register(server, "/stock/find", FindStock); err != nil {
		t.Fatal(err)
	}
	b := httptest.NewServer(server)
	defer b.Close()

	pool, err := discovery.NewResilient(1, 10*time.Second)
	if err != nil {
		t.Fatal(err)
	}
	if err := pool.Replace([]discovery.Node{
		{URL: a.URL + "/rpc", Weight: 3},
		{URL: b.URL + "/rpc", Weight: 1},
	}); err != nil {
		t.Fatal(err)
	}
	breaker, err := governance.NewWindowBreaker(5, time.Minute, 15*time.Second)
	if err != nil {
		t.Fatal(err)
	}
	client := &rpc.Client{
		Timeout: 2 * time.Second,
		Policy:  governance.Policy{Attempts: 2, Backoff: 10 * time.Millisecond, Breaker: breaker},
	}
	got, err := rpc.InvokeWithPool[StockRequest, StockResult](
		t.Context(), client, "/stock/find", StockRequest{SKU: "A1"}, true, pool, nil,
	)
	if err != nil || got.Available != 12 {
		t.Fatalf("库存查询失败，结果 %v，错误 %v", got, err)
	}
	if next, err := pool.Next(); err != nil || next.URL != b.URL+"/rpc" {
		t.Fatalf("预期仅 B 可用，实际 %v，错误 %v", next, err)
	}
}
~~~

运行 `go test -race -count=1 -v ./modules/app -run '^TestStockFailover$'`。测试通过时，两次尝试共用一个请求 ID 和 2 秒总期限。可以对照下面的过程理解两个断言。

| 时刻 | 节点池 | 调用结果 |
| --- | --- | --- |
| 第一次尝试 | 权重 3∶1，先选 A | A 返回 503，达到一次故障的隔离阈值，摘除 10 秒 |
| 退避 10 毫秒后 | 只有 B 可用 | B 返回库存 12，服务熔断器记录一次成功 |
| 再次调用 `pool.Next()` | A 仍在冷却 | 只能选到 B |

`InvokeWithPool` 最后三个参数依次是是否幂等、节点池和退避函数。没有幂等保证的写入传 `false`，只尝试一次。节点池为 `nil` 时返回 `discovery.ErrInvalid`。退避函数传 `nil` 沿用固定间隔，或传入已校验的[指数退避函数](governance.md#rpc-失败后切换节点)。若只需自定义选址，仍可用 `rpc.Invoke`。旧应用要先升级随附框架再使用新接口。

退避结束后，节点池会重新检查[快照时限](discovery.md#限制旧地址的使用时间)。非空列表过期后若未续期，返回 `discovery.ErrStaleSnapshot`。列表为空或有效期内没有可用、可探测的节点时，返回 `discovery.ErrNoNodes`。这两种情况下都不会发送下一次请求，也不会回退到 `client.Next`。

响应 ID 不匹配或结果字段类型不符时，返回响应类型的零值和 `rpc.ErrProtocol`，默认计为依赖故障且不重试。普通业务错误保留 `*rpc.Error`，默认不会摘除节点。

### 幂等 RPC 重试换址

上例中，A 一次失败就会被摘除。如果要求连续失败两次才摘除，而 A 又有较高权重，那么在节点列表刷新前，重试可能再次命中已停止接单的 A。要让重试优先选择其他地址，可在建池时开启以下选项。

~~~go
pool, err := discovery.NewResilient(2, time.Minute)
if err != nil {
	t.Fatal(err)
}
pool.SetPreferDifferentNodeOnRetry(true)
~~~

在上面的 `TestStockFailover` 中，用这段代码替换建池和紧随其后的错误检查。把 A 的权重从 3 改为 5，B 仍为 1。此时一次失败还不会隔离 A，因此删除最后检查 `pool.Next()` 的 `if` 块，保留库存断言。每次重跑测试都会创建新池。

| 选项 | 两次尝试 | 结果 |
| --- | --- | --- |
| 默认关闭或传 `false` | A → A | 两次 HTTP 503，达到隔离阈值，库存断言失败 |
| 传 `true` | A → B | A 只失败一次，B 返回库存 12，测试通过 |

`client.CallWithPool` 和 `rpc.InvokeWithPool` 都会读取这个设置。单独开启时，首次照常选址，重试时优先避开上一次尝试的完整 URL。若没有其他合格节点，仍可重试原节点，但不能绕过隔离、探测限制或[快照时限](discovery.md#限制旧地址的使用时间)。新的调用仍按权重选址，可能再次命中 A。传 `false` 可随时关闭。

换址只改变候选地址，请求 ID、总期限、尝试次数、退避和[限流与熔断规则](governance.md#rpc-失败后切换节点)都保持不变。只有能安全重放的操作才应启用重试。

要验证 Go 调用 PHP 的行为，按[本机联调](#在本机验证双向互通)准备环境，在框架源码根目录执行 `bash .github/checks/services/services-check.sh php`。查看 `TestHyperfTypedPool`。Go 客户端在已摘流的 A 返回 503 后改向 B 查询报价。B 使用 Swoole 和 PHP Hyperf 3.2.9 的 `DataFormatter` 返回响应。选址与重试由 Go 客户端完成。

### 重试优先未尝试的节点

若 A 和 B 都返回 503，只避让上一次的地址可能让第三次尝试又回到 A。要让库存查询有机会到达健康的 C，可继续修改上节的 `TestStockFailover`。用下面的代码替换从 `b := httptest.NewServer(server)` 到 `pool.Replace` 错误检查结束的部分。

~~~go
b := httptest.NewServer(a.Config.Handler)
defer b.Close()
c := httptest.NewServer(server)
defer c.Close()

pool, err := discovery.NewResilient(2, time.Minute)
if err != nil {
	t.Fatal(err)
}
pool.SetPreferUntriedNodesOnRetry(true)
if err := pool.Replace([]discovery.Node{
	{URL: a.URL + "/rpc", Weight: 5},
	{URL: b.URL + "/rpc", Weight: 1},
	{URL: c.URL + "/rpc", Weight: 1},
}); err != nil {
	t.Fatal(err)
}
~~~

把 `Attempts` 改为 3。如果从最初的双节点示例开始修改，还要删除末尾检查 `pool.Next()` 的 `if` 块。运行 `go test -race -count=1 -v ./modules/app -run '^TestStockFailover$'`，然后只替换开关那一行再运行。按上面的入池顺序和默认平滑加权轮询，结果如下。

| 开关 | 选址顺序 | 结果 |
| --- | --- | --- |
| `pool.SetPreferUntriedNodesOnRetry(true)` | A → B → C | 前两次返回 503，C 返回库存 12，测试通过 |
| `pool.SetPreferDifferentNodeOnRetry(true)` | A → B → A | 最后一次仍返回 503，库存断言失败 |

`SetPreferUntriedNodesOnRetry` 默认关闭。开启后，`CallWithPool` 和 `InvokeWithPool` 依次尝试以下策略。每一步都只考虑当前可用或可探测的节点。

1. 优先尝试本次调用尚未使用过的完整 URL。
2. 如果都试过，优先避开上一次的 URL。
3. 如果仍无备选，按原有健康规则选址。

不同 URL 可能指向同一后端。这一策略不保证遍历所有节点，也不能替代写入去重。

上节的 `TestHyperfTypedPool` 还会用权重为 9∶2∶1 的三个节点验证报价。两个已摘流的 Go 端点先后返回 503，第三次尝试到达 PHP Hyperf 端点。

## RPC 服务摘流

从 Nacos 注销 A 后，注册中心的目录可能已经清空，但 PHP 客户端仍持有 A 的地址。此时要让 A 拒绝新业务，同时给已接纳的调用留出时间写回响应。完整下线顺序见[滚动更新和停机预算](deployment.md#滚动更新和停机预算)。

选择摘流入口时，看请求由谁接收。一个进程有多个入口时，需要分别摘流。

| 请求入口 | 调用 |
| --- | --- |
| HF 应用的 `app.HTTP` | `app.BeginDrain()` |
| [直接挂载的 HTTP RPC 服务](#独立-http-服务摘流) | `srv.BeginHTTPDrain()` |
| [顺序 TCP 服务](#顺序-tcp-服务摘流) | `server.BeginTCPDrain()` |
| [多路复用服务](#多路复用服务摘流) | `server.BeginDrain()` |

自行管理 HF 应用时，在旧实例上调用 `app.BeginDrain()`。它单向生效，重复调用安全。摘流期间保持监听，分别核对 HTTP 入口和 RPC 处理器的记录。

| 请求 | HTTP 入口 | 业务处理器 |
| --- | --- | --- |
| 开始摘流前已经进入的报价请求 | 仍可正常返回 200 | 继续执行，仍受原有取消信号和超时限制 |
| 开始摘流后发到 A 的新报价请求 | 返回 503 和 `Cache-Control: no-store` | 不执行 |
| 已注册的就绪和存活探针 | `GET /readyz` 返回 503，`GET /healthz` 仍可响应 | 不执行报价业务 |

PHP Hyperf 3.2.9 的默认 `jsonrpc-http` 传输层把非 200 响应转换成空字符串。上述 503 在 `ServiceClient` 侧表现为 `Hyperf\RpcClient\Exception\RequestException`，消息为 `Invalid response.`，错误码为 0。仅凭这个异常无法判断 HTTP 状态或业务是否执行。用请求 ID 核对提供方的入口记录和业务记录，写请求要先查操作结果或依靠幂等键去重。

`app.BeginDrain()` 不负责注销实例、关闭监听器或等待处理器结束。

在 HF 框架源码根目录执行 `go test -race -count=1 -v ./rpc -run '^TestRPCDrain$'`，无需注册中心。测试通过表示已接纳的两次调用中一次完成、另一次收到调用方取消，摘流后的新请求未进入处理器。要验证常驻 PHP 客户端，参见 [Nacos 刷新失败时的旧地址](discovery.md#nacos-刷新失败时的旧地址)。

### 独立 HTTP 服务摘流

使用 `mux.Handle("/rpc", srv)` 或 `http.Server{Handler: srv}` 直接挂载 `*rpc.Server` 时，调用 `srv.BeginHTTPDrain()`。它只对该实例的 `ServeHTTP` 生效，与 `app.BeginDrain()` 相互独立，不影响直接调用的 `Dispatch`、`Respond`、`RespondHTTP` 或顺序 TCP、多路复用监听器。

| 摘流时请求所处的阶段 | 服务端行为 |
| --- | --- |
| 新到达的 POST | 返回 HTTP 503 和 `Cache-Control: no-store`，RPC 处理器不主动读取正文。非 POST 仍返回 405 |
| 正在读取请求体 | 尚未计入在途请求。读完后再次检查准入，已摘流则返回 503。读取失败返回 400，超过 1 MiB 返回 413 |
| 已接纳 | 继续执行，直到响应的 `Write` 返回或放弃写入。业务错误仍由 HTTP 200 携带 JSON-RPC `error` 返回 |

为复用 HTTP/1.x 连接，Go 的 `net/http` 可能先读取并丢弃部分请求体。客户端上传较慢时，收到 503 的时间也可能推迟。和应用 HTTP 入口一样，PHP Hyperf 3.2.9 的默认 `jsonrpc-http` 客户端会把 503 转换为错误码 0、消息为 `Invalid response.` 的 `RequestException`，不能据此重放写入。

摘流单向生效。重复调用返回同一个只读通道。没有已接纳的请求时，通道立即关闭。关闭只表示在途请求已结束，不保证对端已收包，也不等待拒绝响应、尚未读完的请求或外层中间件。

下例假设 `httpSrv` 是专用于该 RPC 服务的 `*http.Server`。在处理器外调用，最多等 3 秒，再用 5 秒总预算中的剩余时间关闭 HTTP 服务。若共享监听器，`Shutdown` 会同时停止其他路由。

~~~go
func stopRPC(srv *rpc.Server, httpSrv *http.Server) error {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    select {
    case <-srv.BeginHTTPDrain():
    case <-time.After(3 * time.Second):
    }
    if err := httpSrv.Shutdown(ctx); err != nil {
        return errors.Join(err, httpSrv.Close())
    }
    return nil
}
~~~

强制关闭连接可能截断响应。处理器须响应请求上下文的取消。释放共用资源前，确认处理器已退出。

在 HF 框架源码根目录执行 `go test -race -count=1 -run '^TestHTTPDrain$' ./rpc`。按[本机联调](#在本机验证双向互通)准备隔离的 `HYPERF_PHP_HOME` 后执行 `make consul-interop`。`TestHyperfConsulClient` 中，A 先返回正常报价和已接纳的业务错误，再拒绝新请求，处理器只执行两次。A 仍在监听且尚未注销时，[Consul HTTP 就绪检查](discovery.md#consul-http-就绪检查)收到 503，Go 和同一个 PHP 客户端都观察到空表。随后注销 A，注册使用默认 TCP 检查的 B，PHP 客户端自动发现 B。

## PHP Hyperf 调用 Go 服务

使用 Hyperf 的 `multiplex.default` 客户端时，保留 JSON 打包器和服务名，将节点指向独立的 TCP 监听地址。此协议使用 `path` 和 `data`，与顺序 JSON-RPC 监听器分开部署。用 `go doc github.com/hyperf/hf/rpc.MultiplexServer.BeginDrain` 确认项目的框架版本支持下例中的摘流操作。

将以下代码保存为 `cmd/echo/main.go` 并运行 `go run ./cmd/echo`。在同机的 PHP 客户端中把 `ExampleService` 的节点设为 `127.0.0.1:19505`，调用 `echo('hello')` 应得到字符串 `hello`。按 Ctrl+C 结束服务。

~~~go
package main

import (
    "context"
    "encoding/json"
    "errors"
    "log"
    "net"
    "os"
    "os/signal"
    "syscall"
    "time"

    "github.com/hyperf/hf/rpc"
)

func echo(ctx context.Context, req rpc.MultiplexRequest) (rpc.MultiplexResult, error) {
    var out rpc.MultiplexResult
    fields, err := rpc.Object(req.Context)
    var trace string
    if err == nil && json.Unmarshal(fields["trace"], &trace) == nil && trace != "" {
        out.Context, _ = json.Marshal(map[string]string{"trace": trace})
    }
    var args []*string
    if json.Unmarshal(req.Data, &args) != nil || len(args) != 1 || args[0] == nil {
        return out, &rpc.Error{Code: 400, Message: "Expected one string"}
    }
    out.Value = *args[0]
    return out, nil
}

func main() {
    shutdown, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()
    server, err := rpc.NewMultiplexServer(2 * time.Second)
    if err != nil {
        log.Fatal(err)
    }
    if err := server.Handle("/example/echo", echo); err != nil {
        log.Fatal(err)
    }
    ln, err := net.Listen("tcp", "127.0.0.1:19505")
    if err != nil {
        log.Fatal(err)
    }
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    done := make(chan error, 1)
    go func() { done <- server.ServeTCP(ctx, ln, 64, 8, time.Minute) }()
    select {
    case err = <-done:
    case <-shutdown.Done():
        select {
        case <-server.BeginDrain():
        case <-time.After(3 * time.Second):
            log.Print("drain deadline reached")
        }
        cancel()
        err = <-done
    }
    if err != nil && !errors.Is(err, context.Canceled) {
        log.Fatal(err)
    }
}
~~~

处理器自行解码 `Data`、`Extra` 和 `Context`。示例只从请求上下文取出非空字符串 `trace` 并返回。业务错误用 `*rpc.Error` 表示，`Data` 可传 JSON 对象或数组。这里只支持 JSON，不提供 PHP 序列化或自动鉴权。

| 约束 | 上例的设置与行为 |
| --- | --- |
| 并发 | 最多 64 条连接，每条连接最多 8 个并发处理器。超出单连接处理额度时默认返回 `-32000`，心跳仍可用 |
| 通道 | 通道 0 只接受 `ping` 并回复 `pong`，其他载荷会关闭连接。各请求沿原通道返回，保留载荷中的 `id`，完成顺序可以不同 |
| 大小 | 单个 JSON 请求或响应不超过 1 MiB，整帧长度上限为 2 MiB（含通道号） |
| 解码深度 | PHP 默认深度为 512。包括响应外层在内，数组和对象最多嵌套 511 层。超限或含未配对的 UTF-16 转义时默认返回 `-32603` |
| 超时 | 每次读写的期限为 1 分钟，处理器预算为 2 秒。断连或停服会取消处理器上下文，停服时等待处理器退出 |

调用下游时要传递 `ctx`，让处理器能及时响应取消。Go 客户端可用 [`wire.NewMux`](#go-调用-php-hyperf-服务)。

### 多路复用服务摘流

上例收到 Ctrl+C 或 SIGTERM 后，先调用 `server.BeginDrain()` 停止接纳新调用。此操作对该服务器的所有连接单向生效。它不关闭监听器，也不影响其他服务器、HTTP 应用或顺序 JSON-RPC 监听器。

- 已接纳的调用继续执行，仍受原有超时和断连取消约束。
- 现有连接和新连接上的后续请求先做格式校验。校验通过后，即使并发额度已满，也优先返回 `-32002 Server draining`，不查找路由、不执行处理器。响应沿原通道返回，保留 `id`，默认 `error.data` 和 `context` 均为 `[]`。可用 [`ProtocolErrors`](#业务错误上下文与协议迁移) 的键 `-32002` 自定义错误。
- 连接保持期间，通道 0 仍可收发心跳。收到 `pong` 只能确认连接可用。

重复调用 `BeginDrain()` 返回同一个只读通道。所有已接纳调用的响应写完或放弃写入后，通道关闭。没有在途调用时立即关闭。它不等待拒绝帧、心跳或对端确认。处理器内可以发起摘流，但不能同步等待自己的响应完成。

上例最多等 3 秒就取消 `ServeTCP` 的上下文，关闭监听器和连接，并等处理器退出。这个期限只限制摘流等待时间。若处理器忽略取消，停机仍可能超时。

PHP Hyperf 3.2.9 的 `multiplex.default` 客户端收到默认摘流响应时会抛出错误码为 `-32002` 的 `RequestException`。传输层的 `retry_count` 默认是 2，仅连接失败或通道关闭可能触发传输重试，协议拒绝不会触发。业务处理器也能返回同一个错误码，不能只凭 `-32002` 推断写入没有执行。结果不明时，先核对写入记录或使用幂等键去重，再决定是否重试。

在 HF 框架源码根目录运行 `go test -race -count=1 -v ./rpc -run '^TestMultiplexDrain$'` 验证摘流。要用真实 PHP 客户端检查请求和响应，参见[在本机验证双向互通](#在本机验证双向互通)。

### 业务错误上下文与协议迁移

处理器可以在成功和公开业务错误两种响应里，通过 `MultiplexResult.Context` 返回筛选过的 JSON 对象或数组。服务端不会自动复制请求字段。省略上下文、内部错误、超时、panic 或非法响应时，响应上下文为 `[]`。

升级时要检查同时返回 `Context` 和 `*rpc.Error` 的分支。即使用 `%w` 包装，只要 `errors.As` 可以匹配到有效的 `*rpc.Error`，这些字段仍可能发给对端。先排除令牌等敏感信息。

例如在通道 7 发送以下请求，空参数列表会触发上例的业务错误。

~~~json
{"id":"r1","path":"/example/echo","data":[],"context":{"trace":"demo-1","extra":"omit"}}
~~~

通道 7 上的响应保留请求 ID 和 `trace`，不包含 `extra`。

~~~json
{"id":"r1","error":{"code":400,"message":"Expected one string","data":[]},"context":{"trace":"demo-1"}}
~~~

核对 PHP 端时同时检查响应帧和异常。Hyperf 的 `DataFormatter::fetch` 在成功分支写入上下文，在错误分支直接抛出 `RequestException`。需要读取错误上下文时，在调用 `fetch` 前从已解包的响应读取 `context`，按调用隔离，勿沿用上一次成功调用的值。

`rpc.NewMultiplexServer` 保留严格的请求校验。缺少 `id` 默认返回 `-32600`，`context: null` 返回 `-32602`，路径按注册串精确匹配，未命中返回 `-32601`。迁移旧服务时，可按需替换上例的构造调用。

~~~go
server, err := rpc.NewMultiplexServerWithOptions(2*time.Second, rpc.MultiplexOptions{
    AllowMissingID:   true,
    AllowNullContext: true,
    AddLeadingSlash:  true,
    ProtocolErrors: map[int]rpc.Error{
        rpc.InvalidRequest: {Code: 400, Message: "Invalid request"},
        rpc.MethodNotFound: {Code: 404, Message: "Not found"},
        rpc.InternalError:  {Code: 500, Message: "Internal error"},
    },
})
~~~

示例中的三个选项分别为缺失的 `id` 补 `null`，将空值 `context` 转为 `[]`，给没有前导斜线的路径补上 `/`。例如 `{"path":"example/echo","data":["ok"],"context":null}` 会命中上例，响应的 `id` 为 `null`。

错误映射只作用于框架错误，业务错误保留处理器给出的代码、消息和数据。映射后的响应若超过 1 MiB，会退回原协议错误。若旧客户端需要特定异常字段，用 `rpc.Error.Data` 显式配置可公开的 JSON，避免返回内部异常和堆栈。

## Go 调用 PHP Hyperf 服务

PHP 端启用 `hyperf/rpc-multiplex` 的 `multiplex.default` 协议，将 TCP 监听器的接收回调交给 `Hyperf\RpcMultiplex\TcpServer::onReceive`，分帧采用 `Hyperf\RpcMultiplex\Constant::DEFAULT_SETTINGS`。服务注册名为 `ExampleService`，方法 `echo(string $message): string` 原样返回参数，并保留请求上下文中的 `trace`。先核对实际注册路径为 `/example/echo`。

用 [`wire.NewMux`](../api/go/rpc.md#rpcwire) 在同一条 TCP 连接上复用多个请求。创建成功后由 `Mux` 接管连接，调用结束时关闭 `Mux`。

在 HF 应用中将以下代码保存为 `cmd/mux-call/main.go`。运行 `go run ./cmd/mux-call 127.0.0.1:19505`，地址换成 PHP 服务的监听地址。程序先检查心跳，再发起一次调用，预期输出 `你好 demo-1`。也可先启动[上面的 Go 回显示例](#php-hyperf-调用-go-服务)检查调用代码。

~~~go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"net"
	"os"
	"time"

	"github.com/hyperf/hf/rpc/wire"
)

func main() {
	if len(os.Args) != 2 {
		log.Fatal("usage: mux-call host:port")
	}
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	if err := call(ctx, os.Args[1]); err != nil {
		log.Fatal(err)
	}
}

func call(ctx context.Context, addr string) error {
	conn, err := (&net.Dialer{}).DialContext(ctx, "tcp", addr)
	if err != nil {
		return err
	}
	mux, err := wire.NewMux(conn, 8)
	if err != nil {
		conn.Close()
		return err
	}
	defer mux.Close()
	if err := mux.Ping(ctx); err != nil {
		return err
	}

	const request = `{"id":"r1","path":"/example/echo","data":["你好"],"context":{"trace":"demo-1"}}`
	raw, err := mux.Call(ctx, []byte(request))
	if err != nil {
		return err
	}
	var reply struct {
		ID      string
		Result  *string
		Error   *struct{ Code int }
		Context struct{ Trace string }
	}
	if err := json.Unmarshal(raw, &reply); err != nil {
		return err
	}
	if reply.ID != "r1" {
		return fmt.Errorf("unexpected response ID")
	}
	if reply.Error != nil {
		return fmt.Errorf("RPC error %d", reply.Error.Code)
	}
	if reply.Result == nil || reply.Context.Trace != "demo-1" {
		return fmt.Errorf("unexpected echo response")
	}
	fmt.Println(*reply.Result, reply.Context.Trace)
	return nil
}
~~~

多个协程可以共用一个 `Mux`。连接交给 `NewMux` 后，所有读写都通过它进行，最后由持有方调用 `Close`。

`Mux` 只按帧通道分发字节。每次调用都要生成独立的 JSON `id`，收到响应后先核对 `id`，再检查 `error`。超出 JavaScript 安全整数范围的业务编号可用字符串传递。`Call` 的 Go 错误只反映传输和调用状态。PHP 异常可能带有类名和消息，返回给外部前要筛选。

心跳使用通道 0，与普通请求共用并发额度。额度用尽时 `Call` 或 `Ping` 会返回 `wire.ErrBusy`。请求写完后若等待响应时上下文被取消，`Mux` 会丢弃该通道的迟到结果，远端操作仍可能完成。写帧中断或等待心跳超时可能关闭整条连接。断连后显式重建，先核对写入结果再决定是否重试。

切换服务端时，先在相同请求上比较以下行为。表中数字是响应载荷里的 RPC 错误码。

| 请求 | Go 默认服务端 | PHP Hyperf 3.2.9 服务端 |
| --- | --- | --- |
| 省略 `id`，路径和参数有效 | 返回 `-32600` | 执行方法，响应 `id` 为 `null` |
| 未注册的路径 | 返回 `-32601`，上下文为 `[]` | 返回 `404`，错误数据为 `null`，带回本次上下文 |
| `echo` 缺少必填参数 | 由处理器判断，上例返回 `400` | 参数绑定失败时返回 `400`，错误数据包含异常类、代码和消息 |

### 在本机验证双向互通

在 Linux x86-64 的 HF 框架源码根目录操作。需安装 Go、支持竞态检测的 C 工具链、Make、Python 3、curl、sha256sum、tar、xz 和 unzip，并允许下载固定版本的依赖。首次安装时，`HYPERF_PHP_HOME` 必须是尚不存在的绝对路径。以下命令会在临时目录内创建独立的 PHP 运行环境。

~~~bash
work=$(mktemp -d /tmp/hf-interop.XXXXXXXX)
export HYPERF_PHP_HOME="$work/php"
bash php/runtime/setup.sh
~~~

确认安装脚本输出 PHP、Swoole 和 SQLite 的版本后，在同一终端执行互通检查。复测时保留 `HYPERF_PHP_HOME` 指向已安装的环境，只需运行以下命令。

~~~bash
make multiplex-interop
~~~

检查使用本机回环地址和临时端口，无需业务数据库。确认 `TestHyperfMultiplexClient`（PHP 调 Go）与 `TestHyperfMultiplexServer`（Go 调 PHP）都通过。两个方向都要在慢请求尚未返回时收到心跳和快请求的响应，再核对各自的通道、请求标识和上下文。

PHP 调 Go 的测试还会在同一条连接上验证摘流。客户端设置 `retry_count=0`，先收到新调用的 `-32002` 和心跳响应，再收到原有慢调用的结果。Go 回显处理器共执行 4 次，摘流后的调用没有进入处理器。仅建立 TCP 连接或收到 `pong` 不能证明路由和业务响应正确。全部检查结束后可清理本次创建的临时目录。

## TCP 与 gRPC

`rpc.Server.ServeTCP` 可以把已注册的 JSON-RPC 方法暴露在独立的长度前缀 TCP 监听器上，需设置连接数上限和空闲超时。每条连接顺序处理请求，客户端用 `rpc.Exchange` 收发一条消息。HTTP 骨架不会自动开放 TCP 端口。

PHP Hyperf 3.2.9 的 `jsonrpc-tcp-length-check` 使用 4 字节大端长度前缀，长度只计算 JSON 正文。协议名 `jsonrpc` 默认用 `\r\n` 分帧，不能混用。将下例作为 `services.consumers` 中的一项，替换为实际服务名和地址。直接创建 `ServiceClient` 时，第三个参数也要传 `'jsonrpc-tcp-length-check'`，省略时默认使用 HTTP。

~~~php
[
    'name' => 'ExampleService',
    'protocol' => 'jsonrpc-tcp-length-check',
    'nodes' => [['host' => '127.0.0.1', 'port' => 19506]],
    'options' => ['settings' => [
        'open_length_check' => true,
        'package_length_type' => 'N',
        'package_length_offset' => 0,
        'package_body_offset' => 4,
    ]],
]
~~~

### 顺序 TCP 服务摘流

在 `*rpc.Server` 上调用 `BeginTCPDrain()`，该实例的所有 `ServeTCP` 监听器就会停止接纳新调用。此操作不可逆。同一实例的 HTTP、进程内 `Dispatch` 和 `Respond` 不受影响。`multiplex.default` 另用 [`MultiplexServer.BeginDrain()`](#多路复用服务摘流)。

- 服务端读完一帧后才判断是否接纳。空闲连接和未读完的帧不会拖住摘流。每条连接先写完上一笔响应，再读取下一帧。即使客户端提前发送了下一帧，也不能保证它已获接纳。
- 摘流后，新旧连接上合法的方法调用收到 `-32002 Server draining`，保留原 `id` 和请求关联信息，业务处理器不会执行。若 JSON 或请求格式有误、期限已过、方法未注册，或 `params` 缺失或类型不符（必须是数组或对象），仍优先返回原错误。
- 重复调用返回同一个只读通道。所有已接纳帧的响应写完或放弃写入后，通道关闭。它不等待拒绝帧或对端确认，也不关闭监听器。不要在处理器中等待自己的响应。

在处理器外停服。下例假设 `server` 已注册好方法，`ln` 是独立监听器，`stop` 在收到停机信号时取消。用独立上下文控制 `ServeTCP`，先给在途响应最多 3 秒写回，再取消监听并等待其返回。3 秒只限制摘流等待时间，处理器仍需响应取消。

~~~go
func serveTCP(stop context.Context, server *rpc.Server, ln net.Listener) error {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    done := make(chan error, 1)
    go func() { done <- server.ServeTCP(ctx, ln, 64, time.Minute) }()

    select {
    case err := <-done:
        return err
    case <-stop.Done():
    }
    select {
    case <-server.BeginTCPDrain():
    case <-time.After(3 * time.Second):
        log.Print("TCP drain deadline reached")
    }
    cancel()
    if err := <-done; !errors.Is(err, context.Canceled) {
        return err
    }
    return nil
}
~~~

PHP 的 `ServiceClient` 收到摘流错误后抛出 `RequestException`，错误码为 `-32002`。非池化的 `JsonRpcTransporter` 分别对建连和发送调用 `retry(2, …)`，不读取 `retry_count`。收到协议错误不会触发这两处重试。业务方法也可以返回同码错误。写入结果不明时，先核对操作记录或通过幂等键去重，避免重复写入。

在 HF 框架源码根目录运行 `go test -race -count=1 -run '^TestTCPDrain$' ./rpc`。按[本机联调](#在本机验证双向互通)准备隔离的 `HYPERF_PHP_HOME` 后，执行 `bash .github/checks/services/services-check.sh php`。确认 `TestHyperfTCPDrain` 通过。PHP 在同一连接上连续发起 3 次调用，第一笔成功，后两笔收到 `-32002`，Go 处理器只执行一次。

### gRPC 服务

接入 gRPC 需要包含 `grpc` 包的完整框架模块和 grpc-go。默认骨架随附的精简运行时不含该包。保留由 `.proto` 生成的原生客户端和注册函数，用框架的 `grpc.NewClient`、`grpc.NewServer` 创建连接和服务端，分别配置传输凭据。

一元调用的默认超时为 3 秒，单条消息上限默认为 4 MiB。流式调用则要在客户端安装 `StreamClient` 拦截器，在服务端安装 `StreamServer(maxLifetime)`，并给客户端调用上下文设置截止时间。

`CloseSend` 只关闭发送方向。客户端仍要读到 EOF 或终止状态，也可以主动取消上下文。连接可以复用，用完由持有方关闭。服务端可通过 `grpc.Serve` 等待活动请求并按宽限期退出。

### 跨服务结构化错误与 PHP 异常兼容

使用 `github.com/hyperf/hf/errors` 体系时，可以通过对应的协议适配包在 JSON-RPC、PHP Hyperf 遗留服务与 gRPC 之间统一错误语义：

- **JSON-RPC 与 PHP Hyperf 兼容（`errors/rpc`）**：处理器可直接写 `return result, rpcerr.ToError(err)`。要访问 `Code` 或 `Data`，用 `ToRPCError` 并先判空。客户端从 JSON-RPC 响应或 Multiplex 帧中按各自协议提取 `*rpc.Error`，再用 `FromError` 解码为带远端标记的 `*errors.Error`。遇到 PHP Hyperf 3.x 返回的 `400`/`404`/`500` 或 `{"class":"...","code":404,"message":"..."}` 遗留异常载荷时，按外层数字码分类，外层 4xx 不触熔断，业务侧仍可直接从原 `*rpc.Error.Data` 读取 PHP 异常类与业务码。详见 [JSON-RPC 与 PHP 兼容示例](../api/go/errors.md#3-go-互通与-php-hyperf-遗留响应兼容示例)。
- **gRPC 拦截器与详情传播（`errors/grpc`）**：`hf/grpc.NewServer` 与 `hf/grpc.StreamServer` 已自动转换 `*errors.Error`；如需 `WithPanicHandler`、自定义字节上限或客户端自动解码，安装 `UnaryServerInterceptor`、`StreamServerInterceptor`、`UnaryClientInterceptor` 与 `StreamClientInterceptor`，并支持 `WithProtoDetail` 附着任意自定义 protobuf 详情。详见 [gRPC 错误处理（`errors/grpc`）](../api/go/errors.md#errorsgrpc)。
