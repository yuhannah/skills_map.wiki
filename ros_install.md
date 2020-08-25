# ROS 安装

**重要！！在 ROS [官网](https://www.ros.org/)查找 Ubuntu 系统对应的 ROS 版本再进行安装。**

## 版本检测

本文在 ubuntu 16.04 系统下安装 ROS Kinetic Kame。

在 ROS [wiki/Distributions](http://wiki.ros.org/Distributions)页面查看当前可用的 ROS 发行版本（绿色的为 supported release）。

在 ROS [Target Platforms](https://www.ros.org/reps/rep-0003.html)页面查看当前系统支持的 ROS 版本。经过查找，ubuntu 16.04 系统支持 Kinetic Kame 版本。其他依赖如下所示：

> [Kinetic Kame (May 2016 - May 2021)](https://www.ros.org/reps/rep-0003.html#id20)
>
> Required Support for:
>
> - Ubuntu Wily (15.10)
> - **Ubuntu Xenial (16.04)**
>
> Recommended Support for:
>
> - Debian Jessie
> - Fedora 23
> - Fedora 24
>
> Minimum Requirements:
>
> - C++11
>   - GCC 4.9 on Linux, as it's the version that Debian Jessie ships with
> - Python 2.7
>   - Python 3.4 not required, but testing against it is recommended
> - Lisp SBCL 1.2.4
> - CMake 3.0.2
>   - Debian Jessie ships with CMake 3.0.2
> - Boost 1.55
>   - Debian Jessie ships with Boost 1.55
>
> Exact or Series Requirements:
>
> - Ogre3D 1.9.x
> - Gazebo 7
> - PCL 1.7.x
> - OpenCV 3.x
> - Qt 5.3.x
> - PyQt5
>
> Build System Support:
>
> - Same as Indigo

在安装 ROS 前，需要在 ubuntu 系统中完成上述依赖的安装。

## 安装依赖

### 安装CMake

[ubuntu 下高版本 CMake 安装及软链接设置](cmake_install)

