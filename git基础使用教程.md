# Github基础使用教程



### ！首次使用需要先进行全局配置！

#### git conflg --global user.name " your name"

#### git conflg --global user.name " your email"



##一 本地仓库操作

### 1.右键空白处 “Git Bash Here” 打开Git命令行窗口

### 2.创建仓库

####<1>mkdir 文件名            ||创建文件夹

####<2>cd 文件名                   ||进入文件 

####<3>git init                           ||让git管理当前文件

### 3.Git常用操作指令

#### <1>git status                          || 查看当前状态    

####<2.1>git add 文件名           ||添加单个文件到缓存区          

####<2.2>git add file1 file2 file3.......   ||多文件

####<2.3>git add .                          ||添加当前目录   

#### <3>git commit -m "注释内容"    ||提交至版本库

### 4.版本回退

####<1.1>git log                                         ||查看版本详细信息

#### <1.2>git log --pretty=oneline      ||简略直观（推荐）

#### <2>git reset --hard 版本号           ||回退操作

！查看指令只能查看当前之前，回退后无法查看当前之后！

#### <3>git reflog                                      ||查看历史

## 二 线上远程仓库

### 1.线上仓库创建

### 2.1基于http协议

####<1>cd file       ||选取一个文件夹作为本地仓库

####<2>git clone "仓库地址"           ||链接线上仓库

####<3>git push                                     ||提交到线上仓库

<!基本操作与前面相同，提交缓存，本地，再提交到线上!>

####<4>git pull                                      ||拉取线上仓库

<!多人项目工作前先pull，结束后push!>

### 2.2基于ssh协议

<基于ssh 协议与前面http相比,只是影响github对于用户的身份鉴权方式,对于git的具体操作（如提交本地、添加注释、提交远程等操作)没有任何影响。>

步骤： ①生成客户端公私玥文件 ②将公钥上传到 Github

 生成公私玥对指令: ssh-keygen -t rsa -C "注册邮箱" 

d_rsa.pub为公钥   id_rsa为私钥（用记事本打开）

![我勒个豆啊](img/one.png)

#### <1>git clone "ssh的地址"          ||同步线上