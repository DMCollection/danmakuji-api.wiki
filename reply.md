## 评论

点赞，踩的功能还没啥头绪，目前已经实现了发布评论回复的基础功能，还有消息通知的基础功能，以及评论的分页。



这里解释一下以下可能会出现误解的地方。

`评论` 指的是评论，父级评论
`回复` 指的是在别人的评论里回复层主，或者回复某一层里面的某个人

## 发送评论

**请求地址**

`POST /replies`

**请求参数**

参数 | 类型 | 说明
----- | ----- | -----
uid | String | 需要把发布评论的用户的id传过来
ep_id | Integer |  该集数的id
content | String | 评论正文
r_page | Integer |  评论所在的页数，如果是评论可以不填，回复的话最好可以填上，当然不填也可以
is_parent | Integer |  否是父级评论，如果是则 1  ,不是则 0
p_uid | String | 如果是父级评论则不填，如果是回复，将被回复的对象的用户id传进来
p_rid |  String | 如果是父级评论则不填，如果是回复，将该父级评论的id传进来

**请求示例** 
**评论**
```json
{
	"uid":"4028e381638d71d1016392b283ac0000", 
	"ep_id":14,   
	"content":"评论正文 ",    
	"r_page":1, 
	"is_parent":1,    
	"p_uid":"",  
	"p_rid":""
}
```

**回复**
```json
{
	"uid":"4028e3816386ea9b016386f56cf50004",
	"ep_id":14,
	"content":"回复 ",
	"r_page":1,
	"is_parent":0,
	"p_uid":"4028e381638d71d1016392b283ac0000",
	"p_rid":"4028e38163a0726a0163a07741860000"
}
```

**响应格式**
```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "replyId": "4028e38163a090b80163a0b5cfb20000",
        "content": "回复 ",
        "rPage": 1,
        "createTime": 1527409659773,
        "modifyTime": 1527409659773,
        "userId": "4028e3816386ea9b016386f56cf50004",
        "rStatus": "NORMAL",
        "parentId": "4028e38163a0726a0163a07741860000",
        "isParent": 0,
        "rLike": 0,
        "rHate": 0,
        "epId": 14
    }
}
```

## 获取某一集的评论

**请求地址**

`GET /replies?epId={epId}&pn={pn}`

**请求参数**

参数 | 类型 | 说明
----- | ----- | -----
epid | Integer | 该集数的id
pn | Integer | 页数，不填时默认为1

**请求示例**

`/replies?epId=14`

```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "replies": [
            {
                "reply": {
                    "user": {
                        "uId": "4028e381638d71d1016392b283ac0000",
                        "nick": "admin",
                        "face": "",
                        "sex": "不明"
                    },
                    "reply": {
                        "replyId": "4028e38163a0726a0163a07741860000",
                        "content": "案件覅我就佛i为 ",
                        "rPage": 1,
                        "createTime": 1527405560000,
                        "modifyTime": 1527405560000,
                        "userId": "4028e381638d71d1016392b283ac0000",
                        "rStatus": "",
                        "parentId": "",
                        "isParent": 1,
                        "rLike": 0,
                        "rHate": 0,
                        "epId": 14
                    }
                },
                "replies": [  如果有回复 这里就会有数据，没有的话则[]
                    {
                        "user": {
                            "uId": "4028e3816386ea9b016386f56cf50004",
                            "nick": "dick",
                            "face": "",
                            "sex": "不明"
                        },
                        "reply": {
                            "replyId": "4028e38163a090b80163a0b5cfb20000",
                            "content": "回复 ",
                            "rPage": 1,
                            "createTime": 1527409660000,
                            "modifyTime": 1527409660000,
                            "userId": "4028e3816386ea9b016386f56cf50004",
                            "rStatus": "",
                            "parentId": "4028e38163a0726a0163a07741860000",
                            "isParent": 0,
                            "rLike": 0,
                            "rHate": 0,
                            "epId": 14
                        }
                    }
                ]
            }
        ],
        "page": {
            "totalSize": 2,
            "parentTotalSize": 1,
            "pageNumber": 1,
            "pageSize": 20
        }
    }
}
```

**分页信息**

参数 | 说明
---- | ----
totalSize | 该评论下的回复总数
pageSize | 每页父级评论的大小
pageNumber | 当前分页
parentTotalSize | 该评论下的父级评论总数，分页根据这个，总页数 = parentTotalSize / pageSize
