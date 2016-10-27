# 一、[Session原理、安全以及最基本的Express和Redis实现](https://segmentfault.com/a/1190000002630691)
## cookie 和 session：
[alsotang的node教程:cookie 和 session](http://wiki.jikexueyuan.com/project/node-lessons/cookie-session.html)
>cookie 虽然很方便，但是使用 cookie 有一个很大的弊端，cookie 中的所有数据在客户端就可以被修改，数据非常容易被伪造，那么一些重要的数据就不能存放在 cookie 中了，而且如果 cookie 中数据字段太多会影响传输效率。为了解决这些问题，就产生了 session，session 中的数据是保留在服务器端的。
session 的运作通过一个 session_id 来进行。**session_id 通常是存放在客户端的 cookie 中,(这是一个httponly的cookie)**，比如在 express 中，默认是 connect.sid 这个字段，当请求到来时，服务端检查 cookie 中保存的 session_id 并通过这个 session_id 与服务器端的 session data 关联起来，进行数据的保存和修改。

## 几个问题
详细：[Node.js：cookie和session在Express中应用](http://kirochen.com/2015/07/09/about-cookie-session/)
[nodeJS：Express框架中session内存存储](https://segmentfault.com/a/1190000004224029)
session的认证机制必须依赖cookie，所以还应该同时安装一个cookie-parser，安装方法同上。然后再app.js中导入这两个中间件：
```javascript
var cookieParser = require('cookie-parser');
var session = require('express-session');
```
之后定义cookie解析器，注意，该定义必须写在路由分配之前：
```javascript
app.use(cookieParser());
app.use(session({
  secret: '12345',
  name: 'name',
  cookie: {maxAge: 60000},
  resave: false,
  saveUninitialized: true,
}));
```

## Session基础概念
Session管理是Web Application的基础也是一个老生常谈的话题。

HTTP协议在设计的时候是无状态的。这是一个很关键的概念，意味着服务器在处理请求的时候，并不关注这个请求是谁发来的。这对于以提供内容为核心的Web1.0，例如门户网站，非常适合。然而对于以应用服务为核心的Web 2.0而言，服务器端必须有能力从请求中提取出请求者的身份信息，以在请求者不用反复输入身份的情况下，提供连续的服务。

实现请求身份验证的方式很多，其中一种广泛接受的方式是使用服务器端产生的Session ID结合浏览器的Cookie实现对Session的管理，一般来说包括以下4个步骤：

* 服务器端的产生Session ID
* 服务器端和客户端存储Session ID
* 从HTTP Header中提取Session ID
* 根据Session ID从服务器端的Hash中获取请求者身份信息

## 使用Express和Redis对Session管理的实现

express-session
connect-redis：Redis是一个非常适合用于Session管理的数据库。

## Session的安全问题
>SessionId就如同请求者的身份证，一旦被攻击者恶意获得，攻击者便可以伪装成请求者对服务器发起请求，也就是我们经常听到的会话劫持(Session/Cookie Hijack)
关于会话劫持的原理推荐大家去看这篇文章
基于上述实现方法的Session管理，我认为基本上可以排除
* 暴力破解SessionId
* 恶意植入固定SessionId
两种可能，因为uid的库基本上可以保证SessionId的随机性；而传递SessionId则依赖HTTP请求头中的Cookie信息而非URL，同时在用户登录立刻更换SessionId。

>唯一的可能性来源于Session的监听，而对于这种攻击有效的两种防止办法是：
* Https:
很多网站仅仅在Login的阶段使用Https防止用户的用户名、密码信息被监听者获取，但是随后的SessionId同样有可能被监听者获取而伪造登录者的身份信息。因此更加推荐的方式是所有的信息传递全部使用Https实现，这样即使监听着截获了信息也无法破解其中的内容。关于如何使用NodeJS建立一个HTTPS的server可以参考《HTTPS的原理和NodeJS的实现》 这篇文章
* httpOnly:
Express在options中提供了httpOnly的属性，此属性默认值为true，这个属性保证了Cookie的信息不能够通过JavaScript脚本获取。

# 二、express-session&connect mongo用法
## 参考
[expressjs/session使用小记](http://hhxblog.leanote.com/post/expressjs-session%E4%BD%BF%E7%94%A8%E5%B0%8F%E8%AE%B0)

[express-session_github](https://github.com/expressjs/session)

[connect-mongo_github](https://github.com/jdesboeufs/connect-mongo)
## options

### secret

通过设置的 secret 字符串，来计算 hash 值并放在 cookie 中，使产生的 signedCookie 防篡改

### name/key

name/key是用来设置response响应回去的cookie名字的(and read from in the request)。如果你不写的话，默认的cookie名字就是connect.sid。
https://leanote.com/api/file/getImage?fileId=56c6d555ab64413b3700086b

### cookie

用于设置session ID cookie，默认参数{ path: '/', httpOnly: true, secure: false, maxAge: null }。 
一般设置cookie失效就行了cookie: { maxAge: 60000 }}

### store

设置一个session store实例，就是设置session的储存方式，默认存于内存之中

### resave

即使 session 没有被修改，也保存 session 值，默认为 true。
是指每次请求都重新设置session cookie，假设你的cookie是6000毫秒过期，每次请求都会再设置6000毫秒。
### saveUninitialized
 是指无论有没有session cookie，每次请求都设置个session cookie ，默认给个标示为 connect.sid。

## 完整示例
```javascript
var express = require('express');
var session = require('express-session');
//redis
var redisStore = require('connect-redis')(session);
var config = require('./config');
var app = express();
app.listen(config.port);
app.use(session({
  store: new redisStore(),
  secret: config.cookieSecret,
  cookie: {maxAge: 1000 * 60},
  key: config.cookieName
}));
app.get('/', function (req, res) {
  if (req.session.isVisit) {
    req.session.isVisit++;
    res.send('<p>访问量:' + req.session.isVisit + '</p>');
  } else {
    req.session.isVisit = 1;
    res.send('欢迎初次光临');
  }
});
```