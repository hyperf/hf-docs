# 集合与常用工具

[API 索引](README.md) · [开发手册](../../README.md)

[`collection`](#collection) · [`stringable`](#stringable) · [`carbon`](#carbon) · [`translation`](#translation) · [`constants`](#constants) · [`codec/json`](#codecjson) · [`serializer`](#serializer) · [`snowflake`](#snowflake) · [`rpn`](#rpn)

## collection

`github.com/hyperf/hf/collection` · [源码](https://github.com/hyperf/hf/tree/main/collection)

处理一批查询结果时，`Filter` 按原顺序筛选并重新编号，`Map` 逐项转换。若要[按仓库整理发货明细](../../core/collection.md)，对仓库依次为 `west, east, west` 的三行调用 `GroupBy`，第一组的 `Key` 为 `west`，`Items` 保留第 1、3 行。改用 `KeyBy` 时，同名键只保留最后一行，遍历顺序由 Go 的 map 决定。两者都要求键可比较。

`Chunk` 把切片分成每批最多 `size` 个元素的独立切片，`size <= 0` 时返回空切片。所有操作都立即执行，结果容器是新建的，元素只做浅拷贝。回调应避免修改原数据。

~~~text
func Chunk[T any](items []T, size int) [][]T
func Filter[T any](items []T, keep func(T) bool) []T
func GroupBy[T any, K comparable](items []T, key func(T) K) []Group[K, T]
func KeyBy[T any, K comparable](items []T, key func(T) K) map[K]T
func Map[T, U any](items []T, fn func(T) U) []U

type Group[K comparable, T any] struct
    field Group.Items []T
    field Group.Key K
~~~

## stringable

`github.com/hyperf/hf/stringable` · [源码](https://github.com/hyperf/hf/tree/main/stringable)

把字符串转换为 `Value` 后，可连用 `Trim`、`Append`、`Replace`、`Upper`、`Lower`，再用 `String` 取回字符串。原值保持不变。`Studly` 按空白、连字符和下划线分词，将各词首字母大写后拼接。`Camel` 再将结果首字母小写，如 `order_line-item` 变为 `orderLineItem`。

`Length` 和 `Substr` 按 Unicode 码点计数。起点从 0 开始，负起点从末尾倒数，负长度表示去掉末尾对应数量的码点。例如 `Value("中文-🐈-cli").Substr(3, 1)` 得到 `"🐈"`。`Before` 和 `After` 按第一次匹配分割，找不到分隔符时均返回原值。空串作为查找条件时，`Contains` 返回 `false`，`Replace` 保留原值。

~~~text
type Value string
    func (Value).After(part string) Value
    func (Value).Append(parts ...string) Value
    func (Value).Before(part string) Value
    func (Value).Camel() Value
    func (Value).Contains(part string) bool
    func (Value).Length() int
    func (Value).Lower() Value
    func (Value).Replace(search string, replace string) Value
    func (Value).String() string
    func (Value).Studly() Value
    func (Value).Substr(start int, length int) Value
    func (Value).Trim() Value
    func (Value).Upper() Value
~~~

## carbon

`github.com/hyperf/hf/carbon` · [源码](https://github.com/hyperf/hf/tree/main/carbon)

`New` 把 `time.Time` 截断到微秒，保留原时区。`AddDays` 按当地日历加减天数，返回新值。跨越夏令时切换日时，加一天可能只过去 23 小时。

`UnmarshalJSON` 接受 RFC 3339 时间，`MarshalJSON` 统一输出 UTC 和六位小数。例如 `"2025-02-01T01:02:03.123456789+08:00"` 会输出为 `"2025-01-31T17:02:03.123456Z"`。零值与 JSON `null` 对应。输入格式有误时保留原值并返回错误。

~~~text
func New(t time.Time) Time

type Time struct
    field Time.Time time.Time embedded
    func (*Time).UnmarshalJSON(data []byte) error
    func (Time).AddDays(n int) Time
    func (Time).MarshalJSON() ([]byte, error)
~~~

## translation

`github.com/hyperf/hf/translation` · [源码](https://github.com/hyperf/hf/tree/main/translation)

`New` 复制按语言分组的消息表。`FromJSON` 也接受嵌套对象，把分组展开成 `order.paid` 这样的键。空键、非字符串叶子和展开后重名的路径都会导致导入失败。

`Get("zh-TW", key, vars)` 依次查找 `zh-TW`、`zh` 和配置的回退语言，全部缺失时原样返回 `key`。消息中的 `:name` 从 `vars["name"]` 取值，未提供的占位符保留。`Choice` 自动填入 `:count`，优先匹配用竖线分隔的数值或区间。例如 `{0} 暂无订单|[1,*] 共 :count 笔` 在数量为 3 时返回“共 3 笔”。没有命中显式条件时按实际找到的词典选词，中、日、韩文用第一项，其他语言在数量不为 1 且有第二项时用第二项。

~~~text
func FromJSON(fallback string, data []byte) (*Catalog, error)
func New(fallback string, lines map[string]map[string]string) *Catalog

type Catalog struct
    func (*Catalog).Choice(locale string, key string, count int, vars map[string]string) string
    func (*Catalog).Get(locale string, key string, vars map[string]string) string
~~~

## constants

`github.com/hyperf/hf/constants` · [源码](https://github.com/hyperf/hf/tree/main/constants)

用 `New` 把稳定的业务码映射成翻译键。比如 `constants.New(map[int]string{404: "item.missing"}, "unknown")` 会复制传入的映射，之后修改原表不影响查询。`Lookup(404)` 返回 `"item.missing", true`。对于未登记的 `500`，`Lookup` 返回空字符串和 `false`，`Key(500)` 则返回 `"unknown"`。按请求语言翻译键即可，不必改变对外返回的业务码。

~~~text
func New[T comparable](codes map[T]string, fallback string) *Registry[T]

type Registry[T comparable] struct
    func (*Registry[T]).Key(code T) string
    func (*Registry[T]).Lookup(code T) (string, bool)
~~~

## codec/json

`github.com/hyperf/hf/codec/json` · [源码](https://github.com/hyperf/hf/tree/main/codec/json)

包名为 `json`。用 `json.Encode(value)` 得到 JSON 字节串，编码规则与标准库 `encoding/json` 的 `Marshal` 相同。用 `json.Decode[T](data)` 读取一个完整的 JSON 值。输入含非法 UTF-8、对象中有目标结构体不认识的字段，或值后还有非空白内容时，解码会失败。失败时返回 `T` 的零值和错误。字段名匹配和重复键处理沿用标准库规则。

解码到 `any` 时，数字保留为标准库的 `json.Number`。同一文件需要两个包时，保留标准库的 `json` 名称，给 HF 包取别名 `hfjson`，见[缓存商品编号的示例](../../data/cache.md#缓存-json-时保留大整数)。要区分 `null` 和数字 `0`，用 `hfjson.Decode[*int]`，前者得到空指针，后者得到指向零值的指针。

~~~text
func Decode[T any](data []byte) (T, error)
func Encode(value any) ([]byte, error)
~~~

## serializer

`github.com/hyperf/hf/serializer` · [源码](https://github.com/hyperf/hf/tree/main/serializer)

当前主线将 `serializer.Encode` 和 `serializer.Decode[T]` 转发给 [`codec/json`](#codecjson)，返回值和错误处理保持不变。迁移前，在应用目录运行 `go doc github.com/hyperf/hf/codec/json`。能查到两个函数时，即可逐个文件替换导入路径和调用处的包名。若应用使用的框架版本或随附运行时尚未包含新包，可继续使用原路径。

~~~text
func Decode[T any](data []byte) (T, error)
func Encode(value any) ([]byte, error)
~~~

## snowflake

`github.com/hyperf/hf/snowflake` · [源码](https://github.com/hyperf/hf/tree/main/snowflake)

`New(dc, worker)` 采用默认起点 `EpochMS` 和系统毫秒时钟。每个运行中的生成器要分配唯一的机房与工作节点组合，两个编号各为 0～31。重启后复用同一组合，必须等到时钟超过上次发号的毫秒值。框架不分配跨进程租约。

`Next` 在同一实例内串行发号，返回十进制字符串。时钟回退会返回 `ErrBackward`，同一毫秒的序号用尽则等待后续时刻或上下文取消。`NewWithClock` 在构造和每次尝试时都读取传入的非阻塞 Unix 毫秒时钟，适合测试。

`Encode` 使用 41 位毫秒差、5 位机房号、5 位工作节点号和 12 位序号。序号 4095 只供显式编码使用。`Decode` 要传入与编码时相同的起点，才能还原正确时间。超出范围或传入非规范十进制字符串，如 `"001"`，会返回 `ErrRange`。

~~~text
const EpochMS int64 = 1560960000000

var ErrBackward error
var ErrRange error

func Decode(wire string, epoch int64) (Meta, error)
func Encode(m Meta) (string, error)
func New(dc int64, worker int64) (*Generator, error)
func NewWithClock(epoch int64, dc int64, worker int64, clock func() int64) (*Generator, error)

type Generator struct
    func (*Generator).Next(ctx context.Context) (string, error)

type Meta struct
    field Meta.DC int64 json:"dc"
    field Meta.Epoch int64 json:"epoch"
    field Meta.MS int64 json:"ms"
    field Meta.Seq int64 json:"seq"
    field Meta.Worker int64 json:"worker"
~~~

## rpn

`github.com/hyperf/hf/rpn` · [源码](https://github.com/hyperf/hf/tree/main/rpn)

`Calculate` 按空白拆分十进制后缀表达式，支持 `+`、`-`、`*`、`/` 和形如 `[0]` 的占位符。绑定表用字符串 `"0"` 作为该占位符的键。每次运算后都向零截断到 `scale` 位，结果以定长小数字符串返回。把 `[0]` 绑定为 `"-1"` 后，以两位小数计算 `[0] 3 / 3 *`，先得到 `-0.33`，最终得到 `"-0.99"`。

用 `errors.Is` 区分格式或栈错误 `ErrExpression`、缺失绑定 `ErrBinding`、除零 `ErrDivision` 和超限 `ErrLimit`。`scale` 范围是 0～64，表达式最多 16,384 字节、1,024 项，每个数值最多 256 字节，运算后分子的位长最多 4,096 位。

~~~text
var ErrBinding error
var ErrDivision error
var ErrExpression error
var ErrLimit error

func Calculate(expr string, bindings map[string]string, scale int) (string, error)
~~~
