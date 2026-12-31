# 资源、模板与接口描述

[API 索引](README.md) · [开发手册](../../README.md)

[`resource`](#resource) · [`view`](#view) · [`view/blade`](#viewblade) · [`viewengine`](#viewengine) · [`openapi`](#openapi) · [`swagger`](#swagger) · [`graphql`](#graphql) · [`httpclient`](#httpclient)

## resource

`github.com/hyperf/hf/resource` · [源码](https://github.com/hyperf/hf/tree/main/resource)

通过投影函数明确要公开的字段。`Project` 直接返回投影值，`One` 和 `Collection` 在外层加上 `data`，可另填 `Meta`。集合保留顺序，空集合输出 `[]`。`When(false, get)` 不调用 `get`，直接返回空指针。配合带 `omitempty` 的指针字段，可以让无权限的读者看不到价格，同时让有权限的读者看到零元价格。

`Paginate` 要求传入同一快照下的当页记录和总条数，页码从 1 开始。例如总数 21、每页 10 条时，第 3 页只能传入 1 条。空结果只有第 1 页。页码或行数不符、投影函数为空时，投影前就会返回 `ErrPage`。`WithLinks` 返回带导航链接的副本，调用方按页码生成 URL，首尾页的上一页或下一页为 `nil`。传入 `nil` 可移除链接。

~~~text
var ErrPage error

func Collection[T, R any](models []T, project func(T) R) Envelope[[]R]
func One[T, R any](model T, project func(T) R) Envelope[R]
func Paginate[T, R any](rows []T, page int, perPage int, total int, project func(T) R) (Page[R], error)
func Project[T, R any](model T, project func(T) R) R
func When[T any](include bool, get func() T) *T

type Envelope[T any] struct
    field Envelope.Data T json:"data"
    field Envelope.Meta map[string]any json:"meta,omitempty"

type Links struct
    field Links.First string json:"first"
    field Links.Last string json:"last"
    field Links.Next *string json:"next"
    field Links.Prev *string json:"prev"

type Meta struct
    field Meta.CurrentPage int json:"current_page"
    field Meta.LastPage int json:"last_page"
    field Meta.PerPage int json:"per_page"
    field Meta.Total int json:"total"

type Page[T any] struct
    field Page.Data []T json:"data"
    field Page.Links *Links json:"links,omitempty"
    field Page.Meta Meta json:"meta"
    func (Page[T]).WithLinks(build func(int) string) Page[T]
~~~

## view

`github.com/hyperf/hf/view` · [源码](https://github.com/hyperf/hf/tree/main/view)

用 `New` 在启动时编译可信 HTML 模板，每个非空名称对应一个模板。用 `{{template "part" .}}` 引用另一个模板。编译成功的 `Renderer` 可以并发复用。给 `Render` 传递普通业务数据，让模板按 HTML 上下文转义。执行失败时返回空字符串和错误，调用方不会拿到半段 HTML。

~~~text
func New(files map[string]string) (*Renderer, error)

type Renderer struct
    func (*Renderer).Render(name string, data any) (string, error)
~~~

## view/blade

`github.com/hyperf/hf/view/blade` · [源码](https://github.com/hyperf/hf/tree/main/view/blade)

用 `blade.New(files)` 将可信 Blade 模板转换为 [`*view.Renderer`](#view)。支持简单变量输出、布尔条件和具名包含。例如 `@include('part.user')` 引用模板集合中的 `part.user`，其中的 `{{ $name }}` 读取数据中的 `name` 键。小写键可用 map 传入。渲染时仍按 HTML 上下文转义。

转换器不执行 PHP。原始输出 `{!! $raw !!}` 等不支持的语法会让 `New` 返回错误，需要手工迁移。上线前用实际入口模板试渲染，检查是否遗漏子模板。

~~~text
func New(files map[string]string) (*view.Renderer, error)
~~~

## viewengine

`github.com/hyperf/hf/viewengine` · [源码](https://github.com/hyperf/hf/tree/main/viewengine)

旧调用 `viewengine.Blade(files)` 仍可用。切换到 [`blade.New(files)`](#viewblade) 后，模板集合、返回的渲染器类型及错误处理方式保持不变。

~~~text
func Blade(files map[string]string) (*view.Renderer, error)
~~~

## openapi

`github.com/hyperf/hf/openapi` · [源码](https://github.com/hyperf/hf/tree/main/openapi)

用 `openapi.Generate(service, version, ops...)` 从操作清单生成 OpenAPI 3.0.3 JSON。服务名和版本不能留空。生成器只校验和输出 `Service` 与服务名完全匹配的操作，没有匹配项时返回错误。发布前要[核对路由和 OpenAPI 文档](../../web/routing.md#核对路由和-openapi-文档)。

当前主线的所有随附运行时都包含此包。三个类型都是 [`swagger`](#swagger) 中同名类型的别名，可将已有的 `[]swagger.Operation` 直接展开传给 `openapi.Generate`。字段和校验规则见下节。

~~~text
func Generate(service string, version string, ops ...Operation) ([]byte, error)

type Operation = swagger.Operation
type Response = swagger.Response
type Schema = swagger.Schema
~~~

## swagger

`github.com/hyperf/hf/swagger` · [源码](https://github.com/hyperf/hf/tree/main/swagger)

已有代码可继续使用 `swagger.Generate`。它与 [`openapi.Generate`](#openapi) 使用同一套校验规则。调用方显式提供服务名、版本和操作清单，生成器不会自动扫描应用。

同一服务内，每项操作需要唯一的非空 `ID`、带前导斜杠的路径和至少一个响应。方法与路径的组合不能重复。路径参数独占一段且不能重名。`/orders/{id}` 与 `/orders/{number}` 形状相同，不能当作两条不同路径。每个响应都要有非空说明，状态码范围为 100 至 599。HEAD、1xx、204 和 304 响应不能声明 JSON 正文。

`Schema{}` 表示不限制 JSON 值。数组须指定 `Items`，对象的 `Required` 只能引用已声明的属性，属性名不能在必填列表内重复。参见[核对路由和 OpenAPI 文档](../../web/routing.md#核对路由和-openapi-文档)。

~~~text
func Generate(service string, version string, ops ...Operation) ([]byte, error)

type Operation struct
    field Operation.Body *Schema
    field Operation.ID string
    field Operation.Method string
    field Operation.Path string
    field Operation.Responses map[int]Response
    field Operation.Service string

type Response struct
    field Response.Description string
    field Response.JSON *Schema

type Schema struct
    field Schema.Format string json:"format,omitempty"
    field Schema.Items *Schema json:"items,omitempty"
    field Schema.Nullable bool json:"nullable,omitempty"
    field Schema.Properties map[string]Schema json:"properties,omitempty"
    field Schema.Required []string json:"required,omitempty"
    field Schema.Type string json:"type,omitempty"
~~~

## graphql

`github.com/hyperf/hf/graphql` · [源码](https://github.com/hyperf/hf/tree/main/graphql)

把 `Endpoint.Handle` 挂到 POST 路由，先用中间件鉴权。配置带查询根类型的 `Schema` 和正数 `MaxBytes`。请求须为 `application/json`，`Query` 不能为空。方法、媒体类型、大小和请求内容错误分别可返回 405、415、413 和 400。GraphQL 执行错误可能出现在 HTTP 200 的 `errors` 中，客户端应检查响应体。

用 `Prepare` 为每次请求创建独立的 `NewLoader`。字段解析器直接返回 `Load(key)` 产生的函数，让同级字段的键合批。同一个键在该次操作中复用结果或错误，取数函数未返回的键解析为 `null`。`limit` 限制不同键的总数，超出后新键的延迟函数返回错误。

~~~text
func NewLoader[K comparable, V any](ctx context.Context, limit int, fetch func(context.Context, []K) (map[K]V, error)) *Loader[K, V]

type Endpoint struct
    field Endpoint.MaxBytes int64
    field Endpoint.Prepare func(context.Context) context.Context
    field Endpoint.Schema github.com/graphql-go/graphql.Schema
    func (Endpoint).Handle(r *net/http.Request) (web.Response, error)

type Loader[K comparable, V any] struct
    func (*Loader[K, V]).Load(key K) func() (any, error)

type Request struct
    field Request.Operation string json:"operationName"
    field Request.Query string json:"query"
    field Request.Variables map[string]any json:"variables"
~~~

## httpclient

`github.com/hyperf/hf/httpclient` · [源码](https://github.com/hyperf/hf/tree/main/httpclient)

需要严格使用 HTTP/2 时，通过 `NewHTTP2` 创建可复用的连接池客户端。默认要求 TLS 协商出 `h2`，不回落到 HTTP/1，也不自动跟随重定向。仅在对端已明确支持明文 HTTP/2 时开启 `AllowH2C`。

`Timeout` 覆盖请求到读完响应体的全过程，零值取 10 秒，负数会导致构造失败。即使状态码不符合预期，也要关闭响应体。应用停止时调用客户端的 `CloseIdleConnections`。

~~~text
func NewHTTP2(c HTTP2Config) (*net/http.Client, error)

type HTTP2Config struct
    field HTTP2Config.AllowH2C bool
    field HTTP2Config.TLS *crypto/tls.Config
    field HTTP2Config.Timeout time.Duration
~~~
