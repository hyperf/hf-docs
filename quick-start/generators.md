# 生成中间件、请求校验、切面和监听器

[开发手册](../README.md) · [命令行](cli.md) · [应用测试](testing.md)

给 `POST /note` 发送 `{"text":"  你好  "}`，接口应该返回 `{"characters":2}`。它先校验原始文本，再去掉两端的空白，最后按 Unicode 码点计数。如果只传空格，请求会在校验时被拒绝。

用 `hf` 和 Go 在空目录里创建一个最小应用，确保本机端口 `19503` 可用。示例无需数据库或 Redis。

~~~sh
hf new --preset minimal demo example.org/demo
cd demo
hf make middleware note
hf make request note
hf make aspect note
hf make listener note
~~~

四条 `hf make` 命令分别创建一个模块。每个模块的 `entry.go` 都可以直接编辑。下面的示例沿用默认包名。如果目录已被占用，可[单独指定生成包名](cli.md#单独指定生成包名)，再同步修改使用方的导入和调用。按请求的处理顺序看，这四个模块各做一件事。

| 模块（在 `modules/` 下） | 处理逻辑 |
| --- | --- |
| [`middleware_note`](../web/middleware.md) | `Wrap` 包住处理函数。下游正常返回后才添加响应头 `X-Content-Type-Options: nosniff`，其他路由不受影响 |
| [`request_note`](../core/validation.md) | `Bind` 接收最多 16 KiB 的 JSON 请求体。`text` 必须含有非空白字符，长度为 1 至 128 个 Unicode 码点。缺少授权函数时拒绝访问 |
| [`aspect_note`](../core/aop.md) | 调用生成的 `Service.Process` 时，`Normalize` 先去掉两端空白，再执行业务方法。切面只作用于显式声明的目标 |
| [`listener_note`](../core/events.md) | 装配时注册优先级为 10 的 `Handle`。每次发布一个新的 `*Event`，成功后从 `Characters` 读取码点数 |

`hf make` 会更新装配和所需的方法包装。手动修改声明后，运行 `hf generate .` 更新 `wired/` 和 `zz_hyperf_weave.gen.go`，不要手改这些生成文件。

如果从项目外调用生成器，把项目目录写在名称后面，如 `hf make middleware note demo`。名称以小写英文字母开头，其余位置可用小写字母、数字和下划线，总长不超过 63 个字符。避开 Go 关键字和项目保留名。不同类型可以同名，已有目录不会被覆盖。

## 接入一条路由

现在还没有 `/note` 路由。在应用根目录创建 `modules/note` 目录，把处理函数保存为 `modules/note/entry.go`。这里用 `validation.Allow` 公开本机演示接口。处理受限数据时，换成应用自己的授权函数。

~~~go
package note

import (
    "net/http"

    "example.org/demo/modules/aspect_note"
    "example.org/demo/modules/listener_note"
    "example.org/demo/modules/middleware_note"
    "example.org/demo/modules/request_note"
    "github.com/hyperf/hf/event"
    "github.com/hyperf/hf/kernel"
    "github.com/hyperf/hf/validation"
    "github.com/hyperf/hf/web"
)

//hyperf:route POST /note
func Count(r *http.Request, bus *event.NamedDispatcher) (web.Response, error) {
    handle := middleware_note.Wrap(func(req *http.Request) (web.Response, error) {
        in, err := request_note.Bind(req, validation.Allow)
        if err != nil {
            return web.Response{}, err
        }
        text, err := new(aspect_note.Service).Process(req.Context(), in.Text)
        if err != nil {
            return web.Response{}, err
        }
        e := &listener_note.Event{Text: text}
        if err := kernel.Publish(req.Context(), bus, e); err != nil {
            return web.Response{}, err
        }
        return web.JSON(200, map[string]int{"characters": e.Characters})
    })
    return handle(r)
}
~~~

运行以下命令启动应用。

~~~sh
hf generate .
hf check .
go test ./...
go run . serve 127.0.0.1:19503
~~~

在另一个终端发送两次请求。

~~~sh
curl -i -H 'Content-Type: application/json' -d '{"text":"  你好  "}' http://127.0.0.1:19503/note
curl -i -H 'Content-Type: application/json' -d '{"text":"  "}' http://127.0.0.1:19503/note
~~~

第一次返回 200，响应头中有 `X-Content-Type-Options: nosniff`，正文为 `{"characters":2}`。第二次请求未通过校验，最小应用的 JSON 异常处理器返回 422。此时切面和监听器都没有执行。检查完后按 Ctrl+C 停止服务。

## 为已有函数生成切面

上例用 `hf make aspect` 创建了一个 weave 示例模块。如果要给已有的函数或方法添加编译期切面，可以用 `hf aop gen` 在目标包内创建切面和显式的 `Bind` 绑定。

下面是独立示例。请切换到含有[迁移后的 Reader](../core/aop-migration.md) 的项目。先预览，再生成并运行测试。

~~~sh
hf aop gen --dry-run --kind around --name Audit ./modules/catalog Reader.ReadOne
hf aop gen --kind around --name Audit ./modules/catalog Reader.ReadOne
hf go test ./modules/catalog
~~~

编辑 `modules/catalog/aop_Audit_hook.go` 添加业务逻辑。上例使用 `around` 模板，通过强类型的 `next` 调用下游。只需要读取连接点时，用默认的 `point` 模板。只做前置处理可用 `before`。需要提前返回错误可用 `guard`，前提是目标的最后一个返回值为 `error`。重复生成同名符号会报错。

## 生成 PATCH 请求

修改商品时，省略 `enabled` 表示保留原值，传 `false` 表示关闭。用 `--patch` 生成的请求类型可以区分这两种输入。

在应用根目录先确认工具帮助列出了 `--patch`，应用依赖也提供 `web.Optional`，再执行生成命令。

~~~sh
hf help make request
go doc github.com/hyperf/hf/web.Optional
hf make request --patch product
~~~

在父目录也可以执行 `hf make request --patch product demo`。若项目缺少 `web.Optional`，生成器会报错，保留原有依赖版本。升级 CLI 不会替换应用运行时。

普通的 `hf make request product` 和带 `--patch` 的命令共用 `modules/request_product/` 目录，只能选一种。前者生成处理 `text` 的模板，后者在 `modules/request_product/entry.go` 里生成 `Bind` 函数，用 `web.Bind` 读取 JSON。

三个字段都可省略。未知键、重复键和错误类型会被拒绝。只有 `remark` 允许显式传入 `null`。

| 字段 | 接受的值 | 示例中的 `Get()` 结果 |
| --- | --- | --- |
| `enabled` | 布尔值 | 传 `false` 得到 `false, true` |
| `quota` | 有符号 64 位整数 | 省略时得到 `0, false` |
| `remark` | 最多 500 个 Unicode 码点的字符串或 `null` | 传 `null` 得到 `nil, true` |

在应用根目录新建 `modules/request_product/entry_test.go` 验证授权与输入。此处仅在测试中使用 `validation.Allow`。

~~~go
package request_product

import (
	"errors"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"github.com/hyperf/hf/validation"
)

func TestProductPatch(t *testing.T) {
	request := func() *http.Request {
		r := httptest.NewRequest("PATCH", "/products/42", strings.NewReader(`{"enabled":false,"remark":null}`))
		r.Header.Set("Content-Type", "application/json")
		return r
	}
	if _, err := Bind(request(), nil); !errors.Is(err, validation.ErrUnauthorized) {
		t.Fatalf("missing policy: %v", err)
	}
	input, err := Bind(request(), validation.Allow)
	if err != nil {
		t.Fatal(err)
	}
	enabled, set := input.Enabled.Get()
	_, quotaSet := input.Quota.Get()
	remark, clear := input.Remark.Get()
	if !set || enabled || quotaSet || !clear || remark != nil {
		t.Fatal("expected false, omitted quota and explicit null")
	}
}
~~~

在应用根目录运行 `go test -v ./modules/request_product`，预期 `TestProductPatch` 通过。

生成器不注册路由，也不写入数据库。在自己的处理器中调用 `request_product.Bind(r, authorize)`，先检查错误，再按字段权限与 `Get()` 的第二个返回值构造修改集。参见 [PATCH 绑定示例](../web/request.md#用-patch-区分省略和零值)和[带条件的局部更新](../data/database.md#带条件的局部更新)。
