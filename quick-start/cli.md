# hf 命令行

[开发手册](../README.md) · [安装](install.md) · [目录结构](structure.md)

先看要查的是开发工具、应用源码，还是已部署的程序。三个地方都能列出命令，结果可能不同。

| 在哪里查 | 列出命令 | 查看一条命令的用法 |
| --- | --- | --- |
| 本机的 `hf` 工具 | `hf list` | `hf help build` |
| 正在编辑的应用 | `hf list --app` | `hf help --app app info` |
| 已构建的应用 | `./dist/app list` | `./dist/app help app info` |

例如，在最小应用根目录运行 `hf make command ping`，再运行 `hf run ping hello`，就会看到 `ping: hello`。这时 `hf list --app` 能列出 `ping`，旧的部署包要重新构建才会有这条命令。

## 命令速查

在项目外可以[查询工具命令](#查询工具命令)、[检查本机环境](#环境诊断与-json-输出)或[更新 hf](#更新-hf)。下面从创建应用开始，列出开发和构建时的常用命令。

| 任务 | 常用命令 |
| --- | --- |
| [创建最小应用](#选择应用骨架) | `hf new --preset minimal hello example.org/hello` |
| [生成代码](#生成业务代码) | `hf make service greeting`、`hf help make api` |
| [核对声明和装配](#查找问题) | `hf generate .`、`hf check .`、`hf explain 'service greeting'` |
| [查路由、监听器和 weave 切面](#查询路由监听器和切面) | `hf describe routes`、`hf describe listeners`、`hf describe aspects` |
| [查应用命令](#从源码查询应用命令) | `hf list --app [--json] [DIR]`、`hf help --app COMMAND [SUBCOMMAND ...] [--dir DIR]` |
| [从源码运行](#从源码运行应用) | `hf run COMMAND [ARG...]`、`hf serve [地址]` |
| [保存后自动重启](#开发时自动重启) | `hf dev`、`hf dev --with 'jobs run'` |
| [生成切面和同步快照](#编译期切面的文件操作) | `hf aop gen`、`hf aop sync`、`hf aop clean` |
| [检查生成包装和编译期绑定](../core/aop.md#检查切面与包装文件) | `hf aop check [--strict] [--json] [PACKAGE]` |
| [查看编译期切面详情](../core/aop-examples.md) | `hf aop explain`、`hf aop usages`、`hf aop preview` |
| 运行、测试或构建使用 `aop`、`//hyperf:before` 或 `//hyperf:aspect` 的应用 | `hf go run`、`hf go test`、`hf go build` |
| [构建或替换旧产物](#覆盖构建) | `hf build [--force] [--json] [DIR]` |
| [查部署包的版本和路由](#部署环境的只读查询) | `./dist/app version [--json]`、`./dist/app --version [--json]`、`./dist/app describe routes --json` |

查源码需要本机 Go 工具链、已就绪的依赖和最新装配。`hf run` 还需要应用配置，`hf dev` 和 `hf build` 需要可写的项目目录。升级旧项目时，先核对[多词命令和启动参数](#多词命令与旧项目升级)。升级工具不会自动改动项目模板或运行时。

[安装编程助手技能](skills.md)用 `hf skills install`，查看本地安装用 `hf skills`。默认安装到当前项目的 Codex 目录，`-g` 切换到当前用户，`--agent claude` 选择 Claude Code。

[管理已安装的技能](skills.md#只更新技能)时，使用安装时的范围和客户端。用 `hf skills update --check` 查版本，`hf skills update` 更新，`hf skills update --rollback` 回退，`hf skills uninstall` 卸载。写入前可以加 `--dry-run` 预览。

## 选择应用骨架

以下命令分别创建一个新目录。项目名后的 Go 模块路径可按你的仓库地址设置。

| 命令 | 初始能力 | 运行条件 |
| --- | --- | --- |
| `hf new --preset minimal hello example.org/hello` | HTTP、配置、健康检查与应用信息 | Go |
| `hf new --with rpc,metrics api example.org/api` | 最小应用加 JSON-RPC 与指标 | Go |
| `hf new --with sentry,database,queue,metrics checkout example.org/checkout` | [内置组件与传递依赖](../core/components.md)，自动引入 Redis | 就绪检查需要 MySQL 和 Redis |
| `hf new --with queue worker example.org/worker` | 最小应用加异步队列 | Redis |
| `hf new --with rabbit events example.org/events` | 最小应用加 [RabbitMQ 发布器](../services/queue.md#在应用骨架中加入-rabbitmq) | 生成时需要 AMQP 依赖，发布时连接 RabbitMQ |
| `hf new --preset service shop example.org/shop` | 商品目录、缓存、队列、定时任务、RPC 与指标 | MySQL 和 Redis |
| `hf new orders example.org/orders` | 默认订单示例 | 默认使用本地文件 |

所有预设都会在项目根目录创建 [`AGENTS.md`](structure.md)，并提供默认首页 `GET /`。访问首页可以看到 `{"method":"GET","message":"Hi, HF."}`。已有项目升级工具后不会自动添加首页或覆盖项目指南。

在最小应用上用 `--with` 选择组件。`cache` 会引入 `orm`，`schedule` 会引入 `queue`。`database`、`redis`、`sentry`、`rabbit` 可单独选择。需要 Redis 队列和 RabbitMQ 发布器时用 `--with queue,rabbit`。默认随附本地运行时。若已有可从 Go 模块代理下载的版本，可用 `hf new --require VERSION DIR MODULE` 固定依赖。请使用明确的模块版本号。

## 生成业务代码

在应用根目录执行以下命令。选择需要的生成器即可，避免为同一个入口重复声明命令或路由。

| 命令 | 用途 |
| --- | --- |
| `hf make module catalog` | 新建服务、`GET /catalog` 和 `catalog` 命令 |
| `hf make service greeting` | 给同一业务方法添加 HTTP、RPC、命令和任务入口 |
| `hf component install IMPORT_PATH@VERSION` | 安装指定版本并注册外部组件 |
| `hf component install --dry-run IMPORT_PATH@VERSION` | [预览依赖、文件和命令的变化](../core/components.md#预览组件变更) |
| `hf component remove --dry-run IMPORT_PATH` | 预览取消注册及保留的配置。两种预览均可加 `--json` |
| `hf component check` | 检查当前装配与组件声明的框架版本范围 |
| `hf component publish IMPORT_PATH` | [导出组件配置](../core/components.md)，保留已有文件 |
| `hf make component welcome` | 创建包含配置、接口绑定、作用域和切面的组件 |
| `hf make api users` | 创建 HTTP API |
| `hf make command ping`、`hf make command "report daily"` | 创建单词或多词命令，生成时将完整命令名作为一个参数传入 |
| `hf make middleware note`、`hf make request note` | 创建中间件及请求校验函数，在处理器中显式使用 |
| `hf make request --patch product` | [生成 PATCH 请求](generators.md#生成-patch-请求)，区分省略、零值和可空字段的 `null` |
| `hf make listener note`、`hf make aspect note` | 创建事件与监听器、示例服务与切面，见[组合示例](generators.md) |
| `hf make rpc echo` | 注册 RPC 方法 |
| `hf make job notify`、`hf make consumer inbox` | 生成任务与消费入口 |
| `hf make model`、`hf make migration` | 根据表结构生成模型或迁移，见[模型](../data/orm.md)和[迁移](../data/migrations.md) |

生成器创建的业务源码可以直接编辑。`hf make` 会更新装配。手动改动声明后，运行 `hf generate .` 刷新 `wired/zz_hyperf.gen.go` 和 `wired/manifest.json`。如需单独刷新一个包的 `zz_hyperf_weave.gen.go`，可运行 `hf weave ./modules/orders`，将路径替换为实际使用切面的包。

### 单独指定生成包名

如果 `hf make` 报 `modules/command_order_show` 已存在，先检查那里定义了哪条命令。`order show` 和 `order_show` 是两个业务名称，默认会生成相同的目录。在新的最小应用根目录，先运行 `hf help make command`，确认工具支持 `--pkg`，然后执行下面的命令。

~~~sh
hf make command "order show"
hf make command --pkg orderquery order_show
hf run order show hello
hf run order_show hello
~~~

两次调用分别输出 `order show: hello` 和 `order_show: hello`。第二个入口写入 `modules/orderquery/entry.go`，文件声明 `package orderquery`。如果已有 `order_show`，可反过来用 `hf make command --pkg showorder "order show"`。换包名仍然不能重复注册相同的命令或路由。

`--pkg PACKAGE` 放在业务名称之前，末尾的 `DIR` 仍是应用目录。包名以小写英文字母开头，后续可用小写字母、数字、下划线，最多 63 个字符。优先选择简短的领域名，不能使用路径、Go 关键字、`main`、`init`、`internal`、`vendor`、`testdata` 或平台保留的设备名。现有目录不会被覆盖。省略选项时沿用原生成规则。

生成模块、服务、组件、API、RPC、任务、消费者、命令、中间件、监听器、请求或切面都可以用这个选项。`model` 和 `migration` 仍使用各自的固定目录。

- `hf make service --pkg billingapi billing` 使用 `modules/billingapi`，路由仍是 `POST /services/billing`，配置仍在 `services.billing` 下。`hfjobs`、`hfrpc` 是按需创建的共享模块。
- `hf make request --patch --pkg productpatch product` 生成的 `Bind` 位于 `modules/productpatch`。手写处理器需要导入实际包路径，使用 `productpatch.Bind`。
- `hf make aspect` 生成带 `//hyperf:weave` 的方法示例。对已有函数添加编译期绑定请看 [`hf aop gen`](#编译期切面的文件操作)。

## 编译期切面的文件操作

以[迁移后的 Reader](../core/aop-migration.md) 为例，第一条命令预览将要生成的文件，去掉 `--dry-run` 才会创建切面源码。后三条命令分别用于写入、检查和删除注释快照，按需选择。

~~~sh
hf aop gen --kind around --name Audit --dry-run ./modules/catalog Reader.ReadOne
hf aop sync ./modules/catalog
hf aop sync --check ./modules/catalog
hf aop clean ./modules/catalog
~~~

`gen` 默认选择当前包。`sync` 和 `clean` 默认选择 `./...`，可传包路径缩小范围。编译参数 `--aop-annotate` 紧跟 `hf go build`、`hf go run` 或 `hf go test`，会在构建前同步整个 `./...`。普通构建无需快照。

## 查看命令与装配

### 查询工具命令

在任意目录执行 `hf list`、`hf help`、`hf -h` 或 `hf --help` 查看开发工具的命令和用法。以上命令都可加 `--json` 读取工具清单。JSON 对象中的 `commands` 按名称排序，包含 `name`、`usage`。同一命令的多种用法在一个字符串内分行显示。

使用 `hf help make` 或 `hf make -h` 查看这一组生成器，再用 `hf help make api` 或 `hf make api --help` 查看 `hf make api [--pkg PACKAGE] NAME [DIR]` 的用法。执行 `hf build -h` 会显示构建选项。查看帮助不会执行构建或生成代码。`hf run --help` 会把帮助请求交给应用，查询工具的运行命令请用 `hf help run`。

查询本机工具版本可用 `hf version` 或 `hf --version`。加 `--json` 时返回 `application`、`version`、`go_version` 和 `platform`。查看部署包版本请用 [`./dist/app --version`](#部署环境的只读查询)。

### 多词命令与旧项目升级

声明和执行多词命令时，用空格分词。例如 `//hyperf:command jobs status` 对应 `./dist/app jobs status order-1`，处理函数收到的参数是 `order-1`。

分发时优先匹配最长的完整命令名。若同时注册了 `schedule` 和 `schedule list`，执行 `./dist/app schedule list` 会查询调度规则，执行 `./dist/app schedule --once` 会触发单次调度。要把 `list` 作为参数交给较短的业务命令，可以在命令名后加 `--`，前提是该业务命令接受此参数。

下面的命令在最小应用根目录执行。生成器把 `"report daily"` 作为一个名字，在 `modules/command_report_daily` 创建命令。执行时分别传入 `report`、`daily` 两个词。

~~~sh
hf make command "report daily"
hf help --app report daily
hf run report daily hello
~~~

旧项目需要手动迁移。新版不接受用冒号连接的命令声明或调用，也不会自动改写已有项目。

1. 将 `//hyperf:command`、`//hf:usage`、`//hf:example` 中的命令名改用空格分词。同步修改手写用法、组件和测试。命令词不能含冒号或以短横线开头，首词 `serve` 保留给 HTTP 服务。
2. 更新启动脚本、容器参数和任务调度配置。例如进程参数数组写成 `["./dist/app", "jobs", "run"]`。在 Go 代码中调用 `app.Call(ctx, "jobs status", id)` 时，完整命令名仍是一个字符串。
3. 执行 `hf generate .`、`hf check .` 并测试应用。用 `hf list --app` 和新构建的 `./dist/app --help` 核对命令。部署时同步切换二进制与启动参数，回退也需成对恢复。

`hf build` 和 `hf run` 可以为旧运行时适配多词命令分发。使用 `go run .` 或直接 `go build` 时，请先[更新应用运行时](install.md#升级和回退)。使用 [`database.MigrationCommand`](../data/migrations.md#注册迁移命令) 时也需升级运行时的数据库包。

### 从源码查询应用命令

在框架仓库外的空目录运行以下命令。先创建应用并生成 `ping`，然后分别从项目外和业务子目录查询。无需先运行 `hf build`。

~~~sh
hf new --preset minimal demo example.org/demo
(cd demo && hf make command ping)
hf list --app --json demo
hf help --app ping demo/modules/command_ping
hf help --app app info --dir demo
(cd demo/modules/command_ping && hf list --app && hf help --app ping)
~~~

两次查询 `ping` 都能看到用法 `ping TEXT` 和示例 `ping hello`。未声明用法的命令显示 `命令名 [ARG...]`。业务命令与工具同名时，用 `--app` 指定业务命令。例如，若应用注册了 `build`，就用 `hf help --app build demo` 查询。

多词命令逐词传入，跨目录时用 `--dir DIR` 显式指定项目，例如 `hf help --app --dir demo app info`。单词命令也可以把目录写在名称后。若最后一个词碰巧是当前目录下的子目录名，用 `--dir .` 消除歧义。

`hf list --app --json` 返回含 `commands` 数组的对象。使用相同版本的 `hf`、相同源码和构建条件时，结果与新构建的 `./dist/app --help --json` 一致。`serve` 在首位，其余命令按名称排序。每项包括 `name`、`usage` 和可选的 `summary`、`example`。当应用声明了与内置查询同名的命令时，清单显示业务定义。

两种 `--app` 查询都向上查找最近的 HF 应用。指定 `DIR` 时从该目录开始，否则从当前目录开始。遇到无关的嵌套 `go.mod` 会停止查找，此时可显式指定目标应用目录。

查询忽略父级 `go.work`，只使用本地 Go 工具链和已有依赖，不会联网下载模块。缺少依赖时，请先按项目要求准备好本地模块或缓存。查询保留 `GOFLAGS` 中的构建标签（如 `-tags=one,two`）和竞态检测等选项。遇到输出文件、编译器包装程序或外部构建缓存等不支持的设置时会报错。

查询会校验装配，不运行应用的 `init`、构造函数或业务命令，不访问数据库或 Redis，不改写项目文件或 `dist/`。若装配过期，请在应用根目录运行 `hf generate .`，也可在 `demo` 的父目录执行 `hf generate demo` 后重试。

### 从源码运行应用

沿用上面的 `demo` 和 `ping`。从创建 `demo` 的目录开始，进入业务子目录运行应用。

~~~sh
cd demo/modules/command_ping
hf run app info              # 查看应用信息
hf run ping "hello world"    # ping: hello world
hf run ping --help           # 显示用法
hf run ping -- --help        # ping: --help
hf serve 127.0.0.1:8080
~~~

`hf serve` 等同于 `hf run serve`。未指定地址时使用应用的监听配置。按 Ctrl+C 停止服务。若只想查询，`hf help --app ping` 无需运行应用。`hf run --help` 则会编译并启动应用二进制，Go 的包初始化函数也会运行。

`hf run` 从当前目录向上定位应用，在项目外的系统临时目录编译，然后回到应用根目录执行。根目录必须是可执行的 Go 主包，临时目录必须允许执行程序。每次调用都会重新构建，退出时清理临时目录，保留已有的 `dist/` 和校验文件。

编译使用本机平台，忽略父级 `go.work`，按 Go 设置解析依赖。构建选项遵循[查询命令](#从源码查询应用命令)的限制。装配检查、嵌入文件检查和内置帮助与 `hf build` 一致。若装配过期，先在应用根目录执行 `hf generate .`。

应用直接接收参数、标准输入和中断信号，保留标准输出、标准错误和退出码。构建失败的诊断写入标准错误。Linux 和 macOS 下，收到中断或终止信号后最多等待 10 秒，再次中断会强制结束。

请只在可信项目中执行。业务命令可能写文件、连接数据库或处理消息。调用名为 `list` 的业务命令用 `hf run list`，`hf list` 查询开发工具。直接输入 `hf ping` 会报错，工具不会把未知命令转给应用。

### 开发时自动重启

在框架仓库外新建一个应用，进入业务子目录运行以下命令。

~~~sh
hf new --preset minimal demo example.org/demo
cd demo/modules/app
HF_HTTP_ADDR=127.0.0.1:8080 hf dev
~~~

看到 `LISTEN 127.0.0.1:8080` 后，在另一个终端执行 `curl http://127.0.0.1:8080/healthz`，应返回 `ok`。修改业务代码或项目的 `config/local.json`，保存后工具会重新装配、编译并重启。按 Ctrl+C 停止整组进程。

默认只启动 HTTP 服务。`hf dev` 会更新装配和切面文件，请使用可写的开发副本。它在项目外编译并清理临时程序，保留已有 `dist/`。只运行一次可用 [`hf serve`](#从源码运行应用)。

工具每 150 毫秒检查一次文件内容，最后一次变化后等 300 毫秒再编译。它关注源码、模板、`go.mod`、`go.sum` 和配置目录下的 JSON，忽略装配输出、`dist/`、`tmp/`、`temp/`、隐藏目录和 `vendor/`。配置目录默认为 `config/`，可用 `HF_CONFIG_DIR` 覆盖，相对路径从应用根目录解析。改动环境变量后需要重启工具。

| 保存后的情况 | 正在运行的服务会怎样 |
| --- | --- |
| 首次构建失败 | 工具退出，没有可运行的旧版本 |
| 编译期间又保存了文件 | 丢弃过时的编译结果 |
| 重建失败 | 旧版继续服务。标准错误显示 `previous application still running`，修复后保存即可重试 |
| 重建成功 | 先停旧进程再启新进程，切换期间可能短暂无法连接 |
| 启动失败或某个进程意外退出 | 停止整组进程并报错 |

已有队列项目可先执行 `hf list --app` 核对命令，准备好独立开发用的 Redis。按[消息的投递入口](../services/queue.md)选择匹配的进程，每次只需运行下列一条。

| 命令 | 随 HTTP 一起启动 |
| --- | --- |
| `hf dev --with 'jobs run'` | 消费 `jobs dispatch` 投递的可靠任务 |
| `hf dev --with 'jobs work'` | 消费 `jobs publish` 投递的普通任务 |
| `hf dev --with schedule,worker` | 按规则投递定时任务并消费示例任务流，包括 HTTP 投递的任务 |

`--with` 接受以上四个命令名，用逗号分隔，每种只能选一次。含空格时用引号包住整个选项值，例如 `hf dev --with 'jobs run,worker'`。工具先验证所选命令都已注册。不会自动执行数据库迁移、重放消息或添加确认参数。队列和调度会产生实际读写，请使用隔离的开发配置。

### 查询路由、监听器和切面

在项目根目录中查询已声明的入口。下列命令按当前 Go 构建条件校验装配，不启动应用，也不执行构造函数。装配过期时先用 `hf generate .` 刷新。可在选项之后传入项目目录。

~~~sh
hf describe routes
hf describe routes --method GET --path /healthz --json
hf describe listeners --json
hf describe aspects --json
~~~

三种查询都支持 `--json`，没有匹配项时返回空数组。

| 查询 | 如何读结果 |
| --- | --- |
| `routes` | 按路径和方法排序，附处理函数与相对源码位置。`--method` 忽略大小写，`--path /users` 匹配 `/users` 和 `/users/{id}`，不匹配 `/users2` |
| `listeners` | 按事件类型展开，优先级从高到低排列，同优先级保留注册顺序 |
| `aspects` | 只列出 weave 目标和规则，按声明顺序排列。用 `hf aop check` 查看每个公开方法匹配到的切面及顺序 |

即使 `hf describe aspects --json` 返回空数组，项目也可能有编译期切面。用 `hf aop check --json` 同时查看两种来源。`packages` 是检查的包数，`weave` 和 `compile` 分别列出包装文件和编译期绑定，`diagnostics` 列出诊断信息。CI 需要每条编译期绑定都使用 `aop.Require` 时，加 `--strict` 并检查退出状态。

编译期切面用 `hf aop explain [PACKAGE] TARGET` 查顺序，`hf aop usages [PACKAGE] NAME` 反查切面或注解，`hf aop preview [PACKAGE] TARGET` 预览入口。三者默认扫描 `./...`。

## 查找问题

| 现象 | 命令 |
| --- | --- |
| 不清楚正在使用哪个版本或依赖来源 | `hf version`、`hf doctor .` |
| 新路由未生效或生成文件有变化 | `hf check .`，再根据提示执行 `hf generate .` |
| 想查命令用到了哪些构造函数 | `hf explain 'service greeting'` |
| 想查路由、任务或配置声明 | `hf explain 'POST /services/greeting'`、`hf explain 'job greeting'`、`hf explain 'options services.greeting'` |
| 工具需要读取全部声明 | `hf inspect .` 输出 JSON |
| 只生成或校验一个包的方法包装 | `hf weave ./modules/catalog`、`hf weave-check ./modules/catalog` |

`hf explain` 将查询表达式作为一个参数读取。任务与命令同名时，`hf explain 'job greeting'` 查询任务处理函数，`hf explain 'command job greeting'` 查询生成消息的命令。

生成失败时，先按报错中的文件名和行号定位问题。遇到依赖环时，检查构造函数和注入字段是否互相引用。不要通过直接修改装配文件跳过检查。

## 构建与运行

在应用根目录检查装配、运行测试并构建程序。若手动改过声明，先执行 `hf generate .`。已经有 `dist/` 目录时，先移走旧目录或按[覆盖构建](#覆盖构建)操作。

~~~sh
hf check .
go test ./...
hf build .
./dist/app serve 127.0.0.1:9501
~~~

在应用根目录运行时可读取相对路径下的配置。部署到其他位置时，按[部署说明](../services/deployment.md)配置运行目录、环境和密钥。

`hf build`、`hf run` 和 `hf dev` 通过临时 Go overlay 加入内置查询，保留原有的 `main.go`。项目根目录若有同名的 `000_hf_app_help.go`，或 `GOFLAGS` 中另设了 `-overlay`，构建会报错并保留原文件。直接使用 `go build`、`go run .`、`hf go build` 或 `hf go run` 时没有这些查询。

### 覆盖构建

默认情况下，`hf build` 发现 `dist/` 已存在即退出。确认可以替换旧产物后，在应用目录执行以下命令。简写为 `hf build -f`。若 `dist/` 尚不存在，两种写法都能完成首次构建。

~~~sh
hf build --force .
(cd dist && sha256sum -c SHA256SUMS)
~~~

在 Linux 上，校验成功会显示 `app: OK`。从项目外调用时，可用 `hf build -f --json demo` 指定应用目录，检查[返回的目录和摘要](#环境诊断与-json-输出)。

- 旧目录中只能有两个普通文件 `app` 和 `SHA256SUMS`，校验文件的格式和程序摘要必须匹配。目录或文件使用符号链接时会拒绝覆盖。文件缺失、目录中有其他条目或校验失败时也会停止。需保留旧版本或自建文件时，先把整个目录移到安全位置，再执行普通构建。
- 工具在临时目录编译并写入校验文件，编译失败不改旧产物。替换失败时会尝试恢复旧目录。替换期间 `dist/` 可能短暂不可用，请在独立构建目录操作。避免用 `//go:embed` 包含旧产物，覆盖构建会拒绝这类输入。
- 发布产物时使用项目根目录中的 `.hf-build.lock` 互斥。中断后如有残留，先确认没有构建正在发布，再检查 `dist/` 和 `.hf-build-previous-*/dist/`。若回滚受阻，旧产物会保留在备份目录中。核对校验文件与程序后手工恢复，处理完毕再清理空锁目录。

## 查看应用帮助

下面的例子在空目录创建一个最小应用，标记构建版本并查看帮助。示例版本和提交号是演示值，正式构建时请替换为实际发布信息。

~~~sh
hf new --preset minimal demo example.org/demo
cd demo
hf make command ping
HF_APP_VERSION=1.2.0 HF_APP_COMMIT=abc1234 hf build .
./dist/app help
./dist/app list
./dist/app help app info
./dist/app app info -h
./dist/app ping --help
./dist/app ping -- --help
~~~

`./dist/app` 是可执行文件的路径，`app info` 是这份应用声明的命令。无参数运行 `./dist/app` 会启动 HTTP 服务，等同于 `./dist/app serve`。查看 `./dist/app serve -h` 可了解监听地址的选择顺序。

- 使用 `help`、`-h` 或 `--help` 查看顶层帮助。使用 `help COMMAND ...`、`COMMAND ... -h` 或 `COMMAND ... --help` 查看指定命令的摘要、用法与示例。若前缀本身没有对应的命令，还可按组查看。例如在最小应用里执行 `./dist/app help app` 会列出 `app info` 和 `app preflight`。帮助写入标准输出，成功退出码为 0。查询未知命令会写入标准错误并返回非零。
- 仅有一个参数 `--help` 或 `-h` 时，应用显示该命令的帮助。要把这个参数本身传给业务命令，在命令名后加 `--`。上例最后一条输出 `ping: --help`。`ping hello --help` 会把两个参数都交给处理函数，仍须满足该命令的参数要求。

若提示 `unknown command "--help"`，用 `hf version` 和 `type -a hf` 核对构建工具，再用新版工具重新构建。`hf update --force` 只会重装解析到的版本。遇到代理延迟时，可[直连复核主线版本](#直连复核主线版本)。

### 部署环境的只读查询

内置查询在进入 `main` 前返回，无需应用配置、数据库或 Redis，也不会监听端口。Go 仍会执行包初始化代码，请避免在包级变量或 `init` 中连接外部服务。沿用上面的应用，直接查询已构建的二进制文件。

~~~sh
./dist/app list --json
./dist/app version --json
./dist/app describe routes
./dist/app describe routes --path /healthz --method GET --json
~~~

命令清单的 JSON 格式与[源码查询](#从源码查询应用命令)相同。`list [--json]` 可以列出命令。`list --json`、`help --json`、`-h --json` 和 `--help --json` 都返回含 `commands` 数组的对象，`serve` 排在首位。

`version` 和 `--version` 都支持 `--json`。查询本机工具版本请用 `hf version`。部署包的版本字段可按下表核对。

| JSON 字段 | 含义 |
| --- | --- |
| `application` | 应用名，默认取 Go 模块路径最后一段 |
| `version`、`commit` | 构建时指定的 `HF_APP_VERSION` 和 `HF_APP_COMMIT`。未提供的值显示为 `unknown` |
| `hf_framework` | 运行时来源或版本。随附运行时显示 `local`，固定模块项目显示实际版本 |
| `hf_cli`、`go_version`、`platform` | 构建时使用的 HF CLI、Go 版本和目标平台 |

应用版本和提交号分别限 128 个字符，只允许 ASCII 字母、数字及 `.`、`_`、`+`、`-`。两者会写入二进制文件，请勿填入密钥或私有配置。

`describe routes [--method METHOD] [--path PREFIX] [--json]` 只列出构建时声明的 HTTP 方法和路径，不含运行时手工挂载的路由。筛选规则与 [`hf describe routes`](#查询路由监听器和切面) 一致。最小应用默认列出 `GET /`、`GET /healthz` 和 `GET /readyz`。上例最后一条命令应返回 `[{"method":"GET","path":"/healthz"}]`。

应用已注册同名命令时，`help`、`list`、`version`、`describe routes` 让位给业务实现。应用若已声明 `describe`，也会接收 `routes` 参数。此时参数、输出和运行条件由业务决定。可通过 `--help` 和 `--version` 直接使用内置查询。

要检查运行环境或数据，使用应用实际注册的业务命令。这些命令会启动应用，可能访问外部服务。

| 业务命令 | 运行条件 |
| --- | --- |
| `./dist/app app info`、`./dist/app app preflight` | 模板提供相应命令，预检还要准备[生产环境配置](../services/deployment.md#使用生产配置) |
| `./dist/app jobs stats` | 可靠队列和 Redis。另见[按 ID 查询和重放](../services/queue.md) |
| `./dist/app schedule list` | 新版[调度模板](../services/scheduler.md)和有效配置 |
| `./dist/app migrate status` | [显式注册迁移命令](../data/migrations.md#注册迁移命令)后读取数据库历史表 |

### 编写命令帮助

自定义命令可以在同一个声明注释块里添加下列三行。三项均可省略，每项最多写一次，用法和示例以完整命令名开头。没有用法时显示 `命令名 [ARG...]`。帮助会编入可执行文件，请勿写入密钥或私有配置。

~~~go
//hyperf:command jobs status
//hf:summary 按任务 ID 查询处理状态。
//hf:usage jobs status ID
//hf:example jobs status order-1
~~~

## 核对应用使用的配置目录

例如项目放在 `demo/`，设置 `HF_CONFIG_DIR=profiles` 后，在父目录执行 `hf doctor demo` 与进入项目执行 `hf doctor .` 都检查 `demo/profiles`。即使父目录下也有同名目录，选择仍然相同。`hf run` 和 `hf dev` 在项目根启动应用。直接执行二进制时，请从应用根启动，或改用绝对路径。`HF_SECRETS_DIR` 非空时必须为绝对路径。

预览组件变更时，工具会排除默认的 `config/`、`secrets/`、自定义目录和它们指向的实际位置。如果配置或密钥目录覆盖项目根，预览会停止，请先改用独立子目录。一般的未登记符号链接仍不能带入预览副本。

`hf build` 检查 Go 实际嵌入的文件，发现来自这些目录的输入时会拒绝构建。请将 `go:embed` 指向单独的静态资源目录。部署时才挂载的目录无需提前创建。这项检查无法识别手工复制到其他位置的密钥。

## 环境诊断与 JSON 输出

在任意目录执行 `hf doctor --system`。它会查询当前目录实际选中的 Go 工具链和工作区，展示正在运行的 `hf` 的位置、构建版本与来源。这个检查无需 HF 项目，也不会装配应用或读取应用配置。

在项目外的空目录中，可以用以下命令连续创建、检查和构建独立应用。

~~~sh
hf doctor --system --json
hf new --json --preset minimal demo
hf check --json demo
hf doctor --json demo
hf build --json demo
~~~

这些命令无需终端。使用 `--json` 时，标准输出只写一个 JSON 对象。进度和诊断使用标准错误，脚本请分开读取两个输出流。成功时退出码为 0，结果包含 `command`、`ok: true` 和 `data`。

| 命令 | `data` 的内容 |
| --- | --- |
| `doctor --system` | `hf_path`、`hf_version`、`hf_module`、`hf_source` 和构建工具用的 `hf_go_version`。当前 Go 启动程序为 `go_path`，实际选中的版本和安装根目录为 `go_version`、`go_root`。两者可能来自不同的工具链。 |
| `new`、`check` | 应用目录 `dir`、声明数 `declarations` 和构造函数数 `constructors` |
| `doctor` | 同 `check`，另含 `hf_version`、框架版本或来源 `framework`、是否检查了配置文件 `profile_checked`。检查配置时，`profile_source` 区分默认目录 `default`、项目相对路径 `project_relative` 和绝对路径 `absolute`。运行环境检查也必须通过。 |
| `build` | 发布目录 `dir` 和 `app` 的 `sha256`，可与同目录的 `SHA256SUMS` 核对 |

系统诊断中的 `workspace` 是有效的 `go.work` 路径、显式关闭的 `off` 或未发现工作区的 `none`。`hf_source` 根据工具的 Go 构建信息区分 `module`、`source`、`replacement` 和 `unknown`，无法据此验证发行签名。报告包含本机路径，分享前可先隐去个人目录。

失败时退出码为 1，`ok` 为 `false`，读取 `error.code`、`error.message` 和 `error.hint`。例如再次执行上面的构建命令，现有 `dist/` 保持不变。

~~~json
{"command":"build","ok":false,"error":{"code":"destination_exists","message":"The destination already exists.","hint":"Choose a new directory or move the previous output aside."}}
~~~

脚本应按 `error.code` 判断如何处理。JSON 诊断不附带原始编译器输出、代理凭据或配置值。

| 错误码 | 先检查什么 |
| --- | --- |
| `destination_exists` | 移走旧目录，或确认能否[覆盖构建](#覆盖构建) |
| `stale_assembly` | 在应用目录运行 `hf generate .` |
| `dependency_unavailable` | 依赖版本、模块访问权限和本地替换 |
| `go_unavailable`、`go_incompatible` | 前者检查 Go 的安装路径，后者检查版本要求 |
| `invalid_workspace` | 当前目录实际使用的工作区 |
| `invalid_configuration` | 应用配置文件和环境变量 |

`hf list --json`、`hf describe` 的 JSON 查询、`hf inspect` 和 `hf update --check --json` 沿用各自的格式。应用命令自行处理参数和输出。

## 更新 hf

`hf update` 只替换当前调用的命令行工具。应用的 `go.mod`、`go.sum`、随附的 `framework/` 和生成代码保持原样。要升级应用，先用 [`hf upgrade --plan`](install.md#评估应用升级) 查看依赖来源和本地差异。

如果工具从旧目录布局安装，请按[迁移说明](install.md#从-src-布局迁移)单独安装新版，保留旧工具供原项目使用。包管理器安装的工具通过原渠道更新。

在任意目录先运行 `hf update --check`。核对版本和安装路径，确认可以覆盖同目录的 `.hf.previous` 备份后，再更新并检查结果。

~~~sh
hf update --check
hf update
hf version
~~~

| 命令 | 选择规则 |
| --- | --- |
| `hf update --channel main` | 将主线解析为精确版本后安装。Go 伪版本末段是提交号前缀 |
| `hf update --channel stable` | 只选正式版。没有正式版时退出并保留现有工具 |
| `hf update --version VERSION` | 将 `VERSION` 替换为完整模块版本或伪版本，可显式降级。分支名和短提交号不能直接用作版本 |
| `hf update --force` 或 `hf update -f` | 即使目标版本和当前版本相同也重新安装。可与 `--version VERSION` 或 `--channel` 一起使用 |
| [`hf update --direct`](#直连复核主线版本) | 本次查询和安装 HF 时绕过 Go 模块代理。可与 `--check` 或 `--force` 搭配，支持两种渠道和固定版本，不能与 `--rollback` 同用 |
| `hf update --rollback` | 无需 Go 和网络，将当前版本与同目录的 `.hf.previous` 备份交换。仅保留上一份备份 |

通过 `go install` 安装的正式版默认跟随 `stable`，伪版本默认跟随 `main`。Go 的构建信息不保留原分支名，所以从其他分支或指定提交安装的伪版本也跟随 `main`。预发布版、本地构建或来源不明时，请显式指定渠道或版本。渠道更新不会自动降级。

目标版本相同，工具默认直接返回成功。要重装主线版本，用 `hf update -f --channel main`。要保留特定版本，用 `hf update --version VERSION --force`。若 `hf help update` 只列出长参数，请用 `--force`。强制重装仍复用 Go 缓存，仍会检查权限、执行降级保护、校验文件并备份。`--force` 不能与 `--check` 或 `--rollback` 同用。

脚本可以用 `hf update --check --json`，也可以加 `--channel` 或 `--version`。检查成功均返回 0，读取 `current`、`target`、`channel`、`path` 和 `update_available` 判断是否更新。失败时退出码非零，诊断写到标准错误。检查可能更新 Go 模块缓存。

原地更新支持 Linux 和 macOS，需要本机 Go，沿用 Go 的代理和校验设置。直接运行名为 `hf` 的可执行文件。文件和安装目录要归当前用户所有，其他用户不可写。安装目录还须可写并支持文件锁、硬链接和原子重命名。遇到符号链接、受管安装或权限问题，请使用原安装渠道，或[在自己的目录安装](install.md#快速安装)。

更新进度写到标准错误，依次经过版本解析、下载与编译、文件校验、备份与替换、安装后自检。CI 和重定向输出每步一行。交互终端的两条进度条按完成项计数，不估算剩余时间。

| 进度 | 已完成的操作 |
| --- | --- |
| 第 2 步 `1/2` | HF 模块包已就绪。命中缓存时显示 `cached` |
| 第 2 步 `2/2` | 已在临时目录安装工具。编译包数可能为零 |
| 第 3 步 `4/4` | 模块与命令路径、模块版本、平台和 `hf version` 输出均已核对，接下来才会替换工具 |

下载时还会显示正在下载的模块和 Go 报告的编译包数。若能读取缓存中的 HF 压缩包，还会显示其大小（MiB）。直连 Git 或代理尚未写入缓存时，暂时没有可统计的字节数。

替换后的自检失败时，工具会尝试恢复原文件。若指定的旧版本没有 `update` 命令，可[按提交重新安装](install.md#按提交安装)。

### 另存旧入口的备份

[从 `src` 布局迁移](install.md#从-src-布局迁移)后，`hf update --check` 可能显示有新版本，实际更新却提示 `.hf.previous` 来自旧入口。较早的 CLI 可能只显示 `unrecognized hf backup`。检查版本不验证备份，`go install` 也只替换 `hf`，会留下原备份。新版 CLI 不会自动移动或执行旧入口的备份，也不能直接回滚到该入口。

在 Linux 或 macOS 上，用 `type -a hf` 对照报错中的安装目录。将下方路径换成核对过的绝对路径，在同一终端分步操作。期间不要并行安装或更新。

~~~sh
hf_bin='/实际安装目录'
ls -ld "$hf_bin" "$hf_bin/hf" "$hf_bin/.hf.previous"
~~~

确认目录和两个文件都归自己所有，其他用户不可写，两个文件都是普通可执行文件。发现符号链接、异常权限或来源不明的文件时请停止，保持文件原样。确认安全后，只读取备份的构建信息。

~~~sh
go version -m "${hf_bin:?}/.hf.previous"
~~~

仅当 `path` 为 `github.com/hyperf/hf/src/cmd/hf`、`mod` 为 `github.com/hyperf/hf` 且没有模块替换，版本、`GOOS` 和 `GOARCH` 与自己安装过的旧工具相符时，才将备份移入同一目录下新建的私有空目录。以下命令不会覆盖已有归档。

~~~sh
(
  set -eu
  cd -P "${hf_bin:?}"
  test -f ./.hf.previous
  test ! -L ./.hf.previous
  saved=$(mktemp -d "$PWD/.hf-legacy.XXXXXXXX")
  mv -n ./.hf.previous "$saved/hf"
  test ! -e ./.hf.previous
  test -f "$saved/hf"
  printf '%s\n' "$saved/hf"
)
~~~

任一步失败就停止。记下输出的另存路径，确认文件已保存后，重试原来的更新命令并用 `hf version` 核对。成功替换后，新的 `.hf.previous` 保存本次更新前的 CLI。`hf update --rollback` 使用这份新备份，另存的旧文件保持原样。

### 直连复核主线版本

代理可能成功返回缓存的旧提交。通过代理检查 `main` 且显示 `already up to date` 时，文本输出会提示用 `--direct` 复核。`--force` 只重装已解析的版本，不会刷新代理缓存。

先确认网络策略允许访问源仓库。即使设置了 `GOPROXY=off`，加上 `--direct` 也可能访问源站。以下两条命令只检查版本，不替换工具。

~~~sh
hf update --check --channel main
hf update --check --channel main --direct
~~~

对比目标版本和提交号前缀。脚本可给两条命令都加上 `--json`，比较 `target` 和 `update_available`，JSON 字段保持不变。确认要跟随主线后，用 `hf update --channel main --direct` 更新，再运行 `hf version`。

`--direct` 只在本次命令中将 `github.com/hyperf/hf` 加入 Go 当前生效的 `GONOPROXY`，保留原有规则、其他依赖的代理选择、校验策略和渠道的防降级保护。全局配置不变，Go 仍可复用本地缓存。旧版工具可[临时设置 GONOPROXY](install.md#直接从-github-安装)。
