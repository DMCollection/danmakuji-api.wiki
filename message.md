## 获取消息未读信息

**GET** `/{userId}/countInfo`

```json
{
    "code": 0,
    "msg": "OK",
    "data": {
        "total": 0,
        "system": 0,
        "at": 0,
        "like": 0,
        "reply": 0
    }
}
```

## 获取回复列表

**GET** `/messages/{user_id}/type/{type}?pn=1&ps=20`

参数 | 类型 | 说明
---- | ---- | ----
user_id | |
type| String | 消息的类型，目前有 `reply`（回复）,`like`（赞）,`system`（系统通知）,`at`（@）
pn | Integer | 页码，不填 默认为1
ps | Integer | 页大小，不填 默认为20

请求示例 ``

```
{
    "code": 0,
    "msg": "OK",
    "data": {
        "pageInfo": {
            "totalSize": 8,
            "pageSize": 20,
            "pageNumber": 1
        },
        "messages": [
            {
                "id": "4028ef81644067cd0164417e30c7000c", // 消息id
                "type": "REPLY", # 类型
                "is_read": 0, # 该消息是否已读
                "u_id": "4028e381638d71d1016392b283ac0000", // 用户id
                "create_time": 1530028800000,
                "modify_time": 1530028800000,
                "ep_id": 15, // 评论所处某一集下的id
                "content": "男子高中生的日常 12", // 多功能字段，在这里的作用是记录回复所在的地方
                "msg":"123", // 回复的内容
                "reply_id": "4028ef81644067cd0164417e30bf000b", // 该回复的id
                "publisher": { // 发送回复的用户
                    "uid": "4028e3816386ea9b016386f4f5d80002", 
                    "nick": "echisan",
                    "face": "//wx4.sinaimg.cn/large/aefebcf8gy1fspvfrxz6hj208c08cjrr.jpg",
                    "sex": "不明"
                }
            }
        ]
    }
}
```