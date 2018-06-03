# videos

* 获取视频信息
`GET /videos`

__参数__

Name | Type | Description
------ | ----- | ------------
epId | Integer | 剧集id

请求示例
```
GET /videos
```
OR
```
GET /videos?epId=71
```
__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": [
        {
            "videoId": "4028198163835d010163835e7b420000",
            "vMd5": "newmd5",
            "fileSize": 1024,
            "createTime": "2018-05-21T15:43:17.000+0000",
            "modifyTime": "2018-05-21T15:43:17.000+0000",
            "epId": 71
        },
        {
            "videoId": "402819816362359601636235a5070000",
            "vMd5": "xxmd5",
            "fileSize": 40960,
            "createTime": "2018-05-15T05:11:13.000+0000",
            "modifyTime": "2018-05-21T15:44:35.000+0000",
            "epId": 72
        }
    ]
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

* 获取指定id视频
GET /videos/{videoId}

__参数__

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "videoId": "402819816362359601636235a5070000",
        "vMd5": "xxmd5",
        "fileSize": 40960,
        "createTime": "2018-05-15T05:11:13.000+0000",
        "modifyTime": "2018-05-21T15:44:35.000+0000",
        "epId": 72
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

* 通过fileSize和vMd5查找视频

`GET /videos/{fileSize}/{vMd5}`

Name | Type | Description
------ | ----- | ------------
fileSize | Long | 视频文件大小
vMD5 | String | 视频md5值

请求示例
`GET /videos/1024/newmd5`

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "danmakuId": "e477642bd1d14ced84d188b1035546a9",
        "episodeId": 71,
        "bangumiName": "dark",
        "bangumiId": 67,
        "episodeIndex": 2,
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

* 新增视频

`POST /videos`

Name | Type | Description
------ | ----- | ------------
vMd5 | String | 视频MD5
fileSize | Long | 视频文件大小
epId | Integer | 对应剧集id

请求示例
```
POST /videos
{
   "vMd5": "newmd555",
   "fileSize": 2048,
   "epId": 71
}
```

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "videoId": "4028198163836a320163836d34630000",
        "vMd5": "newmd555",
        "fileSize": 2048,
        "createTime": "2018-05-21T15:59:22.203+0000",
        "modifyTime": "2018-05-21T15:59:22.203+0000",
        "epId": 71
    }
}
```

__失败返回数据__
```
{
    "code": 5002,
    "msg": "epId不能为空",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "epId不存在",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "vMd5不能为空",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "文件大小不能为空",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "文件大小不能为负数",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "插入数据不需要提供videoId",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "插入video失败",
    "data": null
}
```

* 修改视频信息

`PUT /videos/{videoId]`

__参数__

Name | Type | Description
------ | ----- | ------------
vMd5 | String | 视频MD5
fileSize | Long | 视频文件大小
epId | Integer | 对应剧集id

请求示例
```
PUT /videos/4028198163836a320163836d34630000
{
   "vMd5": "editedmd5",
   "fileSize": 1,
   "epId":71
}
```

__返回数据__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "videoId": "4028198163836a320163836d34630000",
        "vMd5": "editedmd5",
        "fileSize": 1,
        "createTime": "2018-05-21T15:59:22.000+0000",
        "modifyTime": "2018-05-21T16:09:11.659+0000",
        "epId": 71
    }
}
```

__出错返回数据__
```
{
    "code": 5001,
    "msg": "videoId不存在",
    "data": null
}
```
OR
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
    "code": 5002,
    "msg": "vMd5不能为空",
    "data": null
}
```
OR
```
{
    "code": 5002,
    "msg": "fileSize不能为负数",
    "data": null
}
```

* 删除指定id视频

`DELETE /videos/{videoId}`

__参数__

__返回值__
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "videoId": "4028198163836a320163836d34630000",
        "vMd5": "editedmd5",
        "fileSize": 1,
        "createTime": "2018-05-21T15:59:22.000+0000",
        "modifyTime": "2018-05-21T16:09:12.000+0000",
        "epId": 71
    }
}
```

__失败返回数据__
```
{
    "code": 5002,
    "msg": "video删除失败",
    "data": null
}
```
