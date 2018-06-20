# githook自动部署的原理
概念：
１．git裸仓　(数据存放仓库)
git init 创建的是本地仓(客户端)。
git init -bare　 创建的是裸仓(服务端)。　裸仓的命名是因为没有工作区。
裸仓为一个以xxx.git 为后缀的目录。 clone git项目的地址　最后也是指向一个xxx.git 文件。可以理解，github的一个项目就是一个裸仓
相对与本地仓　裸仓是用于存放git项目的，　本地仓可以向裸仓push数据，而本地仓和本地仓之间并不能push数据。
2.githook 就是git的事件钩子，具体的hook可以到官网了解一下
post-receive 是服务器hook 只有裸仓才有。当本地仓push 到裸仓 完成后触发
裸仓的hook目录在 xxx.git/hook/post-receive, 通过post-receive 来执行 自动部署的脚本

githook自动部署的原理
准备三个git仓库
A: 客户端的本地仓  开发用
B: 服务器中的裸仓  存放数据并触发 自动部署脚本
C: 服务器中的本地仓   用于部署
流程：
A:==[git push B ]==> B ==[ post-receive(){ git pull B } ]==> C
我个人项目的post-receive
```
# 这是一个文件类型声明
#!/bin/bash
unset GIT_DIR
# 进入到部署仓
cd C仓路径  
# 部署获取最新的文件
git pull [B仓的本地路径 | 设置好的 remote ]  
# 重启node 服务器
pm2 restart [你部署的node文件]
```
`chmod -x  xxx/post-receive`  //将post-receive设置为执行文件

unset GIT_DIR  清除GIT_DIR 变量的值。
> GIT_DIR 是 .git 目录的位置。 如果这个没有设置， Git 会按照目录树逐层向上查找 .git 目录，直到到达 ~ 或 /。  

由于脚本有由B仓触发，所以GIT_DIR是有路径的，B仓的路径
如果没有清除GIT_DIR 当你cd 到C 仓位置时，执行git会报错(尽管你已经初始化了C仓)，他不会查找C仓的.git目录
remote: fatal: not a git repository: '.'

### 80端口的权限问题
linux 1024以内的端口使用需要 root 权限，需要设置pm2的root 权限
whereis pm2   //查看pm2 的安装路径
chmod u+s pm2路径   //给pm2添加root权限。
如果只是使用sudo pm2 解决权限问题，会有产生一个问题:当post-receive触发　shell  的pm2 restart时pm2 就没有权限监听80端口

### pm2 是什么
pm2 是一个node程序管理应用，巴拉巴拉一大堆功能我也不太了解
在服务器用node 启动脚本时，当你关闭node窗口时 node进程就会关闭 所以需要通过pm2 来启动

当你跑通了自动部署之后，设置pm2的 开机启动
1.pm2 start app.js  //开启服务器
2.pm2 save    //保存快照
3.pm2 startup  // 开机自动重启