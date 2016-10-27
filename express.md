# express中间件
[参考文档](http://www.expressjs.com.cn/guide/using-middleware.html)

## 使用中间件

Express 是一个自身功能极简，**完全是由路由和中间件构成一个的 web 开发框架**：从本质上来说，**一个 Express 应用就是在调用各种中间件**。

中间件（Middleware） 是一个函数，它可以访问请求对象（request object (req)）, 响应对象（response object (res)）, 和 web 应用中处于请求-响应循环流程中的中间件，一般被命名为 next 的变量。

## 中间件的功能包括：

1. 执行任何代码。
2. 修改请求和响应对象。
3. 终结请求-响应循环。
4. 调用堆栈中的下一个中间件。
如果当前中间件没有终结请求-响应循环，则必须调用 next() 方法将控制权交给下一个中间件，否则请求就会挂起。

## Express 应用可使用如下几种中间件：

1. 应用级中间件

   >应用级中间件绑定到 app 对象 使用 app.use() 和 app.METHOD()， 其中， METHOD 是需要处理的 HTTP 请求的方法，例如 GET, PUT, POST 等等，全部小写。
2. 路由级中间件

   >路由级中间件和应用级中间件一样，只是它绑定的对象为 express.Router()。
3. 错误处理中间件

   >错误处理中间件和其他中间件定义类似，只是要使用 4 个参数，而不是 3 个，其签名如下： (err, req, res, next)。
4. 内置中间件

   >从 4.x 版本开始，, Express 已经不再依赖 Connect 了。除了 express.static, Express 以前内置的中间件现在已经全部单独作为模块    安装使用了。请参考 中间件列表。
   ```
   express.static(root, [options])
   ```
   express.static 是 Express 唯一内置的中间件。它基于 serve-static，负责在 Express 应用中提托管静态资源。

5. 第三方中间件

   >安装所需功能的 node 模块，并在应用中加载，可以在应用级加载，也可以在路由级加载。
   下面的例子安装并加载了一个解析 cookie 的中间件： cookie-parser
   ```javascript
    $ npm install cookie-parser
    var express = require('express');
    var app = express();
    var cookieParser = require('cookie-parser');
    ```
    // 加载用于解析 cookie 的中间件
    `app.use(cookieParser());`


   >所有路由，添加session
   ```javascript
   var session = require('express-session');
   var MongoStore = require('connect-mongo')(session);
   app.use(session({                           //**所有路由，添加session**
    secret:'foo',
    store: new MongoStore(options)     //session储存在mongo中，通过实例化       一个connect-mongo进行连接。
   }));
   ```
作者：张伟
链接：https://zhuanlan.zhihu.com/p/21613281
来源：知乎
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。


使用可选则挂载路径，可在应用级别或路由级别装载中间件。另外，你还可以同时装在一系列中间件函数，从而在一个挂载点上创建一个子中间件栈。

# Express中常用的方法

## 1. express()
express.static 是 Express 内置的唯一一个中间件。是基于 serve-static 开发的，负责托管 Express 应用内的静态资源。
```javascript
app.use(express.static(path.join(__dirname, 'public')));
```
## 2. Application
以下的设置选项将为您展示如何改变Express的行为：

* env 运行时环境，默认为process.env.NODE_ENV（NODE_ENV环境变量）或者”development”;
* trust proxy 激活反向代理模式，默认为未激活；
* jsonp callback name JSON回调函数替换体，默认为空；
* case sensitive routing 用于激活路由大小写敏感，默认为未激活，”/Foo”和”/foo”是相同对待的；
* strict routing 激活严格路由模式，默认”/foo”和”/foo/”是相同对待的；
* view cache 激活模板引擎编译缓存，在生产模式默认是开启的；
* view engine 缺省状态下默认的模板引擎
* views 模板目录地址，默认为”process.cwd() + ‘/views’”

`app.set()` `app.get()`X2 `app.use()` `app.listen()`
```javascript
var express = require('express');
var app = express();
app.set('views', path.join(__dirname, 'views'));
if (app.get('env') === 'development');
app.get("/", function)
app.use('/', routes);
```
## 3. Request
`req.body` `req.query` `req.flash()`(使用中间件) `req.session`(使用中间件)
## 4. Response
`res.render()` `res.redirect()` `res.status()`
## 5. Router
`router.get()` `router.post()`
```javascript
var express = require('express');
var router = express.Router();
```