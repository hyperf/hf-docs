# 应用测试

[开发手册](../README.md) · [创建第一个服务](overview.md) · [生命周期](../core/lifecycle.md)

问候服务有两个入口。改动业务规则后，先用同一个测试检查命令输出和 HTTP 响应，再根据需要补充[测试数据](#准备可复现的测试数据)、[出站请求和通知](#验证出站请求和通知)或 [PATCH 部分更新](#测试-patch-部分更新)的用例。

问候服务的测试沿用[第一个服务](overview.md)里的 `example.org/hello` 模块和 `greeting` 服务，在内存中运行，不占用 TCP 端口。若你的模块名不同，请把示例中的 `example.org/hello` 换成 `go.mod` 里的模块名。要验证多个组件如何配合，可直接[运行组件示例](#运行组件示例)。

## 选择测试边界

| 要验证什么 | 如何运行 |
| --- | --- |
| 业务算法，包括特定输入和失败分支 | 直接调用 Go 函数，通过接口传入测试实现 |
| 配置、依赖注入、路由或切面 | 用 `wired.Build` 构建应用，通过 `app.Call` 或 `app.HTTP` 进入真实调用作用域。有[编译期切面](#测试编译期切面)时用 `hf go test` |
| 监听地址、信号停机或客户端断开 | 启动独立进程，用回环地址请求。内存响应记录器无法模拟真实套接字 |

## 从两个入口验证同一个服务

在应用根目录运行 `go list github.com/hyperf/hf/hftest`。主线新建的离线项目已随附这个包。旧应用升级 CLI 后仍使用原来的运行时，如果找不到包，可用[原生测试入口](#原生测试入口)。

在根目录新建 `greeting_test.go`，只在测试文件中导入 `hftest`。这个测试把配置前缀改为 `shop`，检查两个入口都能读到它，再检查 HTTP 是否拒绝空白文本。

注意命令名的传法。终端里写 `./dist/app service greeting Lin`，把命令名拆成两个词。调用 `c.Call` 时，`"service greeting"` 整体作为一个参数，后面才是业务输入。

~~~go
package main

import (
	"net/http"
	"testing"

	"example.org/hello/wired"
	"github.com/hyperf/hf/hftest"
)

func TestGreeting(t *testing.T) {
	t.Setenv("HF_CFG__SERVICES__GREETING__PREFIX", "shop")
	c := hftest.New(t, wired.Build)
	got, err := c.Call(t.Context(), "service greeting", "Lin")
	if err != nil || got != "command:shop:Lin" {
		t.Fatalf("command = %q, error = %v", got, err)
	}

	for _, tc := range []struct {
		text string
		code int
	}{
		{"Lin", http.StatusOK},
		{" ", http.StatusUnprocessableEntity},
	} {
		rec, err := c.JSON(t.Context(), http.MethodPost, "/services/greeting", map[string]string{"text": tc.text})
		if err != nil {
			t.Fatal(err)
		}
		hftest.AssertStatus(t, rec, tc.code)
		if tc.code == http.StatusOK {
			result, err := hftest.DecodeJSON[struct{ Value string }](rec)
			if err != nil || result.Value != "http:shop:Lin" {
				t.Fatalf("response = %q, error = %v", result.Value, err)
			}
		}
	}
}
~~~

先单独运行 `TestGreeting`，再跑全套竞态检测。后者要求平台支持 Go 竞态检测器，且能使用 C 编译器。

~~~sh
hf check .
go test -run '^TestGreeting$' -v .
go test -race -count=1 ./...
~~~

测试通过时，命令返回 `command:shop:Lin`，HTTP 响应的 `value` 为 `http:shop:Lin`，空白输入返回 422。若出现 `[no tests to run]`，先核对当前目录和测试名。`t.Setenv` 修改进程环境，这个测试不能调用 `t.Parallel()`。

### 生命周期和断言

`hftest.New(t, wired.Build)` 只构建一次应用，构建失败立即停止当前测试。成功后可以通过 `c.App()` 访问容器和 HTTP 处理器。让自己启动的并发调用先退出，测试结束时由 `hftest` 调用 `Close` 并报告清理错误。不要提前关闭容器或连接池。

`c.JSON` 要求请求方法非空，目标形如 `/path?query`。它将输入编码为 JSON。构造请求或编码失败会返回错误，HTTP 4xx 和 5xx 仍会返回可断言的响应。测试自定义请求头、重复键或非法 JSON 时，先用 `httptest.NewRequestWithContext` 构造服务端请求，再调用 `c.Do(req)`。

同样是 422，断言取决于拒绝请求的位置。上例由业务方法拒绝空白输入，没有字段规则码，用 `AssertStatus` 即可。若配置了 [JSON 异常处理](../web/request.md)，且响应含字段规则码，可用 `hftest.AssertFieldError(t, rec, "title", "required")` 同时核对状态码、字段和规则。

`hftest.DecodeJSON[T](rec)` 可以反复读取响应。它遵循 [`codec/json` 的解码规则](../api/go/utilities.md#codecjson)。解码到结构体时需要覆盖全部字段，只关心部分字段时可以解码到 map。

检查数据库记录数时，用 `hftest.AssertCount(t, db, repo, query, 1)` 调用 [Repository.Count](../data/database.md)。查未提交数据要传入同一事务，查已提交结果用隔离库的写连接。显式指定租户和软删除条件。查询失败会使测试失败，测试包不会替换服务或自动回滚数据库。

## 准备可复现的测试数据

先用 `go list github.com/hyperf/hf/hftest/factory` 确认依赖可用，再在测试文件中导入这个包。假设 `Order` 有 `ID uint64` 和 `Paid bool` 两个字段，可以从一份订单工厂派生出已支付订单。

    base := factory.New(func(id uint64) Order { return Order{ID: id} })
    paid := base.State(func(o *Order) { o.Paid = true })
    rows, err := paid.MakeMany(101, 3)

`rows` 中有三笔已支付的订单，编号依次为 101、102、103，尚未写入数据库。原工厂没有变化，`base.Make(101)` 仍返回未支付的订单。生成零条时得到空切片，数量为负或序号溢出会在构造前返回错误。

多个 `State` 按声明顺序执行。需要固定时间时，在构造函数中使用测试提供的值。每次构造都应分配独立的切片、映射和指针，工厂不会深拷贝引用字段。

[批量写入隔离库](../data/orm.md#在测试中批量创建商品)时，若某行失败，可用 `errors.As` 提取 `*factory.RowError`。`Row` 从 1 开始计数，指批次中的位置。例如上面的订单 102 写入失败，`Row` 是 2。测试事务只覆盖通过该事务执行的 SQL。若 HTTP 或命令自行提交，请在独立测试库中复核并清理。

## 验证出站请求和通知

收据服务第一次返回 503，应用应该发布一条重试消息。第二次返回 204，应用应该只发一次送达事件。测试主动调用两次 `notify`，不启动后台消费者。

用 `go list github.com/hyperf/hf/hftest/fake` 确认依赖可用。把下列代码保存为应用根目录的 `notify_test.go`。这里显式传入 HTTP 客户端、队列发布器和独立事件总线，使用合成数据，无需网络或消息代理。

~~~go
package main

import (
	"context"
	"errors"
	"net/http"
	"testing"

	"github.com/hyperf/hf/event"
	"github.com/hyperf/hf/hftest/fake"
	"github.com/hyperf/hf/queue"
)

const endpoint = "https://shop.invalid/receipts?id=42"

func notify(ctx context.Context, client *http.Client, jobs queue.Publisher, bus *event.NamedDispatcher) error {
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, endpoint, nil)
	if err != nil {
		return err
	}
	res, err := client.Do(req)
	if err != nil {
		return err
	}
	res.Body.Close()
	if res.StatusCode == http.StatusNoContent {
		return bus.Dispatch(ctx, "delivered", "42")
	}
	if res.StatusCode != http.StatusServiceUnavailable {
		return errors.New("unexpected receipt status")
	}
	msg, err := queue.NewMessage("42", "retry", "receipt")
	if err != nil {
		return err
	}
	return jobs.Publish(ctx, msg)
}

func TestNotify(t *testing.T) {
	tr := fake.NewTransport()
	if err := tr.Expect("POST", endpoint, fake.Reply{Status: 503}, fake.Reply{Status: 204}); err != nil {
		t.Fatal(err)
	}
	client := &http.Client{Transport: tr}
	jobs := fake.NewPublisher(nil)
	events, err := fake.NewEvents("delivered")
	if err != nil {
		t.Fatal(err)
	}
	for i := 0; i < 2; i++ {
		if err := notify(t.Context(), client, jobs, events.Bus()); err != nil {
			t.Fatalf("notification %d failed", i+1)
		}
		if n, ok := events.Count("delivered"); !ok || n != i {
			t.Fatalf("delivered = %d, registered = %v", n, ok)
		}
	}
	if err := tr.Verify(); err != nil {
		t.Fatal(err)
	}
	if sent := jobs.Published(); len(jobs.Attempts()) != 1 || len(sent) != 1 || sent[0].ID != "42" {
		t.Fatal("expected one retry for receipt 42")
	}
}
~~~

~~~sh
go test -race -count=1 -run '^TestNotify$' -v .
~~~

`TestNotify` 通过时，`delivered` 的累计次数从 0 变为 1，队列中只有一条 ID 为 `42` 的重试消息。

### 判断请求是否符合预期

每个测试用自己的 `fake.NewTransport()`，通过 `http.Client{Transport: tr}` 接入。只有使用该传输层的客户端受影响。提前为每个方法和完整 HTTP 或 HTTPS URL 注册一次 `Expect`。查询参数顺序和转义形式参与匹配。每条回复指定 200 至 599 的状态码，可附响应头和正文，或仅设置 `Err` 模拟传输失败。

未匹配、超出预设次数和未经登记的重定向请求返回 `fake.ErrUnexpectedCall`，不会转到真实网络。用 `errors.Is` 判断错误。即使业务处理了错误，`Verify()` 也会报告这些调用和未用完的回复。客户端跟随重定向时，需另行登记下一跳。

请求体最多 1 MiB。请求取消、读取失败或超限时会关闭请求体，记录错误并保留下一条回复。调用方仍要关闭成功返回的响应体。并发调用按读取完成后领取预设的顺序记录。

`Calls()` 返回每次请求的快照和结果，含原始 URL、请求头和正文。仅检查所需字段。避免直接打印完整快照或 `http.Client.Do` 返回的原始错误，后者可能带查询参数。

### 判断通知是否到达

`jobs.Attempts()` 记录每次发布尝试和错误，`jobs.Published()` 只记录成功接受的消息。核对事件时，`events.Count(name)` 的第二个返回值表示名称是否已登记。只有已登记时，次数为零才表示还没收到该事件。

如果 `go doc github.com/hyperf/hf/hftest/fake.Publisher.Verify` 可用，在两次调用后加上 `if err := jobs.Verify(); err != nil { t.Fatal(err) }`。

上例的 `fake.NewPublisher(nil)` 预设了一次成功发布，`Verify` 能发现未用完的预设或超出预设的有效调用。取消和无效的尝试仍要查 `Attempts()`。详见[测试队列发布](../services/queue.md#测试队列发布)和[事件计数](../core/events.md#在测试中统计事件)。

测试现有业务对象时通过构造函数传入依赖。若需要验证生成的装配，只在独立的临时应用中声明测试 provider 和监听器，再运行 `hf generate .`、`hf check .`，由 `wired.Build` 启动。普通项目沿用生产配置，应用启动后不再更换绑定。

## 测试 PATCH 部分更新

先按[请求绑定示例](../web/request.md#用-patch-区分省略和零值)添加 `modules/app/patch.go`，运行 `hf generate .` 和 `hf check .`。将下面的文件保存为应用根目录的 `patch_test.go`。测试比较整个变更集，能发现漏掉的 `false` 和错误补上的零值。`DecodeJSON` 解码到 `map[string]any` 时用 `json.Number` 保留数字。

~~~go
package main

import (
	"encoding/json"
	"reflect"
	"strings"
	"testing"

	"example.org/hello/wired"
	"github.com/hyperf/hf/hftest"
)

func TestPreviewEdit(t *testing.T) {
	c := hftest.New(t, wired.Build)
	for _, change := range []map[string]any{
		{},
		{"enabled": false, "quota": json.Number("0")},
		{"remark": nil},
		{"remark": ""},
	} {
		rec, err := c.JSON(t.Context(), "PATCH", "/products/preview", change)
		if err != nil {
			t.Fatal(err)
		}
		hftest.AssertStatus(t, rec, 200)
		got, err := hftest.DecodeJSON[map[string]any](rec)
		if err != nil || !reflect.DeepEqual(got, change) {
			t.Fatalf("changes = %#v, want %#v, error = %v", got, change, err)
		}
	}
	rec, err := c.JSON(t.Context(), "PATCH", "/products/preview", map[string]string{
		"remark": strings.Repeat("茶", 501),
	})
	if err != nil {
		t.Fatal(err)
	}
	hftest.AssertFieldError(t, rec, "remark", "length")
}
~~~

运行 `go test -race -count=1 -run '^TestPreviewEdit$' .`。四个有效请求都应返回 200，且预览的键和值与输入一致。最后一条备注超长，应返回 422 和 `length`。接入数据库后，还要用独立连接核对落库值、实际更新列和提交后的通知次数，覆盖无权限、跨租户和已软删除的资源。

## 原生测试入口

也可以直接调用 `app, err := wired.Build()`，检查构建错误后用 `t.Cleanup` 注册清理并检查 `app.Close()` 的错误。用 `app.Call(t.Context(), "service greeting", "Lin")` 执行命令。HTTP 测试创建 `httptest.NewRecorder()`，调用 `app.HTTP.ServeHTTP(rec, req)`，再检查状态码和正文。

## 测试编译期切面

运行 [`hf aop check`](../core/aop.md#142-hf-aop-check-静态检查与-json-输出) 核对包装状态和编译期绑定。若项目要求所有编译期切面都受 `aop.Require` 保护，可在 CI 中加 `--strict`。

脱离业务目标独立单测切面分支、改参或重试逻辑时，可在普通 `go test` 中使用 [`aop/aoptest`](../core/aop.md#11-切面单测aopaoptest与端到端测试)。验证真实绑定、签名校验和多层顺序时，本地与 CI 均运行 `hf test -race -count=1 ./...`（等价于 `hf go test`）。原生 Go 会跳过织入，源码中带 `aop.Require` 的包（含跨包与第三方库绑定）会在未织入时初始化失败。仅有 `//hyperf:weave` 的项目生成包装后仍可运行原生测试。

如果多个测试包导入相同的业务包，只有部分测试声明了针对它的跨包切面，HF 会拒绝合并这些规则。请分别执行 `hf test ./one` 和 `hf test ./two`。

跨包注解使用闭包时，运行 `hf test -count=1 -coverpkg=./... -coverprofile=cover.out .`，让覆盖范围同时包含声明包和目标包。HF 将虚拟绑定中执行的闭包计数归回原声明。用 `go tool cover -func=cover.out` 查看统计，或用 `go tool cover -html=cover.out -o cover.html` 检查源码命中行。Go 在合并前打印的覆盖率百分比可能包含虚拟副本，核对代码覆盖情况请使用生成的报告。

Go 1.28 可以复用上次生成的覆盖率源码。验证跨包织入时保留构建缓存，再运行一次相同命令并追加编译参数。例如目标包为 `example.org/addons/shared` 时，在最后的 `.` 前加入 `-gcflags=example.org/addons/shared=-N`。两次运行都应命中目标切面，覆盖率仍指向原声明。

通过公开方法分别断言正常结果和守卫拒绝的错误。针对内部调用也应覆盖一次拒绝路径。参见[同一组测试验证迁移前后行为](../core/aop-migration.md)。若项目提交了注释快照，在测试前运行 `hf aop sync --check`，避免自动同步掩盖过期内容。

## 运行组件示例

下面单独创建 `example.org/demo`。从 [HF 源码](https://github.com/hyperf/hf)根目录开始，用同一份源码构建工具、创建应用并复制示例。需要 Go 1.26.0 或更高版本和支持竞态检测的 C 编译器。

~~~bash
src=$(pwd -P)
work=$(mktemp -d)
export GOWORK=off GOTOOLCHAIN=local
unset HF_EXAMPLES_REDIS HF_EXAMPLES_MYSQL
go mod download
go build -o "$work/hf" ./cmd/hf
export PATH="$work:$PATH"
cd "$work"
hf new --preset minimal --with cache,schedule,queue,database,rpc demo example.org/demo
cd demo
cp -R "$src/.github/checks/application/testdata/explicit/." .
cp "$src/internal/acceptance/testdata/guide/outbox.go" modules/app/
hf generate .
hf check .
hf aop check --strict
hf go test -race -count=1 -v ./...
~~~

这组命令无需启动外部服务，会测试[队列投递](../services/queue.md#核对投递和消费)、[限流与重试](../services/governance.md#核对限流熔断和重试顺序)、[调度停机](../services/scheduler.md#验证重复触发和停机)和 [OpenAPI 文档](../web/routing.md#核对路由和-openapi-文档)。[标题缓存](../data/cache.md#用切面缓存只读标题)使用编译期切面，普通 `go test` 会在初始化该包时失败。

查看输出中的 `SKIP`。要运行跳过的用例，先准备独占的 Redis 8（`127.0.0.1:16379`）和全新的 MySQL 8.4（`127.0.0.1:13306`，使用 [CI 数据服务配置](https://github.com/hyperf/hf/blob/main/.github/workflows/ci.yml)中的空库 `m3test`）。测试会写入临时键，创建并清理测试表。

~~~bash
HF_EXAMPLES_REDIS=1 HF_EXAMPLES_MYSQL=1 hf go test -race -count=1 -v ./...
~~~

也可以准备好同一套隔离服务，在 HF 源码根目录运行 `make test-component-examples`，由脚本创建临时应用并核对用例。
