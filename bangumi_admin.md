# 番剧管理API

* __获取番剧信息__

`GET /admin/bangumis`

__参数__

Name | Type | Description | required
------ | ----- | ------------ | --------
bangumiName | String | 番剧名称 | false
pageNum | Integer | 页码 | false
pageSize | Integer | 页面大小 | false

请求示例
```
GET /bangumis
```

未提供参数，pageNum默认值为1，pageSize默认值为20

__返回数据__

```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "content": [
            {
                "bangumiId": 177,
                "bangumiName": "长门有希酱的消失",
                "episodeTotal": 4,
                "createTime": 1527243127000,
                "modifyTime": 1527243127000,
                "thumb": "https://img.moegirl.org/common/thumb/f/f3/Nagato_Yuki-chan_no_Shoshitsu.jpg/161px-Nagato_Yuki-chan_no_Shoshitsu.jpg"
            },
            {
                "bangumiId": 176,
                "bangumiName": "樱花庄的宠物女孩",
                "episodeTotal": 2,
                "createTime": 1527242989000,
                "modifyTime": 1527242989000,
                "thumb": "https://commons.moegirl.org/thumb.php?f=Sakurasou.no.Pet.na.Kanojo.full.1226602.jpg&width=220"
            },
            {
                "bangumiId": 178,
                "bangumiName": "Megalo Box",
                "episodeTotal": 3,
                "createTime": 1527245259000,
                "modifyTime": 1527245259000,
                "thumb": "https://static.mengniang.org/common/thumb/2/29/Megalo_Box_KV.jpg/174px-Megalo_Box_KV.jpg"
            },
            {
                "bangumiId": 179,
                "bangumiName": "test",
                "episodeTotal": 3,
                "createTime": 1529247424000,
                "modifyTime": 1529332735000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsfpla358jj20xc0xcn4j.jpg"
            },
            {
                "bangumiId": 181,
                "bangumiName": "t1",
                "episodeTotal": 1,
                "createTime": 1529254767000,
                "modifyTime": 1529332745000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsfplghg0xj20xc0xc7ad.jpg"
            },
            {
                "bangumiId": 185,
                "bangumiName": "t22",
                "episodeTotal": 1,
                "createTime": 1529295042000,
                "modifyTime": 1529332756000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsfplmrex1j209c08dwen.jpg"
            },
            {
                "bangumiId": 184,
                "bangumiName": "t11",
                "episodeTotal": 1,
                "createTime": 1529295036000,
                "modifyTime": 1529332769000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsfplunwzyj20co0ba0ta.jpg"
            },
            {
                "bangumiId": 187,
                "bangumiName": "a1",
                "episodeTotal": 1,
                "createTime": 1529295610000,
                "modifyTime": 1529332781000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsfpm3cnquj20ci0cf765.jpg"
            },
            {
                "bangumiId": 188,
                "bangumiName": "a2",
                "episodeTotal": 1,
                "createTime": 1529295615000,
                "modifyTime": 1529332795000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsfpmafxc7j205i0590sp.jpg"
            },
            {
                "bangumiId": 189,
                "bangumiName": "a3",
                "episodeTotal": 1,
                "createTime": 1529295619000,
                "modifyTime": 1529391363000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsghtycrb5j20ei0fsjss.jpg"
            },
            {
                "bangumiId": 190,
                "bangumiName": "a4",
                "episodeTotal": 1,
                "createTime": 1529295624000,
                "modifyTime": 1529405975000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsgovg546oj20ei0fswk9.jpg"
            },
            {
                "bangumiId": 191,
                "bangumiName": "a5",
                "episodeTotal": 1,
                "createTime": 1529295628000,
                "modifyTime": 1529406001000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsgovw400mj20cn0h1amc.jpg"
            },
            {
                "bangumiId": 192,
                "bangumiName": "a6",
                "episodeTotal": 1,
                "createTime": 1529295632000,
                "modifyTime": 1529590976000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsj5zm8rkvj20aq0aqq4j.jpg"
            },
            {
                "bangumiId": 193,
                "bangumiName": "a7",
                "episodeTotal": 1,
                "createTime": 1529295636000,
                "modifyTime": 1529591101000,
                "thumb": "//wx4.sinaimg.cn/mw690/aefebcf8gy1fsj61k3jvlj20xc0xc7ad.jpg"
            },
            {
                "bangumiId": 194,
                "bangumiName": "a8",
                "episodeTotal": 1,
                "createTime": 1529295643000,
                "modifyTime": 1529295643000,
                "thumb": ""
            },
            {
                "bangumiId": 195,
                "bangumiName": "a9",
                "episodeTotal": 1,
                "createTime": 1529295648000,
                "modifyTime": 1529295648000,
                "thumb": ""
            },
            {
                "bangumiId": 196,
                "bangumiName": "a10",
                "episodeTotal": 1,
                "createTime": 1529295653000,
                "modifyTime": 1529295653000,
                "thumb": ""
            },
            {
                "bangumiId": 197,
                "bangumiName": "a11",
                "episodeTotal": 1,
                "createTime": 1529295656000,
                "modifyTime": 1529295656000,
                "thumb": ""
            },
            {
                "bangumiId": 198,
                "bangumiName": "a12",
                "episodeTotal": 1,
                "createTime": 1529295660000,
                "modifyTime": 1529295660000,
                "thumb": ""
            },
            {
                "bangumiId": 199,
                "bangumiName": "a13",
                "episodeTotal": 1,
                "createTime": 1529295665000,
                "modifyTime": 1529295665000,
                "thumb": ""
            }
        ],
        "page": {
            "totalSize": 27,
            "pageSize": 20,
            "pageNumber": 1
        }
    }
}
```

请求示例
```
GET /bangumis?bangumiName=长
```
通过bangumiName模糊搜索番剧，未提供其它参数，pageNum默认为1，pageSize默认为20

__返回数据__

```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "content": [
            {
                "bangumiId": 177,
                "bangumiName": "长门有希酱的消失",
                "episodeTotal": 4,
                "createTime": 1527243127000,
                "modifyTime": 1527243127000,
                "thumb": "https://img.moegirl.org/common/thumb/f/f3/Nagato_Yuki-chan_no_Shoshitsu.jpg/161px-Nagato_Yuki-chan_no_Shoshitsu.jpg"
            }
        ],
        "page": {
            "totalSize": 1,
            "pageSize": 20,
            "pageNumber": 1
        }
    }
}
```

* __获取指定id的番剧信息__

`GET /admin/bangumis/{bangumiId}`

__参数__

请求示例
```
`GET /admin/bangumis/178`
```

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "bangumiId": 178,
        "bangumiName": "Megalo Box",
        "episodeTotal": 3,
        "createTime": 1527245259000,
        "modifyTime": 1527245259000,
        "thumb": "https://static.mengniang.org/common/thumb/2/29/Megalo_Box_KV.jpg/174px-Megalo_Box_KV.jpg"
    }
}
```

* __新增番剧信息__

`POST /admin/bangumis`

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

`PUT /admin/bangumis/{bangumiId}`

__参数__

Name | Type | Description
------ | ----- | ------------
bangumiName | String | 番剧名称
episodeTotal | Integer | 番剧总集数
thumb | String | 番剧缩略图

__请求示例__
```
PUT /admin/bangumis/70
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

`DELETE /admin/bangumis/{bangumiId}`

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

* __批量删除指定id的番剧信息__

`DELETE /admin/bangumis`

__参数__

Name | Type | Description | required
------ | ----- | ------------ | --------
bangumis | JSON | 番剧信息 | true

请求示例
`DELETE /admin/bangumis`
```
{"bangumis":[
{"bangumiId":207,"bangumiName":"a21","episodeTotal":1,"createTime":1529296179000,"modifyTime":1529296179000,"thumb":""},{"bangumiId":206,"bangumiName":"a20","episodeTotal":1,"createTime":1529295699000,"modifyTime":1529295699000,"thumb":""}
]
}
```
__返回数据__
```
{code: 0, msg: "批量删除成功",…}
```
