#### 前言
Android 应用的内存优化一直是工程师们关心的主题之一，本文是笔者对近期优化工作的心得总结，希望能够帮助到大家。
#### 应用在内存中的布局
首先我们先看下应用是如何启动的：

1. 用户在 Launcher 中点击一个应用，触发一个 startActivity() 操作
2. startActivity 的消息最终会发给 system_server 进程，system_server 进程中运行着多个 Service，其中 ActivityManagerService 收到消息后通过 socket 告知 Zygote 进程
3. **Zygote 进程收到消息后通过 fork 自己创建应用进程**
4. 应用进程启动后实例化 ActivityThread 并执行 main() 函数，之后就是上层的初始化逻辑了

这里重点是第三步（Zygote 进程是 Android 系统启动时通过命令 /system/bin/app_prcess 创建的，是所有应用进程的孵化器）。熟悉 Linux 的同学都了解 fork 采用的是写时复制的策略来提高创建进程的效率，换句话说刚 fork 出来的子进程与父进程共享同一块物理内存（虚拟地址不同，物理地址相同），只有当子进程对内存有写操作时才会发生拷贝操作。
通过分析 [app_main.cpp](https://cs.android.com/android/platform/superproject/+/master:frameworks/base/cmds/app_process/app_main.cpp) 和 [AndroidRuntime.cpp](https://cs.android.com/android/platform/superproject/+/master:frameworks/base/core/jni/AndroidRuntime.cpp) 得知，Zygote 进程执行 main() 函数时会创建 AndroidRuntime 类，并执行 `runtime.start("com.android.internal.os.ZygoteInit", args, zygote)` 方法，start 方法会创建并启动 ART 虚拟机，然后执行 [com.android.internal.os.ZygoteInit.main\(\)](https://cs.android.com/android/platform/superproject/+/master:frameworks/base/core/java/com/android/internal/os/ZygoteInit.java;l=863) 方法，ZygoteInit 里会循环监听 fork 的消息，也就是说`新的子进程和父进程"共享"一个初始化好的 ART 虚拟机`（写时复制），这样既节省了创建和启动虚拟机的时间，也节省了内存。

应用进程对内存的操作都是针对虚拟内存的，操作系统会择机（缺页中断）分配物理内存对应到虚拟内存，所以下文所说的内存都是指虚拟内存。
一个应用启动后的内存布局如下图：
![9a1adb5ae8f3dee5f81e4d8e4daa3c10.png](evernotecid://7E82FD8C-3F83-4ED0-85FE-444FDA330599/appyinxiangcom/17779727/ENResource/p1464)@h=400
其中 .bss .data .text 段是二进制可执行文件加载到内存所占的空间，用户栈由系统控制，运行时堆和内存映射区则是运行时应用动态分配的内存，所以通常来说内存优化主要是针对运行时堆和内存映射区的优化。
#### 应用如何分配内存
应用通过 libc.so 提供的库函数行内存分配，例如：mmap/munmap、malloc/calloc/realloc/free、brk/sbrk 等，而这些库函数又是通过系统调用 mmap/munmap、brk/sbrk 实现。
这些调用根据自己的算法作用到进程内存的不同区域，总结如下图：
![5c8a2d2191330d73e28dd74fa35c5057.png](evernotecid://7E82FD8C-3F83-4ED0-85FE-444FDA330599/appyinxiangcom/17779727/ENResource/p1465)@h=450
其中 mmap 函数只是在虚拟内存地址上映射，并不一定真正分配物理内存，只有当真正需要时（缺页中断）才申请物理内存。
malloc 系列函数内部会管理一系列内存块对象，分配和释放首先作用在块对象上，当没有空闲块时才通过系统调用申请内存，malloc 函数同时支持 mmap 和 brk 两种申请方式，当分配大块内存时（默认大于 256KB）使用 mmap，其他情况使用 brk。
> 这里没有讨论虚拟机的内存分配，因为其本质上也是通过库函数实现，只是在库函数上面又封装了一系列分配器。

#### Android 与 Linux 在内存管理上的区别
##### 交换空间 Swap
早期 Android 系统没有 swap，因为在 Android 上存储器频繁写入会缩短存储媒介的寿命。但在 Android 4.4 版本增加了内核交换守护进程（kswapd）和 zRAM，其目的是实现一个内存 Swap，简单说就是在内存开辟一块 swap 空间，内存不足时将缓存的脏页压缩并移动到 zRAM 区（时间换空间）。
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
内存占用并不是越低越好，充分的利用内存可以提升应用的各方面性能，我们要优化的是不合理的内存占用，不合理的内存占用导致的最直接的问题就是 OutOfMemoryError 崩溃。
翻看 ART 源码会发现，触发 OOM 异常的入口比较固定，如图所示：
![6b2f16590a717732b44b600be075865d.png](evernotecid://7E82FD8C-3F83-4ED0-85FE-444FDA330599/appyinxiangcom/17779727/ENResource/p1466)
其中 **[art/runtime/runtime.cc](https://cs.android.com/android/platform/superproject/+/master:art/runtime/runtime.cc?q=Ljava%2Flang%2FOutOfMemoryError;)** 里的三处分别是栈溢出、OOM 抛出两次、Exception 类分配失败的特殊情况，这里不做分析。
而 **art/runtime/string_builder_append.cc** 是字符数组大小超过 int32 的最大范围时主动抛出的 OOMError，也不常见。
**art/dex2oat/driver/compiler_driver.cc** 是执行 dex2oat 时 抛出的 OOMError，同样不常见。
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
刚才说到除了创建线程，Thread::ThrowOutOfMemoryError 方法还有其他地方会用到，最典型的就是 [art/runtime/gc/heap.cc](https://cs.android.com/android/platform/superproject/+/master:art/runtime/gc/heap.cc;l=1408;drc=master?q=Ljava%2Flang%2FOutOfMemoryError;)，通过 heap.cc 的路径可以猜到这个类是 ART 虚拟机的堆内存管理模块，包括分配和 GC。源码逻辑比较复就不贴了，简单总结就是如果 Heap 分配内存异常，则手动触发一次 GC 再尝试分配（这里的分配方式就是上文介绍的那几种分配器），如果还失败就会调用当前线程的 Thread::ThrowOutOfMemoryError 方法，其 msg 同样是我们熟悉的：`Failed to allocate a 3855012 byte allocation with 3329480 free bytes and 3MB until OOM`。
下面做个总结，OutOfMemoryError 异常原因有三大类：

1. 申请的数量超出阈值
2. 物理内存超过上限，包括堆、栈的硬编码阈值和物理内存剩余大小
3. 虚拟内存地址超出范围，例如 32 位 CPU 或应用的上限是 4GB

第一条不常见，第二条主要是对象泄露和大内存分配导致（一般是大图），我们通过类似 LeakCanary 方案和修改图片库配置来监控和优化。
而第三条才是目前线上大多数 OOM 异常的原因，收集这些 OOM 的数据发现它们的 Java 堆和 Native 大小都很正常，而虚拟内存大小都接近 4GB，这也从侧面印证了这一结论。虚拟内存实际上是通过 mmap/munmap、malloc/free 系列库函数进行分配和释放的，由此开发了内存监控工具 HiMem。
#### 参考
* 《深入理解 Android：Java 虚拟机 ART》
* 《最强 Android 书 架构大剖析》
* 《深入理解计算机系统》
* 《深入 Linux 内核架构》