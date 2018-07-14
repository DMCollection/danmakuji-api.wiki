## 获取用户提交的番剧信息
- **请求URL**
> `/admin/postBangumis`

- **请求方式** 
>**GET**

- **请求参数**
>
 | 请求参数      |     参数类型 | require |  参数说明   |
| :-------- | :--------| :------ | :------
| pn | Integer |  false |  page number
| ps|   Integer|  false | page size
| pbs | String | false | 全称(postBangumiStatus) | 取值为该提交的状态 例如:pending
| s | String | false | 全称(status) | 取值为该数据的状态，默认为(normal)
| bt | Long | false | 全称(beginTime) 用于查找某个时间区间的数据，开始时间
| et | Login | false | 全称(endTime) 同上 ，结束时间

- **返回参数**

> 
| 返回参数      |     参数类型 |   参数说明   |
| :-------- | :--------| :------ |
| bn|   String |  bangumiName|
| et|   Integer |  episodeTotal|
| hzi|   Integer|  hasZeroIndex|
| pbs | String | postBangumiStatus |
| pbs_name | String | postBangumiStatusName|
| manager_user | UserInfo | 负责审核该提交的管理员信息，加入未审核则为null

- **返回示例**
>    
```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "postBangumi": [
            {
                "id": 2,
                "thumb": "",
                "bn": "缘之空",
                "et": 6,
                "hzi": 0,
                "create_time": 1531403569000,
                "modify_time": 1531403569000,
                "status": "NORMAL",
                "pbs": "PENDING",
                "pbs_name": "待处理",
                "msg": "",
                "is_show": 1,
                "post_user": {
                    "uid": "4028e3816386ea9b016386f4f5d80002",
                    "nick": "echisan",
                    "face": "//wx4.sinaimg.cn/large/aefebcf8gy1ft5rlmmjq1j208c08cjrr.jpg",
                    "sex": "不明"
                },
                "manager_user": {
                    "uid": "4028e3816386ea9b016386f4f5d80002",
                    "nick": "echisan",
                    "face": "//wx4.sinaimg.cn/large/aefebcf8gy1ft5rlmmjq1j208c08cjrr.jpg",
                    "sex": "不明"
                }
            },
            {
                "id": 3,
                "thumb": "",
                "bn": "进击的巨人第二季",
                "et": 12,
                "hzi": 0,
                "create_time": 1531409804000,
                "modify_time": 1531409804000,
                "status": "NORMAL",
                "pbs": "PENDING",
                "pbs_name": "待处理",
                "msg": "",
                "is_show": 1,
                "post_user": {
                    "uid": "4028e3816386ea9b016386f4f5d80002",
                    "nick": "echisan",
                    "face": "//wx4.sinaimg.cn/large/aefebcf8gy1ft5rlmmjq1j208c08cjrr.jpg",
                    "sex": "不明"
                },
                "manager_user": null
            }
        ],
        "page": {
            "totalSize": 2,
            "pageSize": 20,
            "pageNumber": 1
        }
    }
}
```

## 处理用户提交的番剧信息
- **请求URL**
> `/admin/postBangumis/{pbId}`

- **请求方式** 
>**PUT**

- **请求参数**
>
 | 请求参数      |     参数类型 | require |  参数说明   |
| :-------- | :--------| :------ | :------
| pbId | Long | true | postBangumi的id
| type | String|  true |  处理类型 (1:已采纳，2:待完善，3: 不采纳)
| msg |   String |  false | 修改建议，当type!=1时，需要本参数

- **请求示例** `/admin/postBangumis/2`
>
```json
{
	"type":"1"
}
```

- **返回示例**
>
```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "id": 2,
        "bangumiName": "缘之空",
        "episodeTotal": 6,
        "thumb": "",
        "hasZeroIndex": 0,
        "createTime": 1531403569000,
        "modifyTime": 1531403569000,
        "status": "NORMAL",
        "postBangumiStatus": "SUCCESS",
        "message": "",
        "userId": "4028e3816386ea9b016386f4f5d80002",
        "managerUserId": "4028e3816386ea9b016386f4f5d80002",
        "isShow": 1
    }
}
```

- **请求示例2** `/admin/postBangumis/11`

```json
{
	"type":"2",
	"msg":"我觉得幼女不行，建议换成御姐"
}
```

- **返回示例2**
```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "id": 11,
        "bangumiName": "很多幼女战记",
        "episodeTotal": 22,
        "thumb": "",
        "hasZeroIndex": 0,
        "createTime": 1531498121000,
        "modifyTime": 1531498121000,
        "status": "NORMAL",
        "postBangumiStatus": "NEED_PERFECT",
        "message": "我觉得幼女不行，建议换成御姐",
        "userId": "4028e3816386ea9b016386f4f5d80002",
        "managerUserId": "4028e3816386ea9b016386f4f5d80002",
        "isShow": 1
    }
}
```

