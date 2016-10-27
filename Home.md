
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




