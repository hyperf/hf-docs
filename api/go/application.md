# 应用与生命周期

[API 索引](README.md) · [开发手册](../../README.md)

[`hf`](#hf) · [`kernel`](#kernel) · [`httpserver`](#httpserver) · [`application`](#application) · [`process`](#process) · [`watcher`](#watcher) · [`skills`](#skills)

## hf

`github.com/hyperf/hf` · [源码](https://github.com/hyperf/hf/tree/main)

在自己的工具里创建 HF 应用时，给出尚不存在的目录和合法的 Go 模块路径。`hf.Create("shop", "example.org/shop")` 会创建默认订单应用，在 `framework/` 中随附可随项目一起移动的运行时。`Framework` 是框架的模块路径，应用不能占用它或它的子路径。

- `CreateVersion` 的版本留空时与 `Create` 相同。传入符合该模块路径的规范 Go 版本时，应用通过 `go.mod` 固定依赖，`main` 等分支名无效。
- `CreateProject` 用 `ProjectOptions` 选择[应用骨架](../../quick-start/cli.md#选择应用骨架)。`Preset` 和 `With` 都留空等同于 `orders`。指定 `minimal` 或只填 `With` 可按需组合组件，例如 `cache` 会引入 `orm`，`schedule` 会引入 `queue`。`orders` 和 `service` 不能再搭配 `With`。

创建过程只写文件，不下载依赖、不运行 Go 工具。父目录须已存在，写入中途失败后先检查已生成的文件，再选择新目录重试。

~~~text
const Framework untyped string = "github.com/hyperf/hf"

func Create(root string, module string) error
func CreateProject(root string, name string, opts ProjectOptions) error
func CreateVersion(root string, name string, version string) error

type ProjectOptions struct
    field ProjectOptions.Preset string
    field ProjectOptions.Version string
    field ProjectOptions.With []string
~~~

## kernel

`github.com/hyperf/hf/kernel` · [源码](https://github.com/hyperf/hf/tree/main/kernel)

`BuildContext` 先检查运行配置，再构造共享服务、执行 `bind`、派发 `Boot`、复核运行参数并装配 HTTP 入口，最后按注册顺序执行启动钩子。`Build` 使用后台上下文。构建成功后，取消启动上下文不会停止应用。`App.Runtime()` 返回启动时确定的配置快照。

- `Lifecycle.Append` 接受名称唯一且非空白的钩子，至少提供 `Start` 或 `Stop`。首次启动前列表冻结。即使某个 `Start` 执行到一半失败，回滚时也会调用它的 `Stop`，再逆序停止前面已启动的组件并释放 DI 资源。
- `Publish` 接受指向具名结构体的非空指针，按包路径和类型名派发事件。构造和绑定期间只能注册监听器，首次发布应放在 `Boot` 监听器或启动钩子中。
- `Run` 监听中断信号和 SIGTERM，输出写入标准输出。`RunContext` 使用调用方传入的上下文和输出流。两者都接管并关闭新构建的应用，同一实例只能有一个运行入口。自行挂载 `App.HTTP` 或用 `App.Call` 调用命令时，由宿主负责关闭。
- `App.Call` 接收完整命令名并原样传递其余参数。`ResolveCommand` 按完整参数匹配最长的已注册名称。例如 `report` 和 `report build` 并存时，`report build -- today` 选择后者，剩余参数只有 `today`。

滚动部署时调用 `BeginDrain`，新业务 HTTP 请求收到 503，命令仍可用。摘流期间只放行显式注册的 `GET /healthz` 或 `HEAD /healthz`。若仅注册了 GET，且没有能匹配该路径的动态 HEAD 路由，HEAD 可以回落到 GET。`Draining` 只反映入口是否停止接流，在途请求可能还未结束。同步回调里用 `RequestShutdown` 请求关闭并尽快返回，避免等待自身退出。外部调用方用 `Shutdown(ctx)` 限制本次等待，超时后清理继续，`Close` 可取得最终结果。摘流和关闭都不可逆，详见[关闭时间预算](../../core/lifecycle.md#关闭时间预算)。

~~~text
const Boot untyped string = "framework.BootApplication"

func Build(cfg *config.Repository, bus *event.NamedDispatcher, services []di.Provider, bind func(*App) error) (out *App, err error)
func BuildContext(ctx context.Context, cfg *config.Repository, bus *event.NamedDispatcher, services []di.Provider, bind func(*App) error) (out *App, err error)
func Publish(ctx context.Context, bus *event.NamedDispatcher, payload any) error
func ResolveCommand(commands map[string]Command, args []string) (string, []string)
func Run(a *App, args []string) (err error)
func RunContext(ctx context.Context, a *App, args []string, output io.Writer) (err error)

type App struct
    field App.Bus *event.NamedDispatcher
    field App.Commands map[string]Command
    field App.Config *config.Repository
    field App.Container *di.Container
    field App.HTTP net/http.Handler
    field App.Lifecycle *Lifecycle
    field App.Routes []web.Route
    func (*App).BeginDrain()
    func (*App).Call(ctx context.Context, name string, args ...string) (string, error)
    func (*App).Close() error
    func (*App).Draining() bool
    func (*App).RequestShutdown()
    func (*App).Runtime() config.Runtime
    func (*App).Shutdown(ctx context.Context) error

type Command func(context.Context, []string) (string, error)

type Hook struct
    field Hook.Name string
    field Hook.Start func(context.Context) error
    field Hook.Stop func(context.Context) error

type Lifecycle struct
    func (*Lifecycle).Append(h Hook) error
~~~

## httpserver

`github.com/hyperf/hf/httpserver` · [源码](https://github.com/hyperf/hf/tree/main/httpserver)

自己管理监听地址时，调用 `httpserver.Serve`，传入已创建的 `net.Listener`、处理器和正数停机宽限期 `grace`。服务接管监听器。即使启动参数校验失败，也会关闭已传入的监听器，调用可选的 `closeApp` 并合并错误。不要再用 `defer` 重复释放这些资源。

主线 CLI 随附的运行时都包含此包。`kernel` 启动 HTTP 服务时调用 `httpserver.ServeWithTimeouts` 并传入[配置中的时限](../../core/config.md#设置受管-http-时限)，由内核负责应用清理。已有的 `application.HTTPTimeouts` 可直接传给 `httpserver.ServeWithTimeouts`。处理器实现的 `application.Drainer` 也会生效。时限和停机顺序见 [`application`](#application)。

~~~text
func Serve(ctx context.Context, ln net.Listener, handler net/http.Handler, closeApp func() error, grace time.Duration) error
func ServeWithTimeouts(ctx context.Context, ln net.Listener, handler net/http.Handler, closeApp func() error, grace time.Duration, timeouts HTTPTimeouts) error

type Drainer = application.Drainer
type HTTPTimeouts = application.HTTPTimeouts
~~~

## application

`github.com/hyperf/hf/application` · [源码](https://github.com/hyperf/hf/tree/main/application)

已有代码可继续使用 `application`，监听器和依赖的释放顺序与 [`httpserver`](#httpserver) 相同。`Serve` 只设 5 秒请求头时限。`ServeWithTimeouts` 还可设置读取、写入和保活等待时限，负值会导致启动失败，零值关闭对应时限。读取包括请求头，写入从读完请求头开始计时。直接使用这两个函数时，不会自动套用[内核的默认时限](../../core/config.md#设置受管-http-时限)。

取消上下文时先停止接收新请求。若处理器实现 `Drainer`，其 `Drain` 与 HTTP 停机并行，共享同一宽限期，用于清理 WebSocket 等已升级的连接。宽限期耗尽后，服务会关闭仍在处理请求的 HTTP 连接并取消请求上下文。`Serve` 仍要等同步处理器和 `Drain` 返回才会释放依赖，因此回调必须响应取消。

~~~text
func Serve(ctx context.Context, ln net.Listener, handler net/http.Handler, closeApp func() error, grace time.Duration) (err error)
func ServeWithTimeouts(ctx context.Context, ln net.Listener, handler net/http.Handler, closeApp func() error, grace time.Duration, timeouts HTTPTimeouts) (err error)

type Drainer interface{Drain(context.Context) error}

type HTTPTimeouts struct
    field HTTPTimeouts.Idle time.Duration
    field HTTPTimeouts.Read time.Duration
    field HTTPTimeouts.Write time.Duration
~~~

## process

`github.com/hyperf/hf/process` · [源码](https://github.com/hyperf/hf/tree/main/process)

`Run` 直接运行 `Path` 指定的程序，将 `Args` 逐项传入，不解析 Shell 管道。`Env` 为 `nil` 时继承父进程环境。只监管直接子进程，退出并回收后才可能启动下一次。

`MaxRestarts` 只计算异常退出后的重启。例如设为 2，最多成功启动 3 次。正常退出或启动失败时立即返回。`Delay` 为零时重启间隔为 250 毫秒，`Grace` 为零时停机宽限为 5 秒。取消运行中的子进程时先发 SIGTERM，超时后强制结束并等待回收，即使平稳退出也会返回 `ctx.Err()`。`Report` 记录实际启动次数、重启次数和是否成功执行了强制终止。

~~~text
func Run(ctx context.Context, c Config) (Report, error)

type Config struct
    field Config.Args []string
    field Config.Delay time.Duration
    field Config.Env []string
    field Config.Grace time.Duration
    field Config.MaxRestarts int
    field Config.Path string
    field Config.Stderr *os.File
    field Config.Stdout *os.File

type Report struct
    field Report.Forced bool
    field Report.Restarts int
    field Report.Starts int
~~~

## watcher

`github.com/hyperf/hf/watcher` · [源码](https://github.com/hyperf/hf/tree/main/watcher)

`Run` 用于[开发时自动重启](../../quick-start/cli.md#开发时自动重启)。`Root` 指定监视目录，子进程的工作目录仍是调用方的当前目录。`Interval` 和 `Debounce` 都要大于零，`Child.MaxRestarts` 必须为 0。检测到文件内容变化后，等到连续一段时间没有变化，才回收旧进程并重新启动。构建失败后会等下一次编辑。

监视范围包括 Go 源码、`.mod`、`.sum`、模板、HTML、`.env`、YAML 和 TOML。隐藏子目录、`vendor`、`node_modules`、`archive`、`wired` 以及 `.gen.go`、`.pb.go` 文件会跳过。扫描出错或上下文取消时，`Run` 停止子进程并返回相应错误。

~~~text
func Run(ctx context.Context, c Config) error

type Config struct
    field Config.Child process.Config
    field Config.Debounce time.Duration
    field Config.Interval time.Duration
    field Config.Root string
~~~

## skills

`github.com/hyperf/hf/skills` · [源码](https://github.com/hyperf/hf/tree/main/skills)

`Files()` 返回随程序编译进去的只读文件系统。用 `fs.ReadFile(skills.Files(), "catalog.version")` 查看内嵌目录版本，或读取 `hf-assistant/SKILL.md` 获取入口内容。这里读到的是编译时的副本。要确认应用实际安装的版本，请在应用目录执行 [`hf skills`](../../quick-start/skills.md)。

~~~text
func Files() io/fs.FS
~~~
