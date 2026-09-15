# DriverException

驱动错误。当底层驱动报错，或当前驱动拒绝/无法执行某项特性时使用。

源码注释原文：「由于驱动的错误或者不执行相关特性时触发该错误」。

本类继承 [`Exception`](Exception.md) 而不是 [`RuntimeException`](RuntimeException.md)。因此 `catch (Fize\Exception\RuntimeException $e)` **接不住**它。这是有意区分：驱动缺失或不支持更接近「环境/能力」问题，而不是单次运行的数据或 I/O 失败。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\DriverException` |
| 文件 | `src/DriverException.php` |
| 继承 | [`Fize\Exception\Exception`](Exception.md) |
| 自身成员 | 无（空子类） |

## 何时使用

- 某数据库/缓存/队列驱动未安装扩展，或该驱动不支持调用方请求的特性。
- 需要在框架里把「换驱动或关特性」与「重试这次操作」分开处理。
- 继续细分子类型时，应继承本类，以便统一 `catch (DriverException $e)`。

## 构造

沿用父类 [`Exception`](Exception.md)：

```php
public function __construct(string $message = "", int $code = 0, ?Throwable $previous = null)
```

没有额外属性。需要记录驱动名时，写入 `$message`，或自行继承本类增加字段。

## 示例

```php
use Fize\Exception\DriverException;

function enableReturning($driver)
{
    if ($driver !== 'pgsql') {
        throw new DriverException("Driver [$driver] does not support RETURNING");
    }
}
```

与运行时异常分开捕获：

```php
use Fize\Exception\DriverException;
use Fize\Exception\RuntimeException;

try {
    // ...
} catch (DriverException $e) {
    // 换驱动、降级特性或提示环境不满足
} catch (RuntimeException $e) {
    // 业务运行时失败
}
```

## 参见

- [Exception](Exception.md) — 直接父类
- [DatabaseException](DatabaseException.md) — 已连上数据库之后的语句/引擎错误，走运行时分支

---

[← RuntimeException](RuntimeException.md) · [目录](index.md) · [下一章 DataException →](DataException.md)
