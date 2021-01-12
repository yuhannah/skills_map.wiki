pc和laptop都在同一个网络下。

pc在某个目录下打开终端。

pc终端输入：
```python3
python3 -m http.server
```
得到端口号：
```python3
Serving HTTP on 0.0.0.0 port 8000 ...
192.168.1.27 - - [12/Jan/2021 15:42:03] "GET / HTTP/1.1" 200 -
192.168.1.27 - - [12/Jan/2021 15:42:09] "GET /JetbrainsCrack-3.1-release-enc.jar HTTP/1.1" 200 -
```

pc终端查询IP：
```bash
ip a
```
得到IP为192.168.1.107：
```bash
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: enp0s31f6: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether e0:d5:5e:a5:f5:39 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.107/24 brd 192.168.1.255 scope global dynamic enp0s31f6
       valid_lft 4963sec preferred_lft 4963sec
    inet6 fe80::9c14:4135:f39d:2c26/64 scope link 
       valid_lft forever preferred_lft forever
```
laptop打开浏览器，地址栏输入IP和端口进行连接：
```
192.168.1.107:8000
```

laptop浏览器上显示pc该目录下的所有文件，都可下载。
