# RuntimeException

运行时异常。本库绝大多数业务异常的公共父类。

它本身是空子类，作用是：在 `Fize\Exception` 命名空间下给出一个可与 PHP 内置 `\RuntimeException` 区分、又能一次捕获「数据 / 数据库 / 文件 / 未找到 / 未设置 / 第三方」整条线的类型。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\RuntimeException` |
| 文件 | `src/RuntimeException.php` |
| 继承 | `\RuntimeException` |
| 自身成员 | 无（空子类） |

```php
namespace Fize\Exception;

use RuntimeException as BaseException;

class RuntimeException extends BaseException
{
}
```

## 何时使用

- 作为 `catch` 的收口类型，处理本库运行时分支上尚未被更具体子类接住的错误。
- 业务里出现「这次执行失败」，但暂时没有更贴切的子类时，可以直接抛本类。
- **不要**指望本类捕获 HTTP 异常：[`HttpClientException`](HttpClientException.md) 等继承的是 `Fize\Http\*`，不是本类。

## 直接子类

| 子类 | 语义 |
| --- | --- |
| [DataException](DataException.md) | 数据内容异常 |
| [DatabaseException](DatabaseException.md) | 数据库错误 |
| [FileException](FileException.md) | 文件错误 |
| [NotFoundException](NotFoundException.md) | 未找到 |
| [NotSetException](NotSetException.md) | 未设置 |
| [ThirdException](ThirdException.md) | 第三方服务错误 |

[`DriverException`](DriverException.md) **不是**本类子类，它挂在 [`Exception`](Exception.md) 下。

## 构造

沿用 `\RuntimeException` / `\Exception`：

```php
public function __construct(string $message = "", int $code = 0, ?Throwable $previous = null)
```

参数含义与 [Exception](Exception.md) 相同。常用方法同样继承自 PHP 内置异常。

## 示例

```php
use Fize\Exception\RuntimeException;
use Fize\Exception\NotFoundException;
use Fize\Exception\FileException;

try {
    // 业务逻辑
} catch (FileException $e) {
    // 文件问题单独处理
} catch (NotFoundException $e) {
    // 所有未找到
} catch (RuntimeException $e) {
    // 其余本库运行时异常
}
```

若还要覆盖 HTTP 线，需要再捕 `\RuntimeException` 或 `Fize\Exception\HttpException\HttpClientException`。

## 参见

- [Exception](Exception.md) — 非运行时根
- [index.md](index.md) — 完整继承树与捕获策略

---

[← Exception](Exception.md) · [目录](index.md) · [下一章 DriverException →](DriverException.md)
