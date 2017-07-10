Welcome to the blog wiki!<br/>
首先，检查是否安装node和mongo,使用命令行检查npm -v 和 mongo --version。<br/>
如果没有请下载，传送门：[Node.js下载地址](https://nodejs.org/en/) 和 [mongo下载地址](https://www.mongodb.com/download-center#community)

mongo需要在mongo的安装文件夹下的bin文件夹打开cmd或git bash执行：`mongo -version`才会出现对应的版本信息。否则会报错：`mongo command not found`<br/>
我的 **mongo版本**：v3.4.4 &nbsp;&nbsp;&nbsp;&nbsp; **npm版本**： v4.0.2


### 构建初始项目
创建项目目录：`mkdir todoListApi`, 进入文件夹 `cd todoListApi`。执行`npm init`创建一个package.json文件。
这个时候会要求填写项目 名称、版本、描述、作者等一些信息。完成之后就会发现 todoListApi文件夹下多了一个名为package.json的文件。用编辑器（我的是sublime）打开之后，可以看到刚才创建的一些信息。<br/>
### 安装所需依赖
在过程中需要安装express框架、nodemon、mongoose，只需要在todoListApi目录下执行`npm install --save-dev nodemon`、 `npm install express --save`和`npm install mongoose`<br/>
会发现多了node_modules文件夹，里面就是所有用到的依赖包
--save  指的是dependencies ，正式产品中用到的依赖
--save-dev  指的是devDependencies，生产中用到的依赖
### 敲代码
创建server.js文件，用作服务端入口文件。`touch server.js`<br/>
server.js 文件
```
var express = require("express"),//引入express框架
	app = express(),//实例化一个express
	port = process.env.Port || 3000, //定义端口
	mongoose = require('mongoose'), //引入mongoose
	Task = require('./api/models/todoListModel'),//定义model进行引入
	bodyParser = require('body-parser');//引入body-parser

mongoose.Promise = global.Promise;
mongoose.connect = require('mongodb');

app.use(bodyParser.urlencoded({extend: true}));
app.use(bodyParser.json());

app.use(function(req, res) {
  res.status(404).send({url: req.originalUrl + ' not found'})
});

var router = require('./api/routes/todoListRoutes');
router(app);

app.listen(port);
console.log('todo list RESTful API server started on:'+ port);
```

### model + controller + route</br>
model: 定义一个mongoose.Schema来定义数据库的字段骨架
route： 定义不同请求执行不同函数的逻辑路由
controller： 具体请求执行函数的具体内容

### 最后用postman调用接口，测试接口是否是好的

ok，到这里全部完成。源码就在本篇对应的code中

