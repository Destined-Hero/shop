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

####<4>