# HttpResponseException

HTTP 响应异常。客户端已经得到响应，但按业务规则视为失败（例如状态码非 2xx、响应体无法按约定解析）。

空包装，继承 `Fize\Http\ResponseException`。这条线**独立于** PSR-18 客户端异常：父类直接继承 `\RuntimeException`，**不实现** `ClientExceptionInterface`。

**依赖：** [`fize/http`](https://github.com/fizechan/FizeHttp)。PHP 实际要求 `>= 7.2.0`。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\HttpException` |
| 全名 | `Fize\Exception\HttpException\HttpResponseException` |
| 文件 | `src/HttpException/HttpResponseException.php` |
| 继承 | `Fize\Http\ResponseException` |
| 父类再继承 | `\RuntimeException`（**不是** `Fize\Http\ClientException`） |
| 自身成员 | 无 |

因此：

- `catch (HttpClientException $e)` 接不住本类。
- `catch (Psr\Http\Client\ClientExceptionInterface $e)` 也接不住本类。
- `catch (\RuntimeException $e)` 可以接到。
- `catch (Fize\Exception\RuntimeException $e)` **接不住**（本类不走本库运行时根）。

## 何时使用

- 把「收到了 HTTP 响应，但业务不接受」从正常返回值里抽出来。
- 需要把整个响应对象交给上层读状态码、头、正文。
- 请求没发出去，或发出去但没有响应：用 [`HttpRequestException`](HttpRequestException.md) / [`HttpNetworkException`](HttpNetworkException.md)。

PSR-18 规定 4xx/5xx 仍应作为 `ResponseInterface` 返回。是否升级成本类，由调用方决定。

## 构造

来自 `Fize\Http\ResponseException`。参数顺序与其它 HTTP 异常不同：**响应在前，前置异常在消息之前**。

```php
public function __construct(
    Response $response,
    Throwable $previous = null,
    string $message = '',
    int $code = 0
)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$response` | `Fize\Http\Response` | （必填） | 响应对象 |
| `$previous` | `Throwable\|null` | `null` | 前置错误 |
| `$message` | `string` | `''` | 错误信息 |
| `$code` | `int` | `0` | 错误码 |

类型是 `Fize\Http\Response`，不是 PSR 的 `ResponseInterface`。传入其它实现需要先转成该类，或不要使用本包装。

常见误用：按「消息、错误码、前置异常」的 SPL 顺序传参，会把字符串当成 `$previous`。

## 方法

### getResponse()

```php
public function getResponse(): Response
```

返回构造时保存的 `Fize\Http\Response`。可用其状态码、头与正文继续处理。

## 示例

```php
use Fize\Exception\HttpException\HttpResponseException;
use Fize\Http\Response;

$response = $client->sendRequest($request);
if ($response->getStatusCode() >= 400) {
    throw new HttpResponseException(
        $response,
        null,
        '上游返回错误状态',
        $response->getStatusCode()
    );
}
```

读取响应：

```php
try {
    fetchUser($id);
} catch (HttpResponseException $e) {
    $res = $e->getResponse();
    $res->getStatusCode();
    (string) $res->getBody();
}
```

与客户端异常并列：

```php
use Fize\Exception\HttpException\HttpResponseException;
use Psr\Http\Client\ClientExceptionInterface;

try {
    $response = $client->sendRequest($request);
    if ($response->getStatusCode() >= 400) {
        throw new HttpResponseException($response, null, 'HTTP 错误', $response->getStatusCode());
    }
} catch (HttpResponseException $e) {
    // 有响应
} catch (ClientExceptionInterface $e) {
    // 没发出去或网络失败
}
```

## 参见

- [HttpClientException](HttpClientException.md) — PSR-18 客户端线
- [HttpRequestException](HttpRequestException.md)
- [HttpNetworkException](HttpNetworkException.md)
- [ThirdException](ThirdException.md) — 需要供应商标识时包裹本类

---

[← HttpNetworkException](HttpNetworkException.md) · [目录](index.md)
