#### 目录
* [前言](#前言)  
* [内存中的布局](#内存中的布局)  
* [如何分配内存](#如何分配内存)  
* [Android 与 Linux 在内存管理上的区别](#Android-与-Linux-在内存管理上的区别)  
  * [交换空间 Swap](#交换空间-Swap) 
  * [Low Memory Killer](#Low-Memory-Killer) 
  * [ART 层的内存分配](#ART-层的内存分配)
* [什么是 OutOfMemoryError](#什么是-OutOfMemoryError)  
* [HiMem 原理](#HiMem-原理)  
  * [库函数 HOOK](#库函数-HOOK)  
    * [无法 hook APK 自带 so 文件](#无法-hook-APK-自带-so-文件)  
    * [无法 hook 线程退出的 munmap](#无法-hook-线程退出的-munmap)  
  * [快速捕获堆栈](#快速捕获堆栈)  
  * [日志解析](#日志解析)  
* [案例分析](#案例分析)  
  * [案例一：数据库 CursorWindow](#案例一：数据库-CursorWindow)  
  * [案例二：获取应用列表](#案例二：获取应用列表)
* [参考](#参考)  

#### 前言
Android 应用的内存优化一直是工程师们关心的主题之一，本文是笔者对近期优化工作的心得总结，希望能够帮助到大家。
#### 内存中的布局
在介绍应用在内存中的布局之前，先看下应用是如何启动的：

1. 用户在 Launcher 中点击一个应用，触发一个 startActivity() 操作
2. startActivity 的消息最终会发给 system_server 进程，system_server 进程中运行着多个 Service，其中 ActivityManagerService 收到消息后通过 socket 告知 Zygote 进程
3. **Zygote 进程收到消息后通过 fork 自己创建应用进程**
4. 应用进程启动后实例化 ActivityThread 并执行 main() 函数，之后就是上层的初始化逻辑了

这里重点是第三步（Zygote 进程是 Android 系统启动时通过命令 /system/bin/app_prcess 创建的，是所有应用进程的孵化器）。熟悉 Linux 的同学都了解 fork 采用的是写时复制的策略来提高创建进程的效率，换句话说刚 fork 出来的子进程与父进程共享同一块物理内存（虚拟地址不同，物理地址相同），只有当子进程对内存有写操作时才会发生拷贝操作。
通过分析 [app_main.cpp](https://cs.android.com/android/platform/superproject/+/master:frameworks/base/cmds/app_process/app_main.cpp) 和 [AndroidRuntime.cpp](https://cs.android.com/android/platform/superproject/+/master:frameworks/base/core/jni/AndroidRuntime.cpp) 得知，Zygote 进程执行 main() 函数时会创建 AndroidRuntime 类，并执行 `runtime.start("com.android.internal.os.ZygoteInit", args, zygote)` 方法，start 方法会创建并启动 ART 虚拟机，然后执行 [com.android.internal.os.ZygoteInit.main\(\)](https://cs.android.com/android/platform/superproject/+/master:frameworks/base/core/java/com/android/internal/os/ZygoteInit.java;l=863) 方法，ZygoteInit 里会循环监听 fork 的消息，也就是说`新的子进程和父进程"共享"一个初始化好的 ART 虚拟机`（写时复制），这样既节省了创建和启动虚拟机的时间，也节省了内存。

应用进程对内存的操作都是针对虚拟内存的，操作系统会择机（缺页中断）分配物理内存对应到虚拟内存，所以下文所说的内存都是指虚拟内存。
一个应用启动后的内存布局如下图：

<img src="https://zkwlx.github.io/HiMem/docs/memory1.png" height="500" alt="进程内存布局" align=center />

其中 .bss .data .text 段是二进制可执行文件加载到内存所占的空间，用户栈由系统控制，运行时堆和内存映射区则是运行时应用动态分配的内存，所以通常来说内存优化主要是针对运行时堆和内存映射区的优化。那么应用是如何使用这两块内存区的呢。
#### 如何分配内存
应用通过 libc.so 提供的库函数行内存分配，例如：mmap/munmap、malloc/calloc/realloc/free、brk/sbrk 等，而这些库函数又是通过系统调用 mmap/munmap、brk/sbrk 实现。
这些调用根据自己的算法作用到进程内存的不同区域，总结如下图：

<img src="https://zkwlx.github.io/HiMem/docs/memory2.png" height="500" alt="进程分配内存" align=center />

其中 mmap 函数只是在虚拟内存地址上映射，并不一定真正分配物理内存，只有当真正需要时（缺页中断）才申请物理内存。
malloc 系列函数内部会管理一系列内存块对象，分配和释放首先作用在块对象上，当没有空闲块时才通过系统调用申请内存，malloc 函数同时支持 mmap 和 brk 两种申请方式，当分配大块内存时（默认大于 256KB）使用 mmap，其他情况使用 brk。
> 这里没有讨论虚拟机的内存分配，因为其本质上也是通过库函数实现，只是在库函数上面又封装了一系列分配器。

知道了应用如何分配内存，下面简单了解下 Android 与 Linux 在内存管理上的区别。
#### Android 与 Linux 在内存管理上的区别
##### 交换空间 Swap
早期 Android 系统没有 swap，因为移动设备上的存储器比较脆弱，频繁写入会缩短存储器的寿命。但在 Android 4.4 版本增加了内核交换守护进程（kswapd）和 zRAM，其目的是实现一个内存 Swap，简单说就是在内存中开辟一块 swap 空间，内存不足时将缓存的脏页压缩并移动到 zRAM 区（时间换空间）。
##### Low Memory Killer
Android 系统会尽量在内存中保留运行的应用进程，但内存不足时 LMK 会根据 /proc/pid/oom_score 评分选择杀掉进程。Linux 虽然也有类似机制，但很少被触发，因为 Linux 有很大的 Swap 空间用于页交换。
##### ART 层的内存分配
ART 虚拟机在库函数的基础上封装了六种内存分配器供虚拟机上层使用，定义在 [space.h](https://cs.android.com/android/platform/superproject/+/master:art/runtime/gc/space/space.h;l=69) 中。分别是：

1. ZygoteSpace：一个不能分配和释放内存的分配器，
2. BumpPointerSpace：简单的顺序分配内存，不支持对象单位的回收，只提供了清理所有内存的实现。性能好，适合做线程本地内存分配 TLAB
3. RegionSpace：将内存资源划分成一个个小块（默认 1MB）并基于块管理内存。同样不支持对象单位的回收
4. DlMallocSpace：使用开源的 dlmalloc 来提供具体的内存分配和释放算法
5. RosAllocSpace：使用了谷歌开发的 rosalloc 内存分配管理器
6. LargeObjectMapSpace：当对象所需内存大小超过阈值（默认3页，12KB）时使用这个分配器，内部实现就是简单粗暴的通过 mmap 申请内存

使用哪种分配器取决于使用哪种垃圾回收器，例如 CMS 对应的就是 RosAllocSpace。

#### 什么是 OutOfMemoryError
内存占用并不是越低越好，充分的利用内存可以提升应用的各方面性能，我们要优化的是不合理的内存占用，不合理的内存占用导致的最直接的问题就是 OutOfMemoryError 崩溃，下面看下 Java 层的 OutOfMemoryError 是怎样触发的。
翻看 ART 源码会发现，触发 OOM 异常的入口比较固定，如图所示：

<img src="https://zkwlx.github.io/HiMem/docs/oom1.png" width="800" alt="进程内存布局" align=center />

其中 **[art/runtime/runtime.cc](https://cs.android.com/android/platform/superproject/+/master:art/runtime/runtime.cc?q=Ljava%2Flang%2FOutOfMemoryError;)** 里的三处分别是栈溢出、OOM 抛出两次、Exception 类分配失败的特殊情况，这里不做分析。
而 **art/runtime/string_builder_append.cc** 是字符数组大小超过 int32 的最大范围时主动抛出的 OOM，也不常见。
**art/dex2oat/driver/compiler_driver.cc** 是执行 dex2oat 时抛出的 OOM，同样不常见。
下面重点分析下 **[art/runtime/thread.cc](https://cs.android.com/android/platform/superproject/+/master:art/runtime/thread.cc?q=Ljava%2Flang%2FOutOfMemoryError;)**。
C++ 层的 Thread 封装了一个 throw oom 的方法 Thread::ThrowOutOfMemoryError(const char* msg)，这个方法主要两处在用：创建线程时发生 OOM；其他任何地方申请内存失败时需要基于线程抛出的 OOM。
下面从源码中找两处典型的例子，首先看下创建线程失败的例子：
``` cpp
void Thread::CreateNativeThread(JNIEnv* env, jobject java_peer, size_t stack_size, bool is_daemon) {
    ...
    pthread_create_result = pthread_create(&new_pthread, &attr, Thread::CreateCallback, child_thread);
    if (pthread_create_result == 0) {
      // 子线程创建成功，父线程正常返回
      child_jni_env_ext.release();
      return;
    }
    ...
    // 子线程创建失败，如果是内存分配失败的话 pthread_create_result == EAGAIN，并且 child_jni_env_ext 不为空
    // 所以 OutOfMemoryError 的 msg 内容是 "pthread_create (1040KB stack) failed: Try again"，是不是很熟悉
    std::string msg(child_jni_env_ext.get() == nullptr ?
        StringPrintf("Could not allocate JNI Env: %s", error_msg.c_str()) :
        StringPrintf("pthread_create (%s stack) failed: %s", PrettySize(stack_size).c_str(), strerror(pthread_create_result)));
    soa.Self()->ThrowOutOfMemoryError(msg.c_str());
}
```
源码中可以看到父线程通过 pthread_create() 的返回值 pthread_create_result 来判断是否成功，当 OOM 时这个返回值为 EAGAIN=11，所以传递给 OutOfMemoryError 的 msg 就是我们熟悉的：`pthread_create (1040KB stack) failed: Try again`，但还是不知道真正造成 OOM 的原因，继续往下看。
pthread_create() 里分配栈空间的逻辑如下：
``` cpp
static int __allocate_thread(pthread_attr_t* attr, bionic_tcb** tcbp, void** child_stack) {
    mapping = __allocate_thread_mapping(attr->stack_size, attr->guard_size);
    if (mapping.mmap_base == nullptr) return EAGAIN;
}
```
忽略无关细节。这里调用 __allocate_thread_mapping() 申请内存，失败时返回 EAGAIN，下面看下 __allocate_thread_mapping() 源码：
``` cpp
ThreadMapping __allocate_thread_mapping(size_t stack_size, size_t stack_guard_size) {
  char* const space = static_cast<char*>(mmap(nullptr, mmap_size, PROT_NONE, flags, -1, 0));
  if (space == MAP_FAILED) {
    async_safe_format_log(ANDROID_LOG_WARN, "libc", "pthread_create failed: couldn't allocate %zu-bytes mapped space: %s", mmap_size, strerror(errno));
    return {};
  }
}
```
可以看到子线程的栈空间是通过 mmap 申请的，如果虚拟内存不足会失败，并打印一条我们熟悉的 log：`libc : pthread_create failed: couldn't allocate 1085440-bytes mapped space: Out of memory`。到此我们知道了创建线程发生 OOM 的原因。
刚才说到除了创建线程，Thread::ThrowOutOfMemoryError 方法还有其他地方会用到，最典型的就是 [art/runtime/gc/heap.cc](https://cs.android.com/android/platform/superproject/+/master:art/runtime/gc/heap.cc;l=1408;drc=master?q=Ljava%2Flang%2FOutOfMemoryError;)，通过 heap.cc 的路径可以猜到这个类是 ART 虚拟机的堆内存管理模块，包括分配和 GC。源码逻辑比较复杂就不贴了，简单总结就是如果 Heap 分配内存异常，则手动触发一次 GC 再尝试分配（这里的分配方式就是上文介绍的那几种分配器），如果还失败就会调用当前线程的 Thread::ThrowOutOfMemoryError 方法，其 msg 同样是我们熟悉的：`Failed to allocate a 3855012 byte allocation with 3329480 free bytes and 3MB until OOM`。
下面做个总结，OutOfMemoryError 异常原因有三大类：

1. 申请的数量超出阈值
2. 物理内存超过上限，包括堆、栈的硬编码阈值和物理内存剩余大小
3. 虚拟内存地址超出范围，例如 32 位 CPU 或应用的上限是 4GB

第一条不常见，第二条主要是对象泄露和大内存分配导致（一般是大图），我们通过类似 LeakCanary 方案和修改图片库配置来监控和优化。
而第三条才是目前线上大多数 OOM 异常的原因，收集这些 OOM 的数据发现它们的 Java 堆和 Native 大小都很正常，而虚拟内存大小都接近 4GB，这也从侧面印证了这一结论。虚拟内存实际上是通过 mmap/munmap、malloc/free 系列库函数进行分配和释放的，由此我们开发了内存监控工具 HiMem。

#### HiMem 原理
HiMem 是针对 Android 系统开发的内存使用监控与分析套件，目前支持 mmap/munmap/malloc/calloc/realloc/free 等库函数的监控，同时提供高性能的 Java 层和 Native 层调用栈捕获能力，整体架构如下图。

<img src="https://zkwlx.github.io/HiMem/docs/himem1.png" width="800" alt="HiMem 架构" align=center />

从图中可以看出 HiMem 核心主要有三点：Hook 内存分配的库函数；捕获堆栈从而追踪调用来源；日志分析。
##### 库函数 HOOK
由于 mmap 等内存分配函数都是 libc 提供的库函数，所以采用稳定性较高的 GOT/PLT Hook 方案即可满足需求，该方案的开源实现很多，最终选择使用业内比较成熟的爱奇艺开源的 [xHook](https://github.com/iqiyi/xHook)。
GOT/PLT Hook 的原理简单来说就是通过修改加载到内存中的 ELF（也就是 .so）文件里的 .plt/.got 段，将目标函数的地址替换为我们自己的函数地址从而达到 Hook 的目的。但实现细节还是很复杂的，感兴趣的同学可以参考 xHook 作者的文章：[Android PLT Hook 概述](https://github.com/iqiyi/xHook/blob/master/docs/overview/android_plt_hook_overview.zh-CN.md)
实践过程中遇到两个严重的问题，一是无法 hook APK 里自带的 so 库，二是无法 hook 线程退出的 munmap 行为。
###### 无法 hook APK 自带 so 文件
通过 /proc/pid/maps 文件可以查看进程中所有内存映射的地址、权限、文件等信息，Android 系统将 so 库加载到内存是通过 dlopen() 实现，而 dlopen 会将 so 库 mmap 到内存中，但 APK 中的 so 库不是这样，他是直接将 base.apk 文件映射到内存中，如下图：

<img src="https://zkwlx.github.io/HiMem/docs/maps.png" width="900" alt="maps 示例" align=center />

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
pthread_exit() 包含各种清理逻辑，如相关对象的析构、munmap 之前申请的信号处理栈等内存（这些内存很小 1KB 级别），唯独没发现栈空间的 munmap，但找到一处可疑的地方 `_exit_with_stack_teardown(thread->mmap_base, thread->mmap_size)`，这里的参数 mmap_base 是栈的基地址，mmap_size 则是栈大小，继续跟进：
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
Java 层获取线程调用栈虽然很方便，但不适合 HiMem，一方面是性能原因，虽然获取自己线程的调用栈不用挂起线程（获取其他线程栈就需要挂起），但 mmap 的回调很频繁，而 Java 层又是通过 Native 实现获取调用栈的，所以需要两次 Java 层到 JNI 的调用，性能可想而知；另一方面也是最重要的，稳定性很差，在实验中不是递归栈溢出就是段错误。那有没有只在 Native 层就可以获取 Java 栈的方法，Facebook 的 [prolifo](https://github.com/facebookincubator/profilo) 给出了答案。
在介绍 profilo 的实现原理之前，先看下 ART 是如何实现获取 Java 调用栈的，我们从 Thread.getStackTrace() 开始：

<img src="https://zkwlx.github.io/HiMem/docs/stackTrace1.png" height="600" alt="jvm 调用流程1" align=center />

从 Java 层一步步走到 JNI 层的 GetThreadStack()，这里会判断获取的是当前线程栈还是其他线程栈，如果是其他线程就需要将目标线程挂起（性能影响很大），然后统一通过 Thread::CreateInternalStackTrace() 获取调用栈，继续往下：

<img src="https://zkwlx.github.io/HiMem/docs/stackTrace2.png" width="700" alt="jvm 调用流程2" align=center />

核心实现在 StackVisitor::WalkStack() 中，WalkStack() 中通过 Thread 对象获取当前线程的 ManagedStack，ManagedStack 是一个单链表，它保存了当前的 ShadowFrame（解释执行） 或者 QuickFrame（AOT 执行） 栈指针，先依次遍历 ManagedStack 链表，然后遍历其内部的 ShadowFrame 或者 QuickFrame 就能够得到一个 ArtMethod 数组（即调用栈），ManagedStack 的遍历过程如下图：

<img src="https://zkwlx.github.io/HiMem/docs/stackTrace3.jpg" width="700" alt="图片来源 Android 开发高手课" align=center />

之后将 ArtMethod 数组转换成 StackTraceElement 数组并返回给调用者。

到此，Java 层的调用栈捕获原理分析完了，那么 profilo 是怎么实现纯 C 层且无需暂停目标线程就可以获取调用栈的，通过之前 Java 层的分析得知，持有调用栈的入口是 ManagedStack，所以理论上只要能够拿到 ManagedStack 的指针，就可以在 C 层遍历出调用栈，而 ManagedStack 是在 Thread 中持有的，所以首先要解决的是如何得到当前线程的 C 层 Thread 对象，再快速回顾下线程创建的源码：
``` cpp
void Thread::CreateNativeThread(JNIEnv* env, jobject java_peer, size_t stack_size, bool is_daemon) {
    pthread_create_result = pthread_create(&new_pthread, &attr, Thread::CreateCallback, child_thread);
...
}
// ⬇️
void* Thread::CreateCallback(void* arg) {
    CHECK(self->Init(runtime->GetThreadList(), runtime->GetJavaVM(), self->tlsPtr_.tmp_jni_env));
...
}
// ⬇️
bool Thread::Init(ThreadList* thread_list, JavaVMExt* java_vm, JNIEnvExt* jni_env_ext) {
#ifdef __BIONIC__
  __get_tls()[TLS_SLOT_ART_THREAD_SELF] = this;
#else
  Thread::self_tls_ = this;
...
}
```
子线程创建后会回调其 Thread::Init() 方法，Init() 方法中通过 `__get_tls()[TLS_SLOT_ART_THREAD_SELF]` 保存对 Thread 的引用，是不是有些眼熟，之前 hook pthread_exit 时就用到过 __get_tls，只不过当时用到的索引是 TLS_SLOT_THREAD_ID = 1，而这次的索引是 TLS_SLOT_ART_THREAD_SELF = 7。
所以以同样的方式可以拿到 Thread 对象的指针，但新的问题来了，上文所涉及到的对象包括 Thread、ManagedStack、ArtMethod 等都是隐藏的（没有在 ndk 中提供），我们已经得到 Thread 对象的指针，有什么办法解析里面的内容吗，聪明的你可能已经发现这个情景和之前 hook pthread_exit 时遇到的问题一样，没错，profilo 也是通过指针偏移的方式解析 Thread、ManagedStack 等类从而得到堆栈数据的，但由于这些类的复杂度比 pthread_internal_t 高出许多，实现起来非常繁杂枯燥，并且不同系统版本的类结构有所不同，所以 profilo 只提供了 Android 5.0~9.0 的实现。细节就不在这里列出了，感兴趣的同学可以参考 [9.0 的实现](https://github.com/facebookincubator/profilo/blob/master/cpp/profiler/unwindc/android_900/arm/unwinder.h#L680)。

Profilo 的这个实现性能非常好，可以看下测试数据：

<img src="https://zkwlx.github.io/HiMem/docs/stack_vs.png" width="900" alt="耗时性能对比" align=center />

上图的数据是两次 Java 常规获取堆栈方式和两次 Profilo 获取堆栈方式的每次耗时，单位是纳秒。

如此一来，我们通过 HiMem 就可以拿到应用运行时内存分配和调用栈的日志了，为了方便分析，还开发了日志解析模块 HiMemAnalyzer。
##### 日志解析
拿到 .himem 格式的日志后（其实就是文本格式）需要进行解析，做数据分析最合适的语言自然是 Python，HiMemAnalyzer 用的是个人比较顺手的开源库 [Bokeh](https://github.com/bokeh/bokeh)，详细用法可以参考官方文档。HiMemAnalyzer 还提供了简单的聚类算法，例如 mmap 的 length、proc、flag 参数和堆栈一致就聚成一类。下面根据真实案例详细介绍下。
#### 案例分析
HiMem 上线后发现了很多问题，下面找两个典型案例分享下。
##### 案例一：数据库 CursorWindow
对数据库的任何读写操作都需要 Cursor 对象，而 Cursor 所查询的数据保存在 CursorWindow 中，CursorWindow 通过 mmap 分配内存，默认 8MB，Cursor close 时会 munmap 这块内存，所以如果没有及时 close，会造成大量的内存泄露。

<img src="https://zkwlx.github.io/HiMem/docs/case1.png" width="700" alt="案例1" align=center />

图中密集的锯齿线就是 CursorWindow 的创建和销毁，可见 Cursor 的使用是非常频繁的。
##### 案例二：获取应用列表
首先看一个代码示例：
``` java
final PackageManager pm = context.getPackageManager();
List<ApplicationInfo> packages = pm.getInstalledApplications(PackageManager.GET_META_DATA);
for (ApplicationInfo packageInfo : packages) {
    String name = packageInfo.loadLabel(pm).toString();
}
```
这段逻辑是获取手机所有已安装应用的名字，看似人畜无害实则不然。因为要获取已安装应用的名字，需要将该应用的 base.apk 映射到内存并将其 label 信息解析出来，而映射方式就是 mmap，虽然很快就会 munmap，但内存的波动很大（虚拟内存）。

<img src="https://zkwlx.github.io/HiMem/docs/case2.png" width="700" alt="案例2" align=center />

图中为了获取 Settings.apk 的名字映射了 60MB 的内存，而大厂的应用都是遍历所有 APK 的操作，细思极恐。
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
