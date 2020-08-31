# ubuntu 系统添加/删除源（以 Git 为例）

在  ubuntu 系统上安装 Git，版本一般会低于最新版本：

```shell
sudo apt-get install git
# 验证版本
git --version
# git version 2.7.4
```

若要升级到最新版本，进行如下操作：

```shell
# 添加 Git 官方的软件源
sudo add-apt-repository ppa:git-core/ppa
# 更新一下软件列表
sudo apt-get update
# 直接升级安装
sudo apt-get install git
# 验证版本
git --version
# git version 2.28.0
```

如果添加的源无法正常使用，要删除刚添加的源，否则每次更新时都会尝试该源的更新：

```shell
sudo add-apt-repository -r ppa:git-core/ppa
```

然后进入 `/etc/apt/sources.list.d` 目录，将相应 ppa 源的保存文件删除。

最后同样更新一下：

```shell
sudo apt-get update
```