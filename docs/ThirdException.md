# ThirdException

第三方异常。封装来自外部 SDK、开放平台或其它进程的错误，并用一个标识区分是哪一家。

「第三方」在这里指本应用之外的服务，例如支付、短信、地图、OAuth。把不同供应商的失败都收成同一类型，再用 `getThirdId()` 分流。

## 定义

| 项 | 值 |
| --- | --- |
| 命名空间 | `Fize\Exception` |
| 全名 | `Fize\Exception\ThirdException` |
| 文件 | `src/ThirdException.php` |
| 继承 | [`Fize\Exception\RuntimeException`](RuntimeException.md) |

## 何时使用

- 调用微信、支付宝、短信网关等 API 失败，需要把对方错误码/描述带上来。
- 多个供应商走同一重试或告警通道，但日志里必须能看出是哪一个。
- 不要用本类表示本库其它语义（数据库、文件、未找到）；那些已有专门类型。HTTP 调用失败若要保留 PSR-18 语义，优先用 [HTTP 异常](HttpClientException.md)，需要供应商标识时再包一层本类（`$previous` 指向 HTTP 异常）。

## 构造

```php
public function __construct($thirdId, $message = "", $code = 0, Throwable $previous = null)
```

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `$thirdId` | 未强制类型，语义为字符串 | （必填） | 第三方标识 |
| `$message` | 未强制类型 | `""` | 错误描述，通常来自对方接口 |
| `$code` | 未强制类型 | `0` | 错误码，可用来保存对方业务码 |
| `$previous` | `Throwable\|null` | `null` | 前置异常（SDK 原始异常或 HTTP 异常） |

`$thirdId` 没有默认值。标识内容由项目约定，本类不做枚举，例如 `BaiDu`、`WeChat`、`AliyunSms`。

## 属性

| 属性 | 可见性 | 类型 | 说明 |
| --- | --- | --- | --- |
| `$thirdId` | `protected` | `string`（注释约定） | 第三方标识 |

## 方法

### getThirdId()

```php
public function getThirdId(): string
```

返回构造时传入的标识。

## 示例

```php
use Fize\Exception\ThirdException;

try {
    $result = $baidu->geocode($address);
} catch (Throwable $e) {
    throw new ThirdException('BaiDu', $e->getMessage(), (int) $e->getCode(), $e);
}
```

按供应商分流：

```php
try {
    $client->send($payload);
} catch (ThirdException $e) {
    if ($e->getThirdId() === 'BaiDu') {
        // 百度侧降级
    }
    throw $e;
}
```

测试中的最小用法：

```php
$e = new ThirdException('BaiDu');
$e->getThirdId(); // BaiDu
```

## 参见

- [RuntimeException](RuntimeException.md) — 父类
- [HttpClientException](HttpClientException.md) — HTTP 传输层失败
- [DatabaseException](DatabaseException.md) — 自家数据库，不是第三方

---

[← ParameterNotSetException](ParameterNotSetException.md) · [目录](index.md) · [下一章 HttpClientException →](HttpClientException.md)
