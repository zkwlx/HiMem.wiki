#### HiMem 原理
HiMem 是针对 Android 系统开发的内存使用监控与分析套件，目前支持 mmap/munmap/malloc/calloc/realloc/free 等库函数的监控，同时提供高性能的 Java 层和 Native 层调用栈捕获能力，整体架构如下图。
![62d7d1845c0390936d86b734961a758d.png](evernotecid://7E82FD8C-3F83-4ED0-85FE-444FDA330599/appyinxiangcom/17779727/ENResource/p1467)@w=800
从图中可以看出 HiMem 核心主要有三点：Hook 内存分配的库函数；捕获堆栈从而追踪调用来源；日志分析。
##### 库函数 HOOK
由于 mmap 等内存分配函数都是 libc 提供的库函数，所以采用稳定性较高的 GOT/PLT Hook 方案即可满足需求，该方案的开源实现很多，最终选择使用业内比较成熟的爱奇艺开源的 [xHook](https://github.com/iqiyi/xHook)。
GOT/PLT Hook 的原理简单来说就是通过修改加载到内存中的 ELF（也就是 .so）文件里的 .plt/.got 段，将目标函数的地址替换为我们自己的函数地址从而达到 Hook 的目的。但实现细节还是很复杂的，感兴趣的同学可以参考 xHook 作者的文章：[Android PLT Hook 概述](https://github.com/iqiyi/xHook/blob/master/docs/overview/android_plt_hook_overview.zh-CN.md)
实践过程中遇到两个严重的问题，一是无法 hook APK 里自带的 so 库，二是无法 hook 线程退出的 munmap 行为。
###### 无法 hook APK 自带 so 文件
通过 /proc/pid/maps 文件可以查看进程中所有内存映射的地址、权限、文件等信息，Android 系统将 so 库加载到内存是通过 dlopen() 实现，而 dlopen 会将 so 库 mmap 到内存中，但 APK 中的 so 库不是这样，他是直接将 base.apk 文件映射到内存中，如下图：
![0df2e92c42ec44693918757488c99f45.png](evernotecid://7E82FD8C-3F83-4ED0-85FE-444FDA330599/appyinxiangcom/17779727/ENResource/p1470)
由于 xHook 也是通过 /proc/pid/maps 查找需要 hook 的 so 库的基地址，所以自然会忽略 base.apk，也就无法 hook APK 中的 so 库。
解决办法是使用 [dl_iterate_phdr](https://man7.org/linux/man-pages/man3/dl_iterate_phdr.3.html) 函数，该函数会遍历所有已经加载过的共享库，并将共享库的信息传递给 callback，这样同样可以拿到 so 库的基地址。
###### 无法 hook 线程退出的 munmap
之前分析 [ART 创建线程流程](https://app.yinxiang.com/shard/s10/nl/17779727/6d2f6924-a3a6-46a2-817c-0fcd6266ef1e/) 时得知创建线程的内存申请都是通过 mmap 完成的，所以理论上线程退出时同样是通过 munmap 释放内存，但经过实践发现 mmap 是可以监控到的，每次创建线程默认会 mmap 1MB 左右的内存，但线程退出却没有回调我们 hook 的 munmap，内存分配和释放不能成对监控的话，分析报告将完全没有意义，所以这个问题必须解决。
于是看下线程退出的源码，流程如下：
``` cpp
static int __pthread_start(void* arg) {
  void* result = thread->start_routine(thread->start_routine_arg);
  pthread_exit(result);
}
```
线程创建后会执行 __pthread_start() 回调，其中 thread->start_routine() 便是回调 java 层的 run() 方法，之后就是线程退出逻辑，看下 pthread_exit()：
``` cpp
void pthread_exit(void* return_value) {
    pthread_internal_t* thread = __get_thread();
    ...
    if (thread->mmap_size != 0) {
      _exit_with_stack_teardown(thread->mmap_base, thread->mmap_size);
    }
}
```
pthread_exit() 包含各种清理逻辑，如相关对象的析构、munmap 之前申请的信号处理栈等内存（这些内存很小 1KB 级别），维度没发现栈空间的 munmap，但找到一处可疑的地方 `_exit_with_stack_teardown(thread->mmap_base, thread->mmap_size)`，这里的参数 mmap_base 是栈的基地址，mmap_size 则是栈大小，继续跟进：
``` arm
// void _exit_with_stack_teardown(void* stackBase, size_t stackSize)
ENTRY_PRIVATE(_exit_with_stack_teardown)
  ldr r7, =__NR_munmap
  swi #0
  mov r0, #0
  ldr r7, =__NR_exit
  swi #0
END(_exit_with_stack_teardown)
```
_exit_with_stack_teardown() 竟然是汇编实现的，可以看到系统调用 __NR_munmap。这条路行不通，只能退而求其次尝试 hook 调用 _exit_with_stack_teardown 的父方法 pthread_exit，这又引发了另一个问题，hook mmap 可以拿到分配到的内存地址和大小，但 hook pthread_exit 无法取得这两个参数，也就是说线程创建申请的内存还是无法和线程退出释放的内存关联起来。
继续寻找突破口，thread 的类型是 pthread_internal_t，是个私有类，但这个类里有个属性 pthread_attr_t，这个结构体是公共的，并且里面的 stack_base 和 stack_size 就是我们要找的栈的基地址和栈大小，这两个类的结构如下：
``` cpp
class pthread_internal_t {
 public:
  class pthread_internal_t* next;
  class pthread_internal_t* prev;
  pid_t tid;
  pthread_attr_t attr;
}

typedef struct {
  void* stack_base;
  size_t stack_size;
} pthread_attr_t;
```
所以只要能够拿到 pthread_attr_t 的指针就能解决问题。pthread_exit 是通过 __get_thread() 获取 pthread_internal_t 指针，看下它的实现：
``` cpp
static inline __always_inline pthread_internal_t* __get_thread() {
  // TLS_SLOT_THREAD_ID == 1
  return static_cast<pthread_internal_t*>(__get_tls()[TLS_SLOT_THREAD_ID]);
}
...
#if defined(__aarch64__)
# define __get_tls() ({ void** __val; __asm__("mrs %0, tpidr_el0" : "=r"(__val)); __val; })
...
```
可以看到 __get_thread 是通过一条汇编指令获取 pthread_internal_t 的指针，于是原封不动的把这段逻辑复制到项目里也能够达到获取线程 pthread_internal_t 结构的目的，但这个结构体是私有的，我们只能通过指针偏移的方式读取里面的字段，还好结构不是很复杂，最后的解决方案如下：
``` cpp
#if defined(__arm__)
#define PTHREAD_ATTR_OFFSET 16U
#elif defined(__aarch64__)
#define PTHREAD_ATTR_OFFSET 24U
...
static pthread_attr_t *getAttrFromInternal() {
    // Android 9.0/8.1/8.0/7.1.2/7.1.1/7.0 结构一致
    void *pthread_internal = __get_tls()[1];
    auto sp = (uintptr_t) pthread_internal;
    auto attr = sp + PTHREAD_ATTR_OFFSET;
    auto *attrP = (pthread_attr_t *) attr;
    return attrP;
}

void my_pthread_exit(void *return_value) {
    pthread_attr_t *attr = getAttrFromInternal();
    if (attr->stack_size != 0) {
        // 模拟调用 munmap
        callOnMunmap(attr->stack_base, attr->stack_size);
    }
    // 回调真正的 pthread_exit()
    pthread_exit(return_value);
}
```
到此，这两个问题算是比较圆满到的解决了。
通过 hook 可以得知哪些地址分配或释放了多少内存，但不知道分配来源是哪，所以下一步要做的就是获取分配内存时的调用栈。
##### 快速捕获堆栈
Java 层获取线程调用栈虽然很方便，但不适合 HiMem，一方面是性能原因，虽然获取自己线程的调用栈不用挂起线程（获取其他线程栈就需要挂起），但 mmap 的回调很频繁，而 Java 层又是通过 Native 实现获取调用栈的，所以需要两次 JNI 调用，性能可想而知；另一方面也是最重要的，稳定性很差，在实验中不是递归栈溢出，就是段错误。那有没有只在 Native 层就可以获取 Java 栈的方案，Facebook 的 [prolifo](https://github.com/facebookincubator/profilo) 给出了答案。
在介绍 profilo 的实现原理之前，先看下 ART 是如何实现获取 Java 调用栈的。


##### 日志解析
拿到 .himem 格式的日志后（其实就是文本格式）需要进行解析，做数据分析最合适的语言自然是 Python，HiMemAnalyzer 用的是个人比较顺手的开源库 [Bokeh](https://github.com/bokeh/bokeh)，详细用法可以参考官方文档。HiMemAnalyzer 还提供了简单的聚类算法，例如 mmap 的 length、proc、flag 参数和堆栈一致就聚成一类。下面根据真是案例详细介绍下。
#### 案例分析
HiMem 上线后发现了很多问题，下面找两个典型案例分享下，详细信息请参考：[6.70.0内存分析报告]()。
##### 案例一：数据库 CursorWIndow
对数据库的任何读写操作都需要 Cursor 对象，而 Cursor 所查询的数据保存在 CursorWindow 中，CursorWindow 通过 mmap 分配内存，默认 8MB，Cursor close 时会 munmap 这块内存，所以如果没有及时 close，会造成大量的内存泄露。
请看示例。
##### 案例二：获取应用列表：
首先看一个代码示例：
``` java
final PackageManager pm = context.getPackageManager();
List<ApplicationInfo> packages = pm.getInstalledApplications(PackageManager.GET_META_DATA);
for (ApplicationInfo packageInfo : packages) {
    String name = packageInfo.loadLabel(pm).toString();
}
```
这段逻辑是获取手机所有已安装应用的名字，看似人畜无害实则不然。因为要获取已安装应用的名字，需要将该应用的 base.apk 映射到内存并将其 label 信息解析出来，而映射方式就是 mmap，虽然很快就会 munmap，但内存的波动很大。
请看示例。
#### 总结
到此关于 Android 内存优化的介绍就结束了，总结一句话就是内存优化不只是优化物理内存，还有虚拟内存。
#### 参考

* 《深入理解 Android：Java 虚拟机 ART》
* 《最强 Android 书 架构大剖析》
* 《深入理解计算机系统》
* 《深入 Linux 内核架构》
* [iqiyi/xHook](https://github.com/iqiyi/xHook)
* [facebookincubator/profilo](https://github.com/facebookincubator/profilo)
* [Android Code Search](https://cs.android.com/)
* [bokeh](https://github.com/bokeh/bokeh)
