# git 速记表

## 初始化

`git init` 或 `git clone url`

## 配置

* `git config --global color.ui true`
* `git config --global push.default current`
* `git config --global core.editor vim`
* `git config --global user.name "Xiang Wangfeng"`
* `git config --global user.email xiangwangfeng@gmail.com`
* `git config --global diff.tool meld`

## 本地分支

### 查看本地分支

`git branch`

### 切换到本地分支

`git checkout branchname`  

### 将分支合并到当前分支

`git merge branchname`

### 删除分支

`git branch -D branchname` 或 `git branch -d branchname`

使用 `-d` 时如果当前分支没有被合并，将给出提示
