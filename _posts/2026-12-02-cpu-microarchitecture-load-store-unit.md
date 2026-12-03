---
layout: post
title: 'CPU Microarchitecture: Load-Store Unit'
date: 2026-12-02 19:27 -0800
---

这是 *Performance analysis and tuning on modern CPUs* 第三章
CPU Microarchitecture 的阅读笔记。

以 Intel Golden Cove 为例，说明右下角粉色部份的 LSU 是如何工作的。

![[Block diagram of a CPU core in the Intel Golden Cove Microarchitecture.png]]

## Line Fill Buffer: 追踪对下级缓存的数据读取

我们先考虑最坏情况，load 指令读取的内存不在 L1-DCache，发生了 cache miss。
那么必须要从下级缓存读取数据。

Fill Buffer 有 16 个 slot, 可以记录 16 个缓存行的读取。
所以我们可以有额外的硬件单元对这些记录进行追踪。

对于一个 l1 cache miss 的 load，
它会在 FB 里挂一个 cache line 读取的条目（多个对同一 cacheline 读取的请求会合并进同一条目）。
等待其他硬件负责把数据从下级缓存送到 FB，再通知在等待数据的 load 指令。

> [!NOTE] 为什么 FB 数量很重要
> FB 个数决定了 CPU 同时能有几个 L1 cache miss 的指令在读数据

> [!NOTE] 为什么到达 FB 就直接通知 load
> 不先等待写入 L1，是因为写入 L1 的耗时多且不确定:
> 
> - 写入 L1 需要等待整条缓存行就绪，而 load 只需要部份数据
> - 如果 victim 是脏的，需要先把 victim 写入 L2
> 
> 所以需要的数据进入 FB 后会直接通知 load。
> load 也会同时检查 L1 Cache 和 FB

## store/load uop 的生命周期

store 指令进入 ROB Allocate 阶段后，
会分配一个 ROB entry, 一个 Store Buffer entry, 并进入 RS 
(*可能占用一个 RS entry 发射两次，也可能占用两个 entry*)。

store uop 是一个 micro-fused uop, 在执行时会拆为两个 uop:

- STA (store address): 使用 AGU port 计算虚拟地址，再通过 TLB 翻译为物理地址，写入 Store Buffer
- STD (store data): 使用 STD port, 读取对应的寄存器，将数据写入 Store Buffer

两个指令发送给执行端口，store 就可以从 RS 离开。然后 ROB 可以尝试将 store 退役。
由于 store 指令不写寄存器，所以它看起来提前退休了。

Store Buffer 的追踪周期最长。当 store 指令从 ROB 退役时，仍然保留在 Store Buffer 中，并标记为以退役。
Store Buffer 中的退役 store, 数据会按照顺序被 commit, 写入 L1-DCache，至此对外部可见。

> [!NOTE] Store Buffer 也会使用 Line Fill Buffer
> store 指令一定要写入 L1-DCache 再逐步 write-back 到下级的缓存/内存。
> 所以如果 cacheline 不在 L1-DCache 内，需要通过 FB 来读取。

load uop 在 OOO engine 中会更简单。
RS 只需要监控分配的 AGU 是否空闲，以及对应写物理寄存器是否被写入。
由 LSU 负责将数据写入寄存器。

## 如何解决数据依赖: store-to-load forwarding

对于只涉及寄存器的读写，可以通过重命名和按序退役来解决。这本质是因为架构寄存器少而物理寄存器多。
而对内存地址的读写无法靠重命名。

由于 Store Buffer 同样是按照顺序生效的 ------ 
指令要等到退役才会按照顺序写入 cache ------
所以 WAW，WAR 的数据依赖可以被 Store Buffer 解决。

> [!NOTE] WAR 是怎么解决的
> 我们需要防止的是， load 读到后续 store 写的值。
> 而 store buffer 会保留 store 指令直到退役才 commit, 
> 所以前面的 load 指令不会错误的读取到后面的 store。

剩下未解决的是 RAW。
LSU 在处理 Load Buffer 中的读指令时，
会同时从 L1-DCache (以及 TLB), Line Fill Buffer, 和 Store Buffer 读取。
ROB allocate Load Buffer entry 的同时，会在 entry 内记录此刻的 Store Buffer 位置。
所以 load 指令可以提前去 Store Buffer 里读取那些排序在自己前面且未 commit 的 store 结果。
这个优化叫做 store-to-load forwarding。

> [!NOTE] store-to-load forwarding 存在 hazard 的部份
> store-to-load forwarding 仍然需要投机。
> 因为在处理一个 load buffer entry 时，排在前面的 STA 指令并不一定全部执行完毕。
> 也就是说可能存在排在前面的往位置地址写入的指令。
> 需要选择等待地址被计算出来，或者推测是往不相关地址写入，发现重叠再回滚。

## x86 / ARM / CPP 内存序

x86 是强内存序的。我们考虑以下顺序:

- store -> store: store buffer FIFO 按照顺序 commit
- load  -> store: store commit 晚于 store retire 晚于 load retire
- load -> load: 靠多核 snoop *书里没提*
- store -> load:  不保证写一个地址再读另一个地址的内存排序

对于 ARM 来说，只保证相同地址的内存序。
对于不同地址的 store buffer 可以相互跨越 commit。

在 x86 平台， CPP 的 load acquire 和 store release 都会被编译为 mov,
和 relaxed 相同。

> [!NOTE] ARM 需要怎么保证 store -> store 的顺序
> 如果是不同地址的 t1 store x -> t2 store y, 
> 需要 t1 store release x -> t2 load acquire x -> t2 store y 来间接排序

> [!NOTE] CPP 原子变量做了什么
> 1. 防止撕裂: 如果不是原子变量，编译器可能生成多条指令来读取一个变量；或者变量可能没有内存对齐
> 2. 正确的读改写指令: 编译器不会生成孤立的读和写
> 3. 防止编译器假设单线程: 防止编译器把读写对其他线程的副作用优化掉
>
> 其中 volatile 只能做到 3 

