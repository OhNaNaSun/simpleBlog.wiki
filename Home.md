
[n-blog教程](https://github.com/nswbmw/N-blog/wiki/%E7%AC%AC1%E7%AB%A0--%E4%B8%80%E4%B8%AA%E7%AE%80%E5%8D%95%E7%9A%84%E5%8D%9A%E5%AE%A2)
# 使用的node的核心模块
## Path
>本模块包含一套用于处理和转换文件路径的工具集。几乎所有的方法只做字符串变换， 不会调用文件系统检查路径是否有效。

## path.join([path1], [path2], [...])
连接所有参数, 并且规范化得到的路径.
```javascript
app.set('views', path.join(__dirname, 'views'));
```

## http
>要使用HTTP服务器或客户端功能

### http.createServer([requestListener])
返回一个新的web服务器对象
参数 requestListener 是一个函数,它将会自动加入到 'request' 事件的监听队列.

```javascript
var server = http.createServer(app);
server.listen(port);
server.on('error', onError);
server.on('listening', onListening);
var addr = server.address();
```
# Express

>Express 是一个自身功能极简，完全是由路由和中间件构成一个的 web 开发框架：从本质上来说，一个 Express 应用就是在调用各种中间件。
中间件（Middleware） 是一个函数，它可以访问请求对象（request object (req)）, 响应对象（response object (res)）, 和 web 应用中处于请求-响应循环流程中的中间件，一般被命名为 next 的变量。

查看相应的wiki

# 使用的数据库MongoDB
MongoDB 是一个基于分布式文件存储的 NoSQL（非关系型数据库）的一种，由 C++ 语言编写，旨在为 WEB 应用提供可扩展的高性能数据存储解决方案。MongoDB 支持的数据结构非常松散，**是类似 json 的 bjson 格式**，因此可以存储比较复杂的数据类型。MongoDB 最大的特点是他支持的查询语言非常强大，其语法有点类似于面向对象的查询语言，几乎可以实现类似关系数据库单表查询的绝大部分功能，而且还支持对数据建立索引。

MongoDB 没有关系型数据库中行和表的概念，不过有类似的文档和集合的概念。文档是 MongoDB 最基本的单位，每个文档都会以唯一的 _id 标识，文档的属性为 key/value 的键值对形式，文档内可以嵌套另一个文档，因此可以存储比较复杂的数据类型。集合是许多文档的总和，一个数据库可以有多个集合，一个集合可以有多个文档。
数据库 -> collection -> document -> 字段

项目db结构：
db： blog
collections： sessions，user， posts
posts：
```javascript
{ 
"_id" ： ObjectId("5810bd8a5be3f8224df1f0e9"),
 "name" : "darr2", 
"title" : "今天是个好日子",
 "post" : "好好👌", 
"time" : { "date" : ISODate("2016-10-26T14:28:26.743Z"), "year" : 2016, "month" : , "day" : "2016-10-26", "minute" : "2016-10-26 22:28" }
 }
```
sessions：
```javascript
{
 "_id" : "qioyzn3rJ2OtBUxVTmz7hdh6gxOGH9NG",
 "session" : "{\"cookie\":{\"originalMaxAge\":2592000000,\"expires\":\"2016-11-23T06:53:34.074Z\",\"httpOnly\":true,\"path\":\"/\"},\"flash\":{}}",
 "expires" : ISODate("2016-11-23T06:53:34.074Z") 
}
```
查看相应wiki

# 使用的几个重要的组件
## 会话支持, 实现注册和登录
用户登陆,发送请求，取数据库数据，验证，登陆成功。用户信息存储在 req.session 中。用户再发送请求，每个请求都会携带这个cookie。即req.session。
通过把 req.session.user 赋值 null 丢掉 session 中用户的信息，实现用户的退出。
我们可以把用户登录状态的检查放到路由中间件中，在每个路径前增加路由中间件，即可实现页面权限控制。
`express-session`
`connect-mongo`

## 实现页面通知
`connect-flash`
flash 是一个在 session 中用于存储信息的特定区域。信息写入 flash ，下一次显示完毕后即被清除。典型的应用是结合重定向的功能，确保信息是提供给下一个被渲染的页面。
## 密码加密
crypto 是 Node.js 的一个核心模块，我们用它生成散列值来加密密码。加密之后存储到数据库中。




