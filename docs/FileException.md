# FileException

文件异常。表示针对某个文件系统路径的操作失败，并把该路径保存在异常上。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\FileException` |
| 文件 | `src/FileException.php` |
| 继承 | [`Fize\Exception\RuntimeException`](RuntimeException.md) |

## 何时使用

- 打开、读取、写入、删除、移动文件失败。
- 路径存在但不可用（权限、锁定、不是预期的文件类型）。
- 路径根本不存在且你更想强调「文件」而不是泛化的「未找到」时，也可以用本类；若语义是「资源未找到」，可改用 [`NotFoundException`](NotFoundException.md) 并把路径传入。

## 构造

```php
public function __construct($filePath, $message = "", $code = 0, Throwable $previous = null)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$filePath` | 未强制类型，语义为路径字符串 | （必填） | 出问题的文件路径 |
| `$message` | 未强制类型 | `""` | 错误描述 |
| `$code` | 未强制类型 | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

`$filePath` 没有默认值，调用时必须传入。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$filePath` | `protected` | `string`（注释约定） | 业务文件路径 |

## 方法

### getFilePath()

```php
public function getFilePath(): string
```

返回构造时传入的业务路径。

**不要和 `getFile()` 搞混：**

| 方法 | 来源 | 含义 |
| --- | --- | --- |
| `getFilePath()` | 本类 | 操作失败的那个文件，例如 `/data/export.csv` |
| `getFile()` | PHP `\Exception` | 抛出本异常的 PHP 源文件，例如 `src/Exporter.php` |

日志里通常两者都要记：一个定位业务对象，一个定位代码位置。

## 示例

```php
use Fize\Exception\FileException;

function readConfig(string $path): string
{
    $content = @file_get_contents($path);
    if ($content === false) {
        throw new FileException($path, "无法读取配置文件: $path");
    }
    return $content;
}

try {
    readConfig('/etc/app/config.json');
} catch (FileException $e) {
    $e->getFilePath(); // /etc/app/config.json
    $e->getFile();     // 抛出位置所在的 PHP 文件
}
```

包装底层异常：

```php
try {
    $fh = fopen($path, 'rb');
} catch (Throwable $previous) {
    throw new FileException($path, $previous->getMessage(), $previous->getCode(), $previous);
}
```

## 参见

- [RuntimeException](RuntimeException.md) — 父类
- [NotFoundException](NotFoundException.md) — 更泛化的「路径未找到」

---

[← DatabaseSQLException](DatabaseSQLException.md) · [目录](index.md) · [下一章 NotFoundException →](NotFoundException.md)
