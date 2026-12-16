# 🌟总结

## PLT hook

Android 的 PLT hook 改写调用方 GOT 中保存的函数指针。以 `malloc` 为例，PLT 跳板每次调用都读取对应的指针，因此同一条调用指令可以转到 `my_malloc`。

## inline hook

inline hook主要是通过修改函数指令来实现的。

函数调用 `malloc` 时，会执行其入口处的机器指令。Inline hook 把入口处的部分指令替换成跳转指令，让程序跳到自定义函数执行。

被覆盖的指令会保存到跳板（trampoline）中，并做必要修正。如果需要调用原来的 `malloc`，就先执行跳板中的指令，再跳回 `malloc` 未被覆盖的部分继续执行。

在 C/C++ 源码中，`asm` 可以用来写汇编指令或定义入口标签。写在函数声明末尾时，`asm` 指定该函数在汇编中使用的符号名。运行时，CPU 进入跳板后会顺序执行其中的机器指令，最后由分支指令跳回原函数体。

> `asm` 是 C++ 关键字，不属于标准库。编译器直接识别它，使用时无需包含头文件。

原malloc函数指令示意：

```
内存地址      指令含义（示意，并非 malloc 的真实实现）
0x1000       保存某个寄存器
0x1004       调整栈空间
0x1008       检查申请的内存大小
0x100C       ……后续分配逻辑……
```

这里 `0x1000` 就是 `malloc` 的入口地址。调用 `malloc` 时，程序取得这个地址（可能经过 PLT/GOT），让 CPU 从这里开始执行。

Inline hook 就是在这个起点改指令：

```
修改前：
0x1000       保存某个寄存器
0x1004       调整栈空间
……

修改后：
0x1000       跳转到 my_malloc
……          （跳转指令可能覆盖原来的多条指令）
```

这样，程序虽然仍然调用原来的 `malloc` 地址，但 CPU 一到入口，就会按照修改后的指令跳到 `my_malloc`。

## 两者对比

假设 `libA.so` 和 `libB.so` 都通过各自的 PLT 调用 `libc.so` 中的同一个 `malloc`。

| 对比项         | PLT Hook                                                     | Inline Hook                                                  |
| -------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 哪些调用受影响 | 如果只改 `libA.so` 的表项，只有经过该表项的调用会进入 `my_malloc`。`libB.so` 仍通过自己的表项调用原函数。 | 两个模块的调用都会进入 `my_malloc`。直接调用或通过函数指针调用时，只要执行到被改写的入口，也会进入 Hook。 |
| 优点           | 容易按调用方限定范围，例如只统计 `libA.so` 的分配。替换的是函数指针，无需搬移机器指令。 | 改一处入口就能覆盖多个调用方，也能拦截模块内部直接跳到该入口的调用。 |
| 缺点           | 要覆盖多个模块，需要逐个处理对应的 GOT 表项。绕过这些表项的调用会漏掉。 | 实现依赖 CPU 架构，搬到跳板的指令若使用相对地址，可能需要修正。只想观察一个调用方时，还要额外筛选。 |

# 动态链接和静态链接

- 静态链接发生在构建阶段。链接器从静态库（`.a`）中取出所需的目标文件，把其中的代码合并到最终的可执行文件或共享库中。

  - 在编译的时候就明确函数相对地址

- 动态链接时，函数的实现保留在单独的共享库（`.so`）中。调用方保留对函数的引用，运行时由动态链接器找到函数的实际地址。


# 代码

`libtest-hook.so` 的源码片段如下。

```c++
#include "TestHook.h"

namespace mezzsy {

void testHook(int &out) {
  int *i = new int(123);
  out = *i;
  delete i;
}

}  // namespace mezzsy 
```

# ELF

## 概述

ELF（Executable and Linkable Format）是一种行业标准的二进制数据封装格式，主要用于封装可执行文件、动态库、object 文件和 core dumps 文件。

其中最重要的部分是：SHT（section header table）、PHT（program header table）。

- SHT：ELF 以 section 为单位来组织和管理各种信息。ELF 使用 SHT 来记录所有 section 的基本信息。主要包括：section 的类型、在文件中的偏移量、大小、加载到内存后的虚拟内存相对地址、内存中字节的对齐方式等。比较重要，且和 hook 关系比较大的几个 section 是：
  - `.dynstr`：保存了所有的字符串常量信息。
  - `.dynsym`：保存了符号（symbol）的信息（符号的类型、起始地址、大小、符号名称在 `.dynstr` 中的索引编号等）。函数也是一种符号。
  - `.text`：程序代码经过编译后生成的机器指令。
  - `.dynamic`：供动态链接器使用的各项信息，记录了当前 ELF 的外部依赖，以及其他各个重要 section 的起始位置等信息。
  - `.got`：Global Offset Table。用于记录外部调用的入口地址。动态链接器（linker）执行重定位（relocate）操作时，这里会被填入真实的外部调用的绝对地址。
  - `.plt`：Procedure Linkage Table。外部调用的跳板，主要用于支持 lazy binding 方式的外部调用重定位。（Android 目前只有 MIPS 架构支持 lazy binding）
  - `.rel.plt`：对外部函数直接调用的重定位信息。
  - `.rel.dyn`：除 `.rel.plt` 以外的重定位信息。（比如通过全局函数指针来调用外部函数）
- PHT：ELF 被加载到内存时，是以 segment 为单位的。一个 segment 包含了一个或多个 section。ELF 使用 PHT 来记录所有 segment 的基本信息。主要包括：segment 的类型、在文件中的偏移量、大小、加载到内存后的虚拟内存相对地址、内存中字节的对齐方式等。

## 连接视图（Linking View）和执行视图（Execution View）

- 连接视图：ELF 未被加载到内存执行前，以 section 为单位的数据组织形式。
- 执行视图：ELF 被加载到内存后，以 segment 为单位的数据组织形式。

hook 操作，属于动态形式的内存操作，因此主要关心的是执行视图，即 ELF 被加载到内存后，ELF 中的数据是如何组织和存放的。

## .dynamic section

这是一个十分重要和特殊的 section，其中包含了 ELF 中其他各个 section 的内存位置等信息。在执行视图中，总是会存在一个类型为 `PT_DYNAMIC` 的 segment，这个 segment 就包含了 .dynamic section 的内容。

无论是执行 hook 操作时，还是动态链接器执行动态链接时，都需要通过 `PT_DYNAMIC` segment 来找到 .dynamic section 的内存位置，再进一步读取其他各项 section 的信息。

libtest-hook.so 的 .dynamic section：

```
> readelf64 -d libtest-hook.so

Dynamic section at offset 0x2eb60 contains 26 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libm.so]
 0x0000000000000001 (NEEDED)             Shared library: [libdl.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so]
 0x000000000000000e (SONAME)             Library soname: [libtest-hook.so]
 0x000000000000001a (FINI_ARRAY)         0x2d048
 0x000000000000001c (FINI_ARRAYSZ)       16 (bytes)
 0x0000000000000004 (HASH)               0x228
 0x000000006ffffef5 (GNU_HASH)           0xbb0
 0x0000000000000005 (STRTAB)             0x3600
 0x0000000000000006 (SYMTAB)             0x15a8
 0x000000000000000a (STRSZ)              5616 (bytes)
 0x000000000000000b (SYMENT)             24 (bytes)
 0x0000000000000003 (PLTGOT)             0x2fd40
 0x0000000000000002 (PLTRELSZ)           1464 (bytes)
 0x0000000000000014 (PLTREL)             RELA
 0x0000000000000017 (JMPREL)             0xc5f8
 0x0000000000000007 (RELA)               0x4ee8
 0x0000000000000008 (RELASZ)             30480 (bytes)
 0x0000000000000009 (RELAENT)            24 (bytes)
 0x000000000000001e (FLAGS)              BIND_NOW
 0x000000006ffffffb (FLAGS_1)            Flags: NOW
 0x000000006ffffffe (VERNEED)            0x4ea8
 0x000000006fffffff (VERNEEDNUM)         2
 0x000000006ffffff0 (VERSYM)             0x4bf0
 0x000000006ffffff9 (RELACOUNT)          886
 0x0000000000000000 (NULL)               0x0
```

# PLT hook

## PLT 和 GOT 的内容与写入时机

| 表 | 存什么 | 什么时候写入 |
| --- | --- | --- |
| PLT（Procedure Linkage Table，过程链接表） | 可执行的跳板指令。`malloc@plt` 负责从 GOT 读取地址，再跳到该地址执行。 | **链接时**，链接器生成跳板指令，写入调用方 ELF 的 `.plt` 节。 |
| GOT（Global Offset Table，全局偏移表） | 函数或数据的地址。本例中，`malloc` 对应的表项保存它的运行时地址。 | **链接时**，链接器为 `malloc` 分配表项并生成重定位记录。**加载时**，Android 动态链接器解析 `malloc`，把实际地址写入内存中的表项。 |

## 函数调用基本原理

假设一个 Android 原生可执行文件在 `main` 中调用 `malloc(4)`，且这次调用经过 PLT。把同一次调用在 Hook 前后各走一遍：

```text
Hook 前：main → .plt 中的 malloc@plt 跳板 → 从 .got 或 .got.plt 读取指针 → libc.so 中的 malloc
Hook 后：main → .plt 中的 malloc@plt 跳板 → 从同一表项读取指针          → my_malloc
```

1. **`main` 调用跳板。** 链接生成可执行文件时，链接器已经确定 `malloc@plt` 在文件映像中的位置，因此可以生成跳到该入口的调用指令。
2. **跳板读取函数指针。** `.plt` 中存放可执行指令。轮到 `malloc@plt` 执行时，它从调用方的 GOT 表项读取一个地址。根据链接布局，这个表项可能在 `.got` 或 `.got.plt` 中。
3. **CPU 跳到指针指向的函数。** Android 动态链接器在加载时已把解析到的 `malloc` 地址填入表项，所以正常调用会进入 `libc.so` 的 `malloc`。PLT hook 把表项的值换成 `my_malloc` 的地址，下一次经过这个跳板的调用就会进入 `my_malloc`。

这个表项属于**发起调用的 ELF 模块**。上图的调用方是 `main` 所在的可执行文件。下文的 `readelf` 输出取自另一个调用方 `libtest-hook.so`，其中的偏移都属于这个 `.so`。改写它的表项，只会影响经过该表项的调用。

### 🌟小结

由于编译链接时，调用方不确定目标函数的绝对地址，所以通过跳板（PLT表）从 GOT 表项中读取地址，再跳转到该地址。GOT表存放的是实际运行地址，在动态链接时写入。

### GOT 已经保存了函数地址，为什么还要经过 PLT？

**GOT 负责存地址，PLT 提供“读出地址再跳转”的指令。** 以 Android ARM64 为例，`main` 里的 `bl malloc@plt` 是一条直接调用指令，只会跳到指定位置。到了 `malloc@plt`，跳板才从 GOT 表项中读出 `malloc` 的地址，再跳到该地址执行。

调用点也可以自己从 GOT 读取函数地址，再通过寄存器间接调用。采用 PLT 的好处是，同一个模块里多处调用 `malloc` 时，每处只需一条 `bl malloc@plt`，读取 GOT 和跳转的指令可以共用一份。即使 Android 在加载时就填好了 GOT，这段跳板仍然有用。

如果 `main` 直接通过 GOT 调用 `malloc(4)`，调用点的 ARM64 指令可以写成这样：

```asm
mov  x0, #4                        // 第一个参数：申请 4 字节
adrp x16, :got:malloc              // x16 = malloc 的 GOT 表项所在页的地址
ldr  x16, [x16, :got_lo12:malloc]  // 加上页内偏移，从表项读出 malloc 的函数地址
blr  x16                           // 保存返回地址，调用 x16 指向的 malloc
```

这里的 `ldr` 完成了一次内存读取。执行完它，`x16` 中就是 `malloc` 在本次进程中的实际地址。`blr` 把下一条指令的地址存入 `x30`，因此 `malloc` 返回后会回到 `main` 的调用点之后，返回的内存指针位于 `x0`。

同样是 `malloc(4)`，经过 PLT 时，调用点和跳板各自执行的伪代码如下。

```text
main 的调用点：
    x0 = 4
    bl malloc@plt             // 调用跳板，把下一条指令的地址保存到 x30
    result = x0               // malloc 返回后，从这里继续

malloc@plt 跳板：
    x17 = 读取 GOT 中 malloc 表项的值
    br x17                    // 跳到 malloc，保留 x30 中的返回地址
```

这里跳板用 `br`，因为 `main` 的 `bl` 已经保存了返回地址。`malloc` 执行完毕后直接返回 `main`。同一模块中的其他调用点也可以用一条 `bl malloc@plt` 复用这个跳板。

## PLT hook具体实现

### 基本思路

PLT hook基本思路就是将GOT表中的目标函数地址修改为hook函数地址。

### 计算绝对地址

1. 获取目标so的基地址
   在进程的内存空间中，各种 ELF 的加载地址是随机的，只有在运行时才能拿到加载地址，也就是基地址。调用 `dl_iterate_phdr`来获取基地址。

2. 找到目标 so 的动态段

   第 1 步中的目标 so 是发起调用的模块。`dl_iterate_phdr` 的回调还会提供它的程序头表，从中找到类型为 `PT_DYNAMIC` 的程序头，就能读取这个模块在内存中的动态链接信息。

3. 按函数名找到对应的 PLT 重定位记录

   通过动态段中的 `DT_JMPREL` 找到 PLT 重定位表。每条记录的 `r_info` 包含符号索引，按索引查动态符号表，再用符号的 `st_name` 查动态字符串表，就能读出函数名。函数名与目标匹配的 `JUMP_SLOT` 记录给出了要找的 GOT 表项。

4. 计算 GOT 表项的绝对地址

   取匹配记录的 `r_offset`，用第 1 步得到的加载基址 `dlpi_addr` 加上它，就得到 GOT 表项在当前进程中的地址。**从这个地址读出的指针**，才是调用方当前使用的函数地址。（注意，这里计算的是 GOT 表项自身的地址，这个地址存放的是目标函数的绝对地址）

5. 明确 Hook 要替换的值

   对可写的 GOT 表项，先保存原函数指针，再把表项的值替换为签名相同的 Hook 函数指针。下次调用时，PLT 跳板仍读取同一个表项，随后跳到 Hook 函数。若表项受 RELRO 只读保护，直接写入会触发写保护。

#### 内存访问权限

如果要执行 hook，就需要写入的权限，可以使用 `mprotect` 来完成：

```
#include <sys/mman.h>
int mprotect(void *addr, size_t len, int prot);
```

注意修改内存访问权限时，只能以“页”为单位。

#### GOT 表项与指令缓存

PLT 跳板执行的是 `.plt` 中的指令，读取的是 GOT 中的指针数据。下方示例调用了 `__builtin___clear_cache`。仅更新 GOT 指针时无需清理指令缓存。指令缓存的一致性问题出现在改写机器指令的场景，例如前面介绍的 inline hook。

#### 完整代码

```c++
void testPltHook() {
#ifdef ANDROID
  SY_LOG("hook前：");
  int i;
  testHook(i);
  SY_LOG("testPltHook i=%d", i);

  pltHookMalloc();

  SY_LOG("hook后：");
  testHook(i);
  SY_LOG("testPltHook i=%d", i);

#endif
}

#define PAGE_START(addr) ((addr) & PAGE_MASK)
#define PAGE_END(addr) (PAGE_START(addr) + PAGE_SIZE)

static void * my_malloc(size_t size) {
  SY_LOG("my_malloc size=%zu", size);
  return malloc(size);
}

static int LoadedSoCallback(dl_phdr_info *info, size_t size, void *data) {
  std::string so_name = info->dlpi_name;
  if (ends_with(so_name, "libtest-hook.so")) {
    SY_LOG("找到libtest-hook.so address=%llu", info->dlpi_addr);
    // 获取绝对地址
    uintptr_t base_addr = info->dlpi_addr;
    uintptr_t address = base_addr + 0x2fef8;
    // 赋予读写权限
    // #include <sys/mman.h>
    mprotect((void *)PAGE_START(address), PAGE_SIZE, PROT_READ | PROT_WRITE);
    // 替换地址
    *(void **)address = (void *)my_malloc;
    // 清除指令缓存
    __builtin___clear_cache((char *) PAGE_START(address), (char *) PAGE_END(address));
  }
  return 0;
}

void pltHookMalloc() {
  SY_LOG("开始plt hook");
  // #include <link.h>
  dl_iterate_phdr(LoadedSoCallback, nullptr);
}
```

```
2023-07-31 11:40:50.400 28194-28194/com.mezzsy.myapplication I/NDK_DEMO: hook前：
2023-07-31 11:40:50.401 28194-28194/com.mezzsy.myapplication I/NDK_DEMO: testPltHook i=123
2023-07-31 11:40:50.401 28194-28194/com.mezzsy.myapplication I/NDK_DEMO: 开始plt hook
2023-07-31 11:40:50.401 28194-28194/com.mezzsy.myapplication I/NDK_DEMO: 找到libtest-hook.so address=522285015040
2023-07-31 11:40:50.401 28194-28194/com.mezzsy.myapplication I/NDK_DEMO: my_malloc size=128
2023-07-31 11:40:50.401 28194-28194/com.mezzsy.myapplication I/NDK_DEMO: hook后：
2023-07-31 11:40:50.401 28194-28194/com.mezzsy.myapplication I/NDK_DEMO: my_malloc size=4
2023-07-31 11:40:50.401 28194-28194/com.mezzsy.myapplication I/NDK_DEMO: testPltHook i=123
```



# 动态链接器（linker）

安卓中的动态链接器程序是 linker。动态链接（比如执行 dlopen）的大致步骤是：

1. 检查已加载的 ELF 列表。（如果 libtest-hook.so 已经加载，就不再重复加载了，仅把 libtest-hook.so 的引用计数加一，然后直接返回。）

2. 从 libtest-hook.so 的 .dynamic section 中读取 libtest-hook.so 的外部依赖的 ELF 列表，从此列表中剔除已加载的 ELF，最后得到本次需要加载的 ELF 完整列表（包括 libtest-hook.so 自身）。

3. 逐个加载列表中的 ELF。加载步骤：

   - 用 mmap 预留一块足够大的内存，用于后续映射 ELF。（MAP_PRIVATE 方式）

   - 读 ELF 的 PHT，用 mmap 把所有类型为 PT_LOAD 的 segment 依次映射到内存中。

   - 从 .dynamic segment 中读取各信息项，主要是各个 section 的虚拟内存相对地址，然后计算并保存各个 section 的虚拟内存绝对地址。

   - 执行重定位操作（relocate），这是最关键的一步。重定位信息可能存在于下面的一个或多个 secion 中：.rel.plt, .rela.plt, .rel.dyn, .rela.dyn, .rel.android, .rela.android。动态链接器需要逐个处理这些 .relxxx section 中的重定位诉求。根据已加载的 ELF 的信息，动态链接器查找所需符号的地址（比如 libtest-hook.so 的符号 malloc），找到后，将地址值填入 .relxxx 中指明的目标地址中，这些“目标地址”一般存在于.got 或 .data 中。

   - ELF 的引用计数加一。

4. 逐个调用列表中 ELF 的构造函数（constructor），这些构造函数的地址是之前从 .dynamic segment 中读取到的（类型为 DT_INIT 和 DT_INIT_ARRAY）。各 ELF 的构造函数是按照依赖关系逐层调用的，先调用被依赖 ELF 的构造函数，最后调用 libtest-hook.so 自己的构造函数。（ELF 也可以定义自己的析构函数（destructor），在 ELF 被 unload 的时候会被自动调用）
     等一下！我们似乎发现了什么！再看一遍重定位操作（relocate）的部分。难道我们只要从这些 .relxxx 中获取到“目标地址”，然后在“目标地址”中重新填上一个新的函数地址，这样就完成 hook 了吗？也许吧。

# inline hook

## 函数入口和跳板分别存放什么

以 Android 上的 `malloc(4)` 为例。进入 `libc.so` 的 `malloc` 时，CPU 从函数入口开始执行机器指令。Inline hook 改写这个入口处的一段指令，使执行流转到签名相同的 `my_malloc`。如果 `my_malloc` 还要使用原来的内存分配逻辑，就需要一个能调用原实现的入口。

| 位置 | 存放的内容 | 何时确定 |
| --- | --- | --- |
| `malloc` 入口 | 原本是 `malloc` 开头的机器指令，安装 Hook 后是转向 `my_malloc` 的指令。 | 原指令随 `libc.so` 构建生成，入口的实际地址在加载时确定，入口指令在安装 Hook 时改变。 |
| `my_malloc` | 自定义函数的代码，接收原调用方传入的 `size_t` 参数，并按原签名返回指针。 | 随定义它的模块构建生成。 |
| 原函数跳板（trampoline） | 执行与原入口被覆盖部分等价的指令，并衔接 `malloc` 剩余的代码。 | 安装 Hook 时准备，供 `my_malloc` 调用原实现。 |

## 具体实现

1. inline hook 时，把目标函数入口处的若干条指令改成跳转到 Hook 函数的指令。以后调用目标函数，CPU 一到入口就会转去执行 Hook 函数。
2. Hook 函数需要调用原实现时，它调用原函数跳板（trampoline）。跳板执行与被覆盖指令等价的逻辑，再跳到原函数中第一条未被覆盖的指令，从那里继续执行。

这样就避开了已经改写的入口。要是 Hook 函数直接调用原入口，又会跳回 Hook 函数，形成递归。

### 指令读取

ShadowHook 读取函数指令，用的就是 **C 的内存读取**。在 Android ARM64 上，一条指令占 4 字节。拿到函数入口地址 `target_addr` 后，读取第一条指令的核心代码可以写成：

```
// target_addr 是当前进程中目标函数的入口地址，所在内存可读
uint32_t first_instruction = *(const uint32_t *)target_addr;
```

`(const uint32_t *)target_addr` 把入口地址当作指向 32 位数据的指针，前面的 `*` 表示读取该地址处的 4 字节。例如，入口处的字节是 `00 04 00 11`，在小端 ARM64 上读出的值就是 `0x11000400`，对应指令 `add w0, w0, #1`。这次读取只会得到机器码，不会执行加法。

### 被覆盖的指令怎样执行，剩余的指令怎样接上？

`my_malloc` 通过与 `malloc` 签名一致的函数指针调用跳板。CPU 从跳板首地址取指，执行与原入口被覆盖部分等价的指令。如果某条指令依赖自身地址，例如 ARM64 的 `adr`，把它移到跳板时需要修正，才能继续指向原来的目标。

跳板末尾的分支指令让 CPU 回到原函数的第一条未覆盖指令。这个地址等于原入口地址加上实际覆盖的字节数。跳转保留了前面指令对寄存器和栈所做的修改，因此原函数体可以接着执行。

**跳回原函数体和返回 Hook 是两个不同的动作。** 在 ARM64 上，`my_malloc` 调用跳板时，调用指令会把返回地址写入 `x30`。跳板末尾的普通分支保留这个地址，因此原函数完成分配后，会把分配结果返回给 `my_malloc`。[Arm 的 AArch64 函数调用约定](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst#subroutine-calls)

# PLT 和 GOT

## Android 何时把函数地址填入 GOT？

Android 的动态链接器采用立即绑定。加载调用方时，它就解析外部函数并填写相应的表项，因此第一次和后续的 `malloc` 调用走的是同一条路径。在支持延迟绑定的其他 ELF 环境中，第一次调用可以先触发符号解析，再将结果填入 GOT 供后续调用使用。[Android bionic 对绑定时机的说明](https://android.googlesource.com/platform/bionic/+/main/libc/include/dlfcn.h)
