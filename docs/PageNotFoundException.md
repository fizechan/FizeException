# PageNotFoundException

页面不存在。用于 HTTP/MVC 场景下的页面、路由或视图未找到。

本类是空子类。框架可以把「控制器动作 404」「模板不存在」「路由无匹配」都抛成本类，再由统一异常处理器映射为 HTTP 404。它仍属于 [`NotFoundException`](NotFoundException.md)，因此也能被「所有未找到」的捕获逻辑接住。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\NotFoundException` |
| 全名 | `Fize\Exception\NotFoundException\PageNotFoundException` |
| 文件 | `src/NotFoundException/PageNotFoundException.php` |
| 继承 | [`Fize\Exception\NotFoundException`](NotFoundException.md) |
| 自身成员 | 无（空子类） |

## 何时使用

- 路由未匹配、模块/控制器/操作不存在。
- 视图文件缺失，且你希望按「页面」而不是「文件」对外表达。
- 需要和 [`DataNotFoundException`](DataNotFoundException.md) 分开：一个给终端用户看 404 页，一个给 API 表示某条业务记录不存在。

## 构造

沿用父类，**`$path` 必填**：

```php
public function __construct($path, string $message = "", int $code = 0, Throwable $previous = null)
```

`$path` 建议使用请求路径或路由标识，例如 `/admin/user/999`、`shop/goods/detail`。

没有默认英文模板。建议同时传入 `$message` 与 HTTP 语义码（如 `404`）。

## 示例

```php
use Fize\Exception\NotFoundException\PageNotFoundException;

function dispatch(string $path, array $routes): void
{
    if (!isset($routes[$path])) {
        throw new PageNotFoundException($path, "页面不存在: $path", 404);
    }
    $routes[$path]();
}
```

处理器示例：

```php
use Fize\Exception\NotFoundException\PageNotFoundException;

try {
    dispatch($requestPath, $routes);
} catch (PageNotFoundException $e) {
    http_response_code($e->getCode() ?: 404);
    echo $e->path();
}
```

文件缺失但对外仍是「页面」：

```php
$view = __DIR__ . "/views/$name.php";
if (!is_file($view)) {
    throw new PageNotFoundException($name, "视图不存在: $name", 404);
}
```

## 参见

- [NotFoundException](NotFoundException.md) — 父类
- [DataNotFoundException](DataNotFoundException.md) — 业务数据未找到
- [FileException](FileException.md) — 强调文件系统失败时用

---

[← DataNotFoundException](DataNotFoundException.md) · [目录](index.md) · [下一章 NotSetException →](NotSetException.md)
