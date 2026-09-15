# HttpNetworkException

HTTP 网络异常。请求在传输过程中因网络原因失败：DNS 失败、连接超时、连接重置、TLS 握手失败等。

空包装，继承 `Fize\Http\NetworkException`，实现 PSR-18 `NetworkExceptionInterface`。构造与 `getRequest()` 来自 `fize/http`。

**依赖：** [`fize/http`](https://github.com/fizechan/FizeHttp)。PHP 实际要求 `>= 7.2.0`。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\HttpException` |
| 全名 | `Fize\Exception\HttpException\HttpNetworkException` |
| 文件 | `src/HttpException/HttpNetworkException.php` |
| 继承 | `Fize\Http\NetworkException` |
| 父类再继承 | `Fize\Http\ClientException` |
| 实现 | `Psr\Http\Client\NetworkExceptionInterface` |

与 [`HttpRequestException`](HttpRequestException.md) 一样，本类**不是** [`HttpClientException`](HttpClientException.md) 的 PHP 子类，二者是堂兄弟。`catch (HttpClientException $e)` 接不住本类。应捕获 `Fize\Http\ClientException` 或 `Psr\Http\Client\ClientExceptionInterface`。

## 何时使用

- 客户端已经认为请求可发送，但套接字/cURL 层失败。
- 需要区分「可重试的传输失败」与「请求本身不合法」。
- 已读到 HTTP 响应但状态码是 4xx/5xx，这不是网络异常，应视业务决定是否抛 [`HttpResponseException`](HttpResponseException.md)。PSR-18 本身不把 4xx/5xx 当作客户端异常。

## 构造

来自 `Fize\Http\NetworkException`：

```php
public function __construct(
    RequestInterface $request,
    $message = '',
    $code = 0,
    Throwable $previous = null
)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$request` | `Psr\Http\Message\RequestInterface` | （必填） | 发送失败的请求 |
| `$message` | 未强制类型 | `''` | 错误信息（常为 cURL 错误串） |
| `$code` | 未强制类型 | `0` | 错误码（常为 cURL errno） |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

签名与 [`HttpRequestException`](HttpRequestException.md) 相同，类型不同，捕获时不要混用。

## 方法

### getRequest()

```php
public function getRequest(): RequestInterface
```

返回相关请求。父类注释说明：经过中间件后，该对象可能与最初交给客户端的请求不是同一实例。

## 示例

```php
use Fize\Exception\HttpException\HttpNetworkException;
use Fize\Http\Request;

try {
    $client->sendRequest(new Request('GET', 'https://example.invalid/'));
} catch (HttpNetworkException $e) {
    $e->getRequest()->getUri();
    $e->getMessage();
}
```

有限次重试（仅网络失败）：

```php
use Fize\Exception\HttpException\HttpNetworkException;
use Fize\Exception\HttpException\HttpRequestException;

$attempt = 0;
while (true) {
    try {
        return $client->sendRequest($request);
    } catch (HttpRequestException $e) {
        throw $e;
    } catch (HttpNetworkException $e) {
        $attempt++;
        if ($attempt >= 3) {
            throw $e;
        }
    }
}
```

## 参见

- [HttpClientException](HttpClientException.md) — 依赖与 PSR-18 总览
- [HttpRequestException](HttpRequestException.md) — 请求不合法
- [HttpResponseException](HttpResponseException.md) — 已有响应

---

[← HttpRequestException](HttpRequestException.md) · [目录](index.md) · [下一章 HttpResponseException →](HttpResponseException.md)
