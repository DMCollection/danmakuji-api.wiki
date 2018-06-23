管理部分

具体由以下几部分组成
* [仪表盘](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E4%BB%AA%E8%A1%A8%E7%9B%98)
    * 当前在线人数
    * 注册用户总数
    * 今日新增用户
    * 

* 用户管理
    * [展示用户](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E5%B1%95%E7%A4%BA%E6%89%80%E6%9C%89%E7%94%A8%E6%88%B7%E6%A0%B9%E6%8D%AEcreate_time%E7%9A%84%E5%80%92%E5%8F%99%E8%BF%9B%E8%A1%8C%E6%8E%92%E5%BA%8F)
    * [查询用户](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E6%9F%A5%E8%AF%A2%E7%94%A8%E6%88%B7)
        * [删除用户](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E5%88%A0%E9%99%A4%E6%8C%87%E5%AE%9Aid%E7%9A%84%E7%94%A8%E6%88%B7)
        * [封禁/解禁](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E5%B0%81%E7%A6%81%E8%A7%A3%E5%B0%81%E7%94%A8%E6%88%B7)
        * [撤销（提升为）管理员](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E6%8F%90%E5%8D%87%E6%92%A4%E9%94%80%E4%B8%BA%E7%AE%A1%E7%90%86%E5%91%98%E7%B3%BB%E7%BB%9F%E7%AE%A1%E7%90%86%E5%91%98%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7)
        * [获取用户信息（单个）](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E8%8E%B7%E5%8F%96%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF%E5%8D%95%E4%B8%AA)
        * 修改用户信息 **PUT**`/admin/users`

* Token管理
    * ~~[获取token列表](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E8%8E%B7%E5%8F%96%E4%B8%80%E7%99%BB%E5%BD%95%E7%9A%84%E7%94%A8%E6%88%B7%E5%88%97%E8%A1%A8)~~
    * [删除指定token](https://github.com/DMCollection/danmakuji-api/wiki/admin-api#%E5%88%A0%E9%99%A4%E6%8C%87%E5%AE%9Atoken)
    * 移除内存中已经过期的token（目前可能会相当耗时，日后优化了存储token的数据结构再说好了）
    * 
* 番剧管理
    * [展示番剧信息](https://github.com/DMCollection/danmakuji-api/wiki/bangumi_admin)
    * 添加番剧信息
        * 批量（填写番剧信息直接添加所有分集的数据）
        * 单个（添加单个分集信息）
        * 
    * [分集管理](https://github.com/DMCollection/danmakuji-api/wiki/episode_admin)
        * 插入新一集
        * 删除某一集
        * 更新某一集信息
            * [视频（video）管理](https://github.com/DMCollection/danmakuji-api/wiki/video_admin)
            * [新增视频信息](https://github.com/DMCollection/danmakuji-api/wiki/video_admin)


* 公告
    * 发布公告
    * 公告列表
        * 修改公告
        * 删除公告
* 日志
    * 用户日志
       * 用户登录信息
    * 系统日志
    



