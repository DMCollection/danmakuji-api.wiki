## 提交番剧信息
- **请求URL**
> `/postBangumis/`

- **请求方式** 
>**POST**

- **请求参数**
> 
 | 请求参数      |     参数类型 | require |  参数说明   |
| :-------- | :--------| :------ | :------
| bangumiName | String |  true |  番剧名称
| episodeTotal | Integer | true | 番剧总集数
| hasZeroIndex | Integer| true | 是否有第0集,(0:无，1:有)
| thumb | String| false | 封面图

- **请求示例**
> `/postBangumis`

```json
{
	"bangumiName":"提交番剧",
	"episodeTotal":12,
	"hasZeroIndex":0,
	"thumb":""
}
```

- **返回结果**
```
{
    "code": 0,
    "msg": "感谢dalao的提交,后续结果请留意系统通知",
    "data": {
        "id": 1,
        "thumb": "",
        "bn": "提交番剧",
        "et": 12,
        "hzi": 0,
        "create_time": 1534255578791,
        "modify_time": 1534255578791,
        "pbs": "PENDING",
        "pbs_name": "待处理",
        "msg": "",
        "is_show": 1
    }
}
```

## 修改番剧信息（用于未被采纳的番剧信息
- **请求URL**
> `/postBangumis/`

- **请求方式** 
>**PUT**

- **请求参数**
> 
 | 请求参数      |     参数类型 | require |  参数说明   |
| :-------- | :--------| :------ | :------
| id | Long |  true |  番剧id
| bn | String |  true |  bangumiName 番剧名
| et | Integer | true | episodeTotal 番剧总集数
| hzi | Integer| true | hasZeroIndex 是否有第0集,(0:无，1:有)
| thumb | String| false | 封面图

- **请求示例**
> `/postBangumis`

```json
{
	"id":1,
	"bn":"提交番剧change",
	"et":13,
	"hzi":0,
	"thumb":""
}
```

- **返回结果**
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "id": 1,
        "thumb": "",
        "bn": "提交番剧change",
        "et": 13,
        "hzi": 0,
        "create_time": 1534255579000,
        "modify_time": 1534256193846,
        "pbs": "PENDING",
        "pbs_name": "待处理",
        "msg": "",
        "is_show": 1
    }
}
```

## 更换番剧封面（用于已被采纳的番剧信息，后续拥有修改封面的权限
- **请求URL**
> `/postBangumis/thumb`

- **请求方式** 
>**PUT**

- **请求参数**
> 
 | 请求参数      |     参数类型 | require |  参数说明   |
| :-------- | :--------| :------ | :------
| id | Long |  true |  番剧id
| thumb | String| false | 封面图

- **请求示例**
> `/postBangumis`

```json
{
	"id":1,
	"thumb":"123.jpg"
}
```

- **返回结果**
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "id": 1,
        "thumb": "123.jpg",
        "bn": "提交番剧change",
        "et": 13,
        "hzi": 0,
        "create_time": 1534255579000,
        "modify_time": 1534256327390,
        "pbs": "AUDITING",
        "pbs_name": "待审核",
        "msg": "",
        "is_show": 1
    }
}
```

## 删除提交的番剧信息
- **请求URL**
> `/postBangumis/{piId}`

- **请求方式** 
>**DELETE**

- **请求参数**
> 
 | 请求参数      |     参数类型 | require |  参数说明   |
| :-------- | :--------| :------ | :------
| pbId | Long |  true |  番剧id

- **请求示例**
> `/postBangumis/1`

- **返回结果**
```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "id": 1,
        "thumb": "123.jpg",
        "bn": "提交番剧change",
        "et": 13,
        "hzi": 0,
        "create_time": 1534255579000,
        "modify_time": 1534256600881,
        "pbs": "AUDITING",
        "pbs_name": "待审核",
        "msg": "",
        "is_show": 1
    }
}
```

## 获取个人提交的番剧信息列表
- **请求URL**
> `/postBangumis/`

- **请求方式** 
>**GET**

- **请求参数**
> 
 | 请求参数      |     参数类型 | require |  参数说明   |
| :-------- | :--------| :------ | :------
| pn | int |  false |  page nubmer
| ps | int | false | page size
| pbsc | int| false | 番剧状态,目前取值有5个（0:已取消 1：待处理 2：已采纳 3：待完善 4：未被采纳 5：待审核）没有取值时按照创建时间的倒序列出全部,默认是无取值的
| pc | int| false | 排序字段（0：创建时间(默认) 1：修改时间）
| dc | int | false | 排序 （0：正序 1：倒序(默认)）
| bn | string | false | 根据番剧名称进行搜索
