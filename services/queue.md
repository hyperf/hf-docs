# 异步队列

[开发手册](../README.md) · [Kafka、NATS 与 NSQ](brokers.md) · [定时任务](scheduler.md) · [部署与停机](deployment.md)

发邮件、生成报表等耗时工作可以交给独立进程。发布端等队列接受消息就能返回，消费者稍后按任务名调用处理函数。看到 `accepted` 只说明投递成功。要知道业务是否完成，还得查任务状态或业务结果。

本章先用 Redis 跑通一个可重试的任务，再介绍[事务去重](#为外部消息建立-mysql-事务回执)、[RabbitMQ](#在应用骨架中加入-rabbitmq)、[按键分区](#按键分区处理同步任务)和 [Redis 故障转移](#redis-streams-接管与切主)。

本文用 [`queue/redisjob`](../api/go/queue.md#queueredisjob) 管理任务状态。它把任务正文、租约、重试计划和死信保存在 Redis。票据由独立的投递驱动传递，下面的示例用 [`queue/redisstream`](../api/go/brokers.md#queueredisstream) 读写 Redis Streams。

随附运行时的队列模板直接导入 `github.com/hyperf/hf/queue/redisjob`。指定 `--require` 时，为兼容较早版本，模板用 `redisjob "github.com/hyperf/hf/queue/reliable"`，两种模板都写 `redisjob.New`。已有项目可以继续使用 `reliable.Config` 和 `reliable.New`。只切换导入时保留原有任务前缀、投递目标和消费命令。

## 选择对应的消费者

| 投递方式 | 启动进程 | 数据和失败处理 |
| --- | --- | --- |
| `jobs dispatch` 读取标准输入 | `jobs run` | 注册任务，Redis 持久化重试状态和死信，支持查询与人工重放 |
| `jobs publish MESSAGE` | `jobs work` | 注册任务的普通 Redis Stream。最终失败的消息保持待确认状态，修复后再接管 |
| `POST /jobs/{id}` 或 `schedule` | `worker` | 示例字符串任务，结果通过 `GET /jobs/{id}` 读取，可[设置保留期](#字符串任务的可选保留策略) |

三个入口使用独立的 Stream，启动 HTTP 服务也不会自动启动消费者。需要在进程重启后保留重试次数、查询失败原因或人工重放时，选择第一行的 `jobs dispatch` 和 `jobs run`。

`jobs status`、`jobs stats` 和 `jobs dead` 只能查到这组命令处理的任务。如果状态一直没变化，先核对消费者命令、Redis 实例、前缀和任务声明。

开发时用 `hf list --app` 查看应用命令，也可以用 [`hf dev --with`](../quick-start/cli.md#开发时自动重启) 同时启动 HTTP 和选定的消费者。部署后用 `./dist/app --help` 确认当前项目有哪些消费者。查看单个命令的帮助不会投递、确认或重放消息。

## 创建并处理第一个任务

准备一套独立的 Redis 6.2 或更高版本实例。以下命令假定本机开发实例在 `127.0.0.1:6379`，无需密码。生产者和消费者使用相同的应用版本和 Redis 前缀。不同应用或环境请设置不同前缀。

在第一个终端创建项目并启动消费者。

~~~bash
hf new --with queue demo example.org/demo
cd demo
hf make service greeting
hf build .
./dist/app jobs dispatch --help
./dist/app jobs replay --help
export HF_CFG__REDIS__ADDR=127.0.0.1:6379
export HF_CFG__REDIS__PREFIX=greeting_dev
./dist/app jobs run
~~~

在第二个终端进入 `demo` 目录，使用相同的 Redis 配置投递任务。

~~~bash
export HF_CFG__REDIS__ADDR=127.0.0.1:6379
export HF_CFG__REDIS__PREFIX=greeting_dev
./dist/app job greeting order-1 你好 | ./dist/app jobs dispatch
./dist/app jobs status order-1
~~~

`job greeting` 把任务编码成一条 JSON 消息，`jobs dispatch` 从标准输入读取它并返回 `{"status":"accepted"}`。如果 `jobs status` 查到的 `state` 还没变为 `done`，稍后再查一次。任务完成后，在消费进程的工作目录读取结果。

~~~bash
cat var/jobs/results/greeting/job-order-1.txt
~~~

文件内容默认为 `job:greeting:你好`。示例把结果写在本机，`HF_JOB_DIR` 可以改变存储根目录。部署多个副本时，改用各副本都能访问的业务存储。

不要把敏感数据放进命令行参数。可在应用中构造任务，或将受保护的文件重定向给 `jobs dispatch`。

## 编写处理函数

打开 `modules/service_greeting/entry.go`，找到标有 `//hyperf:job greeting` 的 `Job` 函数。装配器会按声明的类型解码负载并注入服务依赖。若只需要任务，不需要完整的 `greeting` 服务，也可以单独生成一个任务，例如 `hf make job welcome`。

接下来添加一个报表任务。将以下代码保存为 `modules/service_greeting/report.go`。

~~~go
package service_greeting

import (
	"context"
	"errors"
	"log/slog"

	"github.com/hyperf/hf/queue"
)

type Report struct {
	Month string `json:"month"`
}

//hyperf:job report
func ProcessReport(ctx context.Context, id string, in Report) error {
	if in.Month == "" {
		return queue.Permanent(errors.New("missing month"))
	}
	if err := ctx.Err(); err != nil {
		return err
	}
	slog.InfoContext(ctx, "report requested", "id", id, "month", in.Month)
	return nil
}
~~~

保存后执行 `hf generate .`，停止旧的 `jobs run`，改用 `go run . jobs run` 加载新声明。另一个终端在同一目录用相同的 Redis 配置运行下列命令。

~~~bash
printf '%s\n' '{"id":"report-01","name":"report","payload":{"month":"2025-01"}}' |
  go run . jobs dispatch
go run . jobs status report-01
~~~

示例只记录请求。接入真实业务后，把 `ctx` 传给数据库或外部客户端，以便超时和停机时中止等待。业务结果提交后才返回 `nil`。依赖暂时不可用时返回普通错误，让队列安排重试。像缺少月份这样的永久错误，用 `queue.Permanent(err)` 标记。

## 测试队列发布

假设第一次发布遇到 `errBusy`，业务代码应该重试一次。让待测代码接收 `queue.Publisher`，在测试文件中导入 `github.com/hyperf/hf/hftest/fake`，用 `jobs := fake.NewPublisher(errBusy, nil)` 预设这两次发布的结果。

等所有发布调用结束后，检查 `jobs.Verify()`。它会核对预设结果是否刚好用完，不会清空记录。

| 有效发布次数 | 最后一次发布的返回值 | `jobs.Verify()` 的结果 |
| --- | --- | --- |
| 1 | `errBusy` | 返回错误，还剩一个预设结果，说明没有重试 |
| 2 | `nil` | 返回 `nil`，两项预设都已用完 |
| 3 | `fake.ErrUnexpectedCall` | 返回包装了 `fake.ErrUnexpectedCall` 的错误，说明多发了一次 |

即使业务代码忽略了第三次发布的错误，测试仍可用 `errors.Is(jobs.Verify(), fake.ErrUnexpectedCall)` 检出多余的调用。用 `jobs.Attempts()` 核对每次尝试的错误，用 `jobs.Published()` 核对成功消息的 ID 和内容。上表的后两种情况都只成功发布了一条消息。

只预期一次成功时用 `fake.NewPublisher(nil)`。不限制次数时用 `fake.NewPublisher()`，此时 `Verify()` 始终返回 `nil`。已取消的调用和无效消息也会记录尝试，但不会消耗预设结果。相同 ID 不会自动去重。传入消息和读取快照时都会复制 `Payload`。

要验证任务处理，把捕获的消息交给 `Worker.Handle`。发布记录无法证明代理已持久化消息或消费者已确认消息，驱动行为还要在隔离服务上验证。另见[出站请求与通知示例](../quick-start/testing.md#验证出站请求和通知)。

## 核对投递和消费

按[组件示例](../quick-start/testing.md#运行组件示例)创建应用后，在 `demo` 中运行 `hf go test -count=1 -v -run '^TestDispatch$' .`。[商品索引示例](https://github.com/hyperf/hf/blob/main/.github/checks/application/testdata/explicit/modules/dispatch/dispatch.go)用 `Submit` 向 `queue.Publisher` 发布 `title.index.v1`，用 `//hyperf:job` 注册处理函数 `Apply`。消息 ID 由租户、SKU 和修订号组成，例如 `tenant-7:sku-42:rev-3`。重投同一次变更时沿用原 ID。

测试用替身捕获消息，确认发布后索引仍为空。将同一条消息交给消费者两次，只保留一条结果。同一 ID 对应不同标题时返回永久错误。消费者用原调用上下文再次投递自身时，`Submit` 返回 `ErrRecursive`。

这个索引只在当前进程内去重。退款和待发通知需要共同提交时，改用[事务 Outbox](#用事务-outbox-补发通知)。[`TestRefundReceipt`](https://github.com/hyperf/hf/blob/main/.github/checks/application/testdata/explicit/modules/app/outbox_test.go) 使用真实 MySQL 事务和发布器替身，验证消息 ID 冲突会回滚退款，模拟确认丢失后重复投递只写入一条通知。外部服务仍需按业务键去重。

## 重试和死信重放

`jobs run` 默认给每代任务 3 次尝试机会。第一次遇到普通错误，等 1 秒再试。第二次仍然失败，等 2 秒再试。第三次失败就进入死信。永久错误和未知任务直接进入死信。消费者重启后会接着之前的次数计算。

默认每 100 毫秒检查最多 32 条到期记录，单次处理的协作超时为 3 秒，执行租约为 5 秒。要调整这些参数，查看生成项目 `modules/app/queue.go` 中的 `DurableJobs` 和 `RunJobs`。

排查失败时，先看积压，再按死信 ID 查详情。

~~~bash
./dist/app jobs stats
./dist/app jobs dead
./dist/app jobs status order-1
~~~

`jobs stats` 中，`outstanding` 是等待、传输中和执行中的任务总数。`due` 是其中已到期或租约已过期的部分。`dead` 是待人工处理的死信数。

`jobs dead` 列出最早的 100 个死信 ID。用 `jobs status ID` 查看状态、尝试次数、失败原因和代次 `generation`。重放前先查日志，修复依赖或处理器，并核对是否已发生扣款等外部操作。

假设 `order-1` 处于死信状态且当前代次为 0，此时才执行 `./dist/app jobs replay order-1 0`。上文已完成的示例任务不能重放。命令会核对状态和代次，成功后代次加一，尝试次数归零。若发生冲突或没有收到回复，先重新查询。

### 追踪任务的发送与消费

普通任务直接发送 `queue.NewMessage` 的结果，对应 `worker.Handle`。任务追踪使用独立目的地。首次用 `rec.PublishJob` 发送，或保存 `telemetry.Job` 产生的完整消息。消费时用 `rec.JobHandler(worker.Handle)`。可靠队列把这个函数作为 `redisjob.Config.Handler`，等核对持久化的原始信封后才解包。生成的普通任务仍使用 `queue.Register`，只接受业务值。不要仅替换生产端，详见[升级和回退任务追踪](observability.md#升级和回退任务追踪)。

### 谁决定重试和死信

直接调用 `worker.Handle(ctx, msg)` 时，Worker 按自己的 `queue.Policy` 安排尝试、等待和死信。若 `redisjob.Queue` 使用 `worker.Handle` 作为处理函数，可靠队列负责同一张票的时限、重试和死信。内层 Worker 只执行一次，不会再叠加自己的重试次数或调用自己的死信回调。升级已有组合时，把需要保留的尝试次数和间隔放到外层配置。已有任务沿用首次投递时记录的策略。

中间件应传递收到的上下文，保留消息的 ID、名称和代次，每次只调用下游一次。自行实现调度器时，可用 `queue.RunAttempt(ctx, msg, handler)` 为一次执行建立调用作用域。由调度器负责设置期限、处理 panic 和保存执行结果。

| 处理函数的结果 | 释放本次资源时出错 |
| --- | --- |
| 业务已提交，返回 `nil` | 记为成功，记录清理故障 |
| 暂时失败 | 按业务错误安排重试，即使释放错误为 `queue.ErrPermanent` 或超时 |
| 明确永久失败 | 不再重试，按所选队列的死信策略处理 |

日志中的 `queue: job scope cleanup failed` 表示本次资源释放出错。单独排查释放函数，避免因这条日志重放已提交的业务。自定义驱动收到 Worker 返回的错误时，用 `queue.IsPermanent(err)` 判断是否应终止投递。直接调用 Worker 后，`errors.Is` 仍能检查业务和清理两类原因。RabbitMQ 原生死信也按业务结果分类。

即使处理成功，进程仍可能在持久化终态或发送 ACK 之前退出。请继续使用业务幂等键。协作超时不会强行中断阻塞的清理函数，超过租约也可能触发接管。

### 根据下游响应延后重试

如果下游要求至少等 30 秒再试，在可靠队列的处理函数中返回 `redisjob.RetryAfter(err, 30*time.Second)`。例如原计划等待 2 秒，这次就改为 30 秒。队列取两个等待时间中的较大值，向上取整到毫秒，将下次执行时间写入 Redis，消费者可以继续处理其他任务。

延迟只影响这一次普通临时错误的重试。超时仍按原策略处理，永久错误和次数耗尽的任务仍进入死信。下游提供的等待值若不可信，先按业务要求设置上限。

修复故障后，要错开死信恢复时间，可读取死信记录，调用 `q.ReplayAfter(ctx, id, record.Message.Generation, 5*time.Minute)` 并检查错误。延迟须为非负整毫秒。成功后旧票据失效，尝试次数归零，新一代任务按 Redis 时间延迟 5 分钟。若返回 `redisjob.ErrConflict`，重新查询记录。`ReplayAt` 和命令行重放仍立即调度。

## 用事务 Outbox 补发通知

退款已经入账，进程却在发通知前退出。要在重启后补发，把退款和待发消息写进同一个 MySQL 事务，再由独立进程读取并发布。可容忍进程退出时漏掉的工作仍可使用 `tx.AfterCommit`。同一条通知只选一条发送路径。

### 准备应用和表

- 使用支持此能力的 CLI，在空目录运行 `hf new --preset minimal --with database,queue refunds example.org/refunds`。准备 MySQL 8 和 Redis 6.2 以上版本的隔离实例。只负责写入待发消息的应用可单选 `database`，无需 Redis。
- 随附运行时在选择 `database`、`orm`、`cache` 或 `service` 预设时包含 `framework/queue/outbox` 和两份 SQL。空的 `minimal`、单选 `queue` 和默认 `orders` 不含此包。旧项目先备份，在副本中按所需组件生成对照应用，核对差异后整体更新运行时和模块文件，重新生成、检查和测试。仅升级 CLI 不会改动已有应用。
- 完整模块项目按[升级和回退](../quick-start/install.md#升级和回退)核对固定版本和 `replace`。在应用根目录执行 `GOWORK=off go doc github.com/hyperf/hf/queue/outbox.Store.Relay` 确认当前依赖提供所需 API。
- 在部署前将目标版本的 `outbox.Schema`（`schema.sql`）作为一项新的[数据库迁移](../data/migrations.md)固定下来，显式在业务库建立 InnoDB 表 `hf_jobs`。核对既有表的字段和索引，建表语句不会修补旧结构。启动应用不会自动建表或运行中继。下例无需 `inbox.sql`。

示例使用两张业务表。只在空的示例库中创建，正式项目将它们纳入迁移。

~~~sql
CREATE TABLE refunds (id VARBINARY(200) PRIMARY KEY, cents BIGINT NOT NULL) ENGINE=InnoDB;
CREATE TABLE notices (job_id VARBINARY(255) PRIMARY KEY) ENGINE=InnoDB;
~~~

### 写入和消费

在 `modules/app/outbox.go` 中加入以下函数。退款编号由应用生成，全局唯一，同一笔退款重试时保持不变。示例只在本库写一条通知记录。

~~~go
package app

import (
	"context"
	"database/sql"
	"errors"
	"time"

	"github.com/hyperf/hf/data/transaction"
	"github.com/hyperf/hf/queue"
	"github.com/hyperf/hf/queue/outbox"
)

func recordRefund(ctx context.Context, db *sql.DB, id string, cents int64) transaction.Outcome {
	return transaction.Within(ctx, db, func(tx *transaction.Scope) error {
		if id == "" || len(id) > 200 || cents <= 0 {
			return errors.New("invalid refund")
		}
		msg, err := queue.NewMessage("refund-"+id, "refund.completed", id)
		if err != nil {
			return err
		}
		if _, err = tx.ExecContext(ctx, "INSERT INTO refunds(id,cents) VALUES(?,?)", id, cents); err != nil {
			return err
		}
		return outbox.Enqueue(ctx, tx, msg)
	})
}

func relayRefunds(ctx context.Context, db *sql.DB, p queue.Publisher) (int, error) {
	return (outbox.Store{DB: db}).Relay(ctx, p, outbox.Config{
		Batch: 50, MaxSends: 5, ReceiptWait: 30 * time.Second,
	})
}

func refundHandler(db *sql.DB) queue.Handler {
	return (outbox.Store{DB: db}).Wrap(func(ctx context.Context, tx *sql.Tx, m queue.Message) error {
		if m.Name != "refund.completed" {
			return errors.New("unexpected task")
		}
		_, err := tx.ExecContext(ctx, "INSERT INTO notices(job_id) VALUES(?)", m.ID)
		return err
	})
}
~~~

在应用根目录执行 `hf generate .`、`hf check .` 和 `go test -mod=readonly ./...`。要验证补发行为，三个进程连接同一个 MySQL 主库，让本例独占 `hf_jobs`，只使用一个逻辑订阅者。

1. 先只运行写入端，调用 `recordRefund(ctx, db, "42", 500)` 并检查[事务结果](../data/database.md)。提交后退出，`hf_jobs` 中的 `refund-42` 应为 `pending`，`notices` 为空。若回滚，两项写入都撤销。重复写入会遇到唯一键冲突，提交结果不明或请求重试时，先按原编号核实退款金额和待发消息。
2. 另起中继进程，定期调用 `relayRefunds`。用 `redisstream.New` 创建专用流的发布器和消费者，配置相同的流名和消费组。每次调用只扫描一批到期记录，返回成功发布数和错误。记录错误并退避重试。中继领取后退出、发布失败或发布结果不明，未收到本库回执的消息在 30 秒后可再次领取。
3. 消费进程调用 `driver.Consume(ctx, refundHandler(db))`。处理函数只在收到的事务中写入，返回错误则回滚。成功时通知与 `hf_jobs` 的 `done` 状态一起提交。即使 Redis 确认丢失，重复投递也只应有一条通知。取消上下文后等待消费退出，再关闭驱动及其借用的客户端。

### 处理异常和重放

- 相同 ID 的消息内容与原记录不符时，`Wrap` 返回 `outbox.ErrMismatch`。应隔离并核查来源。业务主键与消息 ID 需要覆盖整个重试和人工重放周期。
- 到达发送上限后，下次到期检查将任务标成 `exhausted`，同代迟到的有效投递仍可完成。核实业务结果、修复问题后，只有 `dead` 或 `exhausted` 的任务可以人工重放。涉及审批或交接时，请[按审批代次重放](#按审批代次重放-outbox-任务)。此处的状态在 MySQL，`jobs replay` 管理的是另一套 Redis 任务。
- 回退应用前先停止写入并核对未完成的任务，保留待发记录和消费回执。邮件、支付和跨库写入仍需各自的幂等键与结果核对。多个逻辑订阅者可各自使用[外部消息回执](#为外部消息建立-mysql-事务回执)。

### 按审批代次重放 Outbox 任务

两名值班人员都查看了第 0 代死信。甲重放后，第 1 代又进入死信。此时乙若只按 ID 调用 `store.Replay(ctx, id)`，就会重置第 1 代的发送次数和失败次数。要让审批只对查看过的那一代有效，请使用 `outbox.Store.ReplayAt`。

先在应用根目录运行 `GOWORK=off go doc github.com/hyperf/hf/queue/outbox.Store.ReplayAt`，确认当前运行时提供该方法。已按当前 `outbox.Schema` 建表的应用无需改表。

1. 从 MySQL 主库读取任务的 `job_id`、`state`、`generation`、`sends` 和 `failed_attempts`，核对业务记录和外部操作。审批时保存任务 ID 和当时的代次，整个审批期内不要删除记录再复用 ID。
2. 执行时用 `store := outbox.Store{DB: db}` 创建操作对象，调用 `store.ReplayAt(ctx, id, generation)`。传入审批时保存的 `uint64` 代次，不要用刚查到的新代次替换它。方法会在一次更新中核对 ID、代次和当前状态是否为 `dead` 或 `exhausted`。
3. 返回 `nil` 表示该代任务已重置为 `pending`，代次加一，发送次数和失败次数归零，可由中继立即领取。同代并发操作最多一次成功。旧代投递和死信不能再更改新代任务。

若 `errors.Is(err, outbox.ErrReplayConflict)` 成立，本次操作不会改变任务状态、发送次数、失败次数和下次发送时间。记录可能不存在、代次不符、已达代次上限或当前状态不允许重放。`done` 任务不能重放。回到第 1 步复查，需要重放时重新审批。上例中乙仍传入 0 会收到冲突，只有复查第 1 代并获批后才能推进到第 2 代。

冲突也匹配 `outbox.ErrNotReplayable`，处理错误时先判断更具体的 `outbox.ErrReplayConflict`。数据库或上下文错误要另外处理，回执不明时先查主库。原有 `Replay(ctx, id)` 仍按 ID 操作，不能用来自动重试冲突。回退到旧运行时前，先停用依赖代次审批的操作入口并移除对新方法的调用。

## 幂等与停机

队列按至少一次投递设计。进程可能在业务写入成功后、登记任务完成前退出。其他消费者等租约过期后可以重新调度这笔任务，因此要用稳定的业务唯一键、事务内幂等记录或下游幂等接口防止重复执行。

例如订单扣款，用订单号和操作类型作为唯一键，把幂等记录与账本变更放在同一笔数据库事务中。若数据库已提交但 HTTP 回复中断，重试仍使用同一个键。命中已有记录时核对金额和业务内容，一致就返回成功，有冲突就停止并核查。

`jobs dispatch` 接受单条不超过 64 KiB 的消息，可附一个换行。首次提交省略 `generation`。同一前缀下的任务共用 ID 空间，即使任务名不同也可能冲突。用相同 ID 和相同编码内容重复提交可复用已有记录，更改内容则可能触发冲突。

Redis 默认保留成功记录 24 小时，死信保留到重放。合理设置持久化和容量，避免未完成的任务被驱逐。业务唯一约束要覆盖全部重试和人工重放周期，不能只依靠 Redis 的记录保留期。停机时发送终止信号后等待消费者退出，给在途任务留足清理时间。

自行接入消息系统时，用 `queue.NewMessage` 构造消息，调用 `queue.Publisher.Publish` 投递。`queue.Driver` 提供消费和关闭接口。若用 `redisjob.Queue` 管理延迟与重试，即使 RabbitMQ 或 Kafka 负责传递消息，任务状态仍保存在 Redis。为领取凭据单独配置投递目标，避免与普通业务消息混用。

### 字符串任务的可选保留策略

如果应用持续接收 `POST /jobs/{id}` 或 `schedule` 投递的任务，先决定结果要保存多久、何时允许复用 ID，以及是否需要回放历史票据。启用商品示例时，`POST /items/{id}/jobs` 也走这条路径。消费命令是 `worker`。

| 入口 | 成功记录与定时槽 | 字符串结果 | 票据与消费者 |
| --- | --- | --- | --- |
| 默认 `tasks.New` | 24 小时 | 不设过期时间 | 确认后仍保留票据，退出后保留消费者 |
| 显式选择 `tasks.NewExclusive` | 默认 24 小时 | 默认 48 小时 | 单组确认后删除该票据，正常退出时尝试移除本次没有待确认项的消费者 |

需要共享流、回放历史或长期保留结果时，继续使用原入口并规划容量。这里管理的是 `<prefix>:tasks|stream`。注册任务的 `jobs dispatch`、`jobs run` 和 `jobs replay` 使用 `:durable`，`jobs publish` 和 `jobs work` 使用 `:registry`，两者都有自己的流。不要用 `jobs replay` 处理字符串任务的死信。

#### 启用独占模式

1. 在应用根目录运行 `GOWORK=off go doc github.com/hyperf/hf/starter/tasks.NewExclusive`。找不到方法时，先[升级固定模块或随附运行时](../quick-start/install.md#升级和回退)。已有项目还要对照新版模板更新 `Worker` 的退出处理，避免将取消时的清理失败当作正常停机。只升级 CLI 不会更新已有项目。
2. 确认票据流只供 `jobs` 消费组使用。同一组可以有多个消费者。工作进程要求 Redis 7.0 以上，依赖 Lua 的 `redis.acl_check_cmd`。Redis 6.2 可继续使用默认入口。
3. 在生成应用的 `modules/app/queue.go` 中，替换 `NewTasks` 里的构造调用，保留错误检查。让 HTTP 服务、调度器和工作进程使用相同版本、任务前缀和保留策略。

~~~go
jobs, err := tasks.NewExclusive(client, prefix, rec, tasks.Retention{
    Success: 24 * time.Hour,
    Result:  48 * time.Hour,
})
~~~

两个字段分别用零值选择默认值，非零时长须为整数毫秒。`Success` 不得短于 5 秒的执行租约，`Result` 不得短于 `Success`。成功记录从任务完成时计时，结果从首次写入时计时。重复提交或重复投递不会刷新仍在保留期内的结果。

只要成功记录或结果仍在，同值重提不会重新入队，异值返回 `tasks.ErrConflict`，HTTP 状态为 409。结果可能先过期，此时 `Result` 返回 `tasks.ErrNotFound`，查询接口返回 404。同值提交即使收到 202，也不会补写已过期的结果。两者都过期后才可将原 ID 用于新任务。死信仍保留。订单等长期不能重复的业务要另存幂等记录。

直接使用可靠队列时，可调用 `q.PublishIfNoResult(ctx, msg, resultKey)`。当前队列使用独立 Redis 实例的 `*redis.Client`。给这个 ID 使用独立的字符串结果键，避免和任务、索引及其他 ID 的结果键冲突。检查结果和调度在同一脚本里完成。返回值依次为结果字符串、`found` 和错误。先检查错误，再在 `found` 为真时比较业务内容。方法不会写入结果或延长保留期。

#### 核对权限与切换顺序

自定义 Redis 账号要对实际任务前缀拥有相应权限。沿用可靠队列及结果读写权限，允许执行 `EVALSHA` 和 `EVAL`，发布脚本还会读取结果键。流的创建、发布、消费和接管需要 `XGROUP CREATE`、`XADD`、`XREADGROUP`、`XAUTOCLAIM`、`XPENDING` 和 `XCLAIM`。独占模式在消费前还检查 `XINFO GROUPS`、`XACK`、`XDEL` 和 `XGROUP DELCONSUMER`。检查失败时消费组可能已经创建，并行的发布操作也可能已经写入票据。修复权限后先核对积压和待确认项。

确认时若发现第二个组，当前组只确认，不删除共享票据。恢复单组后，新确认的票据又会删除，不能靠临时增加消费组保留历史。单组消费期间撤销删除权限，驱动会在确认前报错，待确认项应留给有权限的进程接管。若仅在退出时移除消费者失败，检查 `XINFO CONSUMERS` 和 `XPENDING`，不要据此重做已成功的业务。

建议为字符串任务单独分配新前缀。全局 `redis.prefix` 还影响其他组件。只切换字符串任务时，在 `NewTasks` 中单独为 `tasks.NewExclusive` 设置前缀。先停止旧写入，排空旧任务，核对死信并按需归档结果，再停掉旧消费者。不同前缀之间不会共同去重。复用旧前缀时，历史结果不会补设过期时间，已确认的旧票据不会批量删除。新进程若接管旧的待确认票据，完成单组确认后会删除该票据。回退前同样要停写、排空并核对数据。回退代码无法恢复已删除的票据或已到期的结果。

#### 处理异常退出

进程异常退出后，先让健康进程接管待确认列表并完成处理。不得只按空闲时长批量移除消费者。以下脚本只供维护窗口使用。先停掉这个任务前缀下的所有工作进程，确认不会自动拉起，再逐个处理已确认退出的消费者。

维护账号需能查看 `XINFO CONSUMERS`、查询 `XPENDING`、执行 Lua 及 `XGROUP DELCONSUMER`。将 `<prefix>:tasks|stream` 作为唯一的键，两个参数依次为 `jobs` 和 `XINFO CONSUMERS` 返回的完整消费者名称。检查和移除必须在同一次脚本调用中完成。

~~~lua
if #ARGV ~= 2 or ARGV[1] ~= 'jobs' or #ARGV[2] ~= 45 or not string.match(ARGV[2], '^ephemeral%-hf%-%x+$') then
    return redis.error_reply('invalid consumer')
end
if #redis.call('XPENDING', KEYS[1], ARGV[1], '-', '+', 1, ARGV[2]) ~= 0 then
    return redis.error_reply('pending deliveries remain')
end
return redis.call('XGROUP', 'DELCONSUMER', KEYS[1], ARGV[1], ARGV[2])
~~~

返回值是移除的待确认项数，正常应为 0。再用 `XINFO CONSUMERS` 确认指定名称已消失，并复查 `XPENDING`。

稳定运行时，按每秒新增的不同 ID 数和各自保留期估算成功记录与结果键数量，预留流量波动和积压空间。持续监测 `XLEN`、`XPENDING`、`XINFO CONSUMERS` 和结果键的 `PTTL`。死信、历史数据、未排空的任务、共享流和异常退出留下的消费者都要另计，保留期无法限制 Redis 的总内存用量。

### 为外部消息建立 MySQL 事务回执

要把一条外部消息对应的业务变更和处理回执一起提交，可用[支持事务 Outbox 的运行时](#用事务-outbox-补发通知)中的 `queue/outbox` 包。先通过数据库迁移执行 `outbox.InboxSchema`，在业务库创建 InnoDB 表 `hf_inbox`。生产者无需写入 `hf_jobs`。

给每个逻辑订阅者一个稳定的名称，如 `billing`，所有副本共用。调用 `(outbox.Store{DB: db}).Inbox("billing", apply)`，检查错误后把返回的处理函数交给消费者。

`apply` 的签名是 `func(context.Context, *sql.Tx, queue.Message) error`。只在传入的事务里执行本地 SQL，不自行提交、回滚或执行会隐式提交的 DDL。函数返回错误时业务写入和回执一起回滚，成功时两者一起提交，随后驱动才能确认消息。

- 相同订阅名和消息 ID 的并发投递会在数据库中串行核对。成功后再收到相同内容，直接返回成功。重放代次变化也复用原回执。
- 按 `queue.Encode` 的结果核对内容，计算前将代次归零。任务名、负载或 JSON 对象键顺序变化可能返回 `outbox.ErrMismatch`。隔离冲突消息并排查生产者，避免无限重投。
- 不同订阅者各执行一次。回执没有自动过期机制，清理前应确认所有重投和人工重放窗口都已关闭。HTTP 调用和其他库的写入仍需各自的幂等保证。

## 在应用骨架中加入 RabbitMQ

用支持 `--with rabbit` 的 CLI 在空目录生成应用。准备好 Go 模块缓存或可用的模块代理。以下验证只编译发布器，无需启动 RabbitMQ。

~~~sh
export GOWORK=off
hf new --preset minimal --with rabbit events example.org/events
cd events
mkdir pubcheck
cat > pubcheck/verify.go <<'EOF'
package pubcheck
import "github.com/hyperf/hf/queue/rabbit"
var _ = rabbit.NewPublisher
EOF
go build -mod=readonly ./pubcheck
go mod tidy
go build -mod=readonly ./pubcheck
~~~

两次构建都应成功。默认骨架通过 `replace` 使用 `./framework`。只选 `queue` 不会引入 AMQP 依赖，只选 `rabbit` 也不会启动 Redis 队列。两者都需要时用 `--with queue,rabbit`。

选择 `rabbit` 后，骨架会随附 `queue/rabbit`、`amqp091-go` 依赖及校验信息。`modules/app/rabbit.go` 提供 `OpenRabbitPublisher`，使用已有交换机并启用发布确认。何时连接和关闭由业务代码决定。

已有项目先在副本中按原配置加上 `rabbit` 生成对照项目，按[升级说明](../quick-start/install.md)核对本地改动、随附运行时和模块文件。只运行 `go mod tidy` 无法补齐被本地替换的框架源码。使用 `--require` 时，固定的框架版本须已包含 `rabbit.NewPublisher`。

### 向已有 RabbitMQ 交换机发布原始消息

消费者要求固定的 AMQP 格式时，使用 `rabbit.NewPublisher` 发送原始消息。它只需要连接和写入指定交换机的权限，交换机、队列和绑定由其他组件维护。若要传递 HF 消息信封，使用 `rabbit.New` 和 `Driver.Publish`。前者会声明队列，后者会编码信封并启用强制路由和发布确认。

先用 `go doc github.com/hyperf/hf/queue/rabbit.NewPublisher` 核对版本。在隔离环境创建 topic 交换机 `events.topic`，用 `events.click.web` 和 `events.click.app` 分别绑定两个测试队列。将以下函数放入应用，调用时传入从密钥配置读取的 AMQP URL。

~~~go
package app

import (
    "context"
    "errors"
    "time"

    "github.com/hyperf/hf/queue/rabbit"
    amqp "github.com/rabbitmq/amqp091-go"
)

func PublishClicks(ctx context.Context, url string) (err error) {
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    publisher, err := rabbit.NewPublisher(ctx, rabbit.PublisherConfig{
        URL: url, Exchange: "events.topic", Mandatory: false, Confirm: true,
    })
    if err != nil {
        return err
    }
    defer func() { err = errors.Join(err, publisher.Close()) }()
    for _, event := range []struct{ key, body string }{
        {"events.click.web", `{"source":"web","count":1}`},
        {"events.click.app", `{"source":"app","count":1}`},
    } {
        err := publisher.Publish(ctx, event.key, amqp.Publishing{
            Body: []byte(event.body), ContentType: "text/plain", DeliveryMode: amqp.Persistent,
        })
        if err != nil {
            return err
        }
    }
    return nil
}
~~~

两个队列应各收到一条对应的原始 JSON，内容类型为 `text/plain`，投递模式为 2。示例中的 `Confirm: true` 表明发布方会等待代理确认。要判断消息是否成功路由，还要看 `Mandatory`。

| Confirm | Mandatory | 成功返回的含义 |
| --- | --- | --- |
| false | false | 客户端写入成功，没有等待发布确认 |
| true | false | 收到 broker ACK。未匹配队列时消息仍可能被丢弃 |
| true | true | 收到 ACK 且未被退回。无法路由时用 `errors.Is(err, rabbit.ErrUnroutable)` 判断 |

单独启用 `Mandatory` 会在构造时返回错误。发布确认不能证明消费者已处理消息。超时或断连时消息可能已投递，发布器不会自动重发。上例的两次发布相互独立，若第二次失败，先按业务记录核实结果。

路由键和各层消息头的字段名最多 255 字节。`Headers` 根表之下，表和数组最多嵌套 64 层。AMQP 客户端按有符号 32 位整数编码 Go 的 `int`，超出范围时请显式传入 `int64`。发布器在发送前拒绝超限输入。

常驻服务可复用一个发布器。它串行使用一条连接，默认每条消息使用独立通道。等待轮次时取消只影响当前调用，传输中取消会中断连接，后续发布需新建发布器。由应用决定缓冲、丢弃和排空策略，停机时先停止接收新消息，等待发送结束再调用 `Close`。

### 识别发布结果未知

使用 RabbitMQ 或 NSQ 时，给每次发布设置上下文期限。等待发送名额、建立连接、协议握手、发送和等待确认共用剩余时间。调用方超时不代表代理没有收件。

| 观察到的结果 | 应用如何处理 |
| --- | --- |
| `errors.Is(err, queue.ErrPublishUnknown)` | 可能已写入，保留原 ID 和原消息，先查投递记录及业务回执。即使同时匹配超时或取消，也先按未知处理 |
| 等待名额或协议握手时取消，尚未开始写业务消息 | 本次没有发布，按业务预算决定是否稍后再试 |
| `errors.Is(err, rabbit.ErrUnroutable)` | 代理明确退回消息，检查路由键与绑定 |
| 已收到发布确认，关闭通道时才超时 | 已有确认仍有效，避免重复发布 |

框架任务驱动 `rabbit.New` 与 `rabbit.NewWithDeadLetter` 保留消费连接，首次发布再建立独立连接。按每个同时收发的实例预留两条连接和相应权限。取消正在发送的任务不会关闭消费连接，下次显式发布会重建失效的发布连接。手动创建的原始 `Publisher` 仍需自行重建。两种入口都不会在同一次调用里重发。关闭驱动前先取消消费并等它退出。

### 按需声明交换机和复用通道

如需在连接时声明持久化的 topic 交换机，可用以下代码替换上例的构造调用。只有声明交换机需要额外的配置权限。交换机名称不能为空，已有交换机类型或持久化属性冲突时，构造会返回错误。发布器不会创建队列或绑定。

~~~go
publisher, err := rabbit.NewPublisherWithOptions(ctx, rabbit.PublisherConfig{
    URL: url, Exchange: "events.topic", Confirm: true,
}, rabbit.PublisherOptions{
    DeclareDurableTopic: true,
    CloseTimeout:        2 * time.Second,
})
~~~

只有 `Confirm` 和 `Mandatory` 都为 `false` 时才能设置 `ReuseChannel: true`。复用可以减少反复开关通道的开销，但写入成功后仍可能异步收到错误。评估吞吐和延迟时，保持路由、消息大小和并发度一致，另行核对队列实际收到的消息。

通道关闭后，下一次发布可能只返回 `queue.ErrClosed`。等发送结束后检查 `Close` 返回值，获取已收到的通道错误。即使 `Close` 成功，也不代表发布已获确认。遇到故障应停止使用该发布器，核实投递结果后再决定是否补发。

`CloseTimeout` 限制空闲连接的关闭等待时间，零值沿用 5 秒，负值无效。应用停服还需为停止接收、排空和正在执行的发布预留时间。

### RabbitMQ 仲裁队列换主

先在 RabbitMQ 上将目标虚拟主机的默认队列类型设置为 `quorum`，用新队列启动 `rabbit.New`，确认已建立三个副本且多数成员可用。驱动使用服务端默认队列类型，不会自动转换现有经典队列。

连接所在节点宕机时，等待旧消费调用退出，关闭旧驱动，再连接存活节点。确认只能在收到该消息的原通道上发送，不要把旧通道的投递编号交给新连接。按发布方的 `Message.ID` 和实际业务结果逐笔对账。

若 MySQL 已入账而确认丢失，同一 ID 可能再次投递。让所有副本共用 `outbox.Store.Inbox` 的订阅者名和回执表，并把业务写入放在同一事务里。核对回执和业务记录后再确认重投。跨库写入和外部调用需要各自的幂等保障。

### 使用 RabbitMQ 原生死信队列

直接消费业务消息时，可用主模块中的 `rabbit.NewWithDeadLetter(cfg, "orders.dead")` 创建驱动。应用需要声明队列、发布与消费权限。驱动声明独立的持久化死信队列，源队列通过默认交换机指向它。同一源队列的生产者和消费者须使用一致的声明参数。给已有队列增设参数前请先迁移，否则 RabbitMQ 会拒绝不匹配的声明。

| 消费结果 | 驱动行为 |
| --- | --- |
| 成功 | 确认当前消息 |
| 消息无法解码或处理器返回 `queue.Permanent(err)` | 拒绝且不重新入队，由 RabbitMQ 路由至死信队列，继续下一条 |
| 普通错误或处理失败时上下文已取消 | 重新入队并退出本轮消费，调用方按退避策略重启 |
| 提交后确认前断线 | 用新连接恢复消费，按事务回执去重 |

原有 `rabbit.New` 仍对失败消息重新入队并退出。使用原生死信时不要同时用会吞掉终态错误的自定义死信处理器。监控死信目标的可用性和积压，原生转发在目标不可用时可能丢失消息。检查原始消息与死亡原因后，再决定是否重发。Redis 的 `jobs replay` 不操作 RabbitMQ 死信队列。

## 按键分区处理同步任务

自建服务若在一次调用中发布任务、调度、消费、提交事务并等待确认，单个慢提交可能挡住所有请求。可以用 `queue.NewPartitions` 将互不依赖的任务分开。普通的 `jobs dispatch` 和 `jobs run` 用法不变。

下面的示例需要当前主模块的 `queue`、标准库 `context` 和 `fmt`。用 8 个分区时，`invoice-1` 对应下标 `2`。可在仓库根目录运行 `GOWORK=off go test -run '^ExamplePartitions_Do$' ./queue` 核对输出。

~~~go
partitions, err := queue.NewPartitions(8)
if err != nil {
    panic(err)
}
ctx := context.Background()
err = partitions.Do(ctx, "invoice-1", func(index int) error {
    fmt.Println(index)
    return nil
})
if err != nil {
    panic(err)
}
~~~

启动服务时创建一份分区表，所有请求共用。分区数为 1 至 65536，键遵循消息 ID 的约束。分区下标由键的 UTF-8 字节计算 FNV-1a 32 位散列，再对分区数取余得到。同一键以及恰好落到同一分区的不同键互斥，不保证按到达顺序执行。

为每个分区准备独立的可靠队列前缀、流和驱动。在回调中按下标取得这些对象，完成整次处理和确认后再返回。调度时可能先取得之前到期的任务，务必核对消息 ID，不能只看分区判断票据归属。不要让多个分区同时消费同一驱动。

等待分区时可以取消。进入回调后，需把请求上下文传给所有阻塞操作。回调最多执行一次，错误原样返回，panic 会释放分区并继续传播。不要在回调中等待同一分区的另一个任务。

分区互斥只在当前进程的同一份分区表上有效。各分区和副本要共用相同的逻辑订阅名和事务回执表。调整路由键、分区数或切回串行前，先暂停接收，排空并核对旧前缀中的在途任务、延迟任务和死信。

选择分区数时，既要测分散键，也要测热点键。例如有 12 个并发任务，可以在相同的[数据库连接预算](../data/database.md#为同步任务设置连接预算)下比较 8 和 16 个分区，记录从调用 `Do` 到进入回调的等待时间、提交时间和端到端 p99。

若其中 9 个请求操作同一账户，增加分区只能减少它们与其他键的碰撞，这 9 个请求仍要串行执行。可以按账户限流，不要随机拆散同一个互斥键。每笔业务使用独立消息 ID，重试时沿用原 ID。

### 同机 Redis 的连接方式

同一账户需要串行处理时，发布、领取、续租和确认的每次往返都会延长后续任务的等待。如果应用与 Redis 在同一台 Linux 主机，且 TCP 需要经过容器端口映射，可以对比 Unix 域套接字。保持相同的流、组名、订阅名、持久化策略和数据库连接池，分别测分区等待与任务总耗时。不要仅凭 Redis 的 PING 延迟判断效果。

先在 Redis 配置 `unixsocket` 和 `unixsocketperm`。为套接字使用受限目录，确认服务用户有目录搜索权及套接字写权限。容器间共享时挂载专用目录，在两侧核对实际的组 ID。保留 Redis 的认证和 ACL。

自建客户端时将 `redis.Options.Network` 设为 `"unix"`，`Addr` 填应用可见的套接字绝对路径。对于非幂等写入，设置 `MaxRetries: -1`。启动时用有超时的上下文调用 `client.Ping(ctx).Result()`，期望返回 `PONG` 且无错误。将同一客户端传给 `redisstream.Config.Client` 和 `redisjob.Config.Redis`。创建方在消费退出、驱动关闭后关闭客户端。

固定路径不会自动跟随 Sentinel 切主。地址不可用时返回连接错误，先确认目标实例和已提交的业务记录。跨主机部署或需要自动发现新主库时，沿用下节的故障转移客户端。

## Redis Streams 接管与切主

`redisstream.Config.Idle` 默认 30 秒，最短 100 毫秒。驱动在续租和确认时同时核对消费组中的所有者和 Redis 记录的空闲时间。到达期限后，即使还没有其他消费者接管，原消费者也会收到 `redisstream.ErrLost`。停止当前处理，等待后续消费者重领。处理器应响应上下文取消。

如果 Redis 已执行 `XACK`，响应却在途中丢失，先从独立连接核对待确认列表、任务完成状态和数据库账目。普通流确认后可以保留条目，独占流可在同一次脚本调用中删除条目，因此不能只凭流长度或待确认数判断是否入账。重放时沿用原订阅名、消息 ID 和内容，靠[同库事务回执](#为外部消息建立-mysql-事务回执)防止重复扣款。

使用 Sentinel 时，可以部署三个 Sentinel，将判定客观下线所需的票数设为 2。把三个地址都交给 `redis.NewFailoverClient`，再将得到的客户端传给驱动。非幂等写入应关闭客户端自动重试，设置 `MaxRetries: -1`。

连接错误可能中止本次 `Consume`。等旧调用退出后，退避再重启消费。原持有者失去租约后应停止业务，不再续租或确认。切主后的处理取决于哪些数据已经复制。

| 新主库中的状态 | 如何恢复 |
| --- | --- |
| 待确认消息已复制 | 空闲期结束后可由其他消费者重领 |
| 可靠队列的完成记录、业务结果和待确认消息均已复制，且完成记录未过期 | 重新领取同一凭据时只需要确认 |
| 业务已执行，完成记录未持久化或未同步 | 消息可能再次执行，下游按业务键去重 |

异步复制可能丢失未同步的消息或状态，切主后要按业务键核对外部结果。
