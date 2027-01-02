# HF 开发手册

HF 是一个 Go 应用框架。同一个业务方法可以处理 HTTP 请求，也可以由命令行、RPC 或后台任务调用。

## 快速入门

先[安装 hf](quick-start/install.md#快速安装)，再[创建第一个服务](quick-start/overview.md)。你会从空目录开始，用命令行和 HTTP 调用同一个问候服务，改一次配置，再写一条自己的路由。安装好工具后，只需 Go 和本机回环网络。

接着看[目录结构](quick-start/structure.md)，了解请求怎样进入业务方法，再用 [`hftest` 验证两个入口的返回值](quick-start/testing.md)。想把校验、中间件、切面和监听器串起来，可以试试[统计文本长度的接口](quick-start/generators.md)。

| 已有项目 | 从这里开始 |
| --- | --- |
| 只用缓存、队列或本地调度 | [选择应用骨架](quick-start/cli.md#选择应用骨架) · [核对注册对象](core/components.md#使用内置组件) |
| 按包名、类型或方法查接口 | [Go API 参考手册](api/go/README.md) · [按用途选包](#go-api-参考手册) |
| 生成包与已有目录重名 | [保留业务名并指定 Go 包名](quick-start/cli.md#单独指定生成包名) |
| 查命令、运行或调试应用 | [命令速查](quick-start/cli.md#命令速查) · [查看装配](quick-start/cli.md#查看命令与装配) · [自动重启](quick-start/cli.md#开发时自动重启) |
| 测试异常路径 | [定位批次失败行](data/orm.md#在测试中批量创建商品) · [模拟出站请求](quick-start/testing.md#验证出站请求和通知) · [核对队列发布次数](services/queue.md#测试队列发布) |
| 在独立应用里验证缓存、队列、限流、调度和 OpenAPI | [运行组件示例](quick-start/testing.md#运行组件示例) |
| 诊断环境或在 CI 里处理错误 | [工具链、工作区和 JSON 输出](quick-start/cli.md#环境诊断与-json-输出) |
| 升级工具或应用 | [更新与回滚 hf](quick-start/cli.md#更新-hf) · [评估应用升级](quick-start/install.md#评估应用升级) · [匹配工具与运行时](quick-start/install.md#匹配工具与运行时) · [变更记录](https://github.com/hyperf/hf/blob/main/CHANGELOG.md) |
| 迁移旧项目 | [带 `src` 的包路径](quick-start/install.md#从-src-布局迁移) · [旧版切面包装文件](core/aspect.md#升级后重新生成包装文件) · [冒号命令](quick-start/cli.md#多词命令与旧项目升级) |
| 使用编程助手 | [安装 hf-assistant](quick-start/skills.md) · [离线示例](quick-start/skills.md#按任务查阅离线示例) · [从旧版迁移](quick-start/skills.md#升级与回退) |

除非章节明确沿用前例，每个示例都从独立应用开始。复用项目时，先检查模块名、命令、路由和端口是否冲突。涉及数据库或消息队列的示例，请使用隔离的开发环境。

## HTTP 服务

从[路由](web/routing.md)找到处理函数，沿着[中间件](web/middleware.md)的执行顺序，了解如何[读取请求](web/request.md)、[校验字段](core/validation.md)和[返回响应或错误](web/response.md)。做部分更新时，可[生成 PATCH 请求类型](quick-start/generators.md#生成-patch-请求)，区分[没传字段和显式传入零值](web/request.md#用-patch-区分省略和零值)。

如果要在多次请求间保留用户偏好，可以用 [`web/session` 保存会话](web/request.md#用-redis-保存会话)。这个包需要完整 HF 模块和 Redis。

## 核心组件

| 开发任务 | 相关章节 |
| --- | --- |
| 配置应用，初始化和释放资源 | [配置](core/config.md) · [动态更新业务配置](core/config.md#动态更新业务配置) · [多份配置一起生效](core/config.md#一起应用多份-json-配置) · [Apollo 长轮询](core/config.md#等待-apollo-配置变更) · [etcd 前缀映射](core/config.md#从-etcd-前缀更新业务配置) · [配置提供器](core/config.md#选择配置提供器) · [应用生命周期](core/lifecycle.md) · [启动信号](core/lifecycle.md#迁移已有入口) · [HTTP 时限](core/config.md#设置受管-http-时限) |
| 注册服务、绑定接口、[核对入口依赖](core/di.md#核对入口依赖)、[区分共享与按次实例](core/di.md#区分共享与按次实例) | [依赖注入](core/di.md) · [组件开发](core/components.md) |
| 在一次调用内传值、并行执行任务 | [调用上下文与并行任务](core/context.md) |
| 让多个监听器处理同一事件、[选择首次发布的时机](core/events.md#选择首次发布的时机)、[按需构造事件](core/events.md#按需构造事件) | [事件与监听器](core/events.md) |
| 筛选、分组或转换一批数据 | [集合](core/collection.md) |
| 为多个方法加上相同的检查或日志 | [编译期 AOP（`aop`）](core/aop.md) · [传递 Point 的限制](core/aop.md#132-完整限制清单) · [跨包织入与入口限制](core/aop.md#102-确定切面的目标模块) · [15 个第三方库实战](core/aop.md#103-真实第三方库与生成代码实战15-个-ci-实测案例) · [切面包装生成（`aspect`）](core/aspect.md) · [同步快照](core/aop.md#141-常用-cli-命令) · [检查绑定](core/aop.md#142-hf-aop-check-静态检查与-json-输出) · [迁移指南](core/aop-migration.md) |
| 统一业务错误码、调用栈与跨协议传播 | [错误处理与跨协议传播（`errors`）](api/go/errors.md) · [RFC 9457 HTTP 异常](api/go/errors.md#errorshttp) · [gRPC 状态与拦截器](api/go/errors.md#errorsgrpc) · [JSON-RPC 与 PHP 异常兼容](api/go/errors.md#errorsrpc) |

## 数据访问

[数据库连接、查询与事务](data/database.md)从商品查询讲起，涵盖游标分页、[按主键分批处理](data/database.md#按主键分批处理)、[带条件的局部更新](data/database.md#带条件的局部更新)和读写分离。只需通用事务时，参见[选择事务包与驱动](data/database.md#选择事务包与驱动)。处理批量写入错误时，先[区分局部回滚与事务失效](data/database.md#区分局部回滚与事务失效)，再核对[事务结果](data/database.md#显式事务)。使用多台 MySQL 时，先[配置读写池](data/database.md#配置读写池和建连回退)，再判断[哪些查询能安全地回主库重试](data/database.md#只对可重复的查询回主)。

[模型与 ORM](data/orm.md)介绍[写入与提交事件](data/orm.md#区分已写入和已提交)、关联查询、[按分类统计商品](data/orm.md#按分类统计商品)、部分保存和批量准备测试数据。可在[事务提交后更新 Elasticsearch 索引](data/orm.md#提交后更新-elasticsearch-索引)。[数据库迁移](data/migrations.md)介绍如何注册迁移命令，以及如何从现有 MySQL 表生成代码。

[缓存与租约](data/cache.md)涵盖进程内 LRU、Redis 和 Redis Cluster。更新数据库后若删除缓存失败，先看[补偿期间如何读取模型](data/cache.md#补偿期间读取模型)，再按积压量决定是否[为补偿键增加索引](data/cache.md#为补偿键增加索引)。

## 异步任务与微服务

| 开发任务 | 相关章节 |
| --- | --- |
| 投递任务、选择消费者、处理重试和死信 | [异步队列](services/queue.md) · [字符串任务保留策略](services/queue.md#字符串任务的可选保留策略) · [重试与死信的归属](services/queue.md#谁决定重试和死信) · [定时任务](services/scheduler.md) |
| 退款已入账，进程却在发通知前退出 | [用事务 Outbox 补发通知](services/queue.md#用事务-outbox-补发通知) |
| 值班交接后需要重放已审批的死信 | [按审批代次重放 Outbox 任务](services/queue.md#按审批代次重放-outbox-任务) |
| 对接已有消息系统 | [RabbitMQ](services/queue.md#在应用骨架中加入-rabbitmq) · [Kafka、NATS 与 NSQ](services/brokers.md) · [确认丢失时如何处理](services/queue.md#识别发布结果未知) |
| 在服务之间调用业务方法 | [RPC 服务与客户端](services/rpc.md) · [与 PHP Hyperf 双向互通](services/rpc.md#在本机验证双向互通) |
| 维护可用节点，处理超时和故障 | [服务注册与发现](services/discovery.md) · [核对丢失的注册回执](services/discovery.md#核对丢失的注册回执) · [限流、重试与节点恢复](services/governance.md) · [判断超时后的调用结果](services/governance.md#判断超时后的调用结果) · [半开探测](services/governance.md#判断半开探测是否有效) · [幂等 RPC 如何换节点](services/rpc.md#重试优先未尝试的节点) |

## 运行与部署

上线前，先核对[单服务支持范围](core/support.md)和[构建与部署步骤](services/deployment.md)。自行构建 HF 时，还可以[核对竞态检查结果](core/support.md#核对框架源码的竞态检查结果)。用[离线查询](services/deployment.md#区分离线查询和部署预检)确认部署包里有哪些命令和路由，再通过部署预检检查运行环境。

运行中可用[指标、日志与链路追踪](services/observability.md)定位慢请求和失败调用，[核对 HTTP 告警与失败数](services/observability.md#核对-http-告警与失败数)，按[任务追踪升级顺序](services/observability.md#升级和回退任务追踪)切换消费者，或接入 [Sentry](services/sentry.md) 收集异常和 HTTP 事务。

## Go API 参考手册

先[选择应用入口](api/go/README.md#选择应用入口)，再[按包名查找公开 API](api/go/README.md#按包名查找)，或从下表直接进入对应的参考页。升级到当前主线前，先核对[包名和调用方式的变化](api/go/README.md#迁移已更名的包)。各页列出声明、使用条件和失败时的处理方式。

| 参考页 | 可以查到什么 |
| --- | --- |
| [应用与生命周期](api/go/application.md) | 用 `kernel` 装配和运行应用，或用 [`httpserver`](api/go/application.md#httpserver) 托管 HTTP 监听器并安排停机。 |
| [配置与容器](api/go/configuration.md) | 用 [`config/provider`](api/go/configuration.md#configprovider) 合并配置，区分配置加载、动态更新和依赖的有效期。 |
| [上下文、事件与并行任务](api/go/context.md) | 传递请求状态、调度有关联的任务、组合处理步骤，或用 [`macro`](api/go/context.md#macro) 注册扩展函数。 |
| [切面与代码生成](api/go/aop.md) | 选择显式调用链、编译期绑定或生成包装方法。 |
| [错误处理与跨协议传播](api/go/errors.md) | 用 [`errors`](api/go/errors.md#errors) 定义 AIP-193 结构化错误、单次抓栈与脱敏日志，按服务端故障优先级处理合并错误。通过 [`errors/http`](api/go/errors.md#errorshttp)、[`errors/grpc`](api/go/errors.md#errorsgrpc) 和 [`errors/rpc`](api/go/errors.md#errorsrpc) 在跨协议与 PHP 互通中安全传播。 |
| [HTTP 服务与校验](api/go/http.md) | 组装路由、处理请求和验证输入。 |
| [资源、模板与接口描述](api/go/contracts.md) | 控制输出字段、渲染页面、用 [`view/blade`](api/go/contracts.md#viewblade) 转换 Blade 模板、描述和调用 HTTP 接口。 |
| [数据库与事务](api/go/database.md) | 配置连接池、按主键查询、控制写入条件，用 [`database/transaction`](api/go/database.md#databasetransaction) 处理事务结果。 |
| [ORM 与索引](api/go/orm.md) | 加载关联、跟踪写入结果，用 [`elasticsearch/projection`](api/go/orm.md#elasticsearchprojection) 同步索引。 |
| [缓存与存储](api/go/cache.md) | 用 [`cache/lru`](api/go/cache.md#cachelru) 在进程内缓存数据，通过 Redis 共享缓存和租约，或用 [`modelcache`](api/go/cache.md#modelcache) 按主键缓存 SQL 查询或 ORM 返回的模型。 |
| [队列与可靠投递](api/go/queue.md) | 识别投递结果、用 [`queue/redisjob`](api/go/queue.md#queueredisjob) 管理任务状态和重放，核对事务回执。 |
| [消息代理](api/go/brokers.md) | 根据确认、重试和接管语义选择消息驱动。 |
| [RPC 与传输协议](api/go/rpc.md) | 实现跨服务调用、用 [`rpc/wire`](api/go/rpc.md#rpcwire) 读写帧和管理多路复用连接。 |
| [服务发现与治理](api/go/discovery.md) | 选择可用节点并控制故障影响范围。 |
| [实时连接](api/go/realtime.md) | 管理连接、广播消息和处理断线。 |
| [定时任务与后台执行](api/go/tasks.md) | 调度周期性作业和控制后台工作的执行。 |
| [日志、指标与追踪](api/go/telemetry.md) | 记录业务操作并按需导出追踪数据。 |
| [Sentry 异常上报](api/go/sentry.md) | 配置上报客户端、应用集成与关闭策略。 |
| [应用测试](api/go/testing.md) | 测试真实入口并替换部分外部依赖。 |
| [集合与常用工具](api/go/utilities.md) | 用 Carbon [计算当地日期范围](api/go/utilities.md#按业务地区查询当天订单)、[逐月列出账单日](api/go/utilities.md#按日历间隔遍历账期)、[按工作日推算发货时间](api/go/utilities.md#计算日期差和工作日)、[读写可空的支付时间](api/go/utilities.md#carboncarbonsql)或[用中英文显示日期和相对时间](api/go/utilities.md#carbonlocale)。处理集合、文本、数字和业务标识，或用 [`codec/json`](api/go/utilities.md#codecjson) 读写 JSON。 |

## 参与维护

手册对应 [HF 主线](https://github.com/hyperf/hf)。新增或修订文档时，请遵循[编写要求](AGENTS.md#编写要求)。功能变化时，请一并更新相关章节和本页索引，核对框架的 Skills、README 和变更记录。在独立应用中运行受影响的示例，写清版本、配置、预期结果和限制。

章节间使用相对路径，标题链接使用 GitHub 生成的锚点。在手册根目录使用 Python 3.9 或更高版本检查链接。若本机也有已核对的框架源码，可用第二条命令检查两仓之间的链接，按实际位置替换 `../hf`。

~~~sh
python3 scripts/check-links.py
python3 scripts/check-links.py --framework ../hf
~~~

两项检查均离线运行，不执行示例。交付时记录两仓的提交、验证命令、结果和未测范围。许可条款见 [LICENSE.hyperf](LICENSE.hyperf)。
