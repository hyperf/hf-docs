# 路由

[开发手册](../README.md) · [请求](request.md) · [响应](response.md) · [中间件](middleware.md)

给处理函数加上 `//hyperf:route` 就能注册一个 HTTP 接口。需要按名称生成链接、给一组接口加前缀或共用中间件时，可以在同一应用里再提供一个 `*web.Router`。两种方式都用标准库的 `*http.Request` 接收请求。

## 注册第一个接口

[安装 hf](../quick-start/install.md) 后，选择一个尚无 `shop` 子目录的工作目录，创建最小应用。

~~~bash
hf new --preset minimal shop example.com/shop
cd shop
~~~

在 `shop` 中新建 `modules/app/products.go`，让 `GET /products/42` 返回应用名和商品编号。处理函数的第一个参数是请求，后面的 `*Application` 由容器注入，定义见模板的 `base.go`。

~~~go
package app

import (
    "net/http"
    "strconv"

    "github.com/hyperf/hf/web"
)

//hyperf:route GET /products/{id}
func Product(r *http.Request, app *Application) (web.Response, error) {
    id, err := strconv.ParseUint(r.PathValue("id"), 10, 64)
    if err != nil || id == 0 {
        return web.Response{}, &web.HTTPError{Status: 400, Message: "invalid id"}
    }
    return web.JSON(200, map[string]any{"app": app.Name, "id": id})
}
~~~

在应用根目录生成装配代码，查看路由声明和依赖，再启动服务。

~~~bash
hf generate .
hf describe routes --method GET --path /products
hf explain 'GET /products/{id}' .
go run . serve 127.0.0.1:19503
~~~

`hf explain` 接收声明中的路径模板，发请求时要把 `{id}` 换成具体编号。在另一个终端试试这两个请求。

~~~bash
curl -i http://127.0.0.1:19503/products/42
curl -i http://127.0.0.1:19503/products/abc
~~~

第一个请求返回 200，正文包含 `"id":42`。第二个请求也能匹配路由，但 `abc` 无法解析为整数，处理函数返回 400。后续修改路由声明或注入参数时，按 Ctrl+C 停止服务，重新执行 `hf generate .` 和启动命令。

用 `hf describe routes` 可从路径找到源码位置。部署目录里只有二进制时，用 `./dist/app describe routes --json` 查看构建时的清单。两者都可加 `--path /products --method GET` 筛选该路径及其子路径的 GET 路由。

清单只包含 `//hyperf:route` 声明，通过 `web.Router` 在运行时挂载的路由要发请求验证。详见[路由筛选与输出](../quick-start/cli.md#查看命令与装配)。

## 定制默认首页

当前版本的 `hf new` 已注册 `GET /`，默认返回 `{"method":"GET","message":"Hi, HF."}`。直接修改已有的 `//hyperf:route GET /` 处理函数，并同步调整项目根目录的首页响应测试。重复注册同一方法和路径会导致冲突。

最小预设和服务预设的首页在 `modules/app/base.go`，订单示例的首页在 `modules/transport/`。首页只匹配根路径，其他未匹配的路径仍返回 404。健康检查继续使用 `/healthz`。

## 命名路由和反向生成链接

假设首页要把用户引到某件商品的详情页。给目标路由命名为 `shop.show`，跳转时只需传入商品编码和查询参数。将下面的代码保存为 `modules/app/shop.go`。

~~~go
package app

import (
    "net/http"
    "net/url"

    "github.com/hyperf/hf/web"
)

//hyperf:provide
func ShopRoutes() (*web.Router, error) {
    pages := web.NamedGroup("/shop", nil, web.NamedRoute{
        Name: "shop.show",
        Route: web.Route{
            Method: "GET", Pattern: "/{sku}",
            Handle: func(r *http.Request) (web.Response, error) {
                sku, err := url.PathUnescape(r.PathValue("sku"))
                if err != nil {
                    return web.Response{}, &web.HTTPError{Status: 400}
                }
                return web.Text(200, sku), nil
            },
        },
    })
    return web.NewRouter(nil, pages...)
}

//hyperf:route GET /featured
func Featured(_ *http.Request, rt *web.Router) (web.Response, error) {
    path, err := rt.URL("shop.show", map[string]string{"sku": "A 42"},
        url.Values{"from": {"home"}})
    if err != nil {
        return web.Response{}, err
    }
    res := web.Text(http.StatusFound, "")
    res.Headers.Set("Location", path)
    return res, nil
}
~~~

`NamedGroup` 为组内路由加上 `/shop` 前缀。`Router.URL` 按名称生成站内相对地址，以后调整前缀时，跳转代码无需跟着改。

重新生成并重启后，访问 `/featured` 会收到 302，`Location` 为 `/shop/A%2042?from=home`。用 `curl -L http://127.0.0.1:19503/featured` 跟随重定向，结果应为 `A 42`。

生成链接时给 `URL` 传原文 `A 42`，提前转义会让百分号再次编码。读取时 `r.PathValue("sku")` 保留转义，用 `url.PathUnescape` 解码一次即可。

每个参数值必须能独占一段路径。多传、漏传、传入空值、`.`、`..` 或含斜杠、反斜杠的值都会报错。

## 路由匹配规则

| 场景 | 匹配规则 |
| --- | --- |
| 动态路径 | `{id}` 必须独占一个非空段，参数名在同一路径中不能重复。可选段要拆成多条路由，参数格式由处理函数检查 |
| 普通路由 | 同一方法下，`/users/{id}` 与 `/users/{name}` 冲突。要让 `/users/list` 与 `/users/{id}` 并存，应在 `web.NewServer` 的路由切片中先放静态路径 |
| 命名路由 | 名称相同或同一方法下路径重叠时，构造路由器会失败。与已有路由重叠时，挂载会失败。可改用 `/users/by-id/{id}` 与 `/users/list` |
| 请求方法 | 优先匹配显式声明的 `HEAD`，找不到时回退到 `GET`。路径存在但方法不匹配时返回 405 和 `Allow`，路径不存在时返回 404 |
| 路径分组 | `web.Group` 和 `web.NamedGroup` 原样拼接前缀与子路径。两者交界处应只写一个斜杠。`/shop` 与 `/shop/` 是两条路径 |

已有 Go 服务可把 `web.NewServer` 返回的 `*web.App` 当作 `http.Handler` 使用。`web.Options` 需要事件分发器（如 `event.New()`）和正数 `MaxJSONBytes`。

有命名路由时先调用 `rt.Mount(opts)`，将返回的新配置交给 `web.NewServer`。用 `hf` 生成的应用会自动完成这两步。

## 核对路由和 OpenAPI 文档

按[组件示例](../quick-start/testing.md#运行组件示例)创建独立应用。在 [`modules/contract/contract.go`](https://github.com/hyperf/hf/blob/main/.github/checks/application/testdata/explicit/modules/contract/contract.go) 中，`//hyperf:route` 注册商品预览接口，`Operation()` 单独描述请求与响应。修改路由后要同步更新操作描述，生成器不会扫描路由表。

使用当前主线时，导入 [`github.com/hyperf/hf/openapi`](../api/go/contracts.md#openapi)，调用 `openapi.Generate("catalog", "1.0.0", Operation())`。生成器只输出属于 `catalog` 的操作。示例仍使用 [`swagger`](../api/go/contracts.md#swagger)，两包的类型相同。可以先只把 `swagger.Generate` 换成 `openapi.Generate`，保留 `Operation()` 的返回类型和原来的字段定义。

| OpenAPI 字段 | Go 中的写法 | 生成结果 |
| --- | --- | --- |
| `info.title`、`info.version` | `Generate` 的前两个参数，`Operation.Service` 与服务名一致 | `catalog`、`1.0.0` |
| `paths`、`operationId` | `Operation.Path`、`Method`、`ID` | `POST /products/{sku}/preview`，操作名为 `previewProduct` |
| `parameters` | 在路径中写 `{sku}` | 必填的字符串路径参数 `sku` |
| `requestBody` | `Body` 指向对象类型的 `Schema`，在 `Properties` 中声明 `title`，在 `Required` 中列出它 | 必须提交 JSON 对象，且包含字符串 `title` |
| `responses` | `Responses` 按状态码指定 `Description` 和可选的 `JSON` 模式 | 200 的 JSON 必须包含 `sku` 和 `title`。400、413、415、422 只说明错误含义 |

在 `demo` 目录运行 `hf go run . catalog schema` 查看 OpenAPI 3.0.3 文档，再执行 `hf go test -count=1 -v -run '^TestPreviewContract$' .`。测试对照[独立保存的 JSON](https://github.com/hyperf/hf/blob/main/.github/checks/application/testdata/explicit/testdata/preview.openapi.json)，还会向 `/products/SK-42/preview` 发请求，核对成功响应和四类错误。

生成器会拒绝重复的路径参数和未在 `Properties` 声明的必填字段。`Required` 只能说明字段必须出现，空白标题由处理函数拒绝。当前 `openapi.Operation` 没有查询参数、请求头或鉴权方案字段，需要这些内容时请单独维护并验证。

阅读 PHP 项目的声明时，可按上表逐项查找 `Post` 的 `path` 和 `operationId`、`PathParameter` 的 `name`、`JsonContent` 的 `properties` 和 `required`，再把 `Response` 的 `response` 和 `description` 分别写入状态码和响应说明。请先核对项目锁定的 [swagger-php 构造参数](https://github.com/hyperf/hf/blob/main/internal/acceptance/testdata/annotations/swagger-defaults.csv)。以 `Response` 为例，4.11.1 的 `description` 默认值是 `null`，6.20.5 使用 `OpenApi\Undefined::UNDEFINED`。在 Go 中应显式填写非空说明，每个状态码使用独立的整数键，不能用字符串 `default` 代替。
