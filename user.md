# user

* 注册(新增用户)

__参数__

Name | Type | Description
------ | ----- | ------------
nick | String | 用户昵称(帐号)可以等同于username
pwd | String | 密码
email | String | 邮箱地址

请求示例
```
POST /users
```

__返回数据__
```json
{
    "code": 0,
    "msg": "注册成功",
    "data": {
        "userId": "4028e3816386ddd5016386de3b720000",
        "email": "example555@email.com",
        "pwd": "不让看",
        "phone": "",
        "nick": "echisan555",
        "age": 0,
        "sex": "不明",
        "face": "",
        "role": "ROLE_USER",
        "emailVerified": 0,
        "phoneVerified": 0,
        "createTime": 1526976101210,
        "modifyTime": 1526976101210,
        "isLock": 0,
        "lockTime": 0
    }
}
```

__失败返回数据__
```json
{
    "code": 1001,
    "msg": "该邮箱地址已被使用",
    "data": []
}
```
```json
{
    "code": 1001,
    "msg": "该用户已存在",
    "data": []
}
```

* 获取users列表(**仅允许管理员**)
`GET /users`
`GET /users?page=0&size=10` (**推荐**)

__参数__

Name | Type | Description
------ | ----- | ------------
page| Integer| 需要请求的页码，从0开始
size | Integer | 每一页的大小

__返回数据__
```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "content": [
            {
                "userId": "4028e3816386dd04016386dd3fe90000",
                "email": "example2333333rr3@email.com",
                "pwd": "$2a$10$0.qX3pHnJJpfUpx/cpRyMuzd8z1mKGogcMKtJyr.lAg0CAF/dL5YW",
                "phone": "",
                "nick": "echisanrrr2333222",
                "age": 0,
                "sex": "不明",
                "face": "",
                "role": "ROLE_USER",
                "emailVerified": 0,
                "phoneVerified": 0,
                "createTime": 1526976037000,
                "modifyTime": 1526976037000,
                "isLock": 0,
                "lockTime": 0
            },
            {
                "userId": "4028e3816386ddd5016386de3b720000",
                "email": "example555@email.com",
                "pwd": "$2a$10$AF3riQ2NubmlQ1D2lMRZa.L67yTitqZ6o1qCuiW2xpZ6p21MRi.xC",
                "phone": "",
                "nick": "echisan555",
                "age": 0,
                "sex": "不明",
                "face": "",
                "role": "ROLE_USER",
                "emailVerified": 0,
                "phoneVerified": 0,
                "createTime": 1526976101000,
                "modifyTime": 1526976101000,
                "isLock": 0,
                "lockTime": 0
            }
        ],
        "pageable": {
            "sort": {
                "sorted": true,
                "unsorted": false
            },
            "offset": 0,
            "pageSize": 2,
            "pageNumber": 0,
            "paged": true,
            "unpaged": false
        },
        "totalElements": 8,
        "totalPages": 4,
        "last": false,
        "number": 0,
        "size": 2,
        "sort": {
            "sorted": true,
            "unsorted": false
        },
        "numberOfElements": 2,
        "first": true
    }
}
```

* 获取指定id的用户
`GET /users/{userId}`

```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "userId": "4028e3816386ea9b016386f5ab850005",
        "email": "dick1@qq.com",
        "pwd": "$2a$10$CCbjMmQVHLQaXvAn2URdj.LdbdigfrE2B9kfmjMeO51j.gKiKsf.m",
        "phone": "",
        "nick": "dick1",
        "age": 0,
        "sex": "不明",
        "face": "",
        "role": "ROLE_USER",
        "emailVerified": 0,
        "phoneVerified": 0,
        "createTime": 1526977637000,
        "modifyTime": 1526977637000,
        "isLock": 0,
        "lockTime": 0
    }
}
```

__失败返回数据__

```
{
    "code": 5001,
    "msg": "数据未找到",
    "data": []
}
```

* 更新指定id用户
`PUT /users/{userId}`

__成功返回数据__

```json
{
    "code": 0,
    "msg": "修改成功",
    "data": {
        "userId": "4028e3816386ea9b0163870c95460007",
        "email": "gaygui@gay.com",
        "pwd": "_(:3」∠)_",
        "phone": "1234567890",
        "nick": "gaygui2",
        "age": 0,
        "sex": "不明",
        "face": "",
        "role": "ROLE_USER",
        "emailVerified": 0,
        "phoneVerified": 0,
        "createTime": 1526980201000,
        "modifyTime": 1526982335337,
        "isLock": 0,
        "lockTime": 0
    }
}
```
__失败返回数据__

```json
{
    "code": 6001,
    "msg": "无访问权限",
    "data": []
}
```

```json
{
    "code": 1001,
    "msg": "该昵称已被使用",
    "data": []
}
```


* 删除指定id登陆记录

`DELETE /users/{userId}`

__参数__

__返回数据__

```json
{
    "code": 0,
    "msg": "OK",
    "data": []
}
```

__失败返回数据__

```json
{
    "code": 6001,
    "msg": "无访问权限",
    "data": []
}
```

## 修改邮箱地址

> **`/users/{uid}/email`**

__参数__

Name | Type | Description
------ | ----- | ------------
uid | Long | user id
email | String | 新的邮箱地址
rcode | String | 验证码

__请求实例__
**url:** `/user/1/email`

**body:**<br>
```json
{
  "email":"a@q.c",
  "rcode":"111"
}
```

> (1) [获取验证码](https://github.com/DMCollection/danmakuji-api/wiki/auth#%E8%8E%B7%E5%8F%96%E6%9B%B4%E6%8D%A2%E9%82%AE%E7%AE%B1%E6%97%B6%E7%9A%84%E9%AA%8C%E8%AF%81%E7%A0%81)

![image](https://ws1.sinaimg.cn/large/7fa15162ly1fuakcm2bwtj208i0cwwep.jpg)


