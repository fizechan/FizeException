# Exception

通用异常。本库中不携带额外上下文，作为「非运行时」分支的根类型。

当前源码里，只有 [`DriverException`](DriverException.md) 继承本类。数据、文件、数据库、未找到等日常业务失败都应走 [`RuntimeException`](RuntimeException.md)。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\Exception` |
| 文件 | `src/Exception.php` |
| 继承 | `\Exception` |
| 自身成员 | 无（空子类） |

```php
namespace Fize\Exception;

use Exception as BaseException;

class Exception extends BaseException
{
}
```

## 何时使用

- 需要一个属于 Fize 命名空间、又能和 `\Exception` 区分开的通用类型。
- 描述「结构/驱动层面」而不是「这次运行碰巧失败」的错误，并准备继续细分为 [`DriverException`](DriverException.md) 或你自己的子类。
- 不要用本类表达「记录不存在」「SQL 失败」「文件打不开」——那些已有更具体的运行时类型。

## 构造

沿用 PHP 内置 `\Exception`：

```php
public function __construct(string $message = "", int $code = 0, ?Throwable $previous = null)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$message` | `string` | `""` | 错误描述 |
| `$code` | `int` | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常，用于异常链 |

PHP 7.1 源码中第三参按 SPL 惯例可省略。抛出时建议始终给出可读的 `$message`。

## 继承自 PHP 的常用方法

以下方法由 `\Exception` 提供，本库所有自有异常（HTTP 线除外的包装类同样最终落到 SPL）都可以使用。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `getMessage()` | `string` | 错误描述 |
| `getCode()` | `int` | 错误码 |
| `getFile()` | `string` | **抛出该异常的 PHP 源文件路径**，不是业务文件 |
| `getLine()` | `int` | 抛出位置的行号 |
| `getTrace()` | `array` | 栈追踪 |
| `getTraceAsString()` | `string` | 栈追踪文本 |
| `getPrevious()` | `Throwable\|null` | 前置异常 |
| `__toString()` | `string` | 完整字符串表示 |

## 示例

```php
use Fize\Exception\Exception;

throw new Exception('未分类的通用错误', 1001);
```

捕获时写全命名空间或 `use`，避免和内置 `\Exception` 混淆：

```php
use Fize\Exception\Exception as FizeException;

try {
    // ...
} catch (FizeException $e) {
    // 仅本类及其子类（目前主要是 DriverException）
} catch (\Exception $e) {
    // 其余 PHP 异常
}
```

## 参见

- [RuntimeException](RuntimeException.md) — 本库更常用的运行时根
- [DriverException](DriverException.md) — 本类目前唯一的直接子类

---

[← 目录](index.md) · [下一章 RuntimeException →](RuntimeException.md)
