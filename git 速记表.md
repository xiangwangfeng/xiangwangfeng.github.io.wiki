# git 速记表

## 配置

* `git config --global color.ui true`
* `git config --global push.default current`
* `git config --global core.editor vim`
* `git config --global user.name "Xiang Wangfeng"`
* `git config --global user.email xiangwangfeng@gmail.com`
* `git config --global diff.tool meld`

## 日志

优雅输出 `git log --oneline --graph` 

支持参数

* --author==“Alex Kras" – Only show commits made by a certain author
* --name-only – Only show names of files that changed
* --oneline – Show commit data compressed to one line
* --graph – Show dependency tree for all commits
* --reverse – Show commits in reverse order (Oldest commit first)
* --after – Show all commits that happened after certain date
* --before – Show all commits that happened before certain data

举例

`git log --author="Alex Kras" --after="1 week ago" --oneline`

## 分支

### 显示分支

`git branch -a` （包括远程）

### 合并分支到当前分支

`git merge branchname` 

### 删除分支

`git branch -D branchname` 或 `git branch -d branchname` 

`-d` 为软删除，如果当前分支没被合并，会给出提示


### 建立分支

`git push origin localbranchname:remotebranchname`
`git push origin branchname` (本地和远程分支名一致)

### 删除远程分支

`git push origin :remotebranchname`


### 列出远程信息

`git remote -v`


### 跟踪远程分支

`git checkout --track origin/remotebranchname`


### 为本地分支设置不同的远程分支

`git checkout -b localbranchname origin/remotebranchname`


