# 响应与异常处理

[开发手册](../README.md) · [请求与输入校验](request.md) · [中间件](middleware.md) · [路由](routing.md)

处理器返回 `(web.Response, error)`。成功时返回响应和 `nil`，失败时返回 `web.Response{}` 和错误，交给[异常处理器](#统一错误格式)生成响应。处理链结束后，框架统一写出状态码、响应头和正文。

## 返回 JSON 与响应头

下面的接口按编号返回收据，并通过 `Cache-Control` 禁止缓存。将代码保存到[示例项目](routing.md#注册第一个接口)的 `modules/app/receipt.go`。

~~~go
package app

import (
    "net/http"
    "strconv"

    "github.com/hyperf/hf/web"
)

//hyperf:route GET /receipts/{id}
func ShowReceipt(r *http.Request) (web.Response, error) {
    id, err := strconv.ParseUint(r.PathValue("id"), 10, 64)
    if err != nil || id == 0 {
        return web.Response{}, &web.HTTPError{Status: 400, Message: "invalid receipt id"}
    }
    res, err := web.JSON(http.StatusOK, map[string]uint64{"id": id})
    if err != nil {
        return web.Response{}, err
    }
    res.Headers.Set("Cache-Control", "private, no-store")
    return res, nil
}
~~~

运行 `hf generate .` 并重启服务。在另一个终端执行 `curl -i http://127.0.0.1:19503/receipts/42`，应看到 `Cache-Control: private, no-store` 和正文 `{"id":42}`。

`web.JSON` 在返回前完成编码。先检查错误再修改响应头，避免编码失败时向空的 `Headers` 写入数据。示例只输出收据编号，实际接口也应明确选择可公开的字段，避免直接序列化包含内部信息的数据库对象。

| 目的 | 处理器写法 |
| --- | --- |
| 简短文本 | `return web.Text(200, "ok"), nil` |
| JSON | `return web.JSON(200, value)` |
| 创建成功 | 用 `web.JSON(201, value)` 构造响应，检查错误后调用 `res.Headers.Set("Location", path)` 标明新资源地址 |
| 无正文 | `return web.Response{Status: http.StatusNoContent}, nil` |
| 重定向 | 返回 302 或 303，设置 `Location`。站内路径可用[命名路由](routing.md#命名路由和反向生成链接)生成 |
| 二进制数据 | `return web.Response{Status: 200, Headers: http.Header{"Content-Type": {"application/octet-stream"}}, Body: data}, nil` |

`Headers.Set` 会替换同名头。要发送多个 Cookie，分别调用 `res.Headers.Add("Set-Cookie", cookie.String())` 追加每个 `http.Cookie`。手动构造响应时，先分配 `http.Header` 再调用 `Set` 或 `Add`。

状态码必须在 200–599 之间，超出范围时框架返回 500。`web.JSON` 还会拒绝 204、205 和 304。对于 `HEAD` 请求以及状态码为 204、304 的响应，框架不会写出正文。`web.Response` 将整个正文保存在内存中，大文件下载或持续推送应使用专门的流式处理器。

## 统一错误格式

试着访问 `GET /receipts/abc`。虽然处理函数把错误消息写成了 `invalid receipt id`，客户端看到的却是 400 和标准的 HTTP 描述。

~~~json
{"status":400,"message":"Bad Request"}
~~~

`minimal` 模板在 `modules/app/base.go` 中提供了 `*web.ExceptionChain`，默认用 `web.JSONExceptions(nil)` 处理错误。它会隐藏原始错误消息，并按下表生成响应。

| 错误 | `web.JSONExceptions` 的响应 |
| --- | --- |
| 取消或超时 | 408，连接已断开时客户端可能收不到响应 |
| 表单授权被拒绝 | 403 |
| 字段校验失败 | 422，`errors` 按字段列出规则名 |
| 带标准 4xx 或 5xx 状态的 `*web.HTTPError` | 对应状态及标准描述 |
| 其他错误或处理器 panic | 500 |

需要业务错误码时，把专用处理器放在 `web.JSONExceptions` 前面。处理器返回 `false` 时框架继续查找，第一个返回 `true` 的处理器决定最终响应。

例如，若整个应用都把 `sql.ErrNoRows` 视为资源不存在，可以在 `base.go` 中导入 `database/sql`，用以下函数替换已有的 `Exceptions`，避免重复注册。若只有部分查询适用，应先在业务层识别场景，再返回对应的领域错误。

~~~go
//hyperf:provide
func Exceptions() *web.ExceptionChain {
    missing := func(_ *http.Request, err error) (web.Response, bool) {
        if !errors.Is(err, sql.ErrNoRows) {
            return web.Response{}, false
        }
        res, encodeErr := web.JSON(404, map[string]string{"code": "record_missing"})
        return res, encodeErr == nil
    }
    return &web.ExceptionChain{missing, web.JSONExceptions(nil)}
}
~~~

没有安装 JSON 异常处理器时，默认的文本响应可能直接发送 `HTTPError.Message`，请只写适合公开的内容。

用 `web.WithErrorHeaders` 给错误附加协议头时，框架会按最终状态筛选。400、401 和 403 可带 `WWW-Authenticate`，405 可带 `Allow`，429 和 503 可带 `Retry-After`。

### 使用 RFC 9457 结构化错误（`errors/http`）

如果需要把 AIP-193 错码、字段校验详情和 `Retry-After` 统一输出为 RFC 9457 `application/problem+json`，可将 `errors/http` 的 `ExceptionHandler` 放在异常链首位，后接 `web.JSONExceptions(nil)`。

- 下游服务解码得到的远端错误（`errors.IsRemote(err) == true`）默认按 fail-closed 脱敏（其中 `Unavailable`/`DeadlineExceeded`/`ResourceExhausted` 归为 503，其余归为 500），避免把内部依赖细节透传给外部调用方；确需跨跳透传时，由业务层显式调用 `errors.Expose(err)`。
- `Write` 与 `ExceptionHandler` 输出的 JSON 最多 64 KiB，超限时优先保留错码与业务原因。`DecodeResponse` 只解码与 HTTP 状态一致的 `application/problem+json` 对象，其他响应保留原文前 64 KiB。`FromResponse` 在解码失败时按 HTTP 状态兜底，对 429 和 503 还会解析 `Retry-After`。两者都由调用方关闭正文。

完整状态码映射、选项与端到端示例见 [HTTP 错误处理（`errors/http`）](../api/go/errors.md#errorshttp)。

## 响应已开始写出

一旦提交状态码，写出失败也无法再换成错误响应。框架不会再次调用异常处理器，也不会在已有正文后追加错误信息。要监测写入是否完成，应关注 `Terminated` 事件。

~~~text
Handled → 写出状态码和正文 → Terminated → 释放请求作用域
~~~

`Handled` 或 `Terminated` 的监听器返回错误时，框架默认日志只记录事件名和固定提示，省略错误原文。需要更多信息时，在监听器内记录脱敏后的诊断信息。

启用请求体限制的 HTTP 服务使用框架内置事件总线时，只有该阶段存在监听器才复制响应头和正文。`Handled` 与 `Terminated` 各自得到独立快照，同一阶段的监听器共享一份。请只读访问。监听器返回错误会中止该次事件的后续监听器，框架仍会继续写出和收尾。自定义总线及包装器仍收到完整事件。

如果 `ResponseWriter.Write` 返回错误或只写入部分正文，`Terminated` 的 `RequestEvent.Err` 会同时保留写入错误和先前的业务错误。用 `errors.Is` 检查 `io.ErrShortWrite`，用 `errors.As` 查找原始业务错误。

写入器发生 panic 时，终止事件只记录固定的 panic 描述，原 panic 继续交给 HTTP 服务器处理。写入成功只说明写入器接收了数据，无法证明客户端已收到完整正文。
