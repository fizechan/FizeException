# ParameterNotSetException

参数未设置。表示调用某个函数或方法时，必需参数没有提供。

可以只记参数名，也可以同时记方法（或函数）名与类名，方便日志定位签名。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\NotSetException` |
| 全名 | `Fize\Exception\NotSetException\ParameterNotSetException` |
| 文件 | `src/NotSetException/ParameterNotSetException.php` |
| 继承 | [`Fize\Exception\NotSetException`](NotSetException.md) |

## 何时使用

- 可选参数在某种调用路径下变成必填，例如按模式 A 调用时必须传 `$dsn`。
- 数组参数里缺少约定字段（此时参数名可以写成 `options.dsn`）。
- 动态调用（反射、魔术方法）无法依赖 PHP 自己的 ArgumentCountError，需要业务语义异常。

## 构造

```php
public function __construct(
    $parameter,
    $method = null,
    $class = null,
    string $message = null,
    int $code = 0,
    Throwable $previous = null
)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$parameter` | 未强制类型，语义为参数名 | （必填） | 未设置的参数名 |
| `$method` | 未强制类型 | `null` | 方法名或函数名 |
| `$class` | 未强制类型 | `null` | 类完全限定名；全局函数可省略 |
| `$message` | `string\|null` | `null` | 为 `null` 时使用默认文案 |
| `$code` | `int` | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

默认消息（即使 `$class`、`$method` 为 `null` 也会按此模板拼接）：

```text
ParameterNotSet: `{parameter}` for class `{class}` in method `{method}`
```

注释把 `$method`、`$class` 写成 `string`，实现里默认值是 `null`。以实现为准。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$parameter` | `protected` | `string`（注释约定） | 参数名 |
| `$method` | `protected` | `string`（注释约定） | 方法或函数名，可为 `null` |
| `$class` | `protected` | `string`（注释约定） | 类名，可为 `null` |

## 方法

### getParameter()

```php
public function getParameter(): string
```

返回参数名。只传参数名时，应使用本方法，这是安全的。

### getMethod()

```php
public function getMethod(): string
```

返回方法或函数名。

### getClass()

```php
public function getClass(): string
```

返回类完全限定名。

返回类型都声明为 `string`，**没有** `?string`。若构造时把 `$method` 或 `$class` 留空（`null`），再调用对应 getter，在 PHP 7.1+ 会触发 `TypeError`（返回了 `null`）。

实务建议：

- 只知道参数名：只调用 `getParameter()`，不要调用另外两个 getter。
- 需要读方法或类：构造时传入真实字符串，而不是依赖默认 `null`。

## 示例

只报参数名：

```php
use Fize\Exception\NotSetException\ParameterNotSetException;

throw new ParameterNotSetException('dsn');
```

带方法与类（测试与完整用法）：

```php
use Fize\Exception\NotSetException\ParameterNotSetException;

class Connector
{
    public function connect($dsn = null)
    {
        if ($dsn === null) {
            throw new ParameterNotSetException('dsn', 'connect', self::class);
        }
    }
}

try {
    (new Connector())->connect();
} catch (ParameterNotSetException $e) {
    $e->getParameter(); // dsn
    $e->getMethod();    // connect
    $e->getClass();     // Connector
}
```

全局函数可以把 `$class` 省略，但若之后要 `getClass()`，应传空字符串而不是 `null`：

```php
throw new ParameterNotSetException('path', 'read_file', '');
```

自定义消息：

```php
throw new ParameterNotSetException(
    'token',
    'login',
    Auth::class,
    '登录必须提供 token',
    400
);
```

## 参见

- [NotSetException](NotSetException.md) — 父类
- [MethodNotFoundException](MethodNotFoundException.md) — 方法本身不存在
- [DataNotFoundException](DataNotFoundException.md) — 数据不存在，不是参数没传

---

[← NotSetException](NotSetException.md) · [目录](index.md) · [下一章 ThirdException →](ThirdException.md)
