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

