# FizeException 参考手册

FizeException（Composer 包名 `fize/exception`）是 Fize 项目族群的底层异常定义库。它不处理日志、不接管 PHP 错误处理器，只提供一组语义明确、可按类型捕获的异常类，供业务代码与其他 Fize 组件抛出和识别。

本手册按源码中的类拆章，入口为本页。阅读建议：先看本页的安装、继承树与捕获约定，再按需进入对应类章节。

- 源码命名空间：`Fize\Exception`
- PHP 要求：`>= 7.1.0`
- 许可证：[MIT](https://opensource.org/licenses/MIT)
- 仓库：[github.com/fizechan/FizeException](https://github.com/fizechan/FizeException)

## 安装

```bash
composer require fize/exception
```

HTTP 相关异常继承自 `fize/http` 中的同类异常。仅在使用 `Fize\Exception\HttpException\*` 下四个类时才需要安装该依赖：

```bash
composer require fize/http
```

`composer.json` 将 `fize/http` 声明为 `suggest` 与 `require-dev`，因此默认安装本库不会强制拉取 HTTP 组件。

## 源码布局

自动加载规则为 PSR-4：`Fize\Exception\` → `src/`。

```
src/
├── Exception.php
├── RuntimeException.php
├── DataException.php
├── DatabaseException.php
├── DriverException.php
├── FileException.php
├── NotFoundException.php
├── NotSetException.php
├── ThirdException.php
├── DatabaseException/
│   └── DatabaseSQLException.php
├── HttpException/
│   ├── HttpClientException.php
│   ├── HttpRequestException.php
│   ├── HttpNetworkException.php
│   └── HttpResponseException.php
├── NotFoundException/
│   ├── ClassNotFoundException.php
│   ├── MethodNotFoundException.php
│   ├── FunctionNotFoundException.php
│   ├── DataNotFoundException.php
│   └── PageNotFoundException.php
└── NotSetException/
    └── ParameterNotSetException.php
```

子命名空间与目录名一致：`DatabaseException`、`HttpException`、`NotFoundException`、`NotSetException`。

## 继承树

本库有两条互不交叉的继承线。

1. **本库自有线**：以 `Fize\Exception\Exception` 与 `Fize\Exception\RuntimeException` 为根，覆盖数据、数据库、文件、未找到、未设置、第三方等业务语义。
2. **HTTP 外延线**：`Http*Exception` 不继承本库的 `RuntimeException`，而是继承 `Fize\Http\*`（最终落到 PHP 的 `\RuntimeException`）。

```text
Throwable
├── Exception                                          PHP 内置
│   └── Fize\Exception\Exception
│       └── DriverException
│
└── RuntimeException                                   PHP 内置（SPL）
    ├── Fize\Exception\RuntimeException
    │   ├── DataException
    │   ├── DatabaseException
    │   │   └── DatabaseSQLException
    │   ├── FileException
    │   ├── NotFoundException
    │   │   ├── ClassNotFoundException
    │   │   ├── MethodNotFoundException
    │   │   ├── FunctionNotFoundException
    │   │   ├── DataNotFoundException
    │   │   └── PageNotFoundException
    │   ├── NotSetException
    │   │   └── ParameterNotSetException
    │   └── ThirdException
    │
    └── Fize\Http\…                                    需安装 fize/http
        ├── ClientException                            实现 PSR-18 ClientExceptionInterface
        │   ├── HttpClientException
        │   ├── RequestException                       实现 PSR-18 RequestExceptionInterface
        │   │   └── HttpRequestException
        │   └── NetworkException                       实现 PSR-18 NetworkExceptionInterface
        │       └── HttpNetworkException
        └── ResponseException
            └── HttpResponseException
```

因此：

- `catch (Fize\Exception\RuntimeException $e)` **不会**捕获 HTTP 异常。
- `catch (\RuntimeException $e)` 会同时捕获本库运行时异常与 HTTP 异常。
- `catch (Fize\Exception\Exception $e)` **只**覆盖 [`Exception`](Exception.md) 与 [`DriverException`](DriverException.md)，覆盖不到运行时分支。

## 设计约定

| 约定 | 说明 |
| --- | --- |
| 标记类 | 多数基类是空子类，用来给出可捕获的类型名，而不是堆砌逻辑。 |
| 上下文挂在异常上 | 需要排障的对象（数据、文件路径、SQL、第三方标识等）作为构造参数保存，再用 getter 取出。 |
| 默认文案 | 「未找到 / 未设置」若干子类在 `$message === null` 时生成英文模板消息；传入非 `null` 字符串则完全使用调用方文案。 |
| 与 PHP 内置方法区分 | [`FileException::getFilePath()`](FileException.md) 是业务文件路径；继承来的 `getFile()` 仍是「抛出该异常的 PHP 源文件」。[`NotFoundException::path()`](NotFoundException.md) 是业务路径，不是 `getFile()`。 |
| 可扩展 | 业务项目应优先抛出本库已有类型；若语义不够，再继承对应基类，而不是直接抛 PHP 内置 `Exception`。 |

## 捕获策略

由宽到窄选择类型。越具体的类型越靠近业务含义。

```php
use Fize\Exception\DatabaseException;
use Fize\Exception\DatabaseException\DatabaseSQLException;
use Fize\Exception\NotFoundException;
use Fize\Exception\NotFoundException\PageNotFoundException;
use Fize\Exception\RuntimeException;

try {
    // 业务逻辑
} catch (PageNotFoundException $e) {
    // 仅页面 404
} catch (NotFoundException $e) {
    // 类、方法、函数、数据、页面等所有「未找到」
} catch (DatabaseSQLException $e) {
    // 带 SQL 与绑定参数的语句级错误
} catch (DatabaseException $e) {
    // 其余数据库错误（含 SQL 异常，若上面未单独捕获）
} catch (RuntimeException $e) {
    // 本库运行时分支（不含 DriverException，也不含 Http*Exception）
}
```

HTTP 传输失败不要捕获 `HttpClientException` 指望接住请求/网络包装类——那三个类是堂兄弟，共同父类是 `Fize\Http\ClientException`。推荐捕获 `Psr\Http\Client\ClientExceptionInterface`。已收到响应但业务失败则捕获 [`HttpResponseException`](HttpResponseException.md)，它不在 PSR-18 客户端线上。

## 手册目录

### 根基异常

| 章节 | 类 | 用途 |
| --- | --- | --- |
| [Exception](Exception.md) | `Fize\Exception\Exception` | 通用异常根；目前仅 [`DriverException`](DriverException.md) 继承它 |
| [RuntimeException](RuntimeException.md) | `Fize\Exception\RuntimeException` | 运行时异常根；本库绝大多数业务异常的父类 |

### 驱动与数据

| 章节 | 类 | 用途 |
| --- | --- | --- |
| [DriverException](DriverException.md) | `Fize\Exception\DriverException` | 驱动错误，或不支持某项特性 |
| [DataException](DataException.md) | `Fize\Exception\DataException` | 数据本身有问题，并携带原始数据 |
| [DatabaseException](DatabaseException.md) | `Fize\Exception\DatabaseException` | 数据库错误的类型标记 |
| [DatabaseSQLException](DatabaseSQLException.md) | `Fize\Exception\DatabaseException\DatabaseSQLException` | 某条 SQL 执行失败，携带语句与绑定参数 |
| [FileException](FileException.md) | `Fize\Exception\FileException` | 文件读写或路径相关错误 |

### 未找到

| 章节 | 类 | 用途 |
| --- | --- | --- |
| [NotFoundException](NotFoundException.md) | `Fize\Exception\NotFoundException` | 「未找到」基类，保存业务路径 |
| [ClassNotFoundException](ClassNotFoundException.md) | `Fize\Exception\NotFoundException\ClassNotFoundException` | 类不存在 |
| [MethodNotFoundException](MethodNotFoundException.md) | `Fize\Exception\NotFoundException\MethodNotFoundException` | 方法不存在 |
| [FunctionNotFoundException](FunctionNotFoundException.md) | `Fize\Exception\NotFoundException\FunctionNotFoundException` | 函数不存在 |
| [DataNotFoundException](DataNotFoundException.md) | `Fize\Exception\NotFoundException\DataNotFoundException` | 指定数据不存在 |
| [PageNotFoundException](PageNotFoundException.md) | `Fize\Exception\NotFoundException\PageNotFoundException` | 页面不存在 |

### 未设置与第三方

| 章节 | 类 | 用途 |
| --- | --- | --- |
| [NotSetException](NotSetException.md) | `Fize\Exception\NotSetException` | 「未设置」基类 |
| [ParameterNotSetException](ParameterNotSetException.md) | `Fize\Exception\NotSetException\ParameterNotSetException` | 函数或方法参数未设置 |
| [ThirdException](ThirdException.md) | `Fize\Exception\ThirdException` | 第三方服务错误，携带第三方标识 |

### HTTP 异常

| 章节 | 类 | 用途 |
| --- | --- | --- |
| [HttpClientException](HttpClientException.md) | `Fize\Exception\HttpException\HttpClientException` | `Fize\Http\ClientException` 的空包装；与请求/网络包装类是堂兄弟 |
| [HttpRequestException](HttpRequestException.md) | `Fize\Exception\HttpException\HttpRequestException` | 请求本身无法发送 |
| [HttpNetworkException](HttpNetworkException.md) | `Fize\Exception\HttpException\HttpNetworkException` | 网络层失败 |
| [HttpResponseException](HttpResponseException.md) | `Fize\Exception\HttpException\HttpResponseException` | 已得到响应但按业务视为失败 |

## 与 PHP 内置异常的关系

| 本库类 | 直接父类 | 说明 |
| --- | --- | --- |
| `Fize\Exception\Exception` | `\Exception` | 同名但位于本库命名空间，避免与内置类混淆时请写全名或 `use` |
| `Fize\Exception\RuntimeException` | `\RuntimeException` | 同样需要通过命名空间区分 |
| `Http*Exception` | `Fize\Http\*` | 行为与 `fize/http` 对应类一致，本库仅做类型别名式包装 |

引入时建议始终使用 `use Fize\Exception\...`，不要依赖短类名与内置 SPL 类撞名后的解析结果。

## 版本说明

当前源码相对早期版本有一处结构性调整：原先挂在 `DatabaseException` 上的 SQL 语句、绑定参数及 `getSQL()` / `getBind()` 已拆到 [`DatabaseSQLException`](DatabaseSQLException.md)。`DatabaseException` 现在只作为数据库错误的类型根。构造参数顺序也改为「先 SQL，再消息」。

---

下一章：[Exception](Exception.md)
