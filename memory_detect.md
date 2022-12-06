# Valgrind 内存检测

## 准备工作

1.仿真代码

2.仿真数据

3.屏蔽代码中的SSE加速等，仿真与实际跑机不一样的地方

4.添加编译命令 `add_compile_options(-std=c++11 -g -O0 -Wall)`

> -g:调试信息
> -O0:不优化
> -Wall:全部警告

## 内存泄露

1.按上述准备，编译仿真代码，生成可执行文件

2.检测内存泄露的命令 `valgrind --tool=memcheck --leak-check=full ./test`

3.测试结果

```
==17271== HEAP SUMMARY:
==17271==     in use at exit: 72,832 bytes in 5 blocks
==17271==   total heap usage: 3,627 allocs, 3,622 frees, 3,869,105 bytes allocated
==17271== 
==17271== LEAK SUMMARY:
==17271==    definitely lost: 0 bytes in 0 blocks
==17271==    indirectly lost: 0 bytes in 0 blocks
==17271==      possibly lost: 0 bytes in 0 blocks
==17271==    still reachable: 72,832 bytes in 5 blocks
==17271==         suppressed: 0 bytes in 0 blocks
==17271== Reachable blocks (those to which a pointer was found) are not shown.
==17271== To see them, rerun with: --leak-check=full --show-leak-kinds=all
==17271== 
==17271== For lists of detected and suppressed errors, rerun with: -s
==17271== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

4.分析结果：没有内存泄露，definitely+indirectly+possibly三者都表示存在内存泄露。

## 内存优化

1.按上述准备，编译仿真代码，生成可执行文件

2.分析内存占用的命令：`valgrind --xtree-memory=full ./test`

3.测试结果

```
==18477== xtree memory report: /home/tb/sources/eva/build_pc/apps/test_pc/xtmemory.kcg.18477
==18477== HEAP SUMMARY:
==18477==     in use at exit: 72,832 bytes in 5 blocks
==18477==   total heap usage: 5,823 allocs, 5,818 frees, 7,517,316 bytes allocated
==18477== 
==18477== LEAK SUMMARY:
==18477==    definitely lost: 0 bytes in 0 blocks
==18477==    indirectly lost: 0 bytes in 0 blocks
==18477==      possibly lost: 0 bytes in 0 blocks
==18477==    still reachable: 72,832 bytes in 5 blocks
==18477==         suppressed: 0 bytes in 0 blocks
==18477== Rerun with --leak-check=full to see details of leaked memory
==18477== 
==18477== For lists of detected and suppressed errors, rerun with: -s
==18477== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

4.分析结果：需要用KDE工具KCa..可视化工具打开xtmemory.kcg文件进行分析

> 文件生成了仿真代码的内存占用树状图，从图中能看到哪个接口占用内存比例较高，对占用比例较高的代码进行优化，能高效降低内存占用