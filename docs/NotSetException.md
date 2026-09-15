# NotSetException

「未设置」基类。表示必需的配置、选项或状态尚未赋值。

本类是空子类，只提供类型名。当前唯一的官方子类是 [`ParameterNotSetException`](ParameterNotSetException.md)。配置项、环境变量、对象属性未初始化等，既可以抛本类，也可以再继承细分。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\NotSetException` |
| 文件 | `src/NotSetException.php` |
| 继承 | [`Fize\Exception\RuntimeException`](RuntimeException.md) |
| 自身成员 | 无（空子类） |

## 何时使用

- 必填配置缺失，例如未设置 DSN、密钥、默认磁盘。
- 对象在完成 `setXxx()` 之前就被使用。
- 捕获「所有未设置」，包括参数未设置。

它和 [`NotFoundException`](NotFoundException.md) 的差别：未找到是「去找了，没有」；未设置是「根本没赋过值 / 调用方没传」。

## 构造

沿用 [`RuntimeException`](RuntimeException.md)：

```php
public function __construct(string $message = "", int $code = 0, ?Throwable $previous = null)
```

本类不保存「哪个键未设置」。需要结构化字段时，用 [`ParameterNotSetException`](ParameterNotSetException.md) 或自写子类。

## 示例

```php
use Fize\Exception\NotSetException;

class Mailer
{
    private $from;

    public function send(string $to, string $body): void
    {
        if ($this->from === null) {
            throw new NotSetException('Mailer::$from 未设置');
        }
        // ...
    }
}
```

统一捕获：

```php
use Fize\Exception\NotSetException;
use Fize\Exception\NotSetException\ParameterNotSetException;

try {
    $app->boot();
} catch (ParameterNotSetException $e) {
    // 某个函数参数没传
} catch (NotSetException $e) {
    // 其它未初始化状态
}
```

## 参见

- [ParameterNotSetException](ParameterNotSetException.md) — 参数未设置
- [NotFoundException](NotFoundException.md) — 已查询但没有结果
- [RuntimeException](RuntimeException.md) — 父类

---

[← PageNotFoundException](PageNotFoundException.md) · [目录](index.md) · [下一章 ParameterNotSetException →](ParameterNotSetException.md)
