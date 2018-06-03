# episode

* 获取剧集信息

`GET /episodes`

__参数__

Name | Type | Description
------ | ----- | ------------
bangumiId | Integer | 番剧id
epIndex | Integer | 集数索引

请求示例
1)  `GET /episodes`

2)  `GET /episodes?bangumiId=1`

3)  `GET /episodes?bangumiId=1&epIndex=2`

__返回数据__
1. 
```
{
    "code": 0,
    "msg": "OK",
    "data": [
        {
            "danmakuId": "0755f91651554e338741f7cb75c05c65",
            "episodeId": 217,
            "bangumiName": "樱花庄的宠物女孩",
            "bangumiId": 176,
            "episodeIndex": 1,
            "replyable": 1
        },
        {
            "danmakuId": "37778c4482d94355be8aa8d9709b603a",
            "episodeId": 218,
            "bangumiName": "樱花庄的宠物女孩",
            "bangumiId": 176,
            "episodeIndex": 2,
            "replyable": 1
        },
        {
            "danmakuId": "8eaf7fd9cce541678139650c5bcce6cc",
            "episodeId": 219,
            "bangumiName": "长门有希酱的消失",
            "bangumiId": 177,
            "episodeIndex": 1,
            "replyable": 1
        },
        {
            "danmakuId": "710c3f5da3e4405cac41972a647c9182",
            "episodeId": 220,
            "bangumiName": "长门有希酱的消失",
            "bangumiId": 177,
            "episodeIndex": 2,
            "replyable": 1
        }
    ]
}
```
2.
```
{
    "code": 0,
    "msg": "OK",
    "data": [
        {
            "danmakuId": "8eaf7fd9cce541678139650c5bcce6cc",
            "episodeId": 219,
            "bangumiName": "长门有希酱的消失",
            "bangumiId": 177,
            "episodeIndex": 1,
            "replyable": 1
        },
        {
            "danmakuId": "710c3f5da3e4405cac41972a647c9182",
            "episodeId": 220,
            "bangumiName": "长门有希酱的消失",
            "bangumiId": 177,
            "episodeIndex": 2,
            "replyable": 1
        }
    ]
}
```
3. 
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "danmakuId": "8eaf7fd9cce541678139650c5bcce6cc",
        "episodeId": 219,
        "bangumiName": "长门有希酱的消失",
        "bangumiId": 177,
        "episodeIndex": 1,
        "replyable": 1
    }
}
```
__失败返回数据__
```
{
    "code": 5001,
    "msg": "数据未找到",
    "data": null
}
```

* 获取指定id剧集

`GET /episodes/{epId}`

__参数__

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "danmakuId": "0755f91651554e338741f7cb75c05c65",
        "episodeId": 217,
        "bangumiName": "樱花庄的宠物女孩",
        "bangumiId": 176,
        "episodeIndex": 1,
        "replyable": 1
    }
}
```

__失败返回数据__
```
{
    "code": 5001,
    "msg": "数据未找到",
    "data": null
}
```

* 新增剧集

`POST /episodes`

__参数__

Name | Type | Description
------ | ----- | ------------
bangumiId | Integer | 番剧id
epIndex | Integer | 集数索引
replyable | Boolean | 是否可回复

请求示例
```
POST /episodes
{
    "bangumiId": 177,
    "epIndex": 4,
    "replyable": 1
}
```
__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "danmakuId": "d17fc551e68e4d769829f81f3e4ad6da",
        "episodeId": 226,
        "bangumiName": "长门有希酱的消失",
        "bangumiId": 177,
        "episodeIndex": 4,
        "replyable": 1
    }
}
```

__失败返回数据__
```
{
    "code": 5002,
    "msg": "bangumiId不能为空",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "bangumiId不存在",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "插入数据不需要提供epId和danmakuId",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "epIndex不能为空",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "epIndex不能为负数",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "replyable的值只能为0和1",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "epIndex已存在",
    "data": []
}
```
OR
```
{
    "code": 5002,
    "msg": "episode添加失败",
    "data": null
}
```


* 修改剧集信息

`PUT /episodes/{epId}`

__参数__

Name | Type | Description
------ | ----- | ------------
bangumiId | Integer | 番剧id
epIndex | Integer | 集数索引
bangumiId | String | 弹幕uuid
replyable | Boolean | 是否可回复

请求示例
```
PUT /episodes/73
{
    "epIndex": 4,
    "bangumiId": 67,
    "replyable": 0
}
```

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "epId": 73,
        "epIndex": 4,
        "bangumiId": 67,
        "replyable": 0,
        "createTime": "2018-05-21T12:51:32.000+0000",
        "modifyTime": "2018-05-21T12:53:24.823+0000",
        "danmakuId": "92f98cac149e412699952d5ecd87e7ea"
    }
}
```

__失败返回数据__
```
{
    "code": 5001,
    "msg": "epId不存在",
    "data": null
}
```
OR
```
{
    "code": 5001,
    "msg": "bangumiId不存在",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "epIndex不能为负数",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "replyable的值只能为0和1",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "danmakuId非法",
    "data": null
}
```


* 删除指定id剧集

`DELETE /episodes/{epId]`

__参数__

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "epId": 73,
        "epIndex": 4,
        "bangumiId": 67,
        "replyable": 0,
        "createTime": "2018-05-21T12:51:32.000+0000",
        "modifyTime": "2018-05-21T12:53:25.000+0000",
        "danmakuId": "92f98cac149e412699952d5ecd87e7ea"
    }
}
```

__失败返回数据__
```
{
    "code": 5002,
    "msg": "删除episode失败",
    "data": null
}
```
