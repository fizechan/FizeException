# FunctionNotFoundException

函数不存在。针对全局函数或命名空间函数，而不是类方法。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\NotFoundException` |
| 全名 | `Fize\Exception\NotFoundException\FunctionNotFoundException` |
| 文件 | `src/NotFoundException/FunctionNotFoundException.php` |
| 继承 | [`Fize\Exception\NotFoundException`](NotFoundException.md) |

## 何时使用

- `function_exists($name)` 为 `false`，例如可选扩展提供的函数未加载。
- 配置里写了回调函数名，运行时发现该函数未定义。
- 类方法请用 [`MethodNotFoundException`](MethodNotFoundException.md)。

构造注释同样只强调了 `$function`；实际还接受 `$message`、`$code`、`$previous`。

## 构造

```php
public function __construct($function, string $message = null, int $code = 0, Throwable $previous = null)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$function` | 未强制类型，语义为函数名 | （必填） | 函数名，可含命名空间 |
| `$message` | `string\|null` | `null` | 为 `null` 时使用默认文案 |
| `$code` | `int` | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

默认消息：

```text
Function 【 {function} 】Not Found!
```

父类 `$path` 设为同一个函数名，`path()` 与 `getFunction()` 一致。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$function` | `protected` | `string` | 函数名 |
| `$path` | 继承 | `string` | 与 `$function` 相同 |

## 方法

### getFunction()

```php
public function getFunction(): string
```

返回构造时传入的函数名。

## 示例

```php
use Fize\Exception\NotFoundException\FunctionNotFoundException;

function requireExtFunction(string $name): void
{
    if (!function_exists($name)) {
        throw new FunctionNotFoundException($name);
    }
}

requireExtFunction('mb_convert_encoding');
```

捕获：

```php
try {
    requireExtFunction('imagick_not_exist');
} catch (FunctionNotFoundException $e) {
    $e->getFunction();
    // imagick_not_exist
    $e->getMessage();
    // Function 【 imagick_not_exist 】Not Found!
}
```

## 参见

- [MethodNotFoundException](MethodNotFoundException.md) — 类方法
- [ClassNotFoundException](ClassNotFoundException.md) — 类
- [NotFoundException](NotFoundException.md) — 父类

---

[← MethodNotFoundException](MethodNotFoundException.md) · [目录](index.md) · [下一章 DataNotFoundException →](DataNotFoundException.md)
