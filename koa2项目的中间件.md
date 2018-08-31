## 中间件
### 1.koa-router
```javascript
路由模块
```
### 2.koa-bodyparser
```javascript
koa-bodyparser用来解析body的中间件
```
### 3.koa-logger
```javascript
koa-logger是koa的日志模块，在安装、挂载之后
```
### 4.koa-json
```javascript
用来美观的输出JSON response
```
### 5.kcors
```javascript
用来处理跨域的中间件
```
### 6.koa-jwt
```javascript
JSON-WEB-TOKEN的中间件
```
### 7.koa-compress
```javascript
用来为服务端的静态文件开启压缩
```
### 8.koa-static
```javascript
用来实现访问静态资源，当我们使用webpack进行生产模式的打包之后，都放到了dist目录下
```
### 9.koa-views
```javascript
koa-views对需要进行视图模板渲染的应用是个不可缺少的中间件，支持ejs, nunjucks等众多模板引擎。
```
### 10.koa-session
```javascript
HTTP是无状态协议，为了保持用户状态，我们一般使用Session会话，koa-session提供了这样的功能，既支持将会话信息存储在本地Cookie，也支持存储在如Redis, MongoDB这样的外部存储设备。
```
### 11.koa-helmet
```javascript
网络安全得到越来越多的重视，helmet 通过增加如Strict-Transport-Security, X-Frame-Options, X-Frame-Options等HTTP头提高Express应用程序的安全性，koa-helmet为koa程序提供了类似的功能
```