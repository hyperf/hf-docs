# 请求与输入校验

[开发手册](../README.md) · [路由](routing.md) · [中间件](middleware.md) · [响应与错误](response.md) · [验证器](../core/validation.md)

在处理器中用 `*http.Request` 读取请求。只取一两个值时按键读取即可。接口有固定的字段和类型时，用结构体绑定，明确每个值来自路径、查询串还是正文。调用数据库或外部服务时传入 `r.Context()`，让下游能响应超时和客户端断开。

| 需要读取的内容 | 推荐用法 |
| --- | --- |
| 路由参数、请求头、Cookie | `r.PathValue("id")`、`r.Header.Get("Accept")`、`r.Cookie("sid")` |
| 一个查询参数或嵌套 JSON 字段 | `web.Inputs(r).Query("page")`、`web.Inputs(r).Post("lines.0.name")` |
| 路径、查询串和正文中的多个字段 | [`web.Bind`](#指定每个字段的来源) |
| PATCH 请求中明确传入的字段 | [`web.Bind` 和 `web.Optional[T]`](#用-patch-区分省略和零值) |
| 只从 JSON 正文绑定数据，包括嵌套结构体 | [`web.BindJSON`](#按键读取与嵌套-json) |
| 文件和普通表单字段 | 给路由挂载 [`web.Upload`](#接收上传文件)，再调用 `web.Uploads(r)` |

运行 `hf make request note` 可在 `modules/request_note/entry.go` 生成接收 JSON 字段 `text` 的 `Bind` 函数。调用时传入请求和授权函数，缺少授权函数则默认拒绝。详见[请求校验示例](../quick-start/generators.md)。

要生成局部更新接口的请求模块，运行 [`hf make request --patch product`](../quick-start/generators.md#生成-patch-请求)。生成的字段使用 `web.Optional`。在自己的 PATCH 处理器中调用 `request_product.Bind(r, authorize)`，再按[字段是否传入](#用-patch-区分省略和零值)构造修改集。

## 指定每个字段的来源

商品预览接口从路径取编号，从查询串取通知开关，从 JSON 正文取标题和标签。它只回显通过校验的数据，便于检查客户端发来的请求。

在[路由示例](routing.md#注册第一个接口)的 `modules/app/preview.go` 中加入以下代码。

~~~go
package app

import (
    "net/http"

    "github.com/hyperf/hf/validation"
    "github.com/hyperf/hf/web"
)

type PreviewInput struct {
    ID     uint64   `bind:"path,id" json:"id"`
    Notify bool     `bind:"query,notify,optional" json:"notify"`
    Title  string   `bind:"json,title" json:"title"`
    Tags   []string `bind:"json,tags,optional" json:"tags,omitempty"`
}

//hyperf:route POST /products/{id}/preview
func Preview(r *http.Request) (web.Response, error) {
    form := validation.FormRequest[PreviewInput]{
        Authorize: validation.Allow,
        Fields: []validation.Field{
            {Path: "title", Rules: []validation.Rule{
                validation.Required(), validation.Length(2, 40),
            }},
        },
    }
    input, err := web.Bind(r, 4096, form)
    if err != nil {
        return web.Response{}, err
    }
    return web.JSON(http.StatusOK, input)
}
~~~

在应用根目录执行 `hf generate .`，用 `go run . serve 127.0.0.1:19503` 启动服务。在另一个终端发送请求。

~~~bash
curl -i 'http://127.0.0.1:19503/products/42/preview?notify=false' \
  -H 'Content-Type: application/json' \
  -d '{"title":"茶杯","tags":["陶瓷","蓝色"]}'
~~~

响应中的 `id` 是数字 42，`notify` 是布尔值 `false`。试着在正文中加入 `"id":7`，会得到 400，因为编号只能来自路径。去掉多余的 `id`，再把标题改成空字符串，会得到 422。前一种错误出在输入的结构，后一种错误出在字段校验。

`web.Bind` 先按 `bind` 标签读取并转换字段，再执行授权，最后按 `json` 标签指定的名称校验字段。任一步失败都只返回零值结构体和错误。示例用 `validation.Allow` 放行所有调用者。省略 `Authorize` 时默认拒绝请求。

标签的前两段指定来源和键名。第三段 `optional` 允许省略该键。普通字段省略后取 Go 零值，但校验时仍能分辨省略和显式的零值。若要求文本非空，另加 `Required()`。

`path` 参数会解码一次。`query` 和 `form` 按 URL 编码规则解析。正文来源只能选一种，`form` 对应 `application/x-www-form-urlencoded`，`json` 对应 `application/json`。只绑定路径和查询串时，请求体必须为空。

`Bind` 和 `BindJSON` 都会消费正文，一次请求只选一种。`Bind` 只绑定扁平结构体，普通字段支持字符串、布尔值、整数和 `[]string`。布尔值只接受 `true` 或 `false`。路径参数只接受标量，重复的查询键或表单键要绑定到 `[]string`。

下表以启用 [`web.JSONExceptions`](response.md#统一错误格式) 为前提。

| 状态码 | 先检查什么 |
| --- | --- |
| 400 | 是否有未知键、重复标量、类型错误或普通字段收到 `null`。JSON 键须精确匹配，重复键、大小写变体和尾随文档也会被拒绝 |
| 413、414 | 上例的 `4096` 分别限制请求体和原始查询串的字节数。正文超限返回 413，查询串超限返回 414 |
| 415 | `Content-Type` 是否与正文来源一致 |
| 403 | 授权函数是否缺失或拒绝访问 |
| 422 | 是否缺少必填键或违反字段规则，查看响应的 `errors` |

## 用 PATCH 区分省略和零值

商品编辑时，省略 `enabled` 表示保持原状，传 `false` 表示停用。普通布尔字段在两种情况下都会得到 `false`。

改用 `web.Optional[bool]`，调用 `v, ok := input.Enabled.Get()`，只在 `ok` 为真时写入 `v`。允许清除备注时，用 `web.Optional[*string]` 进一步区分省略、空字符串和 `null`。

先在应用根目录运行 `go doc github.com/hyperf/hf/web.Optional`。若找不到该类型，请检查应用使用的框架版本。升级 CLI 不会替换已有项目的离线运行时。

在[最小应用](../quick-start/overview.md)中新建 `modules/app/patch.go`。这个公开接口只预览变更，不写数据库。

~~~go
package app

import (
	"net/http"

	"github.com/hyperf/hf/validation"
	"github.com/hyperf/hf/web"
)

type EditProduct struct {
	Enabled web.Optional[bool]    `bind:"json,enabled,optional" json:"enabled"`
	Quota   web.Optional[int64]   `bind:"json,quota,optional" json:"quota"`
	Remark  web.Optional[*string] `bind:"json,remark,optional" json:"remark"`
}

//hyperf:route PATCH /products/preview
func PreviewEdit(r *http.Request) (web.Response, error) {
	input, err := web.Bind(r, 4096, validation.FormRequest[EditProduct]{
		Authorize: validation.Allow,
		Fields: []validation.Field{
			{Path: "remark", Nullable: true, Rules: []validation.Rule{
				validation.String(), validation.Length(0, 500),
			}},
		},
	})
	if err != nil {
		return web.Response{}, err
	}
	changes := make(map[string]any)
	if v, ok := input.Enabled.Get(); ok {
		changes["enabled"] = v
	}
	if v, ok := input.Quota.Get(); ok {
		changes["quota"] = v
	}
	if v, ok := input.Remark.Get(); ok {
		changes["remark"] = v
	}
	return web.JSON(http.StatusOK, changes)
}
~~~

运行 `hf generate .`、`hf check .`，再用 `go run . serve 127.0.0.1:19503` 启动服务。在另一终端发送以下请求，或运行[应用测试](../quick-start/testing.md#测试-patch-部分更新)。

~~~bash
curl -i -X PATCH http://127.0.0.1:19503/products/preview \
  -H 'Content-Type: application/json' -d '{"enabled":false,"quota":0}'
~~~

| 请求体 | 预览结果 | 实际写入时的处理 |
| --- | --- | --- |
| `{}` | `{}` | 完成授权和资源检查后，跳过更新和通知 |
| `{"enabled":false,"quota":0}` | 两个键及其零值都保留 | 只改启用状态和配额 |
| `{"remark":null}` | `{"remark":null}`，`Get()` 返回 `nil, true` | 有清空权限时写入 SQL NULL |
| `{"remark":""}` | `{"remark":""}`，得到指向空串的指针 | 写入空串 |
| `{"enabled":null}` 或 `{"quota":"0"}` | 400 | 不写入 |
| 备注超过 500 个 Unicode 码点 | 422，`errors.remark` 包含 `length` | 不写入 |

`Optional[T]` 只记录键是否存在。要允许缺键，标签里还要写 `optional`，否则会触发必填校验。校验器按 `json` 标签检查原始标量或空值，详见[缺失、空值和类型](../core/validation.md#缺失空值和类型)。

`Optional[T]` 只适用于 `web.Bind` 的 `json` 来源。`T` 支持字符串、布尔值、有符号或无符号整数（不含 `uintptr`）及其单层指针。切片、嵌套包装、双层指针和查询串绑定都会导致配置错误。

只在输入结构体中使用 `Optional[T]`，通过 `Get()` 取值后再构建响应或模型。`BindJSON` 的[正文解码规则](#按键读取与嵌套-json)与 `Bind` 有所不同。

实际写入时，用业务授权替换 `validation.Allow`，检查资源归属，只更新有权修改的列。

用 [`UpdateColumnsWhere`](../data/database.md#带条件的局部更新) 在写入时核对租户、软删除状态和版本。`UpdateColumns` 只按主键更新，使用时要另行保护这些条件，例如在同一事务中加锁核对。需要模型事件时见 [ORM 局部更新](../data/orm.md#只更新变更列)。

## 按键读取与嵌套 JSON

假设查询串为 `?item=&lang=zh&lang=en`，JSON 正文为 `{"item":{"qty":0},"remark":null}`。用 `in := web.Inputs(r)` 取得输入视图，第二个返回值表示键是否存在。

| 调用 | 值 | 键存在吗 |
| --- | --- | --- |
| `in.Query("lang")` | `"en"` | 是 |
| `in.Post("item.qty")` | `json.Number("0")` | 是 |
| `in.Post("remark")` | `nil` | 是 |
| `in.Get("item")` | 空字符串 | 是 |
| `in.Get("item.qty")` | `nil` | 否 |

为什么 `Post` 能读到数量，`Get` 却读不到？`Get` 优先取查询串中同名的顶层键。这里的 `item=` 虽然值为空，仍会覆盖正文中的整个 `item` 对象。

只从正文取值时，用 `Post` 读取单个字段，或用 `BindJSON` 绑定嵌套结构体。`web.BindJSON` 先检查媒体类型和正文大小，再按 [`codec/json` 的规则](../api/go/utilities.md#codecjson)解码，成功后执行授权和校验。解码时拒绝未知的结构体字段，字段名的大小写匹配和重复键处理遵循 Go 的 `encoding/json`。

`web.NewServer` 在路由和中间件执行前预解析 `application/json` 和 `text/json`，成功后恢复正文供绑定读取。绑定 JSON 时请发送 `application/json`。

生成应用的全局上限默认是 1 MiB，可用 `HF_HTTP_MAX_JSON_BYTES` 指定正整数字节数。接口只能进一步收紧限制。普通表单和文件上传各自设置上限。

## 表单和 JSON 的类型差异

`x=7` 会不会通过 `Integer()`，取决于绑定后的类型。用 `Bind` 绑定到字符串时，校验器收到 `"7"`。绑定到整数时，框架先尝试转换，转换失败就返回 400。用 `BindJSON[map[string]any]` 时，JSON 数字保留为 `json.Number`。

下表假定字段允许省略、未设置 `Nullable`，并启用了 `JSONExceptions`。表单列的字段均绑定为字符串。表单没有 JSON 的 `null`，`x=` 表示键存在且值为空字符串。

| 规则 | JSON | 表单 | 校验结果 |
| --- | --- | --- | --- |
| `Integer()` | `{"x":"7"}` | `x=7` | 422，`x.integer` |
| `Boolean()` | `{"x":1}` | `x=1` | 422，`x.boolean` |
| `RequiredIf("id", 1)` | `{"id":"1"}` | `id=1` | 字符串与数字不相等，允许缺少 `x` |
| `Same("y")` | `{"x":null}` | `x=` | 两种输入都与缺失的 `y` 不匹配，返回 422 |
| `Same("y")` | `{"x":"  ","y":"a"}` | `x=++&y=a` | 422，`x.same` |

校验失败时立即返回错误，避免继续写入业务数据。

## 接收上传文件

下面的 `POST /photos` 接收一张 JPEG 或 PNG 图片，只返回文件大小和检测到的类型。单个文件最多 1 MiB，整个 multipart 请求最多 2 MiB，含分隔符和各部分的头部。

把代码保存为 `modules/app/upload.go`。如果已经添加了[命名路由](routing.md#命名路由和反向生成链接)示例中的 `ShopRoutes`，请把上传中间件和命名路由合并到它的路由表。一个应用只能注册一个 `*web.Router` 提供者。

~~~go
package app

import (
    "net/http"

    "github.com/hyperf/hf/web"
)

//hyperf:provide
func UploadRoutes() (*web.Router, error) {
    upload, err := web.Upload(web.UploadLimits{
        MaxBytes: 2 << 20, MaxFileBytes: 1 << 20, MaxFiles: 1,
        AllowedTypes: []string{"image/jpeg", "image/png"},
    })
    if err != nil {
        return nil, err
    }
    return web.NewRouter(nil, web.NamedRoute{Name: "photo.inspect", Route: web.Route{
        Method: "POST", Pattern: "/photos", Middleware: []web.Middleware{upload},
        Handle: func(r *http.Request) (web.Response, error) {
            form, ok := web.Uploads(r)
            if !ok || len(form.Files["photo"]) != 1 {
                return web.Response{}, &web.HTTPError{Status: 400, Message: "expected photo"}
            }
            file := form.Files["photo"][0]
            return web.JSON(200, map[string]any{"size": file.Size, "type": file.ContentType})
        },
    }})
}
~~~

重新生成并重启后，用 `curl -F 'photo=@cup.png' http://127.0.0.1:19503/photos` 上传本地图片。`AllowedTypes` 必填，类型检测最多读取文件的前 512 字节。保存文件前还要校验完整内容。

把上传中间件放在认证和配额检查之后。普通字段从 `form.Values` 读取。调用 `file.Open()` 读取文件，用完关闭返回的流。中间件退出时会关闭文件并清理临时目录，异步任务要用的文件必须在处理器返回前复制到业务存储。

上传未完成时，如果客户端断开连接或停机超过宽限期，业务处理器不会收到请求。此时服务端记录的 408 可能无法送达客户端。

临时目录空间耗尽时，即使部分文件已经写完，整批上传也会失败，默认返回 500。中间件会关闭已打开的文件并尝试删除本批目录。可将 `TempDir` 指向便于监控的独立目录，检查剩余容量和文件系统权限后再重试。自定义错误响应时避免暴露临时路径。
