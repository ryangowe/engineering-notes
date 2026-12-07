---
layout: post
title: Core Design of TCMalloc
date: 2026-12-04 14:20 +0800
---

本文尝试说明 TCMalloc 早期版本的一些设计。
从宏观上讨论 TCMalloc 的内存分配策略。

![[tcmalloc_internals.png]]

*本文不讨论 Per-CPU cache 和 Hugepage aware page heap*

## 最简单的内存分配器实现思路

内存分配器的核心是管理空闲的内存块。
在 *CS:APP* 中，提到了 boundary tag 方法: 
对于每个内存块，在头尾用 4 byte 记录块大小和块是否分配的信息。
这样可以形成一个隐式的双向链表。

> [!NOTE] 如何在这样的双向链表上前后移动
> - 当前块地址加上 header 记录的大小跳到下一个块
> - 从紧贴的上一个块 footer 读取上一个块的大小信息，当前块地址减去上一个块大小跳到上一个块。

在分配内存时，我们需要在链表上启发式的找到尽量小且能放下请求的块，偏移指针去掉头部，然后分配给用户。
如果块太大需要分裂为两个块。

在回收内存时，通过块首尾的元信息，将块加回链表。可能需要合并连续的未分配内存块。

这样的最小实现性能会很低，主要原因是几点:

1. 数据结构过于通用。双向链表只是记录了每个内存块，没有为了内存分配这个问题提供特化的信息。
2. 没有在空间和时间上做合理 trade-off。boundary tag 可以分配任意按 16 对齐的内存。但其实并不需要那么紧凑。
3. 没有对热点优化。大多数频繁的内存分配都是小对象，而上述做法把所有分配都平等对待。
4. 没有考虑多线程。任何内存分配都需要加锁。

## TCMalloc 设计的动机和优势

TCMalloc 的核心优势是减少了线程间内存分配的竞争。
对于频繁分配回收的小对象，TCMalloc 很少需要对 malloc / free 加锁。
这是因为 TCMalloc 拥有 thread cache 的 free list。
每个线程可以优先通过 thread cache 锁持有的空闲块进行内存分配，
直到线程内的块被耗尽才需要加锁向共享的 central free list 进行申请。

## Page & Span & Arena: 管理从 OS 申请的内存

TCMalloc 几乎自己实现了一套页表来管理从 OS 申请的内存。

TCMalloc Page 和 OS Page 基本一致。
TCMalloc 将地址分割为 8 KiB (2^13) 对齐的 page，以 page 为管理 OS 内存的最小单位。

TCMalloc 用 span 打包一组连续的 page。span 既是指的连续一段 page, 也是一个实际的内存对象。
span 会记录需要的元数据，作为 TCMalloc 内部分配回收内存的管理单位。

TCMalloc 用基数树 （PageMap）来记录 page 到 span 的映射，以支持地址到 span 的查询。
*(我们知道页表也是基数树，所以说 TCMalloc 基本又实现了一套页表)*。

![[tcmalloc-pagemap.png]]

在上图的结构中，
Root Pagemap 可以靠 OS 给 bss 段 mmap 来分配内存，Page 只是一种概念，所以这两者不需要管理内存。
但其他部份需要 TCMalloc 自己管理内存。

pagemap 和 span 其实也是通过 mmap 来分配内存的。
在 TCMalloc 中, 我们用 Arena 来减少 mmap 次数以更少的进入内核。

Arena 可以用于管理不记名的内存分配。
它通过 mmap 申请一块较大的内存，然后记录这块内存的起止位置。
后续 TCMalloc 通过调整 arena 内的起点指针来分配内存。
*这些内存不会还给 OS。*

> [!NOTE] 这套管理机制浪费了多少内存
> 假设我们将 48 位地址 (通常虚拟内存只用到 48 位) 拆分为 11/12/12/13 的地址段。
> 我们需要 3 级页表管理前三段，最后一段作为页偏移。
>
> 启动时，
> root pagemap 会消耗 2^11 x 8 Bytes = 16 KiB 的内存。
>
> 从每个分配的页来看，每分配 8 KiB 内存，会有 3 级的页表指针和至多一个 span 来对页进行管理。
> 假设 span 有 128 Bytes。那么每个页面额外消耗至多 152 Bytes，占比很少。

> [!NOTE] span 合并后如何回收掉多的 span 对象
> 首先 span 会合并，但被合并掉的 span 内存不会还给 OS。
> 我们用额外的 free list 作为对象池来管理空闲的 span 对象。
> 另外 pagemap 则完全不用考虑回收。

## 侵入式 Free List 内存池

假设我们只为特定的对象或者只为特定长度的对象分配内存。那么可以做哪些优化？

最大的好处是完全不需要再记录分配的对象大小，不再需要额外的 boundary tag。

假设有一块内存空间，以至少 8 bytes 的间隔划分 slot。
对于所有没有被分配的空闲 slot， 储存的是指向下一个未分配 slot 地址的指针。
对于被分配的 slot，在回收前单个 slot 内的数据都由持有者管理。
分配者再额外持有一个指针指向第一个未分配地址。

现在分配者有一个可以串联全部空闲块的单向链表。
由于所有内存分配都是定长的，我们只需要 FILO 的栈就可以处理内存分配，单向链表足够。

这个设计还有一个额外的好处。它不需要记名谁持有了这些被分配的内存块。
或者说它没有一个二值的标签来标记内存块是占用还是空闲。
只要拥有多个链表头，就可以在一块连续内存上放置多个不重叠的 free list。

![[tcmalloc-free-list.svg]]

*红色是一个 free list 所管理的 slot, 绿色是另一个 free list 所管理的 slot, 灰色是分配给用户的 slot*

对于同样的一块内存，我们可以先让一级的分配者持有所有 slot。
一级的分配者先将 slot 作为指针分配给二级分配者。
二级分配者再将 slot 继续分配。

我们可以有一个全局的 free list，以及每个线程各自一个 thread local 的 free list。
slot 先从全局 list 加锁批量转移到 thread local list, 后续无需加锁就可以分配给用户。

> [!NOTE] 从线程 A 分配的内存到线程 B 释放会发生什么
> 会有这样的疑惑是因为混淆了所有权。
> 独占的只有表示内存归属的指针，而虚拟内存空间本身是共享的。
>
> 这样的转移释放并不存在特殊性，只是一个 slot 从 A 转移到 B 了。

## Size Class: 将小对象分级

TCMalloc 将 [0, 256 KiB) 的内存分为了不同的 size class。

对于这些小对象的内存分配请求，TCMalloc 会用对应的 (向上对齐) 的 size class 来处理。
每个 size class 都有自己的 free list。

![[tcmalloc-size-class.png]]

上述的做法听起来有点问题，因为没有人在记录地址对应的内存大小。
当用户调用 `free(p)`，TCMalloc 如何知道之前分配给 p 的内存大小？

这个信息记录在 span 里。当 span 被用于分配定长小对象时，会记录所属的 size 级别。
而每个地址都可以通过 pagemap 查到所属的 span。
这样 TCMalloc 可以将地址插入对应的 size class。

## Central Free List & Thread Cache

free list 数据结构的好处就是可以从一个全局的 free list 分配给 thread local 使用。

**Central Free List** 对每一级的 size class 都具有两层链表。
一层是这一级别对象所属的全部 span 的普通链表，central free list 拥有这些 span 用于切分内存块。
另一层则是内存块的 free list。

> [!NOTE] span 的链表如何组织
> span 内部有空间存前后 span 的指针

**Thread Cache** 对每一级的 size class 拥有内存块 free list。
thread local 先加锁向 central free list 批量申请对象，在 user code 申请对象时可以无锁分配。

> [!NOTE] span 内部全局记录了分配的对象数量，如何避免加锁
> 在从 central 向 thread local 转移时就已经更新了记录。

## Page Heap: 定长 Span 池

![[tcmalloc-PageHeap.svg]]

我们用 128 个链表管理分别拥有 1 ~ 128 个 page 的空闲 span。
其中链表的上下节点写在 span 内部，形成环形双向链表。

对于超出 128 pages 的 span，用 std::set 管理。

> [!NOTE] std::set 的内存谁管理
> 靠 Arena 和 set 节点的对象池管理

对于超过小对象限制的中/大对象，可以直接 ceil 对齐到 page 倍数大小，通过 page heap 进行分配。
分配的大小信息由 span 自己的大小记录。

## TCMalloc 内部内存调度

**Page Heap** 拥有全部从 OS 申请但空闲的 Span。

page heap 存在内部调度，即 span 可以分割或合并:

- 当一个 span 从被占用变回空闲、还给 page heap 时，用 pagemap 检查地址相邻的 span，尝试进行空闲 span 合并。
- 当 page heap 接到 n 个 page 的分配请求时，可以从更大的池子分割 span 进行分配。

page heap 的分配请求主要来自 central free list 和中/大对象的分配。

**Thread Cache** 和 **Central Free List** 会交换定长的内存块。
当 thread 申请一个 slot 的内存时，如果 thread cache 对应的 free list 为空，
会向 central free list 申请一批内存块。
当 thread 将内存块还给 thread cache 时，
如果发现空闲内存块过多，会还一批给 central free list。

> [!NOTE] 如何 trade-off 单线程浪费的空间和向 central free list 加锁申请的次数
> TCMalloc 使用一种慢启动算法，参考 <https://gperftools.github.io/gperftools/tcmalloc.html>
> 
> 简单来说，每个 size class 有一个固定的搬运个数上限 n（主要由一次搬运的字节数确定）。
> 两侧的搬运（分配或释放）都至多搬运 n 个。
> 
> 当 thread cache 的 free list 容量从 1 扩张到 n 前，每次和 central 交换都会让容量 +1。
> 到达 n 则认为这个 size class 为热点，容量会快速 ±n 以尝试匹配线程需要的容量。

**Central Free List** 会在某个 size class 的内存块被分配完毕后向 page heap 申请一批 page 用于切块。

![[tcmalloc-memory-flow.svg]]
