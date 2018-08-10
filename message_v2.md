## 发送评论
- **请求URL**
> `/v2/replies/`

- **请求方式** 
>**POST**

- **请求参数**
> 
 | 请求参数      |     参数类型 | require |  参数说明   |
| :-------- | :--------| :------ | :------
| oid | Long |  true |  objectId，假如是某一集番剧下的评论，这oid=episodeId
| type | Integer | true | 类型，如上面的如果是番剧下的评论type=1,公告下的评论,type=2
| content | String| true | 评论正文
| root | Integer| false | 父级评论的rpid，假如发送的是父级评论，则该参数不用填写，假如是子评论，则需要带上

- **请求示例** 发送子评论，假如是父级评论的则省略root字段
> `/v2/replies`

```json
{
    "oid":1,
    "type":1,
    "content":"yyy",
    "root":233
}
```
- **返回结果**
> 只会返回一个rpid ，具体是什么自己抓包吧，不写了