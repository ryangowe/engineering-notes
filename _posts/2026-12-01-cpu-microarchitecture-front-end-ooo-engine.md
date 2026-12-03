---
layout: post
title: 'CPU Microarchitecture: Front-End & OOO Engine'
date: 2026-12-01 22:41 -0800
---

这是 *Performance analysis and tuning on modern CPUs* 第三章
CPU Microarchitecture 的阅读笔记。

以 Intel Golden Cove 为例，说明顶部黄色部份的 CPU Front End 以及蓝色部份 OOO Engine 是如何工作的。

![[Block diagram of a CPU core in the Intel Golden Cove Microarchitecture.png]]

## Hazard: 要重叠指令执行所必须承担的风险

要提高 CPU 的效率，
最核心的想法就是把数据/指令从 FIFO 的队列转移到全连接或部份全连接的数据结构或者物理结构里。
但数据依赖或者超出预期的停顿都是会真实发生的，所以要重叠执行就必须要做可能需要出错回滚的推测执行。
例如我们用 BPU 来使得能够平稳的获取新指令，但 BPU 推测的下一个指令可能出错。

**structural hazards** 
两条指令使用同样的硬件资源。
假设我们只有一个可用的加法执行单元，那么两条涉及加法的指令就不能在同一个周期执行。

**data hazards**
程序会存在数据依赖。一条指令可能会依赖另一条指令的结果。有三种类型

- read-after-write RAW, 写后读
- write-after-read WAR, 读后写
- write-after-write WAW, 写后写

*这里都只考虑只涉及寄存器的读写*

```
R1 = R0 ADD 1
R2 = R1 Add 2
R1 存在写后读 hazard，需要避免读到写之前的值

---

R1 = R0 ADD 1
R0 = R2 Add 2

R0 存在读后写 hazard，需要避免读取到错误的新值

---

R1 = R0 ADD 1
R2 = R1 SUB R3
R1 = R0 MUL 3

R1 存在写后写 hazard，需要保证写入顺序
```

**control hazards**
程序的函数调用、循环、分支判断会引起跳转。
在这些地方我们需要解析指令或者执行完指令才能知道下一个指令在哪里。


## Branch Prediction Unit 持续提供下一个取指地址

我们可以认为一个程序是 BPU 在驱动运行。
BPU 是这样一个有状态函数, `BPU: address -> address`。
BPU 持续从当前的指令块地址预测下一个指令块地址。

BPU 不需要解析或执行指令，
因此他可以只用一个 cycle 就给出下一个取指地址，远远快于等待指令执行，使得我们能够铺满流水线。
由于 BPU 只用地址进行预测，因此不可能总是正确。如果 BPU 预测错误，就不得不在发现后冲刷流水线。


> [!NOTE] 为什么 BPU 只需要 1 cycle 就能预测跳转并且还有很好的准确率
> 首先 BPU 解耦了查询和更新，查询基本上就是并联查表，所以很快，而更新会更复杂。
> 预测机制利用的两个主要原则是:
> - 时间相关性: 分支的一次执行结果和它下一次执行的结果很可能相同
> - 空间相关性：多个相邻分支的执行结果可能高度相关。
>   比如某一个过程有 10 个不嵌套的 if-else，那么理论有 1024 种执行路径，但程序实际运行 99% 的情况只会踩到 2-3 条路径

## Decode: 解析宏指令并转换为微操作

在 BPU 的引导下，CPU 每个周期从 L1 I-cache 中取出 32 bytes 的 x86 指令。
由于 x86 的指令长度可变，因此需要 Pre-decode 预解码来确定指令的边界。
预解码阶段每个周期最多将 6 个宏指令送入 Instruction Queue。
Instruction Queue 每周期最多将 6 个预解码后的宏指令送入 6 路解码器。
解码器负责将宏操作 macro-ops 转换为微操作 micro-ops，每个周期最多送 6 个微操作进入 IDQ。

**DSB** *Decoded Stream Buffer* 或者叫做 uop cache 可以缓存 macro-ops 到 micro-ops 的转换结果。

**IDQ** *Instruction Decode Queue* 连接 CPU 前端和后端。IDQ 储存至多 144 有序的 uops。

macro-ops 必须要转换为 micro-ops，后端才能够高效的处理。
主要有两点

1. macro-ops 是不定长（1-15 bytes）且不对齐的（编译器只会让 x86 指令在跳转目标对齐），需要解析边界。
2. 一个 macro-op 可能有多个操作，无法被流水线分解；而 micro-op 可以被铺到流水线上执行。

一个 uop 指令包含以下内容:

- Opcode（操作码）：这个 uop 要做什么运算。
- Source operands（源操作数）：可以是寄存器，也可以是 immediate（立即数）。
- Destination operand（目的操作数）：结果写到哪个寄存器。
- Memory operand（内存操作数）的寻址字段：base、index、scale、displacement。真正的地址执行时由 AGU 计算。
- Implicit operand（隐式操作数）：指令里没写出来、但实际会读写的操作数，最典型的是 EFLAGS。

## ReOrder Buffer: 按序 Allocate, 按序 Retire

ROB 用于追踪在 OOO Engine 中被乱序执行的 uop 指令。

当一个指令从 IDQ 进入 ROB 时，会在多个队列分配 entry:

- 分配 ROB entry, 记录指令是否执行完成
- 分配 Reservation Station entry, 追踪 source operands 是否可用。并且同时会根据 Opcode 分配目标执行端口
- 对于涉及内存读写的指令，分配 Load / Store Buffer entry

> [!NOTE] 为什么进入 ROB 就要分配执行端口
> 执行端口分配不会等到有空闲端口再发生，因为 RS 的监控必须足够简单

ROB 中的指令需要按序 retire。
或者说，每个周期只会退休队顶连续的执行完毕的 uop。
对于前方有未 retire 的执行完成 uop, 会留在 ROB 中追踪。

## ReOrder Buffer Rename: 消除 WAR, WAW hazard

CPU 后端 OOO Engien 会乱序执行 IDQ 中的指令，并按照 IDQ 的顺序对外部产生影响。

为了能够乱序执行指令，我们需要处理 data hazards。
在 3 类 data hazards 中，除了 RAW 写后读都可以通过重命名的方式来解决

```
R0 write-after-read hazard

R1 = R0 ADD 1 -> R10 = R00 ADD 1
R0 = R2 Add 2 -> R01 = R20 Add 2

---

R1 write-after-write hazard

R1 = R0 ADD 1  -> R10 = R00 ADD 1
R2 = R1 SUB R3 -> R20 = R10 SUB R30
R1 = R0 MUL 3  -> R11 = R00 MUL 3
```

虽然架构寄存器数量很少 (16 个)，但 cpu 其实有大约 300 个物理寄存器。
不同指令引用的同名架构寄存器，可以被映射到多个不同的物理寄存器中，以消除 WAR 和 WAW。

RAT 用于追踪当前架构寄存器指向哪个物理寄存器。

> [!NOTE] 如果一个写指令退休了，后续指令要怎么读取结果
> 读取不会出错的原因是 RAT 是持久化的，RAT 映射不会跟着指令退休
> 当指令进入 ROB 时：
> 1. 写架构寄存器 R0 的指令，会记录 RAT 中物理寄存器的转移，然后更新 RAT 记录，并标记物理寄存器未就绪
> 2. 后续读 R0 的指令，找到 RAT[R0] 指向的物理寄存器 P；如果 P 就绪、那么进入 RS 时就不依赖物理寄存器，否则转为读取 P
> 
> 当一个将物理寄存器映射从 P0 改到 P1 的指令退休时，回收物理寄存器 P0

## Scheduler / Reservation Station: 追踪源操作就绪以消除 RAW

RS跟踪 uop 所需的资源是否可用，负责两件事

1. 监控指令需要的 source operands 是否就绪
2. 从指定了相同执行端口的就绪指令选择一个执行。*Golden Cove 有 12 个执行端口*

一个指令只有依赖的写入就绪了才会被执行端口执行。

## 如何用 ROB 回滚错误的指令

如果 BPU 给出了错误的预测，那么 ROB 会塞入错误的指令。

由于 ROB track 了所有未退休的指令，使得 CPU 后端可以回滚错误执行的指令。
把错误的指令（以及排在 IDQ/ROB 后面的全部指令），
从 ROB、RS、load/store buffer、IDQ 里直接移除。

还需要回滚 RAT，有两种可能的做法:

- 逆序遍历 ROB, 由于 ROB 记录了被替换的物理寄存器，因此可以逐步替换回去
- 每次重命名记录 RAT 快照。RAT 其实只有 16 个整数。

> [!NOTE] 错误的指令可能退休吗
> 肯定有办法发现。因为退休前面的指令时，任何跳转都全部解码，操作数也都读取了。
> 所以可以发现错误的指令跳转。

> [!NOTE] 为什么不需要回滚物理寄存器
> 因为所有未退休的写入都还保存在未被覆盖的物理寄存器里。
> 回滚 RAT 引用就足够了。

