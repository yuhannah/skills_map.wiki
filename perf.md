# Perf系统级性能分析工具

## ubuntu安装Perf

- 从Linux源码安装

```c++
sudo apt-get install linux-source #安装Linux源码
cd /usr/src #打开文件目录，找到linux-source-x.x.x.tar.gz解压
cd linux-source-x.x.x/tools/perf #进入目录
make && make install #编译
```

- 命令安装

```c++
sudo apt-get install linux-tools-common
sudo apt-get install linux-tools-4.4.0-62-generic
sudo apt-get install linux-cloud-tools-4.4.0-62-generic
```

## 参数配置

==最好，所有的Perf命令都在sudo下使用。==

默认情况下一些参数的配置会限制一些命令的使用，以下列举几个常用的需要修改的参数：

```c++
#打开perf top命令显示信息权限
sudo perf top
#或者
echo -1 > /proc/sys/kernel/perf_event_paranoid
#在Ubuntu16.04下，还需要
echo 0 > /proc/sys/kernel/kptr_restrict
```

对于内核代码的符号表，在编译内核时，使用CONFIG_KALLSYMS=y。 检查如下：

```c++
#打开perf report生成函数调用关系图权限
# cat /boot/config-`uname -r` |grep CONFIG_KALLSYMS
CONFIG_KALLSYMS=y
CONFIG_KALLSYMS_ALL=y
CONFIG_KALLSYMS_EXTRA_PASS=y
```



## 潜在使用指导

### vim编辑/proc目录下的文件后显示“E667 同步失败”

在使用Vim编辑/proc目录下的文件后，保存，显示“E667 同步失败”。

原因解析：因为proc这个目录是一个虚拟文件系统，它放置的数据都是在内存中，本身不占有磁盘空间，所以使用Vim编辑后会出现E667 同步失败，正确的修改方法是使用echo。

例如修改/proc/sys/fs/nr_open 的值为20000000，即：echo 20000000 > /proc/sys/fs/nr_open

### Couldn't record kernel reference relocation symbol

当执行`perf`，出现以下信息:

```c++
Couldn't record kernel reference relocation symbol
Symbol resolution may be skewed if relocation was used (e.g. kexec).
Check /proc/kallsyms permission or run as root.

Kernel address maps (/proc/{kallsyms,modules}) were restricted.
Check /proc/sys/kernel/kptr_restrict before running 'perf record'
If some relocation was applied (e.g. kexec) symbols may be misresolved.
Samples in kernel modules can't be resolved as well.
```

检测第一个问题kallsyms：用执行perf命令的相同的用户执行以下命令，查看输出信息：

```
ls -l  /proc/kallsyms
cat /proc/kallsyms | head
```

检测第二个问题kptr_restrict：执行以下命令，查看输出信息：

```
cat /proc/sys/kernel/kptr_restrict
```

一般来说，要显示符号要么（1）使kptr_restrict失效，kptr_restrict=0；要么（2）总是用root用户执行perf命令，sudo perf。

```
# Run as root user - e.g. after doing "sudo bash"
echo 0 > /proc/sys/kernel/kptr_restrict
# or
sudo sh -c " echo 0 > /proc/sys/kernel/kptr_restrict"
# or
echo 0 | sudo tee /proc/sys/kernel/kptr_restrict
```



## 快速使用Perf分析代码

考查下面这个例子程序。其中函数 longa() 是个很长的循环，比较浪费时间。函数 foo1 和 foo2 将分别调用该函数 10 次，以及 100 次。

清单 1. 测试程序 t1

```c++
//test.c 
void longa() 
{ 
  int i,j; 
  for(i = 0; i < 1000000; i++) 
  j=i; //am I silly or crazy? I feel boring and desperate. 
} 
 
void foo2() 
{ 
  int i; 
  for(i=0 ; i < 10; i++) 
       longa(); 
} 
 
void foo1() 
{ 
  int i; 
  for(i = 0; i< 100; i++) 
     longa(); 
} 
 
int main(void) 
{ 
  foo1(); 
  foo2(); 
}
```

现在将它编译为可执行文件 t1，==先编译成可执行文件，并且给予完整的输入数据，保证代码能够完全被执行==

```c++
gcc – o t1 – g test.c
```

 下面演示了 perf stat 针对程序 t1 的输出：

```c++
$perf stat ./t1
 Performance counter stats for './t1':
 262.738415 task-clock-msecs # 0.991 CPUs
 2 context-switches # 0.000 M/sec
 1 CPU-migrations # 0.000 M/sec
 81 page-faults # 0.000 M/sec
 9478851 cycles # 36.077 M/sec (scaled from 98.24%)
 6771 instructions # 0.001 IPC (scaled from 98.99%)
 111114049 branches # 422.908 M/sec (scaled from 99.37%)
 8495 branch-misses # 0.008 % (scaled from 95.91%)
 12152161 cache-references # 46.252 M/sec (scaled from 96.16%)
 7245338 cache-misses # 27.576 M/sec (scaled from 95.49%)
 0.265238069 seconds time elapsed
```

上面告诉我们，程序 t1 是一个 CPU bound 型，因为 task-clock-msecs 接近 1。对 t1 进行调优应该要找到热点 ( 即最耗时的代码片段 )，再看看是否能够提高热点代码的效率。

```
perf record – e cpu-clock ./t1
perf report
```

结果如下图所示：

**图 2. perf report 示例**

```shell
# Samples: 592670
#
# Overhead Command Shared Object  Symbol
# ........ ....... .............  ......
#
    99.93%      t1  ./t1          [.] longa
     0.02%    perf  [kernel]      [k] read_tsc
     0.01%      t1  [kernel]      [k] _spin_unlock_irqrestore
     0.00%      t1  [kernel]      [k] kmem_cache_free
     0.00%      t1  [kernel]      [k] file_free_rcu
     0.00%      t1  [kernel]      [k] finish_task_switch
     0.00%      t1  [kernel]      [k] __rcu_process_callbacks
     0.00%      t1  [kernel]      [k] add_timer_randomness
     0.00%      t1  [kernel]      [k] __do_softirq
     0.00%    perf  [kernel]      [k] _spin_unlock_irqrestore
     0.00%      t1  [kernel]      [k] check_for_new_grace_period
     0.00%      t1  [kernel]      [k] scsi_softirq_done    [scsi_mod]
     0.00%    perf  [kernel]      [k] ext3_get_blocks_handle      [ext3]
     0.00%      t1  ./t1          [.] fool
     0.00%    perf  [kernel]      [k] kmen_cache_alloc
     0.00%    perf  [kernel]      [k] do_get_write_access   [jbd]
     0.00%      t1  [kernel]      [k] rcu_process_gp_end
     0.00%      t1  [kernel]      [k] blk_update_bidi_request
```

不出所料，hot spot 是 longa( ) 函数。

但，代码是非常复杂难说的，t1 程序中的 foo1() 也是一个潜在的调优对象，为什么要调用 100 次那个无聊的 longa() 函数呢？但我们在上图中无法发现 foo1 和 foo2，更无法了解他们的区别了。因此很需要按照调用关系进行显示的统计信息。

使用 perf 的 -g 选项便可以得到需要的信息：

```c++
perf record – e cpu-clock – g ./t1
perf report
```

结果如下图所示：

**图 3. perf – g report 示例**

```shell
# Samples: 102270
#
# Overhead Command Shared Object Symbol
# ........ ....... ............. ......
#
    99.68%      t1 ./t1          [.] longa
               |
               |--91.04%-- foo1
               |          foo
               |          main
               |          __libc_start_main
               |          0x80482f1
               |
               |--8.96%-- foo2
               |         foo
               |         main
               |         __libc_start_main
               |         0x80482f1
                --0.00% -- [...]
     0.11%    perf [kernel]      [k] read_tsc
               |
               |--79.31%-- do_gettimeofday
```

通过对 calling graph 的分析，能很方便地看到 91% 的时间都花费在 foo1() 函数中，因为它调用了 100 次 
longa() 函数，因此假如 longa() 是个无法优化的函数，那么程序员就应该考虑优化 foo1，减少对 longa() 的调用次数。

==其他使用方法详见以下参考链接==

## 参考链接

> https://www.cnblogs.com/arnoldlu/p/6241297.html
>
> https://www.ibm.com/developerworks/cn/linux/l-cn-perf1/
>
> https://www.ibm.com/developerworks/cn/linux/l-cn-perf2/
>
> https://perf.wiki.kernel.org/index.php/Tutorial







