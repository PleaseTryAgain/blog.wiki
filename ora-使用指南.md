ora 是一个在终端显示输出中显示一些动态内容的优终端显示。改变了以往命令行页面简单枯燥的展示形象。
ora是一个npm包，它的api很少也很容易上手，很适合终端交互展示。

***

第一步 安装ora的npm包  
在文件夹目录下 执行如下命令  
`npm install ora`

***

第二步 就可以引用ora并调用api了。  
`const ora = reqiure('ora');`  
`const spinner = ora('first attemp!!!').start();`

这样你就可以看到一个界面友好的ora展示方式。

***

你如果想停止这个展示再加上一段代码  
> ```setTineout(() => {```  
>   ```spinner.stop();```  
> ```},3000)```  


https://github.com/sindresorhus/ora