# DatabaseSQLException

数据库 SQL 错误。在某条语句执行失败时抛出，同时保存 SQL 文本与绑定参数。

命名空间落在 `Fize\Exception\DatabaseException` 下，与文件目录 `src/DatabaseException/` 对应。它是 [`DatabaseException`](DatabaseException.md) 的子类，因此 `catch (DatabaseException $e)` 也能接到本类。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\DatabaseException` |
| 全名 | `Fize\Exception\DatabaseException\DatabaseSQLException` |
| 文件 | `src/DatabaseException/DatabaseSQLException.php` |
| 继承 | [`Fize\Exception\DatabaseException`](DatabaseException.md) |

## 何时使用

- ORM / 查询构造器在 `query`、`execute`、预处理失败时，把当时的 SQL 和绑定一并抛出。
- 日志或监控需要还原「失败的那条语句」，而不是只看异常消息。
- 连接级、事务级、与具体语句无关的错误仍应抛 [`DatabaseException`](DatabaseException.md)。

## 构造

```php
public function __construct(
    string $sql = '',
    array $bind = null,
    string $message = "",
    int $code = 0,
    Throwable $previous = null
)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$sql` | `string` | `''` | 相关 SQL 语句 |
| `$bind` | `array\|null` | `null` | 绑定参数；无绑定传 `null` |
| `$message` | `string` | `""` | 错误信息（通常来自驱动） |
| `$code` | `int` | `0` | 错误码（通常来自驱动） |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

构造时先调用父类保存消息与错误码，再写入 `$sql`、`$bind`。

与旧版 `DatabaseException` 相比，**SQL、绑定参数在前，消息在后**。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$sql` | `protected` | `string` | SQL 语句 |
| `$bind` | `protected` | `array\|null` | 绑定参数 |

## 方法

### getSQL()

```php
public function getSQL(): string
```

返回构造时传入的 SQL。未传时为空字符串。

### getBind()

```php
public function getBind(): ?array
```

返回绑定参数；未传时为 `null`。可能是位置绑定列表，也可能是命名绑定关联数组，本类不做格式约定。

## 示例

```php
use Fize\Exception\DatabaseException\DatabaseSQLException;
use PDOException;

function query(PDO $pdo, string $sql, array $bind = null)
{
    try {
        $stmt = $pdo->prepare($sql);
        $stmt->execute($bind ?? []);
        return $stmt;
    } catch (PDOException $e) {
        throw new DatabaseSQLException($sql, $bind, $e->getMessage(), (int) $e->getCode(), $e);
    }
}
```

捕获后写出可复现信息：

```php
try {
    query($pdo, 'SELECT 1 FROM `test` WHERE name = :name', ['name' => 'CFZ']);
} catch (DatabaseSQLException $e) {
    $e->getSQL();   // SELECT 1 FROM `test` WHERE name = :name
    $e->getBind();  // ['name' => 'CFZ']
    $e->getMessage();
}
```

无绑定参数时：

```php
throw new DatabaseSQLException('SELECT 1 FROM `test`', null, 'syntax error', 1064);
```

## 参见

- [DatabaseException](DatabaseException.md) — 父类与迁移说明
- [DataException](DataException.md) — 业务数据不合法，不是 SQL 执行失败

---

[← DatabaseException](DatabaseException.md) · [目录](index.md) · [下一章 FileException →](FileException.md)
