# 说明

## Request

Resques 所需要的入参均放置于 `query` 的 `Data` 参数下，Data 参数的值是将入参对象按照[入参约定格式](#入参约定格式)序列化为字符串的值。

**在 API 文档中，我们只体现 Data 的定义**

### 示例

调用 `POST` /api/Server/ExecuteCommand 接口来运行一条命令：

Request 的定义：

| Name | Location in | Schema |
| -- | -- | -- |
| Data | query | ExecuteCommandParam |

Request 中 ExecuteCommandParam 的定义是：

| name | type | description | example |
| -- | -- | -- | -- |
| command | string | 需要执行的命令 | say Hello World! |

所以，按照上述条件生成的请求 URL 是：

POST: `example.com/api/Server/ExecuteCommand?Data={"TimeStamp":1565975076000, "Data": {"command": "Hello World!"}}`

## Response

Response 返回的值是 [JsonResult](#JsonResult) 的序列化值。

**在 API 文档中，我们只体现 returnObject 的定义**

---

## 入参约定格式
```javascript
{
    "TimeStamp": 1565975076000,          // UNIX 时间戳，毫秒
    "Data": [object object]             // 入参对象
}
```

## JsonResult
```javascript
{
    "code": 200,                        // 状态码
    "message": "example msg",                      // 返回消息
    "returnObject": [object object]     // 返回的对象
}
```

# API 文档目录

- [Server Action API](../Server-Action-API)
- [Plugin Action API](../Plugin-Action-API)
- [User Action API](../User-Action-API)
- [Item Action API](../Item-Action-API)