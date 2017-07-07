Welcome to the blog wiki!<br/>
首先，检查是否安装node和mongo,使用命令行检查npm -v 和 mongo --version。<br/>
如果没有请下载，传送门：[Node.js下载地址](https://nodejs.org/en/) 和 [mongo下载地址](https://www.mongodb.com/download-center#community)

mongo需要在mongo的安装文件夹下的bin文件夹打开cmd或git bash执行：`mongo -version`才会出现对应的版本信息。否则会报错：`mongo command not found`<br/>
我的 **mongo版本**：v3.4.4 &nbsp;&nbsp;&nbsp;&nbsp; **npm版本**： v4.0.2


### 构建初始项目
创建项目目录：`mkdir todoListApi`, 进入文件夹 `cd todoListApi`。执行`npm init`创建一个package.json文件。
这个时候会要求填写项目 名称、版本、描述、作者等一些信息。完成之后就会发现 todoListApi文件夹下多了一个名为package.json的文件。用编辑器（我的是sublime）打开之后，可以看到刚才创建的一些信息。




