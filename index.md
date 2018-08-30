## 获取首页信息

> **说明！！必看！！** 为了减少发起的请求，将欢迎语跟推荐合并到一个请求上，ir是推荐列表，is是欢迎语

- **请求URL**
> `/index`

- **请求方式** 
>**GET**

- **请求参数**
> 

- **请求示例**
> `/index`

- **返回结果**
>

```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "ir": [
            {
                "id": 2,
                "title": "小美真好看～小美我老婆",
                "linkUrl": "/#/bangumi/22",
                "imageUrl": "https://i.imgur.com/nEAdTRs.jpg",
                "createTime": 1535560074000,
                "modifyTime": 1535560406000,
                "recommendStatus": "NORMAL",
                "publisherId": 6,
                "showIndex": true
            },
            {
                "id": 5,
                "title": "烂人的空间",
                "linkUrl": "/#/user/13",
                "imageUrl": "http://ws4.sinaimg.cn/large/7fa15162gy1fur1ezt0xfj21ri18gkjl.jpg",
                "createTime": 1535560221000,
                "modifyTime": 1535560221000,
                "recommendStatus": "NORMAL",
                "publisherId": 6,
                "showIndex": true
            },
            {
                "id": 4,
                "title": "ElderDriverBroken♂Man",
                "linkUrl": "/#/bangumi/2",
                "imageUrl": "https://i.imgur.com/VXuX60F.jpg",
                "createTime": 1535560153000,
                "modifyTime": 1535560153000,
                "recommendStatus": "NORMAL",
                "publisherId": 6,
                "showIndex": true
            },
            {
                "id": 3,
                "title": "蕉忍♂疾风传",
                "linkUrl": "/#/bangumi/35",
                "imageUrl": "http://ws1.sinaimg.cn/large/7fa15162ly1fupnfaxlejj20x90imtx2.jpg",
                "createTime": 1535560117000,
                "modifyTime": 1535560117000,
                "recommendStatus": "NORMAL",
                "publisherId": 6,
                "showIndex": true
            },
            {
                "id": 1,
                "title": "【兄贵漂♂移】 重出江湖",
                "linkUrl": "/#/bangumi/36",
                "imageUrl": "http://ws1.sinaimg.cn/large/7fa15162ly1fupp6q0y6fj20dc0a0mxg.jpg",
                "createTime": 1535559909000,
                "modifyTime": 1535559909000,
                "recommendStatus": "NORMAL",
                "publisherId": 6,
                "showIndex": true
            }
        ],
        "is": "要是中文可咋整"
    }
}
```
## 获取在观看视频的在线用户数量列表

> **说明！！必看！！** 为了减少发起的请求，将欢迎语跟推荐合并到一个请求上，ir是推荐列表，is是欢迎语

- **请求URL**
> `/index/ov`

- **请求方式** 
>**GET**

- **请求参数**
> `没有`

- **请求示例**
> `/index/ov`

- **返回结果**
> `返回的online_detail中的key是epid(某一集的id)，value是在线人数`

```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "online_detail": {
            "1": 1,
            "13": 1,
            "51": 1
        },
        "online_total": [
            3
        ]
    }
}
```

> **当没有人在观看时的响应**

```json
{
    "code": 5001,
    "msg": "暂时没有人在观看视频",
    "data": {
        "online_detail": [],
        "online_total": 0
    }
}
```