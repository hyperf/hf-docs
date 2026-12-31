# 配置

[开发手册](../README.md) · [依赖注入](di.md) · [生命周期](lifecycle.md)

把组件的默认值写在 `ConfigProvider`，各环境的差异留给 JSON 文件和环境变量。字段固定时，建议把配置解码成结构体，在启动时检查类型和取值范围。需要按路径动态取值时，可注入 `*config.Repository`。

## 给组件声明默认值

邮件组件默认最多重试 3 次，间隔 250 毫秒。用 `hf new --preset minimal demo example.org/demo` 创建应用，在 `demo/modules/mailer/entry.go` 中写入以下代码。

`path=components.mailer` 把返回的整个对象放到指定路径。`//hyperf:options` 从同一路径读取配置并注入 `*Options`。

~~~go
package mailer

import (
	"context"
	"errors"
	"fmt"
	"time"
)

//hyperf:config 100 path=components.mailer
func ConfigProvider(ctx context.Context) (map[string]any, error) {
	if err := ctx.Err(); err != nil {
		return nil, err
	}
	return map[string]any{
		"limit": 3,
		"retry": map[string]any{"delay": "250ms"},
	}, nil
}

//hyperf:options components.mailer
type Options struct {
	Limit uint8 `config:"limit"`
	Retry Retry `config:"retry"`
}

type Retry struct {
	Delay time.Duration `config:"delay"`
}

var ErrRetryPolicy = errors.New("invalid mail retry policy")

func (o *Options) Validate() error {
	if o.Limit == 0 || o.Retry.Delay <= 0 {
		return ErrRetryPolicy
	}
	return nil
}

//hyperf:command mailer info
func Info(_ context.Context, _ []string, o *Options) (string, error) {
	return fmt.Sprintf("limit=%d retry=%s", o.Limit, o.Retry.Delay), nil
}
~~~

在应用根目录 `demo/` 运行。最小应用已经在 `modules/app/base.go` 启用 `profile`。

~~~sh
hf generate .
hf check .
hf explain 'options components.mailer'
go run . mailer info
HF_CFG__COMPONENTS__MAILER__LIMIT=5 go run . mailer info
~~~

在同一条命令前换用不同的环境变量，观察应用能否启动。

| `HF_CFG__COMPONENTS__MAILER__LIMIT` | 结果 |
| --- | --- |
| 未设置 | `limit=3 retry=250ms` |
| `5` | `limit=5 retry=250ms` |
| `256` | 超出 `uint8` 的范围，解码失败 |
| `0` | 类型正确，但不符合 `Validate` 中的重试规则，启动失败 |

## 选择配置提供器

顶层导出函数 `ConfigProvider` 可以自动发现。使用其他函数名时，在函数前加 `//hyperf:config`。根据配置来源选择签名。

| 签名 | 用法 |
| --- | --- |
| `func() map[string]any` | 返回静态默认值 |
| `func() (map[string]any, error)` | 加载失败时终止启动 |
| `func(context.Context) (map[string]any, error)` | 调用外部配置源时传播启动期限和取消信号 |

`path=` 可以放在任一签名的配置声明中。省略时将返回对象合并到根。路径最多 32 段，各段使用小写 `snake_case`，以英文字母开头。顶层的 `dependencies`、`commands`、`aspects`、`listeners`、`annotations` 和 `publish` 属于保留键。服务、命令和监听器请用对应的 Go 声明注册。

优先级默认为 `0`，数值越大越早执行。优先级相同时依次按包导入路径、文件名和文件内的声明顺序执行。

多个提供器返回相同的键时，对象递归合并，列表依次追加，重复标量收集成列表。例如两个提供器先后给出 `limit=3` 和 `limit=5`，结果是 `[3,5]`，无法直接解码为整数。要把重试次数改成 5，请使用环境配置覆盖默认值。

当前生成器在运行时支持 `kernel.BuildContext` 时提供 `wired.BuildContext(ctx)`。应用可以传入有期限的启动上下文，`wired.Build()` 仍可直接使用。加载器按顺序执行，遇到错误即终止。提供器应主动响应取消并释放临时资源。返回错误的诊断隐藏原错误文本，调用方仍可用 `errors.Is` 或 `errors.As` 识别原因。启动上下文的有效期见[生命周期](lifecycle.md)。

## 按环境覆盖配置

在一个本地配置提供器上写 `//hyperf:config profile`，即可启用环境配置。可以同时指定优先级和挂载路径。每个应用只允许一处声明 `profile`，外部组件不能代为启用。未启用时，装配器只加载 Go 提供器的默认值，内核仍读取专用运行参数。

使用自定义目录时，先[核对配置与密钥目录](../quick-start/cli.md#核对应用使用的配置目录)，再运行诊断和构建。

配置按下表从上到下加载。默认目录为 `config/`，默认环境为 `local`，可用 `HF_CONFIG_DIR` 和 `HF_ENV` 分别指定。

| 来源 | 生效规则 |
| --- | --- |
| Go 配置提供器 | 按优先级合并默认值 |
| `app.json` | 提供整个应用的通用配置。文件必需，无额外设置可写 `{}` |
| `components/<挂载路径>.json` | 按当前装配清单读取已发布的[组件配置](components.md)，文件可省略 |
| `<环境名>.json` | 覆盖当前环境的设置。文件必需，无额外设置可写 `{}` |
| `HF_CFG__` 环境变量 | 覆盖已有标量。路径各段转为大写，用双下划线连接 |
| `hf_deployment.secret_files` | 从 `HF_SECRETS_DIR` 指定的绝对路径读取挂载密钥，每个键只允许一个来源 |
| 内核运行参数 | 优先使用 `HF_HTTP_ADDR`、`HF_HTTP_MAX_JSON_BYTES`、`HF_SHUTDOWN_GRACE`。`serve HOST:PORT` 只改变本次监听地址 |

例如在 `config/local.json` 的根对象中加入以下 `components` 配置，保留原有其他键。

~~~json
{
  "components": {
    "mailer": {"retry": {"delay": "1s"}}
  }
}
~~~

重新运行 `go run . mailer info`，会看到 `limit=3 retry=1s`。这里只改了间隔，重试次数保留原值。JSON 文件之间递归合并对象，其他值整体替换。显式的 `null` 会保留键并把值设为 `nil`。修改文件后重启应用才能生效。

配置文件必须是 UTF-8 常规文件，每个不超过 1 MiB。根值为对象，各层键名使用小写 `snake_case`，不得重复。环境名以小写字母开头，只能包含小写字母、数字、下划线和连字符，最长 64 个字符，且不能使用 `app`。

`HF_CFG__` 变量按原值的类型解析。布尔值只接受 `true` 或 `false`，整数使用规范十进制。加载器忽略未知变量，不会覆盖数组及其元素、对象或 `null`，也不会自动读取 `.env`。

挂载密钥时，先把对应的配置值设为空字符串。例如，配置路径 `mailer.token` 对应文件 `$HF_SECRETS_DIR/mailer.token`。每个路径只能登记一次，也不能同时设置 `HF_CFG__MAILER__TOKEN`，即使环境变量的值为空也会报错。启用 `hf_deployment` 时还要配置 `drain_delay` 和 `termination_grace`，参见[关闭时间预算](lifecycle.md#关闭时间预算)。请勿把凭据写进源码、配置仓库或日志。

## 读取和校验配置

`//hyperf:options` 将配置解码成容器共享的只读快照。结构体须显式声明导出字段，每个字段都需要唯一的 `config` 标签。嵌套对象对应嵌套结构体，字段全部必填。缺少字段、未知键、`null`、匿名嵌入和未导出字段都会导致解码失败。

支持字符串、布尔值、整数、有限浮点数和 `time.Duration`。整数检查目标位宽，不会自动把数字字符串或浮点数转成整数。时长使用 `time.Duration` 或能被 `time.ParseDuration` 解析的字符串。指针、接口、切片、数组和映射字段需要自行读取和转换。

解码完成后会调用顶层指针的 `Validate() error`。可用 `errors.Is(err, config.ErrInvalidOptions)` 识别配置错误，用 `errors.As` 读取 `*config.OptionsError` 的 `Path` 和 `Reason`。自定义错误标记也可以用 `errors.Is(err, ErrRetryPolicy)` 检查。

需要按路径取值时，在构造函数或入口注入 `repo *config.Repository`。例如，`repo.Get("components.mailer.limit", 3)` 只在路径缺失时返回 `3`。键存在且值为 `nil` 时，返回的仍是 `nil`。可用 `repo.Has("components.mailer.limit")` 检查路径是否存在。

`repo.Set` 更新的是当前仓库，已经注入的结构体保留原值。要取得新的快照，请调用 `config.Decode[Options](repo, "components.mailer")`。

`hf generate` 和 `hf check` 只检查装配。`hf doctor` 可预检部署文件和运行参数，不会执行提供器、构造器或自定义校验。部署前应使用目标环境的实际配置启动应用。

## 设置受管 HTTP 时限

`kernel.RunContext` 启动的 HTTP 服务会在 Boot 后确定以下网络时限。配置文件用 Go 时长字符串，Go 提供器也可用 `time.Duration`。负值和缺少单位的非零数字会使启动失败。设为 `"0s"` 可单独关闭一项。请求头另有 5 秒上限。

| 配置键 | 默认值 | 计时范围 |
| --- | --- | --- |
| `http.read_timeout` | `30s` | 读取请求头和正文的总时间 |
| `http.write_timeout` | `60s` | 从读完请求头到写出响应，包含等待正文与处理业务的时间 |
| `http.idle_timeout` | `90s` | 保活连接等待下一个请求的时间。关闭后不会沿用读取时限 |

允许上传持续两分钟并预留一分钟处理和响应时间时，可在启用配置文件的应用中，将以下键合并进 `config/local.json`。保留已有 `http` 字段。

~~~json
{
  "http": {
    "read_timeout": "2m",
    "write_timeout": "3m",
    "idle_timeout": "90s"
  }
}
~~~

执行 `hf check .`，重启应用后用正常 JSON 请求和预期时长的上传分别验证。若文件中已有上述字符串键，可用 `HF_CFG__HTTP__READ_TIMEOUT=150s` 覆盖读取时限。单独增加字节上限无法延长读写时间。

这些时限作用于监听器上的所有路由。流式响应宜放在独立的监听器上，显式关闭写入时限，并为每个流管理取消和空闲期限。网络超时无法强行停止仍在计算的处理器，也无法判断写操作是否已提交。

受管服务由 `kernel` 将上述配置传给 [`httpserver.ServeWithTimeouts`](../api/go/application.md#httpserver)。自建服务使用同一函数时，需显式传入 `httpserver.HTTPTimeouts`，各字段为零表示关闭对应时限。直接使用 `httpserver.Serve` 只设置 5 秒请求头时限。旧项目仍可使用 `application.Serve` 和 `application.ServeWithTimeouts`。
