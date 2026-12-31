# 安装

[开发手册](../README.md) · [创建第一个服务](overview.md) · [命令行](cli.md)

第一次使用 HF，按[快速安装](#快速安装)装好命令行工具即可。希望在团队或 CI 中复现同一版本，按[提交号](#按提交安装)或[模块版本](#固定模块版本)安装。

已有项目中，`hf update` 更新[命令行工具](#更新已安装的命令)，`hf upgrade --plan` 检查[应用依赖](#评估应用升级)，`hf skills update` 更新[编程助手技能](skills.md#只更新技能)。

如果项目仍导入 `github.com/hyperf/hf/src/...` 或 `github.com/hyperf/hyperf-go`，先看对应的 [src 布局迁移](#从-src-布局迁移)或[旧模块迁移](#从旧模块迁移)。

## 环境要求

示例使用 Linux 或 macOS 的终端。准备好 Git 和 Go，首次构建要能下载 Go 模块，也可以提前准备好本地模块缓存。最小应用不依赖 PHP、Swoole、数据库或容器。发送请求可用支持 `--json` 的 curl，也可以换成其他 HTTP 客户端。

主模块最低要求 Go 1.26.0，完整工作区要求 Go 1.26.12。建议使用 Go 1.26.12 或 1.27.0，CI 还会检查 Go 1.28 RC1 的兼容性。

## 快速安装

~~~sh
go install github.com/hyperf/hf/cmd/hf@main
hf version
~~~

`@main` 安装当前主线。看到版本、Go 工具链和平台信息后，就可以[创建第一个服务](overview.md)。如果终端提示找不到 `hf`，把 Go 安装可执行文件的目录加入当前终端的 `PATH`。

~~~sh
hf_bin=$(go env GOBIN)
export PATH="${hf_bin:-$(go env GOPATH)/bin}:$PATH"
hf version
~~~

新终端会重新读取环境变量。要长期生效，可将上面设置 `hf_bin` 和 `PATH` 的两行写入 shell 启动文件。用 `command -v hf` 确认实际调用的文件。

### 检查环境

想单独验证工具链，可以在框架仓库外新建一个最小应用。如果已经创建了问候服务，直接在它的根目录运行 `hf doctor .` 和 `go test ./...` 即可。

~~~sh
hf new --preset minimal checkapp example.org/checkapp
hf doctor checkapp
(cd checkapp && go test ./...)
~~~

出现 `assembly OK` 说明本地工具链可以读取应用、解析声明并比对生成结果。`doctor` 不会启动服务或连接数据库。业务配置是否有效，还要通过实际启动或应用测试验证。

## 直接从 GitHub 安装

默认代理尚未同步主线或返回不完整的模块信息时，先确认网络策略允许 Git 访问 HF 仓库。以下设置只影响这一条安装命令。`go env GONOPROXY` 读取当前生效的规则，包括从 `GOPRIVATE` 继承的默认值，其他依赖继续按原有规则下载。

~~~sh
GONOPROXY="github.com/hyperf/hf,$(go env GONOPROXY)" go install github.com/hyperf/hf/cmd/hf@main
hf version
~~~

若刚安装的 `hf` 检查更新时提示 `refusing to downgrade`，先对比 `hf version` 和提示中的目标版本。代理可能缓存了较早的提交，可用 [`hf update --check --channel main --direct`](cli.md#直连复核主线版本) 复核。旧版 `hf help update` 未列出 `--direct` 时，可用以下一次性设置。

~~~sh
GONOPROXY="github.com/hyperf/hf,$(go env GONOPROXY)" hf update --check --channel main
~~~

### 模块下载范围

通过 Go 模块代理安装或更新时，主线的 HF 模块压缩包仅包含主模块文件。嵌套模块的文件不随主模块下载。已缓存的旧版本大小保持不变。

直连 Git 时，Go 会先获取源码再筛选主模块文件。此时实际传输量可能高于 `hf update` 显示的模块压缩包大小。需要完整仓库时请[从源码安装](#从源码安装命令行工具)。

## 从源码安装命令行工具

选择一个工作目录，在同一个终端执行以下命令。这里把 `hf` 放到当前用户的 `~/.local/bin`，应用项目与框架源码分别存放。

~~~sh
go version
git clone https://github.com/hyperf/hf.git
mkdir -p "$HOME/.local/bin"
(cd hf && GOWORK=off go build -o "$HOME/.local/bin/hf" ./cmd/hf)
export PATH="$HOME/.local/bin:$PATH"
hf version
~~~

版本输出包含构建版本、工具链和平台。源码构建可能显示伪版本，缺少版本信息时显示 `devel`。如需在新终端继续使用，可把上面的 `export PATH` 写进 shell 启动文件。运行 `command -v hf` 确认当前命令来自刚才的目录。

## 按提交安装

要让其他人复现同一次构建，先把提交号解析为精确的 Go 模块版本，再用它安装 CLI，并通过 `--require` 固定新应用的框架依赖。

在仓库外的空目录执行。默认读取远端 `main` 的最新提交。复现以前的安装时，先把 `REVISION` 设为已核对的提交号。目标提交必须包含 `cmd/hf`，更早的提交请使用[旧安装入口](#从-src-布局迁移)。

~~~sh
export GOWORK=off
module=github.com/hyperf/hf
REVISION=${REVISION:-$(git ls-remote https://github.com/hyperf/hf.git refs/heads/main | cut -f1)}
test -n "$REVISION"
version=$(go list -m -f '{{.Version}}' "$module@$REVISION")
export GOBIN="$PWD/bin"
go install -trimpath "$module/cmd/hf@$version"
"$GOBIN/hf" version
"$GOBIN/hf" new --require "$version" shop example.org/shop
"$GOBIN/hf" doctor shop
(cd shop && go list -m -json github.com/hyperf/hf && go test -mod=readonly ./...)
~~~

检查 CLI 和框架均为上面解析出的版本，且没有指向本地目录的 `Replace`。在访问受限的镜像上，需要预先配置 Git 凭据和该模块的 `GOPRIVATE` 规则。不要把令牌放进仓库 URL 或项目文件。

## 固定模块版本

如果已经知道要使用的模块版本，可以跳过提交号解析。把 `version` 设为上一节解析出的版本，或在[发行页](https://github.com/hyperf/hf/releases)核对过的标签。以下命令会在 `~/.local/bin` 安装工具，并创建一个名为 `pinned` 的应用。

先确认该版本的 `go.mod` 声明 `module github.com/hyperf/hf`，CLI 位于 `cmd/hf`。例如，迁移前的 `v0.1.0-beta.1` 候选仍使用旧模块路径，不能把它的版本号直接套用到新路径。

~~~sh
export GOWORK=off
export GOBIN="$HOME/.local/bin"
mkdir -p "$GOBIN"
go install -trimpath "github.com/hyperf/hf/cmd/hf@${version:?set version}"
"$GOBIN/hf" version
"$GOBIN/hf" new --require "$version" pinned example.org/pinned
"$GOBIN/hf" doctor pinned
(cd pinned && go test -mod=readonly ./...)
~~~

输出应包含 `framework github.com/hyperf/hf` 和目标版本。固定模块工程没有随附的 `framework/`，首次构建需要能下载依赖。

### 核对固定模块的客户端配置

使用当前 CLI 新建 `--with cache`、`--with queue` 或 `--preset service` 工程时，同一版本的固定模块与随附运行时都通过组件创建客户端。核对 Redis 用户、逻辑库和重试设置，以及使用 MySQL 时的连接池上限与超时。可在隔离环境写入一个带唯一前缀的键，直接查询指定逻辑库，确认没有写到默认库。

如果固定的旧版缺少模板所需组件，`hf new` 会返回 `framework_incompatible`。选择具备这些组件的兼容版本，或省略 `--require` 使用当前 CLI 随附的运行时。工具不会自动替换你指定的模块。启用队列时，固定的模块还须提供 [`queue/redisjob`](../api/go/queue.md#queueredisjob)。

已有工程的构造函数不会随 CLI 升级自动改变。在临时目录按原选项创建参考工程，比较 `modules/app` 的组件导入和客户端创建逻辑。切换逻辑库前先核对旧库的缓存、未处理消息与写入方，按业务安排迁移或排空。回退时同时恢复应用代码和配置。

## 更新已安装的命令

先执行 `hf update --check`，确认当前版本、目标版本和安装路径，再执行 `hf update`。同版本重装用 `hf update --force`（简写 `hf update -f`）。每次成功替换都会覆盖上一份备份。渠道、权限和回滚条件见[更新 hf](cli.md#更新-hf)。

如果 `hf help` 没有列出 `update`，按[快速安装](#快速安装)重新安装并运行 `command -v hf` 确认路径。包管理器安装的工具仍通过原渠道更新。使用旧包路径的项目应先阅读[从 src 布局迁移](#从-src-布局迁移)。

### 按提交升级工具并离线回退

先在工具副本上演练一次升级。演练结束时，副本应与原工具逐字节一致，应用文件应保持原样。

在不含密钥的独立测试应用根目录操作。临时目录要在应用之外，且能执行程序。用 `type -a hf` 确认当前命令指向自己安装的普通文件，再用 `go version -m "$(command -v hf)"` 确认入口为 `github.com/hyperf/hf/cmd/hf`。

把 `REVISION` 设为已核对的完整目标提交号。在同一个终端分步运行，任一步失败就停止。

~~~sh
installed=$(command -v hf)
trial=$(mktemp -d)
cp "$installed" "${trial:?}/hf"
cp -R . "$trial/before"
target=$(cd "$trial" && GOWORK=off go list -m -f '{{.Version}}' "github.com/hyperf/hf@${REVISION:?}")
"$trial/hf" update --check --version "${target:?}" --json
~~~

确认 `path` 指向临时工具、`target` 对应目标提交且 `update_available` 为 `true`。显式指定版本也允许降级，请核对方向。检查和安装使用同一个精确版本，即使主线有新提交也不会改变目标。

~~~sh
"$trial/hf" update --version "${target:?}"
go version -m "$trial/hf"
cmp "$installed" "$trial/.hf.previous"
diff -qr "$trial/before" .
~~~

构建信息中的 `mod` 应为 `github.com/hyperf/hf` 和目标版本。`cmp` 和 `diff` 成功时没有输出，表示备份与原工具逐字节一致，应用文件（包括运行时、模块、生成物、`dist/` 和已安装的 Skills）没有变化。

此时可以断网。回退会交换临时工具与同目录的 `.hf.previous`，无需 Go 或网络。

~~~sh
"$trial/hf" update --rollback
cmp "$installed" "$trial/hf"
"$trial/hf" version
diff -qr "$trial/before" .
~~~

版本应恢复到升级前，两次比较仍应通过。可分别在升级前、升级后和回退后执行 `GOWORK=off go test -count=1 -mod=readonly ./...` 及同一条应用验收命令。离线测试需提前缓存依赖。测试若会写文件，请在另一份应用副本中运行。

正式更新时，先确认安装目录中已有的备份是否需要另存。每次成功替换（包括用 `-f` 重装）都会刷新唯一的备份。旧入口的备份请[核对后另存](cli.md#另存旧入口的备份)，不明文件保留原样并停止操作。确认后用 `hf update --version "$target"` 更新实际工具，需回退时用 `hf update --rollback`。应用的[依赖升级](#评估应用升级)和 [Skills 更新](skills.md#只更新技能)各自独立。

## 评估应用升级

如果更新了 `hf` 但应用仍找不到新 API，先查 `go.mod`。默认应用通过 `replace` 使用项目内的 `framework/`。升级工具不会替换这份代码。

在应用根目录、业务子目录或指定目录执行以下命令。工具查找最近的 `go.mod`，遇到无关模块就停止。

~~~sh
hf upgrade --plan
hf upgrade --plan --json .
~~~

计划以当前 `hf` 为参照，只读取应用源码，不查询远端，也不修改任何文件。JSON 的 `data.target` 表示工具构建版本，本地开发构建可能显示 `devel`。在 `data.framework` 中读取模块路径、声明的版本和来源。

| `kind` | 下一步 |
| --- | --- |
| `bundled` | 应用使用随附的 `./framework`。比较运行时源文件和许可文件，核对本地改动 |
| `pinned` | 核对 `require` 与拟采用的精确版本，另查实际解析的模块图 |
| `local-replacement` | 本地目录覆盖了版本声明，先单独备份并核实来源及未提交修改 |
| `module-replacement` | 复核 `replacement` 中的替代模块及版本 |

对 `bundled` 项目，`missing` 表示缺少最小运行时的必备文件，`local-only` 表示文件只在本地存在，`differs` 表示文件内容不同。差异可能来自历史版本，也可能是本地修改。可选组件只比较已有文件，工具无法据此推断原始版本和预设。

`legacy: true` 表示 `require`、生效的模块替换目标或随附的 `framework/go.mod` 仍声明旧路径，请先按[模块迁移说明](#从旧模块迁移)核对。新旧模块同时出现在 `require` 中或相同来源的 `replace` 指向不同目标时会报告冲突。精确版本的替换优先于通配替换。

计划只分析单模块声明，忽略外部工作区。请在副本中验证目标依赖、重新生成装配并对照升级前后的命令清单和应用测试。

## 升级和回退

升级前保存可运行的旧 CLI、应用源码、`go.mod`、`go.sum`（如有）、`framework/`（离线工程）和生成清单。目标为当前主线时，先对照[包名迁移表](../api/go/README.md#迁移已更名的包)更新导入和调用。若已有冒号分隔的命令，请在副本里[更新命令名和启动参数](cli.md#多词命令与旧项目升级)。

在工程副本使用目标 CLI 执行 `hf generate .`、`hf check .` 和 `GOWORK=off go test -mod=readonly ./...`，再运行应用自身的验收命令。

使用固定模块时，额外核对 `go list -m -json github.com/hyperf/hf` 的版本和替换路径，避免仍使用旧的本地运行时。

若应用已使用新模块路径，且目标版本已可下载，可在工程副本里从默认离线工程切换到固定模块。以下命令保留旧运行时目录供回退，解除本模块的本地替换。先检查 `go.mod`，若有按版本设置的其他替换项，先逐项核对。

~~~sh
export GOWORK=off
module=github.com/hyperf/hf
go mod edit -dropreplace="$module" -require="$module@${version:?set version}"
go mod download "$module"
go list -mod=readonly -m -json "$module"
hf generate .
hf check .
go test -mod=readonly ./...
~~~

确认 `Version` 为目标版本且没有 `Replace`。默认订单应用可额外执行 `go run -mod=readonly . notify 42`，预期得到 `handled notify:42`。

回退时还原完整应用和原 CLI，重新生成并比对 `wired/manifest.json`，再执行测试与同一条验收命令。应用回退不会撤销数据库迁移、Redis 消息或已经提交的外部操作，这些数据变更需单独安排兼容与恢复。

## 从 src 布局迁移

这次迁移保留了主模块名 `github.com/hyperf/hf`，把 CLI 和 Go 包移到了仓库根目录。只看 `go.mod` 或 `hf upgrade --plan` 的 `legacy` 字段，无法判断包路径是否已经迁完。

| 用途 | 旧布局 | 新布局 |
| --- | --- | --- |
| 安装 CLI | `github.com/hyperf/hf/src/cmd/hf` | `github.com/hyperf/hf/cmd/hf` |
| 导入根包 | `github.com/hyperf/hf/src` | `github.com/hyperf/hf` |
| 调用根包函数 | `bundle.Create` | `hf.Create` |
| 导入 HTTP 包 | `github.com/hyperf/hf/src/web` | `github.com/hyperf/hf/web` |

Go 按导入路径区分类型。业务代码、生成代码和第三方组件混用两套路径时，依赖解析或类型检查可能失败。

仍在维护旧项目时，请优先保留原来的 CLI 与依赖版本。要复现[旧布局基线](https://github.com/hyperf/hf/tree/605c4902d67394b73957589905a822fc78899ff1)，可以在应用和框架仓库外安装独立工具。

~~~sh
old_bin=$(mktemp -d)
GOBIN="$old_bin" GOWORK=off go install github.com/hyperf/hf/src/cmd/hf@605c4902d67394b73957589905a822fc78899ff1
"$old_bin/hf" version
~~~

1. 在独立副本中备份应用源码、生成清单、模块文件、随附运行时和原 CLI。用[按提交安装](#按提交安装)中的新入口安装目标版本的工具。在部署脚本和 CI 中同步更改 CLI 路径。
2. 只在应用自有源码、测试和组件配置中把 HF 包前缀 `github.com/hyperf/hf/src/` 改为 `github.com/hyperf/hf/`。检查第三方组件是否已支持相同版本。保留应用自己的目录和其他依赖的导入路径。
3. 固定模块项目在副本中将 `require` 更新为匹配的精确版本，并检查 `replace`。随附运行时项目用目标 CLI 按原预设和组件选项新建对照应用，核对本地改动后整体更新 `framework/`。不要将两代运行时合并到同一目录。
4. 在应用副本中设置 `GOWORK=off`。使用旧式切面包装时，先逐包运行 `hf weave`。运行 `hf generate .` 和 `hf check .`，核对生成物与模块变动，再运行 `go test -mod=readonly ./...`。使用编译期切面时改用 `hf go test ./...`。对照原应用的命令、路由和业务测试。

如果复用原安装目录，`go install` 会保留原来的 `.hf.previous`。更新时遇到旧入口提示，请先[核对并另存旧备份](cli.md#另存旧入口的备份)。

需要回退时，恢复配套的 CLI、应用代码、生成物、依赖文件及随附运行时，再用原工具复测。`hf update --rollback` 仅回退有兼容备份的 CLI。上面的独立安装不会创建该备份。

## 从旧模块迁移

旧模块 `github.com/hyperf/hyperf-go` 与新模块 `github.com/hyperf/hf` 在 Go 中具有不同的包标识。命令仍为 `hf`。在应用副本中完成以下操作，确认通过后再替换原应用。

1. 备份旧 CLI、应用源码、生成清单和模块文件。框架源码仓库可用 `git remote set-url origin https://github.com/hyperf/hf.git` 更新远端。
2. 同步更新自有代码、组件和测试的 import，以及 `go.mod` 的 require 和 replace。离线工程用新版 CLI 按原预设和原 `--with` 选项创建临时项目，核对并更新随附的 `framework/` 和它的 `go.mod`。固定模块工程使用上面解析的新版本。
3. 在应用根目录设置 `export GOWORK=off`。如果已有切面包装文件，先用新版 CLI 逐包运行 `hf weave`，例如 `hf weave ./modules/orders`。这能在装配前更新包装文件中的旧导入路径。
4. 依次执行 `hf generate .`、`hf check .` 和 `go test ./...`。检查 `go list -m all` 中是否仍有依赖引入旧模块。若存在，先同步升级该依赖再传递跨包类型。

## 常见问题

**提示目标目录已存在。** `hf new` 需要一个尚不存在的目录。先在原目录运行 `hf doctor .` 检查已有工程，或者给新应用换一个名称。

**Go 提示当前目录不属于工作区。** 在框架仓库外创建应用。若应用位于另一个已有 `go.work` 下，可以用 `GOWORK=off go test ./...` 单独测试应用模块。

**执行 `hf update --force` 后版本没变。** `--force` 会重新安装解析到的版本。若怀疑代理缓存滞后，按[直连复核主线版本](cli.md#直连复核主线版本)比较两次检查的 `target`。确认网络策略允许直连且要跟随主线时，运行下列命令。

~~~sh
hf update --channel main --direct
hf version
hf list
~~~

**部署包提示 `unknown command "--help"`。** 直接执行 `go build` 不会加入[内置帮助、版本和路由查询](cli.md#查看应用帮助)。用 `type -a hf` 和 `hf version` 核对工具，再运行 [`hf build --force .`](cli.md#覆盖构建)。若需保留旧产物或旧目录不符合覆盖条件，把 `dist/` 移到安全位置再运行 `hf build .`。构建成功后重试 `./dist/app --help`。

**升级了 `hf` 仍找不到新的 API。** 先[确认应用实际使用的运行时](#评估应用升级)。可在相邻目录用新版工具生成相同预设，比对运行时和依赖差异。更新应用运行时后，重新生成装配并执行测试。

## 隔离验证安装和回滚

如果要验证安装流程在不同来源下是否可靠，可运行框架仓库自带的脚本。日常使用无需执行这项检查。

在 Linux 或 macOS 上准备好干净且已核对的 HF 源码、Python 3.9 或更高版本和本机 Go 工具链。临时目录需位于仓库外。[安装验证脚本](https://github.com/hyperf/hf/blob/main/.github/checks/cli/cli6_distribution.py)会下载缺少的依赖，并为安装创建独立的 `GOBIN`、模块缓存和编译缓存。它只更新临时工具，退出时清理临时项目和程序。建议把报告保存在仓库外。

在框架仓库根目录执行。第二条命令需要当前提交在 GitHub 上公开可读。

~~~sh
out=$(mktemp -d)
python3 -B .github/checks/cli/cli6_distribution.py > "$out/local.json"
python3 -B .github/checks/cli/cli6_distribution.py --remote "$(git rev-parse HEAD)" > "$out/remote.json"
~~~

本地演练用同一份源码在文件代理中创建两个临时版本。先从空缓存安装，再删除代理上的目标 ZIP，保留 Go 查询弃用信息需要的版本列表，检查二次安装能否命中缓存。接着验证同版本重装、指定版本更新和离线回滚。

为检查恢复流程，第三个测试程序只在替换后的自检中故意失败。脚本会确认当前程序与备份均已恢复，并比对随附运行时项目和固定模块项目的文件摘要，包括后者的 `dist/`。

远端演练直连 GitHub 解析完整提交号，保留 Go 公共校验和验证，安装解析出的固定版本并执行 `hf update --check`。新提交的校验和可能尚未同步。重试耗尽后请保留失败信息，稍后在同一提交重试。

要比较两个真实提交，在已推送的干净主线检出中追加以下演练。目标提交应晚于起点，两个提交都要使用 `github.com/hyperf/hf/cmd/hf` 入口。回退时会隔离网络，Linux 需允许 `unshare` 创建用户和网络命名空间，或允许 `strace` 拦截套接字调用。macOS 需提供 `sandbox-exec`。

~~~sh
python3 -B .github/checks/cli/cli6_distribution.py --remote "$(git rev-parse HEAD)" \
  --upgrade-from 8e199fe653f93293547ee88cd4cc241590958e45 > "$out/upgrade.json"
~~~

脚本解析两个提交对应的精确模块版本，在随附运行时和固定模块两类应用中验证工具升级与离线回退。核对报告中的版本、工具及备份摘要、应用逐文件摘要，确认已安装的 Skills 和部署文件也保持原样。报告的 `isolation` 字段标明断网方式。另一个副本使用模拟的旧代理响应，再通过 `--direct` 查询实时主线，查询结果不会用于安装。

各份 JSON 分别记录宿主平台、工具链、版本、耗时、文件大小和 SHA-256。主模块 ZIP 需排除嵌套模块和 Git 工作树的 `.git` 指针文件，压缩后最多 8 MiB，展开后最多 16 MiB。`local-prebuilt` 使用本次生成的临时归档，`cross-build` 只检查目标文件的构建信息，`executed` 为 `false`。这些步骤不会上传程序或创建发行版。

## 校验发行包

旧路径 Beta 候选的单服务验证环境为 Linux/amd64，Go 1.26.12 或 1.27.0。该候选的 Linux/arm64、macOS/amd64 和 macOS/arm64 只有交叉构建检查。在可信的 GitHub Pre-release 中核对提交和工具链，下载四个压缩包和 `SHA256SUMS` 到独立目录。下例以旧路径的 Beta 候选为例，在包含四个压缩包和 `SHA256SUMS` 的目录中执行，使用 GNU 工具验证 Linux/amd64 包。

~~~sh
sha256sum -c SHA256SUMS
mkdir -p unpacked
tar -xzf hf-v0.1.0-beta.1-linux-amd64.tar.gz -C unpacked
cat unpacked/BUILD.txt
./unpacked/hf version
~~~

核对 `BUILD.txt` 中的提交与预期一致。校验清单能检查文件完整性，来源仍需独立确认。发行包的版本应为 `hf v0.1.0-beta.1`。文件名包含 `-preview-` 的包是单独的预览构建。私有模块需要 Git 读取权限。
