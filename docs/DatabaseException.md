# DatabaseException

数据库错误的类型标记。本身不再保存 SQL 或绑定参数。

早期版本曾在本类上提供 `getSQL()` / `getBind()`。现已拆到子类 [`DatabaseSQLException`](DatabaseSQLException.md)。本类只负责「这是数据库相关失败」，便于一次捕获连接、引擎、事务以及 SQL 语句等所有数据库错误。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\DatabaseException` |
| 文件 | `src/DatabaseException.php` |
| 继承 | [`Fize\Exception\RuntimeException`](RuntimeException.md) |
| 自身成员 | 无（空子类） |

## 何时使用

- 连接失败、事务回滚、引擎报错等**与单条 SQL 文本无必然对应**的情况，直接抛本类。
- 作为 `catch` 类型，统一处理本类与 [`DatabaseSQLException`](DatabaseSQLException.md)。
- 已有明确 SQL 与绑定参数时，应抛 [`DatabaseSQLException`](DatabaseSQLException.md)，而不是本类。

## 构造

沿用 [`RuntimeException`](RuntimeException.md)：

```php
public function __construct(string $message = "", int $code = 0, ?Throwable $previous = null)
```

当前实现**没有** `$sql`、`$bind` 参数。下面这种旧写法已不适用：

```php
// 旧版构造（已移除）：message, code, previous, sql, bind
// new DatabaseException('测试错误', 1, null, $sql, $bind);
```

## 示例

```php
use Fize\Exception\DatabaseException;
use Fize\Exception\DatabaseException\DatabaseSQLException;

try {
    $db->begin();
    $db->query('UPDATE account SET balance = balance - 1 WHERE id = ?', [8]);
    $db->commit();
} catch (DatabaseSQLException $e) {
    // 单条语句失败：可记录 $e->getSQL()、$e->getBind()
} catch (DatabaseException $e) {
    // 连接、事务或其他数据库错误
}
```

只关心「是不是数据库问题」时，捕获本类即可同时接住 SQL 子类：

```php
catch (DatabaseException $e) {
    reportDbFailure($e);
}
```

## 迁移提示

| 旧 API（`DatabaseException`） | 现 API |
| --- | --- |
| `new DatabaseException($message, $code, $previous, $sql, $bind)` | `new DatabaseSQLException($sql, $bind, $message, $code, $previous)` |
| `$e->getSQL()` / `$e->getBind()` | 仅 [`DatabaseSQLException`](DatabaseSQLException.md) 提供 |

参数顺序从「消息在前」改为「SQL 在前」。

## 参见

- [DatabaseSQLException](DatabaseSQLException.md) — 携带 SQL 的子类
- [DriverException](DriverException.md) — 驱动不具备能力，不是已执行后的数据库错误

---

[← DataException](DataException.md) · [目录](index.md) · [下一章 DatabaseSQLException →](DatabaseSQLException.md)
