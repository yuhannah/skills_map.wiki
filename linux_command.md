# Linux 下常用命令

## 查询`sudo apt-get install`命令安装的软件位置

用 dpkg 命令，比如，查 pcmanfm 这个软件安装的位置：`dpkg -L pcmanfm`

```shell
~$ dpkg -L pcmanfm
/.
/usr
/usr/bin
/usr/bin/pcmanfm
/usr/share
/usr/share/locale
/usr/share/locale/zh_TW
/usr/share/locale/zh_TW/LC_MESSAGES
/usr/share/locale/zh_TW/LC_MESSAGES/pcmanfm.mo
/usr/share/locale/zh_CN
/usr/share/locale/zh_CN/LC_MESSAGES
/usr/share/locale/zh_CN/LC_MESSAGES/pcmanfm.mo
/usr/share/locale/hu
```

## 查询`apt-get`获得的软件包存放的位置

由 apt-get 获得的软件包保存在：`computer/var/cache/apt/archives`目录下。下载文件的位置可以在`/etc/apt/source.list`文件中指定。

## Linux命令行下终止当前程序

快捷键：

```shell
Ctrl+c # 在命令行下起着终止当前执行程序的作用
Ctrl+d # 相当于 exit 命令，退出当前 shell
Ctrl+s # 挂起当前 shell（保护作用很明显哦）
Ctrl+q # 解冻挂起的 shell 再不行就重新连接打开一个终端，reboot linux 或 kill 相关进程
```

## Linux 下切换普通用户和 root 用户

### 从普通用户切换到 root 用户

- 方法一

  ```shell
  yu@yu-virtual-machine:~$ sudo su – root
  [sudo] password for yu:
  root@yu-virtual-machine:~#
  ```

  可以看到普通用户 yu 和 root 用户之间的差异：$ 和 #。

- 方法二

  ```shell
  yu@yu-virtual-machine:~$ exit
  root@yu-virtual-machine:~#
  ```

  使用命令exit可以不用输入密码

### 从 root 用户切换到普通用户

```shell
root@yu-virtual-machine:~# su - yu
yu@yu-virtual-machine:~$
```



