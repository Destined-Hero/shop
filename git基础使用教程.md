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

## 三 分支管理

### 1 .分支相关指令

####<2>git branch 分支名                             ||创建分支

#### <3>git checkout 分支名                         ||切换分支

####<4>git checkout -b 分支名                   ||创建并切换分支

####<5>git branch -d 分支名                        ||删除分支

<!删除分支时一定要先退出该分支!>

#### <6>git merge 被合并的分支名               ||合并分支



### 2.线上分支基本步骤示例

##### 1. 创建并切换到 feature/login 分支.
git checkout -b feature/login

##### 2. 做一些修改（模拟添加登录页面）
echo "<form>登录</form>" > login.html
git add login.html
git commit -m "add login page"

##### 3. 推送本地分支到远程仓库origin（线上会创建 feature/login）
git push -u origin feature/login

##### 4. 切回 main 分支，准备合并
git checkout main

##### 5. 拉取最新的远程 main（确保是最新）
git pull origin main

##### 6. 合并 feature/login 到 main
git merge feature/login

##### 7. 推送到远程 main
git push origin main

##### 8. 删除本地 feature/login 分支（先切到 main 或别的分支）
git branch -d feature/login

##### 9. （可选）删除远程 feature/login 分支
git push origin --delete feature/login

## 四 忽略文件操作

<!在项目目录下有很多万年不变的文件目录,例如dss、 is、 images等,或者还有一些目录即便有改动,我们也不想让其提交到远程仓库的文档,此时我们可以使用“忽略文件”机制来实现需求。!>

<添加一个.gitignore文件，在该文件内声明忽略规则>

<windos系统不允许创建以.开头的文件，可以在命令行中输入touch .gitignore>

### 1 常见规则

#### <1>/mtk（文件夹名）/                                    ||过滤整个mtk文件夹

#### <2>*.zip（文件类型）                                     ||过滤所有的zip类型文件

#### <3>/mkt/do.c                                                         ||过滤具体的某个文件

#### <4>!index.php（文件名）                              ||忽略具体的某个文件

## 五 Git实用技巧

### 1 图形化管理工具

#### <1>Github for Desktop

#### <2>Source tree

#### <3>TortoiseGit

#### <4>Git GUI Here

 <自带但是全英文界面，功能也不如上面的

>

