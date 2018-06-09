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
                "expAt": 1531125795000  过期时间戳
            },
        ]
    }
}
```