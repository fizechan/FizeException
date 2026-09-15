# DataNotFoundException

未找到数据。按主键、唯一键、缓存键或其它查询条件得不到记录时使用。

源码注释：「未找到指定数据时触发该错误」。

本类是空子类，不增加字段。路径、消息仍走父类 [`NotFoundException`](NotFoundException.md)。它和 [`DataException`](DataException.md) 相对：一个是「没有这条数据」，一个是「这条数据有问题」。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\NotFoundException` |
| 全名 | `Fize\Exception\NotFoundException\DataNotFoundException` |
| 文件 | `src/NotFoundException/DataNotFoundException.php` |
| 继承 | [`Fize\Exception\NotFoundException`](NotFoundException.md) |
| 自身成员 | 无（空子类） |

## 何时使用

- `find($id)` 得到 `null`，而调用方要求必须存在。
- 缓存、配置中心、字典表按键取值失败。
- 需要让上层用 `catch (NotFoundException $e)` 一并处理「数据 404」。

本类**没有**默认消息模板，也不会保存整行数据。若要把查到的脏数据带出去，用 [`DataException`](DataException.md)。

## 构造

完全沿用父类，**第一个参数 `$path` 必填**：

```php
public function __construct($path, string $message = "", int $code = 0, Throwable $previous = null)
```

`$path` 由调用方约定含义，例如：

| 场景 | `$path` 示例 |
| --- | --- |
| 主键 | `user:42` |
| 表 + 条件 | `order.sn=20260001` |
| 缓存键 | `cache:session:abc` |

`new DataNotFoundException()` 会因缺少 `$path` 失败。

## 方法

仅继承 [`path()`](NotFoundException.md) 与 PHP 内置异常方法。没有 `getData()`。

## 示例

```php
use Fize\Exception\NotFoundException\DataNotFoundException;

function userOrFail(int $id): array
{
    $row = User::find($id);
    if ($row === null) {
        throw new DataNotFoundException("user:$id", "用户不存在: $id", 404);
    }
    return $row;
}

try {
    userOrFail(42);
} catch (DataNotFoundException $e) {
    $e->path();      // user:42
    $e->getCode();   // 404
}
```

## 参见

- [NotFoundException](NotFoundException.md) — 父类与 `path()`
- [DataException](DataException.md) — 数据存在但不合法
- [PageNotFoundException](PageNotFoundException.md) — 页面/路由未找到

---

[← FunctionNotFoundException](FunctionNotFoundException.md) · [目录](index.md) · [下一章 PageNotFoundException →](PageNotFoundException.md)
