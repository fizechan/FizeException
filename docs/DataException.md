# DataException

数据异常。表示「数据在，但内容不合法、不完整或无法继续处理」，并把那份数据保存在异常对象上。

它和 [`DataNotFoundException`](DataNotFoundException.md) 不同：后者是「按路径/条件找不到数据」，前者是「找到了（或已经拿到了）但数据本身有问题」。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\DataException` |
| 文件 | `src/DataException.php` |
| 继承 | [`Fize\Exception\RuntimeException`](RuntimeException.md) |

## 何时使用

- 校验、导入、转换失败，需要把原始数组带给上层日志或响应。
- 批量处理中某一条记录无法落库，但仍希望调用方取出那条记录做对照。
- 不要用本类表示「查询结果为空」——应使用 [`DataNotFoundException`](DataNotFoundException.md)。

## 构造

```php
public function __construct(array $data, $message = "", $code = 0, Throwable $previous = null)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$data` | `array` | （必填） | 出问题的数据，会原样保存 |
| `$message` | `string`（未强制类型） | `""` | 错误描述 |
| `$code` | `int`（未强制类型） | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

第一个参数是强制的数组，这是本类与普通 `RuntimeException` 最大的差别。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$data` | `protected` | `array` | 构造时传入的数据 |

## 方法

### getData()

```php
public function getData(): array
```

返回构造时保存的数组，不会拷贝变换。调用方拿到的就是当时传入的那份数据。

## 示例

```php
use Fize\Exception\DataException;

function assertUserRow(array $row): void
{
    if (!isset($row['id'], $row['name'])) {
        throw new DataException($row, '用户记录缺少 id 或 name', 422);
    }
}

try {
    assertUserRow(['name' => 'CFZ']);
} catch (DataException $e) {
    $invalid = $e->getData();
    // ['name' => 'CFZ']
}
```

链式包装更底层的异常：

```php
try {
    decode($payload);
} catch (Throwable $previous) {
    throw new DataException($payload, '无法解析数据', 0, $previous);
}
```

## 参见

- [DataNotFoundException](DataNotFoundException.md) — 数据不存在
- [RuntimeException](RuntimeException.md) — 父类

---

[← DriverException](DriverException.md) · [目录](index.md) · [下一章 DatabaseException →](DatabaseException.md)
