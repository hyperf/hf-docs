# HF Go API 参考手册

用包名或标识符查找声明，按调用场景核对参数、返回值和错误处理。第一次编写 HF 应用，可以先[创建一个服务](../../quick-start/overview.md)。如果你要描述自己的 HTTP 接口，请看 [OpenAPI 文档生成](contracts.md#openapi)。

| 我想确认 | 从这里查 |
| --- | --- |
| PATCH 传入 `false` 时如何与省略字段区分 | [`web.Optional.Get`](http.md#请求绑定和上传) · [请求示例](../../web/request.md#用-patch-区分省略和零值) |
| 如何分批导出记录，回调出错后会怎样 | [`database.Repository.ChunkByID`](database.md#仓储与查询) · [导出示例](../../data/database.md#按主键分批处理) |
| 事务返回了错误，是否还能重试扣款 | [`transaction.Outcome` 和 `Scope`](database.md#datatransaction) · [显式事务](../../data/database.md#显式事务) |
| 如何处理已提交但还没发出的通知 | [`queue/outbox.Store`](queue.md#queueoutbox) · [补发示例](../../services/queue.md#用事务-outbox-补发通知) |
| RPC 写入超时后如何确认结果 | [客户端与回包](rpc.md#客户端与回包) · [核对业务提交](../../services/governance.md#判断超时后的调用结果) |
| RPC 重试时能否换一个节点 | [`discovery.Pool`](discovery.md#节点选择与故障处理) · [客户端与回包](rpc.md#客户端与回包) |

## 选择应用入口

| 想做什么 | 推荐入口 | 容易混淆的地方 |
| --- | --- | --- |
| 启动应用或托管已有监听器 | [`kernel`](application.md#kernel) 负责装配与运行，[`httpserver`](application.md#httpserver) 负责 HTTP 监听和关闭 | 项目创建用根包 `hf`。路由和响应在 `web`。 |
| 合并配置或注册服务 | [`provider`](configuration.md#provider) 合并配置，[`di`](configuration.md#di) 注册类型和管理生命周期 | 可在调用文件中使用别名 `configprovider`。`Assemble` 会拒绝 `dependencies` 等可执行配置。 |
| 读写一份 JSON 文档 | [`codec/json`](utilities.md#codecjson) 提供 `json.Encode` 和 `json.Decode[T]` | 与标准库 `encoding/json` 同时使用时，把 HF 包导入为 `hfjson`。 |
| 迁移 Blade 模板 | [`blade.New`](contracts.md#viewblade) 转换受支持的语法，返回 `*view.Renderer` | 只接收可信模板，不执行 PHP。原生 Go HTML 模板直接用 `view.New`。 |
| 读写 RPC 帧 | [`rpc/wire`](rpc.md#rpcwire) 处理长度帧和多路复用 | 顺序调用和带通道 ID 的多路复用要选择对应的帧格式。 |
| 生成接口文档 | [`openapi.Generate`](contracts.md#openapi) | 使用显式声明生成 OpenAPI 3.0.3。 |
| 计数 | [`counter.Local` 与 `counter.NewShared`](cache.md#counter) | 前者为进程内计数，后者借用 Redis 客户端。 |
| 操作数据库 | [`data/transaction`](database.md#datatransaction) 负责事务，[`poolguard/mysqlsession`](database.md#poolguardmysqlsession) 临时设置 MySQL 会话变量 | 驱动由应用选择。`data.Open` 面向本地订单实验，`poolguard.Probe` 只在隔离环境使用。 |
| 调度和投递 | 进程内任务用 `task`，跨进程投递看 [`queue`](queue.md#queue)，定时触发用 `schedule` | `async` 仅兼容特定订单协议。[`queue/redisjob`](queue.md#queueredisjob) 用 Redis 保存任务状态，投递票据时需另选驱动。 |
| 按名称调用扩展函数 | [`macro.Registry`](context.md#macro) 在运行时注册和查找函数 | 每个注册表单独保存扩展，共享时传递同一个指针。 |
| 为方法增加切面 | `aspect.Bind` 直接返回可调用的方法，`aop.Bind` 是编译期标记 | [核对构建方式](../../core/aop.md)，避免漏掉织入步骤。 |

主线 CLI 的随附运行时默认包含 `codec/json`、`macro`、`view/blade`、`rpc/wire`、`openapi`、`httpserver` 和 `poolguard/mysqlsession`。选择 `--with redis`、`--with cache`、`--with queue`、`--with schedule` 或 `--preset service` 时，运行时还包括 `counter`。其中后三种选项启用队列，并提供 `queue/redisjob`。

同一文件需要运行时和组件配置时，为组件使用明确的导入别名，例如 `dbcomponent "github.com/hyperf/hf/components/database"`。这样 `dbcomponent.Options` 和 `database.Session` 可以共用。其余可按需使用 `queuecomponent`、`rediscomponent`、`sentrycomponent`。若同时使用原生 gRPC 与 HF，保留 `grpc.Server`，把 `github.com/hyperf/hf/grpc` 导入为 `hfgrpc`。组件发现所用的 `//hyperf:component` 空白导入仍需保留。

## 迁移已更名的包

当前主线已删除以下八个旧包。这项破坏性变更尚未发布。升级后，保留旧导入的代码将无法编译。表中路径都相对于 `github.com/hyperf/hf`。

| 旧路径 | 新路径 | 典型调用或类型 |
| --- | --- | --- |
| `application` | [`httpserver`](application.md#httpserver) | `httpserver.ServeWithTimeouts` |
| `swagger` | [`openapi`](contracts.md#openapi) | `openapi.Generate` |
| `memory` | [`counter`](cache.md#counter) | `counter.NewShared` |
| `serializer` | [`codec/json`](utilities.md#codecjson) | `hfjson.Decode[T]` |
| `viewengine` | [`view/blade`](contracts.md#viewblade) | `blade.New(files)` |
| `protocol` | [`rpc/wire`](rpc.md#rpcwire) | `wire.NewMux` |
| `queue/reliable` | [`queue/redisjob`](queue.md#queueredisjob) | `redisjob.New` |
| `macroable` | [`macro`](context.md#macro) | `macro.Registry[T, A, R]` |

在应用副本中[核对并更新实际依赖](#确认应用实际使用的版本)，同步修改业务代码、组件和测试中的导入与调用。将 `viewengine.Blade(files)` 改为 `blade.New(files)`。同一文件还要使用标准库 `encoding/json` 时，用 `import hfjson "github.com/hyperf/hf/codec/json"` 区分两个包。

随包迁移的具名类型会变更身份。例如，`reflect.TypeFor[httpserver.HTTPTimeouts]().PkgPath()` 现在返回 `github.com/hyperf/hf/httpserver`。如果应用按反射得到的包路径查找类型，请更新对应的键。

部分诊断信息的前缀也会变化，例如 `json:`、`macro:` 和 `redisjob:`。业务逻辑应优先用 `errors.Is(err, macro.ErrMissing)` 等方式判断已公开的错误。检查依赖错误文本的测试和日志规则，运行 `hf generate .` 重新生成装配，再用 `hf check .` 和[应用测试](../../quick-start/testing.md)核对依赖和业务行为。

## 确认应用实际使用的版本

本页对应 [HF da90e82 的公开声明](https://github.com/hyperf/hf/blob/da90e82a6324802d54a97dbca88f1ed7f1a6ab4e/internal/apicheck/testdata/api.txt)。分组页中的源码链接跟随框架主线。已创建的应用可能使用随附运行时、本地替换或固定版本，升级 CLI 不会自动升级它们。

在应用模块根目录执行下列命令。第一条显示模块版本及替换路径，后两条分别查类型和方法。找不到标识符时，先对照当前依赖和[升级说明](../../quick-start/install.md)，不要仅凭 CLI 版本判断。

~~~sh
go list -m github.com/hyperf/hf
go doc github.com/hyperf/hf/web.Optional
go doc github.com/hyperf/hf/database.Repository.ChunkByID
~~~

在随附运行时的应用里，第一条命令可能显示 `github.com/hyperf/hf v0.0.0 => ./framework`，此时查到的是项目内的副本。`go doc` 会显示导出声明和已有的源码注释。若只看到签名，可在下面的包索引中查看调用条件和返回值的含义。

## 如何读声明

各页使用框架公开 API 快照的记法，便于逐项核对。`func (*Router).URL` 表示指针接收者的方法，`field Options.Routes` 表示公开字段，`embedded` 表示嵌入字段。`type … struct` 只列公开部分，字段按名称排序。`net/http.Request` 等限定名保留包路径，编写 Go 代码时需要导入该包并使用包名，例如 `http.Request`。

例如，[`web.Optional[T]`](http.md#web) 的 `Get() (T, bool)` 返回字段值和存在标记。假设请求中只有一个可选布尔字段 `enabled`，绑定成功后可这样判断。

| 请求 JSON | `enabled, present := input.Enabled.Get()` | 更新行为 |
| --- | --- | --- |
| `{}` | `false, false` | 跳过该列 |
| `{"enabled":false}` | `false, true` | 明确写入 `false` |
| `{"enabled":true}` | `true, true` | 明确写入 `true` |

公开声明包括应用骨架、组件装配与生成代码使用的接口。可导入某个包不代表已配置对应服务，部署前还要核对[支持范围](../../core/support.md)。

## 按包名查找

下表按模块内的相对路径排列。根包为 `github.com/hyperf/hf`，其他包在其后加对应路径。点击包名进入调用说明，在该页搜索方法名可定位完整签名。

| 包 | 主要用途 | 参考页 |
| --- | --- | --- |
| [`aop`](aop.md#aop) | 绑定目标、传递注解与控制调用 | 切面与代码生成 |
| [`aspect`](aop.md#aspect) | 组合强类型切面与调用链 | 切面与代码生成 |
| [`async`](queue.md#async) | 仅处理 order.changed v1 订单队列与租约 | 队列与可靠投递 |
| [`cache`](cache.md#cache) | 缓存读写、提前刷新与租约 | 缓存与存储 |
| [`carbon`](utilities.md#carbon) | 解析与计算日期时间 | 集合与常用工具 |
| [`codec/json`](utilities.md#codecjson) | 读写单个 JSON 文档，保留大整数精度 | 集合与常用工具 |
| [`collection`](utilities.md#collection) | 转换、分组和筛选集合 | 集合与常用工具 |
| [`components/database`](database.md#componentsdatabase) | 装配数据库连接和读写池 | 数据库与事务 |
| [`components/queue`](brokers.md#componentsqueue) | 从应用配置装配队列驱动 | 消息代理 |
| [`components/redis`](cache.md#componentsredis) | 装配单机或集群客户端 | 缓存与存储 |
| [`components/sentry`](sentry.md#componentssentry) | 按配置启用上报组件 | Sentry 异常上报 |
| [`config`](configuration.md#config) | 加载配置、合并来源和解码选项 | 配置与容器 |
| [`configcenter`](configuration.md#configcenter) | 订阅配置、保留历史和处理冲突 | 配置与容器 |
| [`constants`](utilities.md#constants) | 将业务码映射到翻译键 | 集合与常用工具 |
| [`contextx`](context.md#contextx) | 存取、复制与隔离上下文值 | 上下文、事件与并行任务 |
| [`dag`](context.md#dag) | 执行有向无环图中的任务 | 上下文、事件与并行任务 |
| [`counter`](cache.md#counter) | 本地计数和 Redis 共享计数 | 缓存与存储 |
| [`data`](database.md#data) | 旧版事务入口、类型别名与本地订单示例 | 数据库与事务 |
| [`data/transaction`](database.md#datatransaction) | 选择驱动、执行事务、处理保存点和提交后回调 | 数据库与事务 |
| [`database`](database.md#database) | 构造查询、分批处理、路由读写与迁移 | 数据库与事务 |
| [`di`](configuration.md#di) | 绑定服务、延迟解析和作用域清理 | 配置与容器 |
| [`discovery`](discovery.md#discovery) | 服务注册、节点解析与快照更新 | 服务发现与治理 |
| [`elasticsearch`](orm.md#elasticsearch) | 调用搜索接口并检查批量写入结果 | ORM 与索引 |
| [`event`](context.md#event) | 注册监听器和分发事件 | 上下文、事件与并行任务 |
| [`filesystem`](cache.md#filesystem) | 管理文件和存储对象 | 缓存与存储 |
| [`governance`](discovery.md#governance) | 限流、熔断与重试策略 | 服务发现与治理 |
| [`graphql`](contracts.md#graphql) | 执行 GraphQL 请求并合并取数 | 资源、模板与接口描述 |
| [`grpc`](rpc.md#grpc) | 接入 gRPC 调用与流式传输 | RPC 与传输协议 |
| [`hf`](application.md#hf) | 创建应用与选择运行时版本 | 应用与生命周期 |
| [`hftest`](testing.md#hftest) | 在内存中测试 HTTP 和命令入口 | 应用测试 |
| [`hftest/factory`](testing.md#hftestfactory) | 准备单个或批量测试模型 | 应用测试 |
| [`hftest/fake`](testing.md#hftestfake) | 核对 HTTP 请求、队列投递与事件 | 应用测试 |
| [`httpclient`](contracts.md#httpclient) | 创建复用连接的 HTTP/2 客户端 | 资源、模板与接口描述 |
| [`httpserver`](application.md#httpserver) | 托管 HTTP 监听器与优雅退出 | 应用与生命周期 |
| [`invocation`](context.md#invocation) | 管理调用范围和并行子任务 | 上下文、事件与并行任务 |
| [`kernel`](application.md#kernel) | 装配应用、解析命令和管理生命周期 | 应用与生命周期 |
| [`logger`](telemetry.md#logger) | 配置具名日志通道和字段脱敏 | 日志、指标与追踪 |
| [`macro`](context.md#macro) | 按名称注册和调用强类型扩展函数 | 上下文、事件与并行任务 |
| [`modelcache`](cache.md#modelcache) | 缓存模型并补偿失效操作 | 缓存与存储 |
| [`openapi`](contracts.md#openapi) | 按服务生成 OpenAPI 3.0.3 文档 | 资源、模板与接口描述 |
| [`orm`](orm.md#orm) | 跟踪模型变更、批量加载关联与统计 | ORM 与索引 |
| [`pipeline`](context.md#pipeline) | 串联处理步骤 | 上下文、事件与并行任务 |
| [`poolguard`](database.md#poolguard) | 运行 MySQL 本地诊断与旧版租户回调 | 数据库与事务 |
| [`poolguard/mysqlsession`](database.md#poolguardmysqlsession) | 在一次回调内设置并清理 MySQL 租户变量 | 数据库与事务 |
| [`process`](application.md#process) | 管理子进程与退出信号 | 应用与生命周期 |
| [`provider`](configuration.md#provider) | 装配应用与组件配置 | 配置与容器 |
| [`queue`](queue.md#queue) | 创建消息、注册处理器与控制重试 | 队列与可靠投递 |
| [`queue/kafka`](brokers.md#queuekafka) | 按分区消费和移交 Kafka 消息 | 消息代理 |
| [`queue/nats`](brokers.md#queuenats) | 使用 NATS JetStream 消费与确认 | 消息代理 |
| [`queue/nsq`](brokers.md#queuensq) | 连接 NSQ 节点和发现服务 | 消息代理 |
| [`queue/outbox`](queue.md#queueoutbox) | 同库投递、消费者回执与人工重放 | 队列与可靠投递 |
| [`queue/rabbit`](brokers.md#queuerabbit) | 使用 RabbitMQ 队列或向交换机发布 | 消息代理 |
| [`queue/redisjob`](queue.md#queueredisjob) | 用 Redis 管理任务状态、租约和重试 | 队列与可靠投递 |
| [`queue/redisstream`](brokers.md#queueredisstream) | 投递和接管 Redis Streams 消息 | 消息代理 |
| [`resource`](contracts.md#resource) | 投影业务对象与生成分页链接 | 资源、模板与接口描述 |
| [`rpc`](rpc.md#rpc) | 处理 JSON-RPC、强类型调用与多路复用 | RPC 与传输协议 |
| [`rpc/wire`](rpc.md#rpcwire) | 读写长度帧和带通道 ID 的多路复用帧 | RPC 与传输协议 |
| [`rpn`](utilities.md#rpn) | 求值十进制后缀表达式 | 集合与常用工具 |
| [`schedule`](tasks.md#schedule) | 解析计划、补跑与多实例协调 | 定时任务与后台执行 |
| [`scout`](orm.md#scout) | 将模型变更投影到 Elasticsearch 索引 | ORM 与索引 |
| [`sentry`](sentry.md#sentry) | 发送异常、事务、日志和指标 | Sentry 异常上报 |
| [`session`](http.md#session) | 管理会话和 Cookie | HTTP 服务与校验 |
| [`skills`](application.md#skills) | 读取内嵌的技能文件 | 应用与生命周期 |
| [`snowflake`](utilities.md#snowflake) | 生成分布式 ID | 集合与常用工具 |
| [`socketio`](realtime.md#socketio) | 处理 Socket.IO 命名空间、房间与 ACK | 实时连接 |
| [`starter/catalog`](orm.md#startercatalog) | 管理示例商品目录与缓存 | ORM 与索引 |
| [`starter/tasks`](tasks.md#startertasks) | 使用应用骨架中的任务组件 | 定时任务与后台执行 |
| [`stringable`](utilities.md#stringable) | 处理字符串 | 集合与常用工具 |
| [`task`](tasks.md#task) | 派发后台任务 | 定时任务与后台执行 |
| [`telemetry`](telemetry.md#telemetry) | 关联请求、任务及异常，记录指标和追踪 | 日志、指标与追踪 |
| [`telemetry/otel`](telemetry.md#telemetryotel) | 接入 OpenTelemetry SDK | 日志、指标与追踪 |
| [`telemetry/otlp`](telemetry.md#telemetryotlp) | 通过 OTLP/HTTP 导出采样数据 | 日志、指标与追踪 |
| [`translation`](utilities.md#translation) | 加载多语言词典和选择数量表达 | 集合与常用工具 |
| [`validation`](http.md#validation) | 配置字段规则和读取校验错误 | HTTP 服务与校验 |
| [`view`](contracts.md#view) | 编译并渲染 HTML 模板 | 资源、模板与接口描述 |
| [`view/blade`](contracts.md#viewblade) | 转换 Blade 模板子集 | 资源、模板与接口描述 |
| [`watcher`](application.md#watcher) | 监听文件变化并重启开发服务 | 应用与生命周期 |
| [`weaving`](aop.md#weaving) | 生成和核对方法包装文件 | 切面与代码生成 |
| [`web`](http.md#web) | 注册路由、绑定输入、鉴权、上传与响应 | HTTP 服务与校验 |
| [`websocket`](realtime.md#websocket) | 建立 WebSocket 连接、定向推送和重连 | 实时连接 |

[返回开发手册](../../README.md)
