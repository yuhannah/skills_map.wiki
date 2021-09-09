# 使用MRPT作为三方库

## 下载MRPT源码

## 编译MRPT源码

## 新建测试工程

1.新建目录test
```
mkdir test
cd test
```
2.新建测试文件test.cpp

3.新建CMakelists.txt文件
```
CMAKE_MINIMUM_REQUIRED(VERSION 2.8.7)

add_compile_options(-std=c++11)

project(test)

SET(MRPT_DIR "/home/yu/sources/mrpt/build")

FIND_PACKAGE( MRPT REQUIRED slam gui obs base maps opengl tfest)

if (MRPT_FOUND)
    message(STATUS "FOUND MRPT")
    message(STATUS "MRPT_VERSION  = ${MRPT_VERSION}")
    message(STATUS "MRPT_LIBS     = ${MRPT_LIBS}")
    message(STATUS "MRPT_INCLUDE_DIRS     = ${MRPT_INCLUDE_DIRS}")
    message(STATUS "MRPT_LINK_DIRECTORIES = ${MRPT_LINK_DIRECTORIES}")

    add_executable(${PROJECT_NAME} test.cpp)
    target_link_libraries(${PROJECT_NAME} mrpt-slam mrpt-gui mrpt-obs mrpt-base mrpt-maps mrpt-opengl mrpt-tfest)
endif(MRPT_FOUND)
```

4.新建build目录存放编译结果
```
mkdir build
```

## cmake命令

```
cmake .. -DCMAKE_INSTALL_PREFIX=/home/yu/sources/mrpt/build
```

