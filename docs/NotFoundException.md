# NotFoundException

「未找到」基类。保存一个业务路径（类名、`类::方法`、函数名、数据键、URL 等），供子类和调用方识别「找不到的是什么」。

本类是空逻辑之外的唯一点：强制接收 `$path`，并提供 `path()`。类、方法、函数、数据、页面等具体「未找到」都应继承本类，以便统一 `catch (NotFoundException $e)`。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\NotFoundException` |
| 文件 | `src/NotFoundException.php` |
| 继承 | [`Fize\Exception\RuntimeException`](RuntimeException.md) |

## 何时使用

- 需要表达「按某个路径找不到对象」，但又不适合更细的子类。
- 作为 Web/框架层的统一 404 收口：页面、路由、数据都可以先落到本类再细分。
- 已有对应子类时（类、方法、函数、数据、页面），应抛子类而不是本类。

## 子类

| 子类 | 路径习惯 |
| --- | --- |
| [ClassNotFoundException](ClassNotFoundException.md) | 类的完全限定名 |
| [MethodNotFoundException](MethodNotFoundException.md) | `{class}::{method}` |
| [FunctionNotFoundException](FunctionNotFoundException.md) | 函数名 |
| [DataNotFoundException](DataNotFoundException.md) | 调用方自定义（表名、主键、缓存键等） |
| [PageNotFoundException](PageNotFoundException.md) | 调用方自定义（URL、路由名等） |

## 构造

```php
public function __construct($path, string $message = "", int $code = 0, Throwable $previous = null)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$path` | 未强制类型，语义为字符串 | （必填） | 未找到的业务路径 |
| `$message` | `string` | `""` | 错误信息 |
| `$code` | `int` | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

`$path` 没有默认值。`new NotFoundException()` 会因参数不足失败。

本类**不会**在 `$message` 为空时自动生成文案。需要默认英文模板的是若干子类。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$path` | `protected` | `string`（注释约定） | 业务路径 |

## 方法

### path()

```php
public function path(): string
```

返回构造时保存的路径。方法名是 `path()`，不是 `getPath()`。

同样不要和 `getFile()` 混淆：`path()` 是业务标识，`getFile()` 是 PHP 源文件。

## 示例

```php
use Fize\Exception\NotFoundException;

throw new NotFoundException('/user/profile', '资源不存在', 404);
```

统一处理所有未找到：

```php
use Fize\Exception\NotFoundException;
use Fize\Exception\NotFoundException\PageNotFoundException;

try {
    dispatch($request);
} catch (PageNotFoundException $e) {
    http_response_code(404);
} catch (NotFoundException $e) {
    // 类未加载、方法不存在、数据缺失等
    $e->path();
}
```

## 参见

- [ClassNotFoundException](ClassNotFoundException.md)
- [MethodNotFoundException](MethodNotFoundException.md)
- [FunctionNotFoundException](FunctionNotFoundException.md)
- [DataNotFoundException](DataNotFoundException.md)
- [PageNotFoundException](PageNotFoundException.md)

---

[← FileException](FileException.md) · [目录](index.md) · [下一章 ClassNotFoundException →](ClassNotFoundException.md)
