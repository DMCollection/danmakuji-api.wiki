# bangumis
* __获取番剧信息__

`GET /bangumis`

__参数__

Name | Type | Description | required
------ | ----- | ------------ | --------
bangumiName | String | 番剧名称 | false

请求示例
```
GET /bangumis
```
上面的请求返回所有数据
下面的请求根据bangumiName模糊匹配
```
GET /bangumis?bangumiName=番
```

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": [
        {
            "bangumiId": 74,
            "bangumiName": "xin新番1",
            "episodeTotal": 12,
            "createTime": 1527082627000,
            "modifyTime": 1527082627000,
            "thumb": "/static/test.png"
        },
        {
            "bangumiId": 69,
            "bangumiName": "新番1",
            "episodeTotal": 25,
            "createTime": 1526885535000,
            "modifyTime": 1526885535000,
            "thumb": "/static/picccc.png"
        },
        {
            "bangumiId": 60,
            "bangumiName": "番剧test",
            "episodeTotal": 12,
            "createTime": 1526373988000,
            "modifyTime": 1526373988000,
            "thumb": "static/face.png"
        },
        {
            "bangumiId": 75,
            "bangumiName": "新xin新番大幅度1",
            "episodeTotal": 12,
            "createTime": 1527082643000,
            "modifyTime": 1527082643000,
            "thumb": "/static/test.png"
        },
        {
            "bangumiId": 77,
            "bangumiName": "新番是扣流量",
            "episodeTotal": 12,
            "createTime": 1527082669000,
            "modifyTime": 1527082669000,
            "thumb": "/static/test.png"
        }
    ]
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

* __获取指定id的番剧信息__

`GET /bangumis/{bangumiId}`

__参数__

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "bangumiId": 69,
        "bangumiName": "新番1",
        "episodeTotal": 25,
        "createTime": "2018-05-21T06:52:15.000+0000",
        "modifyTime": "2018-05-21T06:52:15.000+0000",
        "thumb": "/static/picccc.png"
    }
}
```

* __新增番剧信息__

`POST /bangumis`

__参数__

Name | Type | Description
------ | ----- | ------------
bangumiName | String | 番剧名称
episodeTotal | Integer | 番剧总集数
thumb | String | 番剧缩略图

请求示例：
```
POST /bangumis
{
	"bangumiName":"新番2",
	"episodeTotal":"12",
	"thumb":"/static/x.pic"
}
```

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "bangumiId": 70,
        "bangumiName": "新番2",
        "episodeTotal": 12,
        "createTime": "2018-05-21T07:31:23.533+0000",
        "modifyTime": "2018-05-21T07:31:23.533+0000",
        "thumb": "/static/x.pic"
    }
}
```

__失败返回数据__
```
{
    "code": 5002,
    "msg": "BangumiName 不能为空",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "集数不能为负数",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "非法参数(插入数据不需要提供id)",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "添加番剧信息失败",
    "data": null
}
```

* __修改指定id的番剧信息__

`PUT /bangumis/{bangumiId}`

__参数__

Name | Type | Description
------ | ----- | ------------
bangumiName | String | 番剧名称
episodeTotal | Integer | 番剧总集数
thumb | String | 番剧缩略图

__请求示例__
```
PUT /bangumis/70
{
	"bangumiName":"Darker",
	"episodeTotal":"200",
	"thumb":"/static/darker.pic"
}
```
__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "bangumiId": 70,
        "bangumiName": "Darker",
        "episodeTotal": 200,
        "createTime": "2018-05-21T07:37:40.000+0000",
        "modifyTime": "2018-05-21T07:49:51.228+0000",
        "thumb": "/static/darker.pic"
    }
}
```
__失败返回数据__
```
{
    "code": 5002,
    "msg": "BangumiName不能为空",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "番剧集数不能为空或负数",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "BangumiId不存在",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "bangumi已存在",
    "data": []
}
```
OR
```
{
    "code": 5002,
    "msg": "更新番剧信息失败",
    "data": null
}
```

* __删除指定id的番剧信息__

`DELETE /bangumis/{bangumiId}`

__参数__

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "bangumiId": 70,
        "bangumiName": "Darker",
        "episodeTotal": 200,
        "createTime": "2018-05-21T07:37:40.000+0000",
        "modifyTime": "2018-05-21T07:49:51.000+0000",
        "thumb": "/static/darker.pic"
    }
}
```

__失败返回数据__

```
{
    "code": 1001,
    "msg": "删除番剧失败",
    "data": null
}
```