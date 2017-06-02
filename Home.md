## 项目概览
该项目后端使用了Node.js和Mongodb, 前端使用了bootstrap和Vue。

## 工作原理

向bilibili的以下接口发送请求以修改弹幕屏蔽列表：
* https://api.bilibili.com/x/dm/filter/user?jsonp=jsonp 获取用户当前屏蔽词
* https://api.bilibili.com/x/dm/filter/user/add 添加屏蔽词
   * type:0/1/2 普通/正则/用户
   * filter:值
   * jsonp:"jsonp"
   * csrf:""

## 数据储存
bilibili的cookie只储存在浏览器本地，不在服务器保存。

服务器对于每个用户都会在users里储存一条数据{"uid":Int, "token":String}。其中，token是在每一次用户登录时随机生成的，范围从0~100000000000的随机数。token会通过cookie返回给用户。
