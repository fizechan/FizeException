# HttpRequestException

HTTP 请求异常。请求本身无法作为一次合法发送交出去（缺 Host、方法非法、URI 不可用、消息体状态不对等）。

空包装，继承 `Fize\Http\RequestException`，实现 PSR-18 `RequestExceptionInterface`。构造与 `getRequest()` 均来自 `fize/http`。

**依赖：** [`fize/http`](https://github.com/fizechan/FizeHttp)。PHP 实际要求随该包为 `>= 7.2.0`。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception\HttpException` |
| 全名 | `Fize\Exception\HttpException\HttpRequestException` |
| 文件 | `src/HttpException/HttpRequestException.php` |
| 继承 | `Fize\Http\RequestException` |
| 父类再继承 | `Fize\Http\ClientException`（即本库 [HttpClientException](HttpClientException.md) 的父类） |
| 实现 | `Psr\Http\Client\RequestExceptionInterface` |

直接父类是 `Fize\Http\RequestException`，**不是** [`HttpClientException`](HttpClientException.md)。二者是堂兄弟：都挂在 `Fize\Http\ClientException` 下，但中间隔着不同的 `fize/http` 类。

因此 `catch (HttpClientException $e)` **接不住**本类。要一次捕获「客户端 + 请求 + 网络」，应写：

```php
catch (\Fize\Http\ClientException $e) { /* ... */ }
// 或
catch (\Psr\Http\Client\ClientExceptionInterface $e) { /* ... */ }
```

```text
Fize\Http\ClientException
├── HttpClientException          空包装（堂兄弟）
├── Fize\Http\RequestException
│   └── HttpRequestException     本类
└── Fize\Http\NetworkException
    └── HttpNetworkException
```

## 何时使用

- 请求在发出前已被判定为无效，重试同一请求不会成功。
- 需要把当时的 `RequestInterface` 留下来排查。
- 网络超时、连接失败应使用 [`HttpNetworkException`](HttpNetworkException.md)。

## 构造

来自 `Fize\Http\RequestException`：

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
| `$request` | `Psr\Http\Message\RequestInterface` | （必填） | 出问题的请求 |
| `$message` | 未强制类型 | `''` | 错误信息 |
| `$code` | 未强制类型 | `0` | 错误码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常 |

第一个参数必须是 PSR-7 请求对象，不能省略。

## 方法

### getRequest()

```php
public function getRequest(): RequestInterface
```

返回保存的请求。PSR-18 允许该对象与当初交给 `ClientInterface::sendRequest()` 的不是同一实例（例如被中间件改写过）。

## 示例

```php
use Fize\Exception\HttpException\HttpRequestException;
use Fize\Http\Request;

$request = new Request('GET', '');
if ($request->getUri()->getHost() === '') {
    throw new HttpRequestException($request, '请求缺少 Host');
}
```

捕获：

```php
use Fize\Exception\HttpException\HttpRequestException;
use Psr\Http\Client\ClientExceptionInterface;

try {
    $client->sendRequest($request);
} catch (HttpRequestException $e) {
    $failed = $e->getRequest();
    $failed->getMethod();
    $failed->getUri();
} catch (ClientExceptionInterface $e) {
    // 其它客户端失败
}
```

## 参见

- [HttpClientException](HttpClientException.md) — 语义根与依赖说明
- [HttpNetworkException](HttpNetworkException.md) — 网络失败（也可 `getRequest()`）
- [HttpResponseException](HttpResponseException.md) — 已有响应

---

[← HttpClientException](HttpClientException.md) · [目录](index.md) · [下一章 HttpNetworkException →](HttpNetworkException.md)
