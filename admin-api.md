# Token管理

## 获取以登录的用户列表

**GET** `/admin/tokens?pn={pn}&ps={ps}`

参数 | 类型 | 说明
---- | ----| ----
pn | 页码 | 第几页（必要）
ps | 页大小 | 每一页获取多少数据（默认值为`20`）

返回结果

```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "page": {
            "totalSize": 17,
            "pageSize": 10,
            "pageNumber": 1
        },
        "tokensInfo": [
            {
                "uid": "4028e3816386ea9b016386f4f5d80002",
                "nick": "echisan",
                "issAt": 1528533795000, 签发时间戳
                "expAt": 1531125795000,  过期时间戳
                "token": "eyJ0eXAiOiJKV1QiLCJhbGc... ...rgLq73XRwKG-pnNC6QmEwI5dveoFqepCeAQn9w"
            },
        ]
    }
}
```

***


## 删除指定token 
**由于url有大小限制，token太长，只能以这样的方式进行删除了。**

**DELETE** `/admin/tokens`

参数 | 类型 | 说明
---- | ----| ----
token | String | 需要删除的token

请求示例
```json
{
	"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJI......Z3ugGsGg"
}
```

返回结果
```json
{
    "code": 0,
    "msg": "删除成功",
    "data": []
}
```
```json
{
    "code": 5001,
    "msg": "该token不存在，无法删除",
    "data": []
}
```
