# MethodNotFoundException

方法不存在。类已解析，但指定实例方法或静态方法找不到。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\NotFoundException` |
| 全名 | `Fize\Exception\NotFoundException\MethodNotFoundException` |
| 文件 | `src/NotFoundException/MethodNotFoundException.php` |
| 继承 | [`Fize\Exception\NotFoundException`](NotFoundException.md) |

## 何时使用

- 反射调用、RPC、控制器动作分发时，`method_exists` / `is_callable([$obj, $method])` 失败。
- 需要同时保留「哪个类」和「哪个方法」，而不是只丢一句消息。

源码注释只写了 `$class`、`$method` 两个参数；实际构造还接受 `$message`、`$code`、`$previous`，与兄弟类一致。

## 构造

```php
public function __construct($class, $method, string $message = null, int $code = 0, Throwable $previous = null)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$class` | 未强制类型，语义为类名 | （必填） | 类完全限定名 |
| `$method` | 未强制类型，语义为方法名 | （必填） | 方法名，不含 `::` |
| `$message` | `string\|null` | `null` | 为 `null` 时使用默认文案 |
| `$code` | `int` | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

默认消息：

```text
Method 【 {method} 】Not Found In Class 【 {class} 】!
```

父类路径被拼成：

```text
{class}::{method}
```

因此 `path()` 返回类似 `Tests\Foo::bar` 的标识，而 `getMethod()` 只返回 `bar`。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$class` | `protected` | `string` | 类完全限定名 |
| `$method` | `protected` | `string` | 方法名 |
| `$path` | 继承 | `string` | `{class}::{method}` |

## 方法

### getClass()

```php
public function getClass(): string
```

返回类完全限定名。

### getMethod()

```php
public function getMethod(): string
```

返回方法名。

## 示例

```php
use Fize\Exception\NotFoundException\MethodNotFoundException;

function callAction($controller, string $action)
{
    if (!method_exists($controller, $action)) {
        throw new MethodNotFoundException(get_class($controller), $action);
    }
    return $controller->$action();
}

try {
    callAction(new \App\UserController(), 'exportXlsx');
} catch (MethodNotFoundException $e) {
    $e->getClass();   // App\UserController
    $e->getMethod();  // exportXlsx
    $e->path();       // App\UserController::exportXlsx
}
```

## 参见

- [ClassNotFoundException](ClassNotFoundException.md) — 类本身不存在
- [FunctionNotFoundException](FunctionNotFoundException.md) — 全局函数
- [ParameterNotSetException](ParameterNotSetException.md) — 方法在，但参数未给

---

[← ClassNotFoundException](ClassNotFoundException.md) · [目录](index.md) · [下一章 FunctionNotFoundException →](FunctionNotFoundException.md)
