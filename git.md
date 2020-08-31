# Git 常用命令

## 配置工具 Configure tooling

### 查看配置

```shell
git config --list
```

### 全局配置 Global config

单用户时，为所有仓库配置全局信息：

(1) Sets the name you want attached to your commit transactions(操作)

```shell
git config --global user.name "[name]"
git config --global user.email "[email address]"
```

(2) Enables helpful colorization of command line output(彩色命令行输出)

```shell
git config --global color.ui auto
```

(3) 删除全局配置

```shell
git config --global --unset user.name
```

(4) 编辑全局配置文件

```shell
git config --global --edit
```

### 局部配置 Local config

当在同一台电脑上有多个 git 用户时，为避免混乱，在**各自的仓库**下配置局部信息：

```shell
git config --local user.name "[name]"
git config --local user.email "[email address]"
```

## 分支 Branches

(1) 创建和切换分支

```shell
git branch [branch-name] # 创建新的分支
git switch [branch-name] # 切换到[branch-name]分支
git checkout [branch-name] # 切换到[branch-name]分支
```

(2) 查看所有分支

```shell
git branch # 获得所有现有 branch 的列表
  experimental
* master # 星号标记当前所在的分支
```

(3) Combines the specified branch’s history into the current branch. This is usually done in pull requests(拉取请求PR), but is an important Git operation.

```shell
git merge [branch] # 拉取并合并[branch]到当前分支
```

**如果没有冲突，则合并完成。如果有冲突，需要解决冲突再提交。使用`git diff`查看当前冲突内容。**

(4) Deletes the specified branch

```shell
git branch -d [branch-name] # 删除无修改的分支
git branch -D [branch-name] # 强行删除分支
```

(5) 图形界面显示

```shell
gitk # 将以图形方式很好地显示结果历史记录
```

## 进行更改 Make changes

(1) 查看日志

```shell
git log # 查看分支的历史版本
git log --follow [file] # 查看文件的历史版本
git log -p # 在每个步骤中看到完整的差异
git log --stat --summary # 在每个步骤中看到更改的概述
```

(2) 显示差异

```shell
git diff # 显示已进行但尚未添加到索引中的所有更改
git diff --cache # 查看即将提交的内容
git diff [first-branch]...[second-branch] # 显示两个分支之间的差异
```

(3) Outputs metadata(元数据) and content changes of the specified(指定) commit

```shell
git show [commit]
```

(4) Snapshots(快照处理) the file in preparation for versioning

```shell
git add [file]
```

(5) Records(记录) file snapshots permanently in version history

```shell
git commit -m "[descriptive message]"
```

(6) 合并 add 和 commit

```shell
git commit -a # 自动注意到所有已修改（但不是新的）文件，将它们添加到索引中并提交
```

## 重做提交 Redo commits

Erase mistakes and craft(构建) replacement history

(1) Undoes(撤销) all commits after `[commit]`, preserving changes locally(在本地保存更改)

```shell
git reset [commit]
```

(2) Discards(放弃) all history and changes back to the specified(指定) commit

```shell
git reset --hard [commit]
```

> CAUTION! Changing history can have nasty side effects(不良后果). If you need to change commits that exist on GitHub (the remote), proceed with caution. If you need help, reach out at github.community or contact support.

## 创建仓库 Create repositories

When starting out with a new repository, you only need to do it once; either locally, then push to GitHub, or by cloning an existing repository.

### 在本地创建仓库并连接远程空仓库

```shell
git init
```

After using the `git init` command, link the local repository to an **empty** GitHub repository using the following command:

```shell
git remote add origin [url]
```

### 拉取一个远程仓库到本地

Clone (download) a repository that already exists on GitHub, including all of the files, branches, and commits

```shell
git clone [url]
```

## The .gitignore file

Sometimes it may be a good idea to exclude files from being tracked with Git. This is typically done in a special file named `.gitignore`. You can find helpful templates for `.gitignore` files at [github.com/github/gitignore](https://github.com/github/gitignore).

## 同步更改 Synchronize changes

Synchronize(同步) your local repository with the remote repository on GitHub.com

(1) Downloads all history from the remote tracking branches

```shell
git fetch
```

(2) Combines(合并) remote tracking branches into current local branch

```shell
git merge
```

(3) Uploads all local branch commits to GitHub

```shell
git push
```

(4) Updates your current local working branch with all new commits from the corresponding remote branch on GitHub. `git pull` is a combination of `git fetch` and `git merge`

```shell
git pull
```

## 辅助命令

### 查看命令手册

```shell
git help log
```

## 附录A：术语表Glossary

- **git**: an open source, distributed(分布式) version-control system
- **GitHub**: a platform for hosting(托管) and collaborating(协作管理) on Git repositories
- **commit**: a Git object, a snapshot(快照) of your entire repository compressed into a SHA
- **branch**: a lightweight(轻型) movable pointer to a commit
- **clone**: a local version of a repository, including all commits and branches
- **remote**: a common repository on GitHub that all team members use to exchange their changes
- **fork**: a copy of a repository on GitHub owned by a different user
- **pull request**: a place to compare and discuss the differences introduced on a branch with reviews(评审), comments, integrated tests(集成测试), and more
- **HEAD**: representing your current working directory, the HEAD pointer can be moved to different branches, tags, or commits when using `git checkout`





这种情况适用于本地和远程的代码没得任何问题，就是远程仓库改了个名称，直接在本地修改远程仓库地址即可：

**git remote set-url origin newAddress**

另外还可以先删除，然后添加地址：

**git remote rm origin**

**git remote add origin newAddress**



## 1.查看当前仓库地址

```
git remote show origin
```



# git之删除untrack files

有时候，在修改程序，发现自己写乱了，想要reset到之前的稳定版本，并且撤销那些未提交的修改， 同时删除untrack files。

- 退回版本

```
git reset --hard commit_id  //不保留未提交的修改
git reset --soft commit_id  //默认方式，保留未提交的修改
```

- 撤除本地没有提交的修改

```
git checkout .
```

- 将没有提交的修改暂存到stash中

```
git stash
```

在实际中，使用reset后，会有一些untrack files， 使用git checkout .是不能删除这些文件的。



## 删除untrack files

- 删除当前目录下untrack文件，不包括文件夹和.gitignore中指定的文件和文件夹

```
git clean -f
```

- 删除当前目录下untrack文件和文件夹， 不包括.gitignore中指定的文件和文件夹

```
git clean -df
```

- 删除当期目录下的所有untrack的文件和文件夹

```
git clean -xdf
```

- 显示会被删除的文件

```
git clean -nxfd
git clean -nf
git clean -nfd
```



### 使用git切换到tag

git clone 整个仓库后使用，以下命令就可以取得该 tag 对应的代码了。 



```properties
git checkout tag_name 
```

但是，这时候 git 可能会提示你当前处于一个“detached HEAD" 状态。

因为 tag 相当于是一个快照，是不能更改它的代码的。

如果要在 tag 代码的基础上做修改，你需要一个分支： 



```properties
git checkout -b branch_name tag_name
```

这样会从 tag 创建一个分支，然后就和普通的 git 操作一样了。



### 命名规则



> GIT库名一律采用`项目名-类型-年月`的形式。其中对`项目名`的规范如下：

1. 库名中不得出现下述规定的字符`-` `\` `@` `!` `#` `$` `%` `^` `&` `*` `()` `[]` `{}` `|` `\` `;` `:` `''` `’` `，` `。` `《` `》` `<` `>` `·` `~` 。
2. 库名应尽量避免使用 `名.名`的形式。
3. 库名应尽量使用英文，禁止使用中文字符。一般情况下，库名中出现的各个单词的首字母应使用大写。各个单词不能使用连接符 `-`连接；如有必要，应使用下划线 `_` 。
4. 缩写的单词一律使用大写。

- 对`类型`的规定如下：
- TST——测试项目
- BC——已完成项目
- SUS——被搁置项目
- ING——正在进行的项目
- TST-BC——已完成的测试项目
- TST-SUS——被搁置的测试项目
- TST-ING——正在进行的测试项目