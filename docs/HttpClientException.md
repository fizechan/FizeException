# HttpClientException

HTTP 客户端异常。`Fize\Http\ClientException` 的空包装，对应 PSR-18 的 `ClientExceptionInterface`。

本类是空包装：不增加成员，直接继承 `Fize\Http\ClientException`。目的是让应用依赖 `Fize\Exception\HttpException\*`，而不是直接绑在 `Fize\Http\*` 类名上。

**依赖：** 必须安装 [`fize/http`](https://github.com/fizechan/FizeHttp)。未安装时本类无法自动加载。`fize/http` 要求 PHP `>= 7.2.0`，高于本库自身的 `>= 7.1.0`。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\HttpException` |
| 全名 | `Fize\Exception\HttpException\HttpClientException` |
| 文件 | `src/HttpException/HttpClientException.php` |
| 继承 | `Fize\Http\ClientException` |
| 父类再继承 | `\RuntimeException`，并实现 `Psr\Http\Client\ClientExceptionInterface` |
| 自身成员 | 无（空子类） |

**本类不继承** [`Fize\Exception\RuntimeException`](RuntimeException.md)。`catch (Fize\Exception\RuntimeException $e)` 接不住它。

## 何时使用

- 需要在 `Fize\Exception\HttpException` 命名空间下抛出一个通用的 PSR-18 客户端异常，且没有更贴切的请求/网络语义。
- 不要用本类去 `catch` 请求失败或网络失败：那两个包装类**不是**本类的 PHP 子类。
- [`HttpResponseException`](HttpResponseException.md) 也不在本类线上，必须单独捕获。

## 实际继承（PHP `extends`）

本库四个 HTTP 类都是对 `Fize\Http\*` 的空包装，彼此不是父子。

```text
Fize\Http\ClientException                    实现 ClientExceptionInterface
├── HttpClientException                      本类，空包装
├── Fize\Http\RequestException
│   └── HttpRequestException
└── Fize\Http\NetworkException
    └── HttpNetworkException

Fize\Http\ResponseException                  不实现 PSR-18 客户端接口
└── HttpResponseException
```

要一次接住「客户端 + 请求 + 网络」三种包装，应捕获 `Fize\Http\ClientException` 或 `Psr\Http\Client\ClientExceptionInterface`，而不是本类。

## 构造

沿用 `Fize\Http\ClientException` → `\RuntimeException`：

```php
public function __construct(string $message = "", int $code = 0, ?Throwable $previous = null)
```

本类不携带请求或响应对象。需要请求时用 [`HttpRequestException`](HttpRequestException.md) 或 [`HttpNetworkException`](HttpNetworkException.md)；需要响应时用 [`HttpResponseException`](HttpResponseException.md)。

## 与 PSR-18 的关系

| 接口 | 本库对应 |
| --- | --- |
| `Psr\Http\Client\ClientExceptionInterface` | 本类，以及请求/网络包装类（经 `Fize\Http\ClientException`，不是经本类） |
| `Psr\Http\Client\RequestExceptionInterface` | [HttpRequestException](HttpRequestException.md) |
| `Psr\Http\Client\NetworkExceptionInterface` | [HttpNetworkException](HttpNetworkException.md) |

也可以选择捕获 PSR 接口，以便同时兼容其它 PSR-18 客户端。

## 示例

```php
use Fize\Exception\HttpException\HttpNetworkException;
use Fize\Exception\HttpException\HttpRequestException;
use Psr\Http\Client\ClientExceptionInterface;

try {
    $client->sendRequest($request);
} catch (HttpNetworkException $e) {
    // 超时、DNS、连接重置：可考虑重试
} catch (HttpRequestException $e) {
    // 请求不合法：重试无意义
} catch (ClientExceptionInterface $e) {
    // 含直接抛出的 HttpClientException，以及其它 PSR-18 实现
}
```

## 参见

- [HttpRequestException](HttpRequestException.md)
- [HttpNetworkException](HttpNetworkException.md)
- [HttpResponseException](HttpResponseException.md)
- [ThirdException](ThirdException.md) — 需要供应商标识时再包一层

---

[← ThirdException](ThirdException.md) · [目录](index.md) · [下一章 HttpRequestException →](HttpRequestException.md)
