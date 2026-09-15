# ClassNotFoundException

类不存在。在自动加载失败、工厂按名字实例化失败、或配置里的类名无法解析时抛出。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\NotFoundException` |
| 全名 | `Fize\Exception\NotFoundException\ClassNotFoundException` |
| 文件 | `src/NotFoundException/ClassNotFoundException.php` |
| 继承 | [`Fize\Exception\NotFoundException`](NotFoundException.md) |

## 何时使用

- `class_exists($class)` 为 `false`，而业务必须用该类继续。
- 插件/驱动名映射到类后发现类未定义。
- 需要把「找不到的类名」单独取出，而不是只看异常消息。

## 构造

```php
public function __construct(string $class, string $message = null, int $code = 0, Throwable $previous = null)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$class` | `string` | （必填） | 类的完全限定名 |
| `$message` | `string\|null` | `null` | 为 `null` 时使用默认文案 |
| `$code` | `int` | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

默认消息：

```text
Class 【 {class} 】 Not Found!
```

父类的 `$path` 被设为同一个 `$class`，因此 `path()` 与 `getClass()` 返回值相同。

传入空字符串 `""` 作为 `$message` 时**不会**走默认模板，消息就是空串。只有 `null` 才生成默认文案。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$class` | `protected` | `string` | 类完全限定名 |
| `$path` | 继承 | `string` | 与 `$class` 相同 |

## 方法

### getClass()

```php
public function getClass(): string
```

返回构造时传入的类名。

另可使用继承的 [`path()`](NotFoundException.md)。

## 示例

```php
use Fize\Exception\NotFoundException\ClassNotFoundException;

function make(string $class)
{
    if (!class_exists($class)) {
        throw new ClassNotFoundException($class);
    }
    return new $class();
}

try {
    make('App\\Driver\\NotExist');
} catch (ClassNotFoundException $e) {
    $e->getClass();
    // App\Driver\NotExist
    $e->getMessage();
    // Class 【 App\Driver\NotExist 】 Not Found!
}
```

自定义消息：

```php
throw new ClassNotFoundException(
    $class,
    "配置项 cache.driver 指向的类不存在: $class",
    500
);
```

## 参见

- [NotFoundException](NotFoundException.md) — 父类
- [MethodNotFoundException](MethodNotFoundException.md) — 类在、方法不在
- [FunctionNotFoundException](FunctionNotFoundException.md) — 全局函数不存在

---

[← NotFoundException](NotFoundException.md) · [目录](index.md) · [下一章 MethodNotFoundException →](MethodNotFoundException.md)
